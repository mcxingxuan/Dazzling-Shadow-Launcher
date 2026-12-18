# Dazzling Shadow Launcher（DSL）

> 液态玻璃风格的 Minecraft Java 版启动器。Avalonia 11 · Skia 自绘 · .NET 8 · GPL-3.0
>


Dazzling Shadow 把「版本清单 → 补全文件 → 选择 Java → 组装参数 → 启动游戏 → 崩溃归因」这条完整链路收进一套会流动的液态玻璃界面里。不是界面演示：Windows 与 Linux 桌面版都打通了完整启动链，在装有对应 Java 的机器上可直接启动原版。Android 版当前交付界面、资源、实例、版本文件下载与诊断工具，JVM / 渲染引擎仍在第二阶段。

## 平台支持

| 平台 | 包 | 启动 Java 版 | 开服 | 陶瓦联机 | Java |
| --- | --- | --- | --- | --- | --- |
| Windows x64 | 单文件 exe（`.zip`） | 支持 | 支持 | 内置 x64 核心 | 自动发现 / 手动指定 |
| Linux x64 | 免 FUSE 单文件程序 | 支持 | 支持 | 内置 x64 核心 | 自动发现 / 手动指定 |

两个平台共用同一套 Avalonia 代码，功能一致：下载中心、实例导入导出、陶瓦联机、16 个服务端核心、
崩溃分析、主题与多语言都在。**本版不再提供 Java 在线下载**，Java 由用户自行安装（Windows 装
Adoptium Temurin / Zulu / Microsoft OpenJDK 均可，Linux 用发行版包管理器），启动器只负责扫描、
选择并调用。Android 版不在本版范围内。

## 功能

**开服（原版 + 十五个核心）**
- 当前核心：Vanilla、Paper、Purpur、Spigot、Leaves、Leaf、Folia、Mili、Luminol、Fabric、Forge、NeoForge、SpongeForge、Mohist、Youer、Silkard
- 原版与十五个服务端核心统一入口，全部走官方地址：原版 Vanilla（`piston-meta.mojang.com` 版本 json 的
  `downloads.server`）、Paper（`fill.papermc.io/v3`）、Leaves（`api.leavesmc.org/v2`）、
  Luminol / Lophine（GitHub Releases）、Mohist（`mohistmc.com/builds-raw`）、
  Youer / Silkard（`api.mohistmc.com/project/{项目}` + `builds-raw` 构建目录）
- MohistMC 家族按官网下载中心拆分：Mohist（Forge + Bukkit）、Youer（NeoForge + Paper/Purpur）、
  Silkard（Fabric + Bukkit/Spigot），三个都能直接下载
- 版本按数字段排序，正式版排在 `-rc` / `-pre` 前面；构建列表显示 build 号、渠道、体积
- 一键创建：下载核心 → 生成 `eula.txt` 与 `server.properties`（中文 MOTD 按 Properties 规范转义）→ 就绪
- 构建列表按官方元数据标注装载器版本（如 `build 1035 · NeoForge 26.3.0.118`），构建倒序排列
- 进程托管：`java -Xms/-Xmx -jar <core> nogui`，stdout / stderr 双流实时进控制台并落盘
  `.servers/<id>/logs/console.log`，stdin 支持 `say` / `op` / `whitelist` 等原生命令
- 在线人数从日志 `joined the game` / `left the game` 统计，停止时先发 `stop` 等 25 秒再杀进程树
- Java 版本自动对齐：1.21 与 1.20.5+ 要 21，1.17–1.20.4 要 17，≤1.16.5 要 8，26.1 起的年份版本要 25
- 服务端默认完全隔离：`<软件根>/.servers/<服务器>/` 一个服务器一个目录，核心、world、mods、插件、配置都不和客户端共用
- 内网穿透：托管用户自己的 frpc（OpenFrp / ChmlFrp / SakuraFrp 通用），只负责进程与日志，不碰账号

**启动链**
- 版本清单智能源优先官方、慢时切国内镜像，磁盘缓存 + 离线回落
- 安装计划纯函数生成：客户端 jar、libraries、natives、资源索引、全部资源对象、Log4j 配置
- 2 MiB 起的分段 Range 并发下载、`.part` 断点续传、SHA-1 校验、镜像失败自动切换
- `inheritsFrom` 链式合并（Forge / NeoForge 风格版本可直接解析）
- Mojang 规则求值（操作系统 / 架构 / features），natives 按平台分类器选择
- modern `arguments` 与 legacy `minecraftArguments` 两种参数格式，占位符完整替换
- Java 自动发现（JAVA_HOME / PATH / 各平台安装目录），读取 `java.version` 选主版本
- 进程 stdout/stderr 双流落盘，令牌自动脱敏，退出后做崩溃签名归因
- 内存分配：自动按本机内存 1/4（2–8 GB）或手动按实例值；启动前可回收启动器工作集
- 个性化：五套主题（炫影蓝 / 极光紫 / 曜石青 / 暖砂橙 / 浅色玻璃）即时切换，液态动效开关，并可选择本地照片作为背景、本地 MP3 / WAV 作为启动器音乐
- 液态背景强化：六层极光光晕、两条漂移光束、四条带镜面高光的焦散波带，静态时仍保留完整光感

**账户**
- 离线账户：MD5 v3（与离线服一致）或随机 v4 UUID
- 微软正版：设备码登录（MSA → Xbox Live → XSTS → Minecraft），令牌过期自动刷新
- 外置登录（Yggdrasil）：默认 `https://mcskin.ml/api/yggdrasil`，登录/刷新令牌，启动时自动下载并注入 authlib-injector

**版本与内容**
- 版本清单按 **正式版 / 预览版 / 远古版 / 愚人节版** 分类，频道计数实时更新
- 资源社区（v2.5.7）：搜索卡重新设计，名称 / 来源 / 版本 / 加载器 / 类型五项条件，版本可直接手填，类型按 Modrinth 分类标签筛选；筛选以 facets 组合下发
- 资源详情（v2.5.10）：重新设计；版本按游戏版本分组卡片，当前实例对应的版本组默认展开，组内逐版本列出并点行下载；顶部列「前置资源」，每项可点进详情；工具栏含「转到 Modrinth / 转到 MC百科 / 复制名称」
- 资源分页：每页 40 条，底部分页为「首页 / 上一页 / 第 N 页 / 下一页」并可输入页码跳转；切分类自动重置加载器与类型，翻页后列表回顶（实测「全部资源」共 14.9 万条）
- 资源卡图标：Modrinth 封面本地缓存到 `DSL/cache/icons`，网络失败时回退为分类徽标，列表不再出现空白图标
- 资源安装：按当前实例版本挑选兼容文件，SHA-1 校验后装进对应目录；模组安装前读取 required 前置并询问是否一起安装
- Java 运行时：不随包内置，也不提供在线下载；设置页「扫描本机 Java」列出 JAVA_HOME、PATH、`/usr/lib/jvm`（Windows 为各 JDK 安装目录）里的运行时，也可手动指定 `java` / `javaw.exe` 路径

**界面（v1.5 系列重写）**
- 液态玻璃主题：1400×880 无边框窗口，232px 浮动玻璃侧栏，24–26px 大圆角与发光选中点
- `LiquidBackdrop` 用 Skia 实时绘制：深墨蓝底、5 个缓慢漂移的径向光斑、3 条带柔光拖尾的正弦波带、边缘暗角；33ms 刷新，不是静态位图
- 玻璃卡片 / 按钮 / 输入框 / chips：半透明深蓝底、白色高光描边、柔和投影，内容区透出流动背景
- 侧栏重绘：按「游戏 / 社区 / 系统」三组收纳八个入口，每项配 24×24 矢量线性图标、中文副标题、发光左侧轨道与激活箭头；底部新增当前实例卡、双列实例/收藏统计与账户卡
- 启动页重做：渐变 Hero、液态球体、玻璃统计块、渐变启动按钮与最近实例卡
- 下载中心聚合页：原版游戏 / 资源社区切换、资源搜索卡、七类内容 chips、真实 Modrinth 图标
- 原版游戏（v1.1.0）：下载页重新排版，顶部「最新版本」卡列出最新正式版与预览版，下面正式版 / 预览版 / 远古版 / 愚人节版四个可折叠分组，取消分页；搜索时自动展开命中的分组
- 收藏（v1.1.0）：收藏页重新设计，类型页签与「下载到所选版本」卡同页，只有 Mod / 地图 / 资源包 / 光影包 / 数据包五类；收藏夹、未分类、全选、搜索、逐条移动与删除、一键批量下载，重复文件自动跳过
- 八语言界面（v2.2）：简体中文 / English / Español / Français / Deutsch / Русский / Português (Brasil) / Türkçe，
  入口在「设置 → 个性化 → 界面语言」；切换即时生效并写回设置，日期与数字格式跟语言走，中文保留「万 / 亿」写法
- 语言全覆盖：XAML / C# 动态文案全部进语言包，八种语言各 1424 条；命名占位符会按位置匹配运行时模板，源码词条覆盖测试兜底；
  切语言不再重搜社区、不丢版本筛选，设置内存统计与下载分类、联机状态同步换语言；补修德语 / 俄语 / 土耳其语长文案裁切
- 字体层级重排：内置 Noto Sans CJK SC Regular / Medium / Bold，display 42 / h1 33 / h2 27 / h3 18 / 正文 13.5 / 注释 12.5；按钮 13–14、元信息 10.5–12；标题、正文、元信息行高分别为 43 / 20 / 15，移除会裁切大标题的全局行高
- 无边框窗口，可拖拽 / 双击最大化

**启动器更新与协议**
- 全新「光刃 S」应用图标，统一窗口、任务栏、exe 与侧栏品牌标识；协议、更新、导出弹窗跟随深浅主题
- 设置页「启动器更新」读取 GitHub 仓库 `mcxingxuan/Dazzling-Shadow-Launcher` 的 Release；显示当前版本、仓库地址、检查状态，默认启动时自动检查
- 发现新版本弹窗展示更新日志；Windows 下载 zip/exe、Linux 下载 tar.gz，校验 SHA-256 后退出并由临时脚本替换重启（Windows 用 cmd，Linux 用 sh）；macOS 转到发布页
- 仓库自带 `.github/workflows/release.yml`：推送 `v*` 标签后自动构建、测试、打包 zip 并创建 GitHub Release，Release 资源可直接被启动器更新检查识别
- 每次启动先弹「用户协议与免责声明」，勾选同意才能进入；不同意或关闭弹窗直接退出；完整条款打开 https://dazzlingshadow.rth1.xyz/#rules，正文随包提供 `User-Agreement.txt`

**整合包与报错分析**
- 实例卡「导出」打开整合包导出页：只生成 Modrinth 整合包（`modrinth.index.json` + `overrides/`），Mod / 资源包 / 光影只查 Modrinth 并写入 `files`；查不到或勾选「打包资源文件」时留在 `overrides`
- 取消「附带启动器」只生成 `.mrpack`；默认附带启动器时生成 `.zip`，根目录为 `DazzlingShadowLauncher.exe` + `modpack.mrpack`
- 导出选项覆盖游戏设置、个人信息、OptiFine、Mod、禁用 Mod、重要数据、Mod 设置、TaCZ、沉浸画、地图、JEI / EMI / 帕秋莉、资源包、光影、截图、结构、录像、存档、协议、服务器列表、Java
- `导入整合包` 只接受 Modrinth `.mrpack`，或根目录含 `modpack.mrpack` 的启动器 zip；不再支持 CurseForge、HMCL、MMC、MCBBS、普通客户端 zip 和旧 `.dslpack`；自动处理重名、安装加载器、补齐基础版本
- 「诊断」按崩溃日志分析逻辑：从堆栈提取包名，剔除 Java / Mojang / 加载器白名单，过滤通用词，最多 10 个关键词，再与当前实例 `mods/` 文件名匹配，给出「可能是 Mod 导致崩溃」
- 规则覆盖 OptiFine 与 Forge 冲突、Shaders Mod、Mod 被解压、Mixin 引导缺失、Java 过高 / 不兼容、JDK / OpenJ9、32 位 Java、Forge 安装不完整、Night Config、Mod 超限、调试崩溃、文件校验、材质过大、Mod 互不兼容 / 初始化失败、方块 / 实体崩溃与 `0xC0000005` / `0xC0000409`

**桌面体验**
- 实例独立目录、独立内存，两步确认删除
- 下载进度页汇总本次会话的安装任务
- 收藏页共享资源社区的星标
- 联机页内置 **Terracotta | 陶瓦联机 v0.4.2**：房主点「创建房间」后自动扫描本机游戏端口并生成连接码，房间内可随时关闭；成员在页面粘贴连接码加入、点「退出房间」离开；保留局域网 IPv4 作为直连备用

## 架构

四层，依赖方向严格单向：

| 层 | 程序集 | 职责 | 依赖 |
| --- | --- | --- | --- |
| 领域 | `Dsl.Core` | 版本/规则/库/实例/账户模型、Maven 坐标、UUID、路径布局 | 无 |
| 应用 | `Dsl.Application` | 安装计划、启动参数、崩溃归因、版本合并、端口接口 | Core |
| 基础设施 | `Dsl.Infrastructure` | HTTP 下载、镜像、JSON 解析、持久化、日志、Java、微软认证、游戏进程 | Core + Application |
| 界面 | `Dsl.App` | Avalonia 视图、ViewModel、组合根 | 以上三层 |

组合根只有一处：`src/Dsl.App/Services/LauncherServices.cs`。核心算法（安装计划、参数构建、规则求值、合并）都是纯函数，测试不碰网络与磁盘。

```
版本清单 ──► 版本 JSON ──► 安装计划 ──► 并发下载 + SHA-1
                                   │
实例 + 账户 + Java ──► 启动参数 ──► Process ──► 日志 / 崩溃归因
```

## 数据目录（便携 + 版本隔离）

启动器自身数据不写用户目录，全部在**软件根目录**（exe 所在目录）下。整个文件夹可以拷到 U 盘或另一台电脑，路径不变、数据跟着走；Java 是系统级运行时，按需安装到 Java 默认目录。

```
<软件根>/
├─ DazzlingShadowLauncher.exe
├─ DSL/                          # 启动器自己的东西
│  ├─ launcher.json              # 设置
│  ├─ accounts.json              # 账户
│  ├─ logs/                      # 启动器日志
│  ├─ cache/                     # 清单与版本 JSON 缓存
│  ├─ terracotta/0.4.2/          # 内置陶瓦核心释放目录
│  ├─ authlib-injector.jar       # 外置登录时按需下载
│  └─ instances/<实例>.json      # 实例元数据（名称、内存、Java）
├─ .minecraft/                   # 游戏数据（Minecraft Wiki 标准结构）
   ├─ assets/{indexes,objects,log_configs}/
   ├─ libraries/                 # Maven 布局，所有实例共享
   ├─ logs/                      # 游戏全局日志
   ├─ crash-reports/
   ├─ resourcepacks/  saves/  screenshots/  shaderpacks/  schematics/
   ├─ versions/<版本id>/          # 公共版本文件，所有实例共用下载
   └─ instances/<实例>/           # 实例游戏目录，所有隔离档位都落在这里
      ├─ <实例>.json             # inheritsFrom 原版版本的包装 JSON
      ├─ <实例>.jar              # 从共享版本复制，常见启动器可直接识别
      ├─ mods/
      ├─ config/
      ├─ saves/
      ├─ resourcepacks/
      ├─ shaderpacks/
      ├─ schematics/             # 投影文件固定放这里
      ├─ screenshots/
      ├─ logs/
      └─ crash-reports/
└─ .servers/<服务器>/             # 服务端默认完全隔离，和客户端不共用 .minecraft
   ├─ <核心>.jar
   ├─ world/  mods/  plugins/  config/
   └─ logs/console.log
```


要点：

- `DSL` 与 `.minecraft` 是软件根下的同级目录，互不混放。删启动器不会删 `.minecraft` 里的存档。
- `.minecraft` 的共享部分按 Minecraft Wiki 的 `.minecraft` 结构；每个实例再按版本隔离方式独立出 `mods / saves / config / schematics` 等目录。
- `instances/<实例>` 同时是版本目录和游戏目录：启动器用 `--gameDir` 指向它，常见启动器也能直接把它当版本读取；`versions/<版本id>` 只放公共版本文件。
- 实例的 `<实例>.json` 使用 `inheritsFrom` 指向原版版本 ID，`<实例>.jar` 是该版本的客户端 jar 副本；同一版本开多个实例时互不覆盖。
- 投影文件夹统一命名 `schematics`，实例内和 `.minecraft` 根各有一份；投影模组默认读取实例内那份。
- Java 由用户自行安装；启动器会扫描 `JAVA_HOME`、`PATH`、Windows 各 JDK 安装目录与 Linux 的 `/usr/lib/jvm`，便携包旁边的 `DSL/java` 也会被自动发现。
- 升级说明：v1.6.x 的旧数据在 `%USERPROFILE%\DazzlingShadow`，本版不会自动搬动。需要保留时，把旧 `libraries / assets / versions` 复制到 `.minecraft`，把 `instances/<实例>/minecraft` 的内容复制到 `.minecraft/versions/<实例>`。

## 构建与运行

需要 .NET 8 SDK。Windows 与 Linux 使用同一套 Avalonia 代码，按 RID 发布；Linux 侧要带
`-p:TerracottaPlatform=linux`，只嵌入 Linux 版陶瓦核心。

### Linux（Debian / Ubuntu x64）

```bash
dotnet publish src/Dsl.App/Dsl.App.csproj -c Release -r linux-x64 \
  --self-contained true -p:PublishSingleFile=true \
  -p:IncludeNativeLibrariesForSelfExtract=true -o publish/linux-x64
./publish/linux-x64/DazzlingShadowLauncher
```

若从源码直接运行，需要 `libx11-6 libice6 libsm6 libfontconfig1 libgl1 libglib2.0-0`；发布包内含 .NET 运行时，不需要另装 .NET。

### Windows x64

```powershell
dotnet publish src/Dsl.App/Dsl.App.csproj -c Release -r win-x64 `
  --self-contained true -p:PublishSingleFile=true `
  -p:IncludeNativeLibrariesForSelfExtract=true `
  -p:EnableCompressionInSingleFile=true -p:DebugType=none `
  -p:TerracottaPlatform=windows -o publish/win-x64
```

`-p:TerracottaPlatform=windows` 不能省：陶瓦内核的 Windows / Linux 两份宿主二进制是按这个属性条件嵌入的，漏了会把另一份也打进包（多出约 12 MB）；改过条件后请先清 `src/Dsl.Infrastructure/obj`、`src/Dsl.Infrastructure/bin` 再发布，否则增量构建会沿用旧产物。

## 联机（内置陶瓦）

- 启动器以未经修改的二进制形式内置 Terracotta | 陶瓦联机 v0.4.2：Windows x64 含 `VCRUNTIME140.DLL`，Linux x64 为静态链接单文件；均嵌入程序集，首次使用时释放到 `DSL/terracotta/0.4.2`，不访问下载站。
- 房主进入存档、对局域网开放后，点「创建房间」；核心会启动并自动扫描端口，生成 `U/XXXX-XXXX-XXXX-XXXX` 连接码。把连接码发给朋友，朋友粘贴后点「加入房间」；成功后游戏多人列表会出现「陶瓦联机大厅」，双击进入。房主点「关闭房间」、成员点「退出房间」即可结束联机。
- 房主的 Minecraft 退出存档后房间自动关闭；成员 10 秒无心跳会被移出。P2P 连通性取决于双方网络。关闭启动器时会结束由它拉起的陶瓦核心。
- 启动器通过回环 HTTP API 与陶瓦核心通信，端口由 `--hmcl` 临时文件发现，不开放外部端口。
- 陶瓦为 Burning_TNT 的第三方开源项目，AGPL-3.0-or-later，附打包例外；许可与声明见 `DSL/THIRD-PARTY-NOTICES.txt`、`DSL/licenses/Terracotta-LICENSE.txt`。

## 账户说明

- 离线账户开箱即用，用户名 3–16 位。
- 微软登录需要自备 Azure 应用 **Client ID**（注册时勾选「个人 Microsoft 账户」，并允许 Xbox Live 范围）。在「账户」页填入后点「使用设备码登录」，按提示在浏览器输入验证码即可；启动器不内置任何密钥。

## 下载与镜像

- 默认「智能源」：优先走 Mojang 官方，官方线路超过 15 秒未响应、或持续低速时自动切 BMCLAPI 镜像；设置里也可锁定「官方源」或「镜像源（国内镜像源）」。
- 镜像只改写 host，保留原路径与查询串；资源域自动补 `/assets` 前缀。
- 每个 URL 都保留官方地址与镜像候选；校验失败或 HTTP 失败会自动尝试下一个候选。
- 所有下载先写 `.part`，SHA-1 通过后才原子改名，失败不会污染已装文件。
- 本版不再下载或捆绑任何 JDK，Java 由用户自行安装，许可随所选发行版。社区资源走 `api.modrinth.com`，下载前校验 SHA-1。


## 许可

GPL-3.0，见 [LICENSE](LICENSE)。

https://dazzlingshadow.rth1.xyz