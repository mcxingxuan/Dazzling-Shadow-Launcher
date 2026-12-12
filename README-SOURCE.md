# Dazzling Shadow Launcher 1.0.0 — Source Code

Windows x64 Minecraft launcher built with Avalonia 11 / .NET 8. GPL-3.0.

## Requirements

- .NET 8 SDK
- Windows 10/11 x64 to run the published single-file build
- Network access for NuGet restore

## Layout

```text
src/Dsl.Core             models, paths, rules, offline identity
src/Dsl.Application      install planning, launch arguments, crash analyzer, agreement store
src/Dsl.Infrastructure   downloads, Java, auth, Modrinth, server cores, instance packs
src/Dsl.App              Avalonia UI, themes, skins, localization
tests/Dsl.Tests          xUnit tests (143)
tools/Screenshots        headless screenshot and integration harness
bundled/                 Terracotta multiplayer host binaries
licenses/                third-party license texts
build.yml                GitHub Actions Windows workflow
DSL.sln                  solution
```

## Build and test

```bash
dotnet restore DSL.sln
dotnet build DSL.sln -c Release
dotnet test DSL.sln -c Release --no-build
```

## Publish Windows single-file exe

```bash
dotnet publish src/Dsl.App/Dsl.App.csproj -c Release -r win-x64 \
  --self-contained true \
  -p:PublishSingleFile=true \
  -p:IncludeNativeLibrariesForSelfExtract=true \
  -p:EnableCompressionInSingleFile=true \
  -p:DebugType=none \
  -p:TerracottaPlatform=windows \
  -o publish
```

The result is `publish/DazzlingShadowLauncher.exe`. `TerracottaPlatform=windows` is required so the bundled Terracotta host matches the target platform.

## Runtime data

The folder containing the exe is the software root. Settings, accounts, logs, skins, and instances are created under `DSL/`; game data is under `.minecraft/`. `DSL/agreement.json` stores the first-run agreement acceptance.

## License

GPL-3.0, see `LICENSE`. Third-party components and assets follow `licenses/` and their own project licenses.
