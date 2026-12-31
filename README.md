# Minecraft Forge 版 一键下载安装启动脚本

> 一个**单文件、纯 Windows 命令行**的 Minecraft Java 版 + **Forge** 一键安装启动脚本。
> 双击运行 → 自动装好 Java → 下载原版 → 调用 Forge 官方安装器安装加载器 → 合并父子版本参数 → 离线/正版账号启动。
> 不需要 HMCL、PCL2 等第三方启动器。

`Windows 10 1803+` · `纯 cmd + PowerShell` · `国内镜像优先` · `自动装 Forge` · `离线 / 正版登录` · `可选 mod`

---

## 这是什么

一个 `.txt` 文本文件，里面是完整的 Windows 批处理命令。复制一份改名为 `Minecraft-Forge版.bat` 双击运行，它就会：

1. 检查本机有没有 Java，没有或版本不够就自动装 **OpenJDK 27**（便携版，装在游戏目录里，不改系统环境变量）；
2. 优先走国内高速镜像（BMCLAPI、清华、华为云、GitHub 加速站）下载原版游戏文件，失败自动回退 Mojang 官方源；
3. 自动选该游戏版本最新的 Forge（或你指定的版本），下载 **Forge 官方安装器** 并调用它完成安装；
4. 合并原版与 Forge 的启动参数，用离线账号或正版微软账号启动游戏；
5. 下次再运行时跳过下载和安装，直接启动。

**它不是什么**：

- 不是通用的 mod 管理器，不提供图形界面；
- 不支持 Forge 以外的加载器（该用 Fabric 请用主脚本，NeoForge 请用 HMCL/PCL2）；
- 对 1.12.2 及更早的老版本只做了兼容处理，未充分实测（那些版本还必须 Java 8）。

---

## 快速开始

### 方式一：双击

1. 把 `Minecraft-Forge版.txt` **复制**一份，重命名为 `Minecraft-Forge版.bat`；
2. 双击运行；
3. 等它自动完成下载、安装 Forge 和启动。

游戏会安装到 **脚本所在目录下的 `MC\` 文件夹**。例如脚本放在 `D:\脚本\`，游戏就在 `D:\脚本\MC\`。

### 方式二：带参数指定版本（推荐，不用改文件）

```bat
Minecraft-Forge版.bat 26.1.2 64.1.8
```

- 第 1 个参数 = 游戏版本（如 `26.1.2`、`1.21.4`、`1.20.1`）；
- 第 2 个参数 = Forge 版本（可省略，省略时自动选该游戏版本的最新 Forge）。

这个方式的好处：**不用编辑脚本**，也就不会因为编辑器把文件存成 UTF-8 而触发 cmd 的解析问题。

---

## 配置项

用记事本打开脚本，改**文件顶部配置区**等号右边的值。注意：**不要加空格、不要再套引号**。

```bat
REM 游戏版本：Forge 必须对应具体版本，建议 26.1.2 / 1.21.4 / 1.20.1
set "MC_VERSION=26.1.2"
REM 离线登录用户名：3-16 位字母、数字或下划线，不要中文和空格
set "PLAYER_NAME=Steve"
REM 分配给游戏的最大内存
set "MEMORY=4G"
REM 1 = 国内镜像优先（推荐）   0 = 只用官方源
set "USE_MIRROR=1"
REM 本机没有 Java 时要安装的 OpenJDK 主版本号
set "JAVA_MAJOR=27"
REM Forge 版本：留空 = 自动选最新；也可填短版本号如 64.1.8
set "FORGE_VERSION="
REM 登录方式：offline = 离线账号（默认）   msa = 正版微软账号
set "LOGIN=offline"
```

### ⚠️ 编码注意（重要）

脚本的 `.txt` 是 **ANSI/GBK 编码 + `chcp 936`**，**不是 UTF-8**。

原因：在 `chcp 65001`（UTF-8）下，cmd 解析 `if (...)` 块里的中文行会出现按字节错位截断，产生 `'RGE_VERSION' is not recognized` 之类的诡异报错。

因此：**用记事本改配置后，保存时请选「ANSI」编码**；更省事的办法是用上面的命令行参数，根本不要改文件。

---

## 运行流程

```
[1/7]   检查 Java 运行环境        → 内置 java？系统 java？都没有 → 装 OpenJDK 27
[2/7]   获取版本清单             → BMCLAPI 拿 version_manifest_v2.json，确定游戏版本
[3/7]   解析版本文件             → 算出原版需要的库、classpath、所需 Java 版本
[3.5/7] 检查并安装 Forge 加载器    → 解析 Forge 版本 → 下载官方安装器 → 预热依赖 → 安装 → 合并参数
[4/7]   检查 Java 版本是否满足    → 版本要求高于当前 Java 时补装 OpenJDK 27
[4.5/7] 正版登录（仅 msa）       → 微软 device code 登录（仅当 LOGIN=msa）
[5/7]   下载核心文件             → 原版依赖库 + 客户端 jar + 资源索引 + 日志配置 + Forge 补充库
[6/7]   下载资源文件             → 数千个贴图/音效/语言文件，curl 并行 24 线程
[7/7]   生成启动参数并启动       → 写入 tmp\args.txt，用 java @argfile 启动
```

### 3.5 步 Forge 安装内部流程

1. **解析版本**：BMCLAPI maven 元数据 → BMCLAPI forge 版本接口 → 官方 maven，取该游戏版本下最新的 Forge；都失败时沿用已安装/缓存的版本；
2. **下载安装器**：`forge-installer-<游戏版本>-<Forge版本>.jar`（走 BMCLAPI maven 镜像），文件名带版本，避免新旧版本串用；
3. **预热依赖（关键）**：从安装器 jar 里读取 `install_profile.json` 和 `version.json`，把里面的 50+ 个依赖全部通过 **BMCLAPI maven 镜像** 预先下载到 `libraries/`，这样安装器基本只需做本地 patch；
4. **无头安装**：`java -jar 安装器 --installClient <MC目录>`，自动准备 `launcher_profiles.json` 和原版客户端 jar；失败自动重试，最多 3 次，仍失败时把安装器日志最后 12 行打印到屏幕上；
5. **合并参数**：读取安装器生成的 `versions\<游戏版本>-forge-<Forge>\.json`，与原版版本 json 合并：
   - 库按 Maven 坐标 `group:artifact:classifier` 去重，**Forge 优先**（保证 Forge 的 client jar 和它指定的 asm 版本生效）；
   - 主类换成 Forge 的（`net.minecraftforge.bootstrap.ForgeBootstrap`）；
   - 追加 Forge 的 JVM / 游戏参数（如 `--launchTarget forge_client`）；
   - 路径全部转成绝对路径（Forge 的 ModLauncher 要求），`args.txt` 用系统 ANSI 编码写（Java 按本地编码解析参数文件）。

---

## 下载源与回退顺序

| 内容 | 国内镜像（优先） | 官方源（回退） |
|---|---|---|
| 版本清单 | `bmclapi2.bangbang93.com` | `piston-meta.mojang.com` |
| 版本 JSON / 客户端 jar | `bmclapi2.bangbang93.com` | `piston-meta.mojang.com` |
| 原版依赖库 | `bmclapi2.bangbang93.com/maven/` | `libraries.minecraft.net` |
| 资源索引 / 资源对象 | `bmclapi2.bangbang93.com/assets/` | `resources.download.minecraft.net` |
| Forge 安装器 / 依赖 / 预热库 | `bmclapi2.bangbang93.com/maven/` | `maven.minecraftforge.net` |
| Forge 版本列表 | `bmclapi2.bangbang93.com/maven/.../maven-metadata.xml`、`.../forge/minecraft/<版本>` | 官方 maven |
| OpenJDK 27 | 清华 Adoptium → 华为云 → `ghfast.top` → `gh-proxy.com` → `ghproxy.net` | `api.adoptium.net` |

`USE_MIRROR=0` 时跳过所有国内镜像，只用官方源。

---

## 目录结构

```
脚本所在目录\
├─ Minecraft-Forge版.txt        ← 本脚本（复制改名为 .bat 运行）
├─ Minecraft-Forge版.bat        ← 通常直接改名的成品
├─ README-Forge.md              ← 本文件
└─ MC\                          ← 运行后自动生成
   ├─ java\                     OpenJDK 27 便携版
   ├─ versions\
   │  ├─ 26.1.2\               原版版本 json + 客户端 jar
   │  └─ 26.1.2-forge-64.1.8\  Forge 安装后生成的版本 json
   ├─ libraries\                依赖库（含 Forge 安装器生成的 client/universal/shim jar）
   ├─ assets\                   资源文件
   ├─ natives\                  原生库临时目录
   ├─ game\                     游戏数据：saves 存档、options.txt、config、resourcepacks
   │  └─ mods\                  **Forge 模组放这里**
   ├─ logs\latest.log           游戏日志（启动失败先看这里）
   └─ tmp\                      下载清单、安装器、args.txt、安装日志等
      └─ forge-install.log      Forge 安装器日志
```

> 存档在 `MC\game\saves`，想备份整个游戏直接拷 `MC` 文件夹即可。

---

## 装 mod

把 Forge 版 mod 的 `.jar` 直接丢进 `MC\game\mods`（不用解压），重新启动即可。

注意：
- mod 必须和 **游戏版本 + Forge 版本** 匹配（26.1.2 的 Forge mod 不能丢进 1.21.4）；
- 1.21.x 之后不少 mod 转向了 **NeoForge**，下载时认准 Forge 版；
- 装 mod 后建议把 `MEMORY` 提到 `6G`~`8G`。

---

## 常见问题（FAQ）

**Q：双击打开了记事本，没有运行？**
`Minecraft-Forge版.txt` 是文本，要复制改名为 `.bat`（或直接用现成的 `Minecraft-Forge版.bat`）再双击。

**Q：提示「需要预热 0 个安装依赖」，正常吗？**
正常。说明这台机器之前已经把 Forge 安装器需要的依赖下好了，直接复用，不需要再下。

**Q：卡在「正在运行 Forge 安装器」重试 3 次后失败？**
看窗口里自动打印的安装器日志最后 12 行，或完整日志 `MC\tmp\forge-install.log`。
最常见原因：网络连不上 `maven.minecraftforge.net`（安装器预热后仍需本地 patch，但个别文件可能仍要联网）。
可多跑几次，或用参数指定一个旧一点的 Forge 版本，或先手动检查网络。

**Q：主类找不到：`ClassNotFoundException: net.minecraftforge.bootstrap.ForgeBootstrap`？**
这是参数文件的编码问题：Java 解析 `@args.txt` 用的是系统 ANSI 编码，脚本已强制用 ANSI 写 `tmp\args.txt`，如果你的系统区域设置不是中文，可以试着把文件保存为对应的系统编码；另外确认 `MC\versions\26.1.2-forge-64.1.8\` 和 `libraries\net\minecraftforge\bootstrap\` 下的文件都在。

**Q：`'RGE_VERSION' is not recognized`、`'ORGE_VERSION' is not recognized` 这类奇怪报错？**
这是脚本被编辑器改成 UTF-8 保存后触发的 cmd bug（`chcp 65001` + 块内中文行错位）。请确认打开脚本后用记事本另存为 **ANSI** 编码，或直接用命令行参数，不要编辑文件。

**Q：能不能用正版账号登录？**
可以：把 `LOGIN` 改成 `msa`，或用主脚本同样的方式登录微软账号；登录后皮肤、正版服务器都能用。

**Q：能不能进正版服务器？**
用 `LOGIN=offline` 不行；用 `LOGIN=msa` 登录自己的正版账号后可以。

**Q：怎么彻底卸载？**
删掉脚本旁边的 `MC` 文件夹即可。JDK 也装在 `MC\java`，不改系统环境变量、不写注册表。

**Q：想要 Fabric 而不是 Forge？**
用主脚本 [Minecraft一键下载启动.txt](Minecraft一键下载启动.txt)（支持 `MOD_LOADER=fabric`）。

**Q：老版本 1.12.2 / 1.16.5？**
这些需要 **Java 8**，脚本只会装/使用 OpenJDK 27（或系统已有 Java）。可以填版本号下载，但启动大概率崩溃，需要自己装 JDK 8。另外 Forge 对 1.12.2 的版本依赖和安装方式和 1.21.x 差异很大，未实测。

**Q：Forge 版本自动解析失败？**
用命令行参数指定具体版本，例如 `Minecraft-Forge版.bat 26.1.2 64.1.8`，或把 `FORGE_VERSION` 改成具体版本号。

---

## 已知限制

- 只支持 **Windows**（依赖 cmd / curl / tar / Java 的 Windows 路径）。
- 只支持 **Forge** 加载器；Forge 官方安装器必须有网络，且依赖它自己的下载源（脚本已做镜像预热，但不能保证 100% 离线安装）。
- Forge 是按游戏版本发布的，`MC_VERSION` 必须填具体版本。
- 1.21.x 之后不少 mod 只发 NeoForge 版本，Forge 生态弱于 NeoForge/Fabric。
- 旧版本（≤1.16.5）需要 Java 8，脚本不会自动装 Java 8。
- 版本建议 1.13 及以上；1.12 及更早的旧版启动参数格式（`minecraftArguments`）只做了兼容，未充分实测。
- 控制台游戏日志是 XML 格式（Minecraft 官方行为），不是脚本问题。
- 脚本文件必须保持 **ANSI/GBK** 编码，编辑时别存成 UTF-8。

---

## 实测记录

在 Windows 10 22H2（19045）、系统已装 Java 21 的机器上完整跑通：

- **1.21.4 + Forge 54.1.22**：安装器首次因 `org.jline` 下载超时中断，脚本重试后成功生成 `forge-1.21.4-54.1.22-client.jar`（29 MB）；启动日志 `ModLauncher running` → `MinecraftForge v54.1.22 Initialized` → `Setting user: Steve` → `Sound engine started`。
- **26.1.2 + Forge 64.1.6**：自动解析版本、预热依赖（0 个需要，已缓存）、合并 96 个库，启动成功。
- **26.1.2 + Forge 64.1.8**：修复安装器缓存按版本命名后，安装 → `MinecraftForge v64.1.8 Initialized` → `Setting user: Steve` → `Backend library: LWJGL version 3.4.1+2` → `Sound engine started`，进主菜单。
- 放一个 Forge mod（entityculling-forge）进 `MC\game\mods` 后，日志出现 `Found mod file ... of type MOD with provider {mods folder locator at ...}`，确认 Forge 能加载 mod。

---

## 免责声明

- 本脚本仅用于个人学习、离线试玩与教学演示。**Minecraft 是 Mojang / Microsoft 的商业软件，请购买正版**。
- 脚本只从 Mojang 官方源、BMCLAPI 镜像、MinecraftForge 官方源下载公开文件，不包含、不打包、不修改任何游戏文件；不执行任何未经用户要求的第三方程序（只会调用 Forge 官方安装器完成安装）。
- 离线账号不提供任何绕过正版验证的能力，请勿用于侵权用途。

---

## 相关文件

| 文件 | 作用 |
|---|---|
| `Minecraft-Forge版.txt` | 本脚本（Forge 版），复制改名为 `.bat` 运行 |
| `Minecraft-Forge版.bat` | 可直接运行的成品 |
| `Minecraft一键下载启动.txt` | 原版 / Fabric 版脚本 |
| `README.md` | 主脚本的说明文档 |
| `README-Forge.md` | 本文件 |
