# Dazzling Shadow Launcher 1.0.0

## Download center, maps, server packs, and skin library (this round)

### Download center
- Vanilla, Mods, Modpacks, Datapacks, Resource Packs, Shaders, Maps, and Loaders now switch inside one download page. Clicking a resource category no longer jumps to a separate Community page; the right-hand list changes in place.
- The vanilla list, resource search, version details, and install wizard share the same left navigation. Click **Vanilla** to switch back at any time.
- Category switches carry the matching filter, keeping source, game version, loader, type, and pagination state.
- Fixed the download page landing on the wrong category after returning from Favorites or a resource page.

### Standalone loader downloads
- **Download files only** no longer requires a locally installed version; you can choose a Minecraft version and download with no vanilla install.
- The Fabric installer does not require a Minecraft version and downloads directly by installer version. Forge / NeoForge require a target version first.
- Fixed the button appearing unresponsive when clicked before installer or target versions finished loading.
- The saved path is shown after download; files go to `DSL/downloads/loaders`.

### Maps
- The Maps category no longer reports "not connected"; it searches Modrinth for maps published as modpacks.
- A map download extracts only `saves` from the `.mrpack` into the current instance's `saves` folder, without touching mods, configs, or resource packs.
- If the map's MC version differs from the current instance, the launcher falls back to all versions of that map and still installs only the save.
- Packs without `saves` now report a clear message instead of leaving an empty folder.
- Fixed map details being treated as a normal modpack.
- Fixed map downloads from the version list being blocked by a stale notice.

### Modpack server packs
- Every modpack version now has a **Server** button that converts the `.mrpack` into a server pack.
- `modrinth.index.json` `env.server` is honored: server mods and configs are kept; resource packs, shaders, saves, screenshots, logs, and crash reports are skipped.
- `eula.txt` (`eula=false`), `server.properties`, and `README-SERVER.txt` are generated automatically.
- The matching Fabric / Forge / NeoForge installer and `start.bat` / `start.sh` are included. A Fabric pack downloads the server core on first start; a vanilla pack tries to fetch `server.jar`.
- Output goes to `DSL/downloads/serverpacks` as `name-version-server.zip`. Cancelling removes only this target file, not every server pack created in the last five minutes.

### Cancel cleanup
- Cancelling a version install, loader install, loader installer download, or resource install removes the `.part` file, the version folder created by that task, and files written by that task into `mods`, `resourcepacks`, `datapacks`, `shaderpacks`, `saves`, and `modpacks`.
- Completed downloads and other tasks are left untouched.

### Skin manager
- Offline account cards have a new **Skin manager** button that opens the local skin library.
- Import one or many 64×64 / 64×32 PNG files; the list shows name, model, and date added.
- Classic (Steve) and Slim (Alex) arm models are supported, with the preview redrawn immediately.
- Front and back 2D paper-doll previews plus a raw texture preview.
- Apply and delete are supported; the active skin shows a **In use** badge.
- Skins live in `DSL/skins/library`; deleting an account does not delete the library. Microsoft and external accounts do not use the local library.

### Download speed
- Large files download with four byte ranges by default, reusing the pooled TLS client instead of reconnecting per chunk.
- Streaming buffers are now 256 KB, reducing per-chunk copy and progress-callback overhead.
- Server-pack files download in parallel according to the concurrency setting instead of one by one.
- Resources, maps, and modpacks reuse Modrinth's declared size and SHA-1, avoiding an extra length probe.
- Fixed an interrupted ranged download leaving a full-size sparse file that a later retry mistook for complete.

### Agreement
- The agreement is confirmed only on first run. Acceptance is stored in `DSL/agreement.json`; later launches go straight to the main window.
- Deleting the DSL folder or moving the launcher to a new folder asks again. A corrupt marker is also treated as not accepted.
- The dialog now states that the choice is remembered, in all eight languages.

### Stability and fixes
- Community large-file downloads now stream to disk and verify SHA-1 while writing, avoiding memory spikes on large maps and modpacks.
- Map and modpack downloads no longer use the API's 40-second timeout; they use a dedicated download client and cancellation token.
- Server pack, map, and resource install errors are logged and shown in the UI instead of leaving an empty state.
- All eight catalogs were aligned at 1,424 entries with new download-center, map, server-pack, and skin-manager strings; all 143 tests pass.

## Vanilla Game Downloads
- Reorganized the vanilla download page: the "Latest Versions" card at the top lists the latest release and the latest snapshot.
- Releases, snapshots, ancient versions, and April Fools versions are split into four collapsible groups with item counts in the headers; pagination has been removed.
- Searching a version number automatically expands matching groups and collapses them when the search is cleared; clicking anywhere on a row selects it and updates the install wizard on the right.

## Server Hosting
- Added the Mili core, a Folia fork for technical Minecraft; versions and builds are read directly from xucy10/Mili GitHub Releases.
- The Leaf core's official site is now leafmc.one; versions and builds still come from Winds-Studio/Leaf.
- Mili now requires Java 25, preventing 1.21 versions from being started with Java 21 by mistake.

## Install Wizard
- Reworked the install wizard into a card stack: version name input, Minecraft card, four loader cards (Fabric / Forge / NeoForge / OptiFine), and a full-width "Start Installation" button at the bottom.
- Selecting a loader highlights its card with a green checkmark and "Will install the latest version"; unselected cards show "Can be added"; "No loader" returns to a vanilla install.
- Fabric API is offered only when Fabric is selected; the OptiFine website link appears only when OptiFine is selected.
- After installation, the instance is created from the entered version name; the default name is used only when the field is empty.
- Version icons now use standard blocks: grass block for releases, command block for snapshots, cobblestone for ancient versions, and gold block for April Fools versions; the Minecraft card also uses the grass block.

## Favorites
- Rebuilt the favorites page: type tabs and "Download to selected version" are combined in one card, limited to mods, maps, resource packs, shaders, and datapacks; modpacks are excluded.
- "My Favorites: X" card: folders, uncategorized, select all, search, move items one by one, and red delete buttons; clicking a row opens the resource details.
- Batch downloads choose files based on the target version's vanilla version and loader; mods automatically include required dependencies; files already present in the target folder are marked "Skipped"; a summary reports downloaded / skipped / failed counts.
- Target versions are shown as "Instance name (vanilla version, loader)"; mods list only instances with Forge / NeoForge / Fabric / Quilt.
- Favorites remain in local `favorites.json` and survive restarts and launcher upgrades.

## Themes
- Added a theme card in Settings with five one-click color schemes: Dazzling Blue (default), Aurora Purple, Obsidian Teal, Warm Sand Orange, and Light Glass.
- Each theme switches accent colors, panels, cards, text, borders, and the liquid background together, applying across all pages immediately without a restart.
- Light Glass is genuinely light: windows, dropdowns, input fields, buttons, and watermarks are recolored for light backgrounds, and console logs remain readable.
- The theme choice is stored as `AccentIndex` in `launcher.json` and restored on the next launch.

## Localization
- All eight languages aligned at 1,125 entries with identical key sets and no empty or missing translations.
- Runtime status for installation, launch, downloads, and Java installation now uses the language packs instead of translating only buttons while leaving logs in Chinese.
- Crash prompts, vanilla instance labels, version JSON errors, and Java-not-found messages now follow the selected language.
- Fixed runtime template placeholders: naming placeholders such as `{minecraft}` and `{Instance.JarName}` now map to `{0}`, `{1}` by position instead of falling back to Chinese.
- Added 76 runtime strings covering Microsoft login status, server core download errors, server console logs, Java installation progress, and favorite batch-download results.
- Fixed fixed light-colored text on the multiplayer page, fixed dark gray text on the community page, and insufficient contrast for success/error colors on light backgrounds in the light theme.

## Version
- Version number unified at 1.0.0; User-Agent updated to `DazzlingShadow/1.0.0`.

## User Agreement
- The agreement is provided with the package as the plain-text file `用户协议.txt`; the launcher itself has no agreement page or navigation entry.

## Instance Packs and Error Analysis
- Added **Import instance pack** on the Instances page and **Export** on every instance card. Packs now use only the Modrinth format.
- Exports include the instance's own mods, config, saves, resourcepacks, shaderpacks, schematics, screenshots, and instance wrapper; logs and crash reports are excluded.
- `modrinth.index.json` records the pack name, version, loader dependencies, and download files; `overrides/` holds configs, saves, and other instance files. Import installs the loader from dependencies, extracts overrides, and downloads missing files by SHA-1.
- Import resolves duplicate names by appending a number, does not migrate the local Java path, and completes a missing base version online; on failure the instance is kept with a clear warning.
- Added a **Diagnostics** page: paste a log, open a `.log` / `.txt` / crash report, or scan the latest crash with one click.
- Built-in rules cover Java version, out of memory, missing main class, missing/conflicting mod dependencies, duplicate mods, Mixin, graphics/OpenGL, accounts, network, file permissions, configs, worlds, servers, JVM crashes, resource packs/shaders, and `0xC0000005` / `0xC0000409` exit codes.
- Findings are sorted by severity and show cause, evidence line, and advice; all eight language catalogs were expanded from 1125 to 1253 entries.


## Modrinth-only (Repack)
- Modpack export now uses the Modrinth format: root `modrinth.index.json` with assets in `overrides/`; mods, resource packs, and shaders are looked up on Modrinth by SHA-1 / SHA-512 only, and matches move to `files` with download URLs instead of staying local.
- Added a modpack export page: pack name/version, game settings, personal data, OptiFine, mods, disabled mods, important data, mod settings, TaCZ, paintings, maps, JEI / EMI / Patchouli, resource packs, shaders, screenshots, schematics, replays, saves, license, server list, Java, include launcher, bundle assets, and bundle assets.
- Turning off "Include launcher" exports only a plain `.mrpack`; keeping it exports a `.zip` with `DazzlingShadowLauncher.exe` + `modpack.mrpack` at the root. Both containers hold a Modrinth pack inside.
- Import modpack accepts only Modrinth `.mrpack`, or a launcher zip containing `modpack.mrpack` at its root. CurseForge, HMCL, MMC, MCBBS, plain client zips, and legacy `.dslpack` are no longer supported; it installs the loader, extracts overrides, downloads by SHA-1, and resolves duplicate names.
- Crash analysis now follows a log-based Mod crash analysis: read the current instance's `mods/` names, extract packages from stack traces, strip Java / Mojang / loader whitelists, filter common words, keep at most 10 keywords, match them to mod files, and report "A mod may have caused the crash" or "Suspicious keywords".
- Added rules for OptiFine / Forge conflicts, Shaders Mod, extracted mods, missing Mixin bootstrap, Java too new / incompatible, JDK / OpenJ9, 32-bit Java, incomplete Forge, Night Config, too many mods, debug crash, file verification, oversized textures, incompatible / failed-to-init / unresolved mods, Fabric solutions, near-empty output, and block / entity crashes.
- All eight language catalogs cover every UI string with identical key sets; new tests cover Modrinth export/import, rejection of non-Modrinth packs, ModCrash keywords, OptiFine rules, and launcher version comparison (141 passing).

## Launcher update repository
- Added a **Launcher updates** card in Settings; the source is the GitHub repository `mcxingxuan/Dazzling-Shadow-Launcher`, showing the current version, repository URL, and check status.
- **Check for updates** reads the latest GitHub Release and compares it with the current version. A repository with no Release gets a clear notice, not a failure.
- Added **Check for updates at startup** (on by default). A newer version opens an update window with version, publish date, changelog, asset name, and size.
- The Windows single-file build supports **Download and install**: it downloads the Release zip/exe, verifies SHA-256 when a digest is provided, then exits and lets a temporary cmd script replace the exe and restart.
- When automatic replacement is unavailable, the asset is missing, or the download fails, the status stays in Settings and the GitHub release page opens for a manual download.
- Added `.github/workflows/release.yml`: pushing a `v*` tag builds, tests, packages, and creates a GitHub Release automatically.
- All eight catalogs gained the agreement and update strings; each now has 1373 entries.

## Official project link on Multiplayer
- Added the official Terracotta project link `https://github.com/burningtnt/Terracotta` at the bottom of the Multiplayer page. Clicking opens it in the browser; hovering shows the full URL.
- All eight catalogs gained **Official project** and **Could not open the official project** strings; the total is now 1373 entries.

## Agreement dialog and launcher icon
- The agreement dialog no longer shows the rules URL next to **View full agreement**; only the button remains, and it still opens the full terms page.
- The agreement, update, and export dialogs now explicitly follow the launcher theme: background, body text, buttons, and window icon use dynamic theme resources. Both dark and light themes were verified.
- Replaced the launcher icon with a new **light-blade S** mark: cyan-to-violet gradient with a sharp shadow, applied to the window icon, taskbar icon, exe icon, and sidebar brand.
- The icon ships as a multi-size ico (16/24/32/48/64/128/256) with transparent rounded edges for high-DPI and small taskbar sizes.

## Wording cleanup
- Removed third-party launcher comparison wording from the UI, tutorial, README, and changelog; copy now describes what the launcher does directly.
