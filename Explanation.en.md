# Dazzling Shadow Launcher v1.0.0 — Overview and User Guide

This document combines a project overview with a step-by-step user guide. It is the English counterpart of `Explanation.md`.

---

# Part 1 — Overview

Dazzling Shadow Launcher is a third-party launcher and management tool for Minecraft: Java Edition. It brings version discovery, file completion, Java selection, account sign-in, launch argument assembly, instance management, server hosting, LAN-style multiplayer, community resources, and crash triage into one continuous desktop experience.

Dazzling Shadow Launcher is not an official Minecraft product and is not affiliated with, endorsed by, or authorized by Mojang Studios, Microsoft, or their affiliates. Minecraft accounts, game files, and third-party content remain subject to their own terms and licenses.

## Who it is for

- Java Edition players who want one launcher instead of a pile of separate tools.
- Players who keep several vanilla, modded, and save-specific instances side by side.
- People who want to spin up a local vanilla, plugin, or modded server without assembling scripts by hand.
- Users who like a liquid-glass interface, switchable color themes, and an eight-language UI.

## What it does

**A complete launch chain**

Version manifests, version JSON, libraries, asset indexes, Java selection, argument assembly, process logs, and crash attribution all live inside the launcher. Downloads use ranged requests, resumable `.part` files, and SHA-1 verification, with automatic mirror fallback when the official route slows down.

**Unified download page: vanilla and loaders**

The left column switches categories inside one page: Vanilla, Mods, Modpacks, Datapacks, Resource Packs, Shaders, Maps, and Loaders. Releases, snapshots, ancient versions, and April Fools versions are grouped into four collapsible sections; searching expands the matching group. The install wizard supports vanilla, Fabric, Forge, NeoForge, and OptiFine, creates an instance under the name you enter, and can also download only the loader installer.

**Instance management**

Every instance has its own directory, memory limit, and Java selection. The default isolation model uses version isolation, with full isolation, mods-only isolation, and fully shared `.minecraft` also available. Existing instances are not moved just because you change the setting.

**Community resources, maps, and server packs**

Modrinth search with filters for name, source, game version, loader, and content type, plus pagination, details, required dependencies, and installation into the selected instance. Maps install as world saves in `saves`; every modpack version can generate a server pack containing only server-side mods and configs.

**Favorites and batch downloads**

Favorites, uncategorized items, search, select-all, item-by-item moves, and deletion all sit on one page. Batch downloads choose files based on the target instance's vanilla version and loader, skip files that already exist, and report downloaded, skipped, and failed counts at the end.

**Server hosting**

Vanilla plus 15 server cores, 16 entries in total: Paper, Purpur, Folia, Leaves, Leaf, Mili, Spigot, Luminol, Fabric, Forge, NeoForge, SpongeForge, Mohist, Youer, and Silkard. Creation asks for a name, port, memory, MOTD, and online-mode setting, then writes `eula.txt` and `server.properties`. A live console, player count, and command input are built in.

**Multiplayer**

Terracotta 0.4.2 is bundled. The host opens a world to LAN in Minecraft, and the launcher scans the game port and generates a room code. Friends paste the code to join; no port forwarding or account registration is required. A direct IPv4 address remains available as a LAN fallback.

**Local skin library**

Offline accounts can import, manage, and apply skins from a local library, with 64×64 / 64×32 PNG support, classic and slim arm models, and front/back previews. Every skin stays in the local `DSL/skins/library` folder.

**Desktop experience**

Five color themes: Dazzling Blue, Aurora Purple, Obsidian Teal, Warm Sand Orange, and Light Glass. Liquid background, light beams, and caustic bands can be turned off independently. Local photos can be used as a background, and local MP3 / WAV files as launcher music. The UI is available in Simplified Chinese, English, Spanish, French, German, Russian, Brazilian Portuguese, and Turkish.

## Highlights in v1.0.0

- The vanilla download page was reorganized: no pagination, four collapsible version groups, and search-driven expansion.
- The install wizard was rebuilt as a card stack; loader selection, Fabric API, and the OptiFine website link appear only when relevant.
- The favorites page was redesigned, with five resource types, folders, batch downloads, and duplicate-file skipping.
- Five themes were added. Light Glass recolors windows, inputs, and logs for a genuinely light background.
- All eight language packs were aligned at 1,424 entries, with new strings for the download page, maps, server packs, and the skin manager, plus fixed named placeholders that previously fell back to Chinese.
- Mili was added to server hosting, Leaf's official site moved to leafmc.one, and Mili now requires Java 25.
- The version number was unified at 1.0.0 and the User-Agent at `DazzlingShadow/1.0.0`.
- The full agreement is shipped as plain-text `User-Agreement.txt`; the agreement dialog appears only on first run and the choice is stored in `DSL/agreement.json`; it is shown again only after the DSL folder is deleted or the launcher moves to a new folder. Disagreeing exits the launcher. The online text is at https://dazzlingshadow.rth1.xyz/#rules.
- Resource categories now stay on the download page, maps can be searched and installed, loaders can be downloaded separately, and cancelling cleans temporary files.
- Faster downloads: four byte ranges for large files, a pooled TLS client, 256 KB streaming buffers, parallel server-pack and batch downloads, and declared size/SHA-1 reused to skip probe requests.
- Fixed map downloads from the version list being blocked by a stale "not supported" message.
- Modpacks can generate matching server packs; offline accounts gained a local skin library with classic/slim previews.

## Technical notes and boundaries

- Platform: Windows 10 / 11 x64.
- Runtime: .NET 8, self-contained single-file build; no separate .NET installation is required.
- UI: Avalonia 11 with a Skia-drawn liquid backdrop.
- Java: not bundled. Settings can download Azul Zulu JDK 8 / 16 / 17 / 21 / 25 on demand, or point to an existing local Java.
- Data: settings, accounts, instances, and game data live under the launcher directory by default, so the whole folder can be copied or moved.
- License: GPL-3.0, with source included. Third-party components and resources remain under their own licenses.

---

# Part 2 — User Guide

The UI in this guide uses English labels where possible. The same controls are available in all eight languages; their positions do not change.

## 1. Install and first launch

1. Extract `DazzlingShadowLauncher-1.0.0.zip` into a writable folder, for example `D:\Games\DazzlingShadow`. Do not run the exe from inside the archive.
2. Open `target` and run `DazzlingShadowLauncher.exe`.
3. Windows SmartScreen may show "Unknown publisher". Choose **More info**, then **Run anyway**. This build is not code-signed.
4. The **User Agreement and Disclaimer** appears on first run. Read it, tick **I have read and agree**, then choose **Agree and continue**; acceptance is stored in `DSL/agreement.json`, so later launches skip the dialog until the DSL folder is deleted or the launcher moves to a new folder. Choosing **Disagree, exit** or closing the dialog exits the launcher. **View full agreement** opens https://dazzlingshadow.rth1.xyz/#rules.
5. The launcher is a self-contained .NET 8 single-file build; no separate .NET installation is required. Java is not bundled and must be installed or selected before the first game launch or server start.
6. The launcher does not write its own data into the system user profile. Settings, accounts, instances, and game data stay beside the exe. The whole folder can be copied to a USB drive or another PC.

The sidebar has seven entries:

| Entry | Purpose |
| --- | --- |
| Launch | Current instance, recent instances, launch button, instance management |
| Servers | Create and manage Minecraft servers |
| Download | Vanilla downloads, install wizard, community resources |
| Progress | Install and download tasks for this session |
| Multiplayer | Terracotta rooms and LAN direct connection |
| Favorites | Saved mods, maps, resource packs, shaders, datapacks |
| Settings | Download source, Java, memory, themes, language, isolation, data root |

The bottom bar shows the current instance, instance and favorite counts, and the active account. Click the account card to open Accounts; click the current instance card to manage instances.

## 2. Set up Java

Java is required to run Minecraft. The launcher does not bundle it, but it can download a runtime from Settings.

1. Open **Settings**.
2. Find the **Java Runtime** card.
3. For normal play, keep **Auto Select Java**. The launcher scans `JAVA_HOME`, `PATH`, and common install locations, then picks the major version required by the game version.
4. If auto-detection fails, click **Detect** or **Browse…** and point to `javaw.exe` / `java`.
5. You can also click **Download** next to a major version. The page offers Azul Zulu JDK 8, 16, 17, 21, and 25:
   - 1.16.5 and older: Java 8
   - 1.17 – 1.20.4: Java 17
   - 1.20.5 – 1.21.x: Java 21
   - 26.1 and newer year-based versions: Java 25
   - Mili server core: Java 25
6. On Windows, Zulu installs to `C:\Program Files\Zulu\zulu-<version>`, or to the current user profile if elevation is unavailable, and updates `JAVA_HOME` and the user `PATH`.

> One Java runtime can run vanilla, but modpacks and server cores may require different major versions. If the launcher reports no suitable Java, install the requested version in Settings instead of forcing Java 8 on a 1.21 game.

## 3. Add an account

The launcher does not provide its own account registration. Accounts supports three methods.

### 3.1 Offline account

Use this for offline servers, single-player, or when you do not have a Microsoft account.

1. Open Accounts and choose **Offline**.
2. Enter a **Game username** of 3–16 characters.
3. The UUID is derived using the offline UUID rule by default; edit it if you need a fixed UUID.
4. Click **Add and switch**. The new account becomes active immediately.

Offline accounts need no online verification, but they cannot join servers with online-mode enabled.

### 3.2 Microsoft account

1. Choose **Microsoft**.
2. Click **Sign in and switch**. The launcher opens `microsoft.com/link` and copies an 8-character device code.
3. Paste the code in the browser, sign in to Microsoft, and confirm Minecraft access.
4. Return to the launcher. The account is added and set as active.
5. If the code expires, click **Reopen page** and start again. Expired tokens are refreshed automatically when possible.

### 3.3 External login (Yggdrasil)

Use this for a skin site or a self-hosted authentication server.

1. Choose **External**.
2. Enter the **Server** address. The default is `https://mcskin.ml/api/yggdrasil`; replace it with your auth server if needed.
3. Enter the email/username and password, then click **Sign in and switch**.
4. At launch, the launcher downloads and injects `authlib-injector`; skins and whitelists are handled by that server.

> Passwords are only used to exchange a token with the selected authentication server and are not uploaded to the launcher operator. Tokens are stored locally in `DSL/accounts.json`. Do not share your data directory.

### 3.4 Skin manager (offline accounts)

Offline account cards have an extra **Skin manager** button:

1. Click **Skin manager** to open the local skin library. Skins live in `DSL/skins/library` and are never uploaded.
2. Click **Import skin…**; you can select one or many PNG files. Both 64×64 and 64×32 skins are accepted.
3. Select a skin on the left. The right pane shows front and back previews.
4. Choose **Classic (Steve)** or **Slim (Alex)** under **Arm model**; the preview updates immediately.
5. Click **Apply skin**. The launcher writes the skin to that account and refreshes its avatar; it persists across restarts.
6. **Delete** removes only that library entry. It does not delete the account or other skins.
7. The **Skin file** button on the account card remains available for a quick one-off avatar change. Use **Skin manager** for long-term management.

> The skin library is an offline-account feature. Microsoft and external accounts get their skins from their account service or server.

## 4. Download and install the game

### 4.1 Browse versions and resource categories

The left column under **Download** is one shared set of categories: Vanilla, Mods, Modpacks, Datapacks, Resource Packs, Shaders, Maps, and Loaders.

1. Open **Download** → **Vanilla**.
2. The **Latest Versions** card at the top lists the latest release and latest snapshot.
3. Below it, versions are grouped into **Releases**, **Snapshots**, **Ancient**, and **April Fools**. Click a group header to expand or collapse it.
4. Type a version number in the search box; matching groups expand automatically. Clearing the search restores the collapsed state.
5. Click anywhere on a row to select it; the install wizard on the right updates to that version.

Clicking Mods, Modpacks, Datapacks, Resource Packs, Shaders, or Maps does **not** jump to a separate page. The page stays on **Download** and only the right-hand content switches to that resource list. Click **Vanilla** to switch back.

### 4.2 Use the install wizard

1. Enter a **Version name**, for example "Survival 1.21". This name appears on the launch page and in the instance list.
2. The **Minecraft** card shows the selected vanilla version.
3. Choose **Fabric**, **Forge**, **NeoForge**, or **OptiFine** in the loader cards, or keep **No loader** for vanilla.
4. Fabric API appears only when Fabric is selected; the OptiFine website link appears only when OptiFine is selected.
5. Click **Start Installation**. The launcher downloads the client, libraries, asset objects, and loader, then verifies SHA-1.
6. When installation finishes, an instance is created from your version name; the default name is used only if the field is empty.
7. If you only want the loader installer or files for a manual install, click **Loaders** on the left, then switch to **Download files only**. No instance is created in that mode.

To download a loader installer separately:

1. Click **Loaders** on the left.
2. Select **Download files only**.
3. Choose the loader (Fabric / Forge / NeoForge; OptiFine has no public direct link and only offers its website).
4. Choose a **Minecraft version**. The Fabric installer does not depend on a locally installed version, so it can be downloaded even with no vanilla version installed.
5. Choose an installer version and click **Download installer file**.
6. The file is saved to `DSL/downloads/loaders`; the completion message shows the full path. **Open download folder** opens that directory.

### 4.3 Create an instance manually

If the version is already installed, you can skip the wizard:

1. Open **Launch** → **Instances**.
2. Enter an instance name, the version ID, and the maximum memory.
3. Click **Create instance**. Missing version files are completed on first launch.

The version ID is the installed version folder name, for example `1.21.8` or `fabric-loader-0.16.9-1.21.8`. If you are unsure, use the install wizard and let it create the instance.

## 5. Launch the game

1. On **Launch**, confirm the **Current instance**. If there is none, click **Download** or **Instances** and create one first.
2. Click **Launch**. The launcher checks Java, builds the argument list, starts the process, and writes stdout and stderr to logs.
3. The first launch completes missing assets and takes longer than later launches.
4. If the game exits unexpectedly, the launcher shows a crash summary. Full stacks are in `.minecraft/logs/latest.log` and `.minecraft/crash-reports/`.
5. Each instance has its own Java and maximum memory in **Instances**. The **Launch**, **Folder**, and **Delete** buttons start the game, open the instance folder, or remove the instance.

> Deleting an instance deletes its saves, mods, and configuration. The launcher asks for confirmation; back up `.minecraft/instances/<instance>/saves` first.

## 6. Download progress

**Progress** summarizes install tasks for this session, including version installs, loaders, resources, Java, and server cores.

- You can leave the page; tasks continue in the background.
- Failed tasks show a reason. Common causes are mirror timeouts, low disk space, locked files, or SHA-1 mismatches.
- Check free disk space before retrying. Large modpacks may need 10 GB or more.
- Cancelling a task also removes the `.part` temporary file, unfinished version folder, and resource files written by that task. Other completed tasks are left alone.

## 7. Community resources

1. Open **Download** → **Community**.
2. The search card has five filters: name, source, game version, loader, and type. The version field can be typed directly; type filters follow Modrinth categories.
3. Results show 40 items per page. Use first, previous, next, or enter a page number.
4. Click a resource card to open details. Versions are grouped by game version; the group matching the current instance is expanded by default.
5. **Required resources** at the top lists required dependencies. Each item opens its own details.
6. Select the target instance and click download. The launcher picks a compatible file, verifies SHA-1, and installs it into the instance's `mods`, `resourcepacks`, `shaderpacks`, or the appropriate folder.
7. Before installing a mod, the launcher reads required dependencies and asks whether to install them. Accept this unless you already have them; otherwise the game may fail at startup.

### 7.1 Maps

1. Click **Maps** on the left. The list shows maps published on Modrinth as modpacks.
2. Open details and download a version. The launcher extracts only `saves` from the `.mrpack` into the current instance's `saves` folder; mods and configs are not overwritten.
3. If the map's game version differs from the current instance, the launcher falls back to all versions of that map and still installs only the save. Open it from **Singleplayer** in game.
4. If the archive has no `saves` folder, the launcher reports that no world save was found.

### 7.2 Modpack server packs

1. In modpack details, each version has a **Server** button on the right.
2. It reads `modrinth.index.json` from the `.mrpack`, keeps server-side mods, configs, and overrides, and filters resource packs, shaders, saves, screenshots, logs, and other client content.
3. It writes `eula.txt` (defaults to `eula=false`), `server.properties`, and `README-SERVER.txt`, and adds the Fabric / Forge / NeoForge installer plus `start.bat` and `start.sh`.
4. The generated pack is saved to `DSL/downloads/serverpacks` as `name-version-server.zip`.
5. Before the first start, change `eula=false` to `eula=true` in `eula.txt`, then run the start script. A Fabric pack downloads the server core on first start.

> Community content comes from Modrinth and its authors. Check the loader, game version, and license before downloading. Resources limited to personal use must not be redistributed commercially.

## 8. Favorites and batch downloads

1. Open **Favorites**. The type tabs cover mods, maps, resource packs, shaders, and datapacks; modpacks are not included.
2. The **My Favorites** card supports folders, uncategorized items, search, select-all, item-by-item moves, and red delete buttons.
3. Click a row to open the resource details.
4. In **Download to selected version**, choose the target instance. The target is shown as "Instance name (vanilla version, loader)".
5. Click **Batch download**. Files are chosen based on the instance's vanilla version and loader; mods include required dependencies automatically.
6. Files already present in the target folder are marked **Skipped**. A summary reports downloaded, skipped, and failed counts.
7. Favorites are stored locally in `favorites.json` and survive restarts and upgrades.

## 9. Multiplayer (Terracotta)

Terracotta 0.4.2 is bundled. Both host and members need an instance of the same version. The bottom of the Multiplayer page links to the official project: https://github.com/burningtnt/Terracotta.

### Host

1. Enter a save in Minecraft, press `Esc`, choose **Open to LAN**, then **Start LAN World**.
2. Return to **Multiplayer** in the launcher and click **Create room**.
3. The launcher scans the local game port, prepares the multiplayer core, and generates a room code.
4. Send the code to your friends. Joined members appear under **Room members**.
5. Friends enter Minecraft; **Terracotta LAN Lobby** appears in the multiplayer list. Double-click to join.
6. When finished, click **Back to idle** or close the room. Members disconnect when the host closes it.

### Member

1. Open **Multiplayer** and paste the host's room code into **Join room**.
2. Click **Join room**. The page shows **Joined room** when successful.
3. Return to Minecraft; **Terracotta LAN Lobby** appears in the multiplayer list. Double-click to enter.

### Direct LAN fallback

On the same LAN, use the **Direct address** shown on the page: IPv4 plus the open game port. It does not depend on the Terracotta relay and works well when both players are behind the same router.

> A room code is an access credential; do not share it with untrusted people. Members without a heartbeat for 10 seconds are removed. P2P connectivity depends on both networks; if it fails, change networks or use the LAN direct address.

## 10. Server hosting

**Servers** combines server download, configuration, launch, console, and tunneling. Servers are fully isolated by default: each server has its own directory and does not share cores, worlds, or mods with the client `.minecraft`.

### 10.1 Create a server

1. Open **Servers** and click **+ New server**.
2. Enter a **Server name**. It must be unique.
3. Choose a **Core**. Vanilla plus 15 cores, 16 entries in total:
   - Vanilla / plugin-oriented: Vanilla, Paper, Purpur, Spigot, Leaves, Leaf, Folia, Mili, Luminol
   - Modded / hybrid: Fabric, Forge, NeoForge, SpongeForge, Mohist, Youer, Silkard
4. Choose a **Game version** and a **Build / download file**. The build list shows build number, channel, and size, sorted newest first.
5. Set **Port** (default `25565`) and **Maximum memory (MB)** (default `4096`, minimum `1024`).
6. Enter a **MOTD**. Chinese MOTDs are escaped as `\uXXXX` according to Java Properties rules.
7. Decide whether to enable **Online mode**. Keep it on for genuine accounts; turn it off for offline friends, which reduces security.
8. Check **I agree to the Minecraft EULA**. Creation is blocked otherwise.
9. Click **Create and download core**. When the download finishes, `eula.txt` and `server.properties` are written and the server is ready.

Different cores require different Java versions. The Java hint on the page states the requirement; Mili always requires Java 25. Install the matching runtime in Settings first.

### 10.2 First start

1. Select the server on the left.
2. Click **Start** in the top right.
3. The first start generates the world and streams logs to the console. Wait for `Done` before connecting.
4. For a local test, add `localhost` or `127.0.0.1` in Minecraft's multiplayer list, using the port configured above.
5. Other computers on the LAN connect using the server's LAN IPv4 address and port.

### 10.3 Console and commands

The console accepts vanilla commands directly:

- `say Welcome to the server` — broadcast a message
- `op <player>` — grant operator
- `whitelist add <player>` — add to whitelist
- `stop` — save and shut down cleanly

**Clear screen** only clears the display; it does not delete `.servers/<server>/logs/console.log`. Player counts are derived from `joined the game` / `left the game` log lines.

### 10.4 Public access and tunneling

To let friends outside your LAN join:

1. Forward a public port on your router to the server port on this PC, and allow the port through Windows Firewall.
2. If you cannot change router settings, open **Servers** → select the server → **Tunneling**, and use a tunnel you created in OpenFrp / ChmlFrp / SakuraFrp.

The tunneling card needs two items:

- `frpc` executable
- `frpc.toml` / `frpc.txt` configuration

Click **Start tunnel**. The launcher only manages the frpc process and logs; it never handles your account or token. The public address is shown by your frp provider.

> Opening a server exposes a port to the network. Use a strong password, whitelist, online mode, and backups. Do not expose an admin-capable server to the internet unless you understand the risk.

## 11. Settings and personalization

Changes apply immediately and are saved automatically; there is no Save button.

### 11.1 Downloads and performance

- **Download source**: Official, Mirror (China), Smart / official first (recommended). Smart tries the official route first, switches to the mirror when it slows down, and falls back on failure.
- **Concurrent download threads**: 1–16. Lower to 4–8 on unstable networks; raise it on fast connections.
- **Memory allocation**: Auto estimates one quarter of physical memory, clamped to 2–8 GB; Manual controls each instance's heap. Existing instances are edited in **Instances**.
- **Optimize memory before launch**: releases the launcher's managed memory and working set to leave more for the JVM; it does not touch other programs.

### 11.2 Java runtime

- **Auto Select Java**: pick the runtime required by the game version.
- **Manual**: always use the `javaw.exe` / `java` path you provide; fall back to auto if it cannot be found.
- **Detect / Browse…**: rescan or choose a file.
- **Zulu download**: install major versions 8 / 16 / 17 / 21 / 25.

### 11.3 Instance isolation

- **Isolate all instances (default)**: version files, mods, saves, resource packs, shaders, and screenshots are duplicated per instance.
- **Automatic (recommended for mixed use)**: if an instance already has `mods` or `saves`, it gets its own save; clean vanilla instances share `.minecraft`.
- **Mods only**: mods follow the instance; saves, resource packs, shaders, and screenshots are shared.
- **Fully shared**: all instances share one `.minecraft`, like the vanilla launcher; mods across versions can conflict.

Changing isolation does not move existing instance files; it only changes how directories are resolved. Back up before switching.

### 11.4 Themes and appearance

- Five themes: Dazzling Blue (default), Aurora Purple, Obsidian Teal, Warm Sand Orange, Light Glass.
- Switching changes accent colors, panels, cards, text, borders, and the liquid backdrop immediately, with no restart.
- Turning off **Liquid background animation** keeps the glow, beams, and static gradient but stops the caustic bands and beam drift.
- **Local photo background** fills the window with an image and applies a dark overlay.
- **Local music** supports MP3 / WAV, loops while the launcher is open, and is not written into the game directory.

### 11.5 UI language

**Settings → Personalization → Language** offers Simplified Chinese, English, Spanish, French, German, Russian, Brazilian Portuguese, and Turkish. Switching is immediate; date and number formats follow the language, while Chinese keeps the 万 / 亿 notation.

### 11.6 Launcher updates

The **Launcher updates** card in Settings uses the GitHub repository `https://github.com/mcxingxuan/Dazzling-Shadow-Launcher` as its update source:

- Shows the current version and the repository URL.
- **Check for updates** reads the latest Release and compares it with the current version. With no Release, it reports "The update repository has no Release yet; try again later." instead of failing.
- With **Check for updates at startup** enabled, one background check runs after launch. A newer version opens an update window with the changelog and asset size.
- **Download and install** downloads the Release zip/exe, verifies SHA-256 when the Release provides a digest, then exits and lets a temporary script replace the exe and restart.
- If automatic replacement is unavailable or the Release has no exe/zip asset, the launcher points you to the GitHub release page for a manual download.

A failed check never blocks startup; the error appears only in the Settings status line and the log.

To publish an update, create a GitHub Release tagged `vX.Y.Z` and attach `DazzlingShadowLauncher-X.Y.Z.zip` or a same-named `.exe`. The launcher reads the latest Release tag, notes, and assets. The source includes `.github/workflows/release.yml`, so pushing a `v*` tag builds, tests, packages, and publishes the Release automatically. A zip must contain `DazzlingShadowLauncher.exe`, or the update is rejected.

---

## 12. Modpacks and crash analysis

### 12.1 Exporting a modpack

The Export button on each instance card opens a modpack export page. Exports use **only the Modrinth format**; the custom `.dslpack` format is no longer produced:

- Root `modrinth.index.json` with `game`, `formatVersion`, `versionId`, `name`, `summary`, `files`, and `dependencies`.
- `overrides/` containing the selected parts of the instance: `config`, `saves`, resource packs, shader packs, screenshots, and so on.
- Mods, resource packs, and shader packs are hashed with SHA-1 / SHA-512 and looked up on Modrinth only. When a hosted version matches, its download URL goes into `files` and the local copy is removed from `overrides`; otherwise the file stays in `overrides`. CurseForge is no longer queried.
- "Bundle assets" skips the Modrinth lookup and keeps every resource in `overrides`, which is useful offline. Do not publish packs with bundled assets; this may violate some mod licenses.
- "Include launcher" is on by default: the output is a `.zip` with `DazzlingShadowLauncher.exe` and `modpack.mrpack` at the root. Turn it off to export a plain `.mrpack`. Both containers hold a Modrinth pack inside.
- The options include: game settings, personal data, OptiFine settings, mods, disabled mods, important pack data, mod settings, TaCZ gun packs, immersive paintings, mapped maps, JEI / EMI / Patchouli personal data, resource packs, shader packs and settings, screenshots, schematics, replays, singleplayer saves, license, server list, and Java inside the version folder.
- At minimum, export Mods, important pack data, and Mod settings to keep the pack working.
- `logs` and `crash-reports` are never packed, so local paths, server addresses, and crash dumps do not leak.

The progress line shows "Collecting export contents…", "Querying Modrinth file information…", and "Building modpack…". The final file is written only after the archive is complete.

### 12.2 Importing a modpack

Import modpack accepts **only the Modrinth format**: `.mrpack`, or a launcher `.zip` containing `modpack.mrpack` at its root. CurseForge, HMCL, MMC, MCBBS, plain client zips, and legacy `.dslpack` are no longer supported and are rejected with a clear format message.

1. **Modrinth `.mrpack`**: reads `modrinth.index.json`, installs the loader from `dependencies`, extracts `overrides/` and `client-overrides/`, and downloads missing `files` by SHA-1. Optional files are skipped and listed in the result instead of being installed without confirmation.
2. **Launcher `.zip`**: extracts `modpack.mrpack` from the root or one nested folder and imports it by the rule above; the outer launcher executable is not installed.

Duplicate names get ` (2)`, ` (3)`, and so on. Local Java paths are not migrated; missing base versions or loaders are installed online, and a failed install keeps the instance with a readable warning.

### 12.3 Crash analysis

The Diagnostics page follows a log-based Mod crash analysis rather than fixed keyword matching alone:

- Reads the current instance's `mods/` file names and uses them to map stack package names to mod files.
- Extracts package names from `at ...` stack lines in crash reports, game logs, and `hs_err_pid`; removes whitelisted roots such as `java`, `sun`, `javax`, `jdk`, `org.lwjgl`, `com.mojang`, `net.minecraft`, `net.minecraftforge`, `net.fabricmc`, `cpw.mods`, and `org.spongepowered`.
- Splits the remaining names on `.`, filters common words such as `core`, `init`, `mods`, `util`, `event`, `mixin`, `render`, and `client`, keeps at most 10 keywords, and matches them against `mods/` file names.
- On a match it reports "A mod may have caused the crash", lists the matched jars, and recommends disabling them first. If only keywords are found, it reports "Suspicious keywords in the crash stack".
- Rules cover common cases: OptiFine vs Forge, OptiFine plus Shaders Mod, extracted mod jars, missing Mixin bootstrap, Java too new / incompatible, JDK or OpenJ9, 32-bit Java, incomplete Forge, Night Config, too many mods, manually triggered debug crash, file verification failure, oversized textures, incompatible / failed-to-init / unresolved mods, Fabric's suggested solution, near-empty output, block or entity crashes, and `0xC0000005` / `0xC0000409` exit codes.
- Read log, scan latest crash, and open log folder work as before; findings stay sorted by severity with the evidence line.

Crash analysis is heuristic. A full crash report and the last `Caused by` in the log remain the source of truth.

---
## 13. Data, backup, and migration

The launcher directory is the software root. A typical layout:

```text
DazzlingShadowLauncher.exe
DSL/
  launcher.json          settings
  accounts.json          accounts and tokens
  logs/                  launcher logs
  cache/                 manifest and version JSON cache
  instances/<name>.json  instance metadata
.minecraft/
  assets/  libraries/  versions/
  instances/<name>/      per-instance game directory
  saves/  resourcepacks/  shaderpacks/  screenshots/
.servers/<server>/
  world/  mods/  plugins/  config/
  logs/console.log
```

Backup advice:

- Saves only: `.minecraft/instances/<name>/saves` or `.minecraft/saves`.
- Full backup: copy the entire software root; paths stay the same and data follows.
- Server: at minimum back up `.servers/<server>/world`, `mods`, `plugins`, `config`, and `server.properties`.
- Before upgrading or changing Java, copy `.minecraft` and `DSL`.

To migrate, copy the whole folder; Java is system-level and must be reinstalled or re-selected on the new machine.

## 14. Troubleshooting

**Double-click does nothing / SmartScreen blocks it**

Make sure the archive is fully extracted and you are not running from inside the zip. On SmartScreen, choose **More info → Run anyway**. Some antivirus products flag unsigned single-file exes; submit the file for review or redownload from the official site and verify SHA-256.

**No Java found**

Open Settings → Java Runtime, click **Detect**, then download the required major version or select `javaw.exe` manually. 1.21 needs Java 21, 1.17–1.20.4 need 17, 1.16.5 and older need 8, and 26.x needs 25.

**Microsoft sign-in never completes**

Confirm the browser opened `microsoft.com/link`, the device code is 8 characters, and it has not expired. If expired, click **Reopen page**. After signing in, return to the launcher and wait a few seconds. If it still fails, check the system clock, proxy, and browser blocking of Microsoft sign-in.

**Downloads are slow or fail**

Switch the download source in Settings, or lower the thread count to 4–8 and retry. Check free disk space and make sure no other program has locked the target file. On SHA-1 mismatch, delete the corresponding `.part` file and download again.

**The game crashes after launch**

Check the launch-page summary, then open **Diagnostics** and load `.minecraft/logs/latest.log` or a crash report. Common causes are the wrong Java major version, too little memory, missing mod dependencies, or mod conflicts. Move newly added mods out of `mods` one by one to isolate the cause.

**A mod is installed but does not appear**

Confirm the mod matches the instance's loader and game version. Fabric needs Fabric API; Forge / NeoForge need their own dependencies. Check that the file went into the correct `mods` folder, not the shared `.minecraft/mods`.

**Friends cannot join the server**

Confirm the console reached `Done`, the port and firewall are open, and the address is correct. With online mode on, offline accounts cannot join. For internet access, set up router port forwarding or an frp tunnel.

**A multiplayer room fails to join**

Confirm the host opened the world to LAN and the launcher shows a generated room code. Remove spaces from the code. If the networks are far apart, use the LAN IPv4 direct address. Members without a heartbeat for 10 seconds are removed.

**Settings are broken and need a reset**

Close the launcher, rename `DSL/launcher.json` as a backup, and restart to generate defaults. Accounts are in `DSL/accounts.json`; instance metadata is in `DSL/instances`. Do not delete them by mistake.

**Full uninstall**

Close the launcher and delete the software folder. Back up `.minecraft/saves`, `.minecraft/instances`, and `.servers` first. Zulu installed from Settings is a system program and must be removed separately in Windows **Apps & features**.

## 15. What to include in a bug report

- Launcher version: Settings → Version, or the exe properties.
- Windows version, CPU architecture, and RAM size.
- Java path and major version.
- Steps to reproduce: which page, which button, expected result, actual result.
- Relevant logs: `DSL/logs`, `.minecraft/logs/latest.log`, crash reports, or server `console.log`.

Logs may contain local paths, server addresses, and account tokens. Redact them before sharing, and never publish `accounts.json`.

Official site: https://dazzlingshadow.rth1.xyz/#home
