# Dazzling Shadow Launcher 1.0.0

[中文](#中文) · [English](#english)

面向 Minecraft: Java Edition 的第三方启动与管理工具。Windows x64 单文件发布，基于 Avalonia 11 与 .NET 8，采用 GPL-3.0 许可证。

A third-party launcher and manager for Minecraft: Java Edition. Distributed as a single Windows x64 executable, built with Avalonia 11 and .NET 8 under GPL-3.0.

---

## 中文

### 软件介绍

炫影启动器把「找版本、补文件、选 Java、登录账户、组装启动参数、管理实例、开服、联机、找资源、看崩溃」这些原本分散的步骤，收进一套连续的桌面界面。它不是界面演示：版本下载、加载器安装、实例启动、模组与整合包管理、服务端创建和联机都能在同一个程序里完成。

### 主要功能

- **版本与加载器**：原版正式版、预览版、远古版、愚人节版分组浏览；安装向导支持 Fabric、Forge、NeoForge 和 OptiFine，也可以只下载加载器安装文件。
- **统一下载中心**：原版、Mod、整合包、数据包、材质包、光影包、地图和加载器在同一页切换，不再跳到独立资源页。
- **资源社区**：接入 Modrinth，按名称、来源、游戏版本、加载器和类型筛选，支持分页、详情、前置依赖和一键安装；地图按存档安装到 `saves`。
- **整合包**：只使用 Modrinth 格式导入导出；每个整合包版本可以生成配套服务端包，自动过滤客户端内容并附 EULA、配置和启动脚本。
- **实例管理**：每个实例独立的目录、内存和 Java 选择，支持版本隔离、完全隔离、仅隔离 Mod 或全部共用。
- **账户与皮肤**：微软设备码登录、离线账户和外置登录；离线账户带本地皮肤库，支持经典 / 纤细模型与正背面预览。
- **开服与联机**：原版加 15 个服务端核心，共 16 个条目；内置陶瓦联机，房主开局域网后自动生成连接码。
- **诊断与下载**：崩溃日志分析、Mod 匹配和修复建议；下载支持断点续传、SHA-1 校验、分段并发和失败清理。
- **桌面体验**：五套配色、液态玻璃背景、自定义背景图和启动音乐，界面支持简体中文、English、Español、Français、Deutsch、Русский、Português (Brasil)、Türkçe 八种语言。
- **便携数据**：配置、账户、日志、皮肤、实例和游戏数据都在程序目录下的 `DSL/` 与 `.minecraft/`，整个文件夹可以复制迁移。

### 运行说明

- 平台：Windows 10 / 11 x64。
- 运行时：.NET 8 自包含单文件，不需要另装 .NET。
- Java：不随包内置，可在设置页按需下载 Azul Zulu JDK 8 / 16 / 17 / 21 / 25，或指定本机 Java。
- 协议：首次启动确认，同意记录保存在 `DSL/agreement.json`；删除 DSL 文件夹后会重新询问。

### 许可证

GPL-3.0，见 `LICENSE`。第三方组件和资源分别适用 `licenses/` 与各自项目页面的许可证。

---

## English

### Overview

Dazzling Shadow Launcher brings version discovery, file completion, Java selection, account login, launch arguments, instance management, server hosting, multiplayer, resource browsing, and crash diagnosis into one continuous desktop interface. It is not a UI demo: version downloads, loader installation, instance launching, mod and modpack management, server creation, and multiplayer all work inside the same application.

### Features

- **Versions and loaders**: browse releases, snapshots, ancient versions, and April Fools versions in groups. The install wizard supports Fabric, Forge, NeoForge, and OptiFine, and can also download only the loader installer.
- **Unified download center**: Vanilla, mods, modpacks, datapacks, resource packs, shaders, maps, and loaders switch within one page instead of jumping to a separate resource page.
- **Modrinth resources**: search by name, source, game version, loader, and type, with pagination, details, required dependencies, and one-click install. Maps are installed as saves under `saves`.
- **Modpacks**: import and export only the Modrinth format. Every modpack version can generate a matching server pack with client content filtered out, plus EULA, configuration, and start scripts.
- **Instances**: each instance has its own folder, memory, and Java selection, with version isolation, full isolation, mods-only isolation, or a shared setup.
- **Accounts and skins**: Microsoft device-code login, offline accounts, and external authentication. Offline accounts have a local skin library with classic / slim models and front/back previews.
- **Servers and multiplayer**: vanilla plus 15 server cores, 16 entries in total. Terracotta multiplayer is built in; the host opens a LAN world and the launcher generates a join code.
- **Diagnosis and downloads**: crash-log analysis with mod matching and repair hints. Downloads support resume, SHA-1 verification, concurrent ranges, and cleanup on failure.
- **Desktop experience**: five color themes, a liquid-glass backdrop, custom background images and startup music. The UI supports Simplified Chinese, English, Español, Français, Deutsch, Русский, Português (Brasil), and Türkçe.
- **Portable data**: settings, accounts, logs, skins, instances, and game data live under `DSL/` and `.minecraft/` beside the executable, so the whole folder can be copied.

### Running notes

- Platform: Windows 10 / 11 x64.
- Runtime: a self-contained .NET 8 single file; no separate .NET installation is needed.
- Java: not bundled. Settings can download Azul Zulu JDK 8 / 16 / 17 / 21 / 25 on demand or point to an existing local Java.
- Agreement: confirmed on first run and stored in `DSL/agreement.json`; deleting the DSL folder asks again.

### License

GPL-3.0, see `LICENSE`. Third-party components and assets follow `licenses/` and the licenses of their own project pages.

---

官网 / Official website: <https://dazzlingshadow.rth1.xyz/>
