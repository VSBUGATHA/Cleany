<p align="right">
  <a href="https://vsbugatha.github.io/Cleany/#support">
    <img alt="Support me by buying me a coffee" src="https://img.shields.io/badge/%E2%98%95%20Support%20me%20by%20buying%20me%20a%20coffee%20%E2%99%A5-f5c451?style=for-the-badge&labelColor=261e14">
  </a>
</p>

<p align="center">
  <img src="assets/cleany-icon.png" width="96" alt="Cleany logo">
</p>

<h1 align="center">Cleany</h1>

<p align="center">
  <b>28-method disk &amp; memory cleaner powered by the Priexo engine.</b><br>
  See what's eating your space in plain English, and clean safely across Windows, macOS, and Linux.<br>
  <a href="https://vsbugatha.github.io/Cleany/">🌐 Project Page</a> · <a href="https://github.com/VSBUGATHA/Cleany/releases/tag/v0.2.0">⬇️ Download v0.2.0</a>
</p>

<p align="center">
  <img alt="Publisher: PRIEXO" src="https://img.shields.io/badge/Publisher-PRIEXO-f2c14e?labelColor=18181b">
  <img alt="Platinum+ Optimizer & Cleaner" src="https://img.shields.io/badge/Platinum%2B-Optimizer%20%26%20Cleaner-ec4899?labelColor=18181b">
  <img alt="28 Cleanup Methods" src="https://img.shields.io/badge/Cleanup%20Methods-28-10b981?labelColor=18181b">
  <img alt="Windows 10 & 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-f4f4f5?labelColor=18181b">
  <img alt="macOS arm64 & x64" src="https://img.shields.io/badge/macOS-arm64%20%7C%20x64-f4f4f5?labelColor=18181b">
  <img alt="Linux x64" src="https://img.shields.io/badge/Linux-x86__64-f4f4f5?labelColor=18181b">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-f4f4f5?labelColor=18181b">
</p>

## What's New in v0.2.0 — `Platinum+` Tab (Windows)

Cleany now includes a dedicated second tab (**`Platinum+`**) right next to **`Cleaner`** in the title bar, bringing together **only** the two core Platinum+ features with high-contrast **Pink** (selected) and **Yellow** (unselected) tabs:

### 1. Platinum+ Optimizer (`SELECT MODE`)
- **`[1] Quick Optimization` (Recommended)** — Automatic setup for less experienced users. Prompts for confirmation before launching elevated PowerShell directly into Quick Optimization (creates a System Restore Point before applying tweaks and auto-reboots when finished).
- **`[2] Advanced Mode`** — Maximum control and flexibility for experts. Launches the interactive Advanced Mode wizard directly in elevated PowerShell.
- Runs from an **offline embedded copy** of `platinum.ps1` bundled inside `Cleany.exe` (no remote `irm ... | iex` fetch required at runtime).

### 2. Platinum Cleaner (`Run PlatinumCleaner Now`)
- Displays live status: `Installed (Standard / FiveM / Paused / Not Installed)`, **`Last User Run`**, **`Last System Run`**, **`Cleaner Task`**, and **`StoreGuard Task`**.
- **`[1] Execute PlatinumCleaner & StoreGuard Now`** forces an immediate execution of `PlatinumCleaner.ps1` (ignoring the 20-hour cooldown) and triggers the `\Platinum_StoreWuAutoStop` / `PlatinumStoreGuard` SYSTEM task without waiting for the next logon or reboot.
- Built-in real-time **Activity Log** right inside Cleany.

## Three Operating Systems Supported

Cleany ships native self-contained setup packages for **Windows**, **macOS**, and **Linux**:

| Operating System | Setup File | Architecture | Installation |
|---|---|---|---|
| **Windows** | `Cleany-Setup.exe` | Windows 10 / 11 (`x64`) | Double-click `Cleany-Setup.exe` (per-user install, no admin required for standard scan) |
| **macOS** | `Cleany-macOS-Setup.tar.gz` | Universal (`arm64` Apple Silicon + `x64` Intel) | Extract archive and double-click `install.command` (or run `./install.sh`) |
| **Linux** | `Cleany-Linux-x64.deb` | Debian / Ubuntu (`amd64` / `x86_64`) | `sudo apt install ./Cleany-Linux-x64.deb` (universal tarball `Cleany-Linux-x64-Setup.tar.gz` also provided) |

## All 28 Cleanup Methods (Cleany Engine)

Cleany combines **12 core Priexo safe cleanup methods** with **16 extended Priexo system, backup, cache, and memory cleanup methods** for **28 total cleanup methods** on Windows (plus native cross-platform cleanup + Memory Cleanup on macOS and Linux):

### Core Safe Cleanup Methods (1–12)

| # | Method | What It Cleans | Elevation |
|---:|---|---|---|
| 1 | **Recycle Bin** | Empties items currently sitting in the Windows Recycle Bin | Standard |
| 2 | **Temporary Files** | Cleans user `%TEMP%` files older than 1 day | Standard |
| 3 | **Browser Cache** | Clears caches for Chrome, Edge, Brave, Vivaldi, Chromium, Firefox, and Opera | Standard |
| 4 | **App Caches** | Cleans Discord, Slack, Microsoft Teams, Spotify streaming/web caches, Epic Games Launcher, VS Code, Steam browser, Battle.net, EA app, Ubisoft Connect, Riot Client, GOG Galaxy, npm, pip, Yarn, and NuGet | Standard |
| 5 | **Shader Cache** | DirectX (`D3DSCache`), NVIDIA (`DXCache`/`GLCache`/`NV_Cache`), AMD (`DxCache`/`DxcCache`/`GLCache`/`VkCache`), Intel, and Steam `shadercache` | Standard |
| 6 | **Crash Reports** | User `CrashDumps` and Windows Error Reporting (`WER`) folders | Standard |
| 7 | **Windows Leftovers** | `SoftwareDistribution\Download`, Delivery Optimization cache, `Windows\Temp`, and system dumps | Admin |
| 8 | **Old Installers** | `.exe`, `.msi`, `.msix`, `.appx` installers sitting untouched in Downloads for 7+ days | Standard |
| 9 | **Big Downloads** | Large files (>= 250 MB) untouched in Downloads for 30+ days | Standard |
| 10 | **Unplayed Games** | Steam games (>= 1 GB) unplayed for 60+ days (uninstalled safely via Steam) | Standard |
| 11 | **Old Windows** | Previous Windows installation folder (`C:\Windows.old`) via Windows cleanup | Admin |
| 12 | **Hibernation File** | `hiberfil.sys` (6–16 GB) managed safely via Windows `powercfg` | Admin |

### Extended Priexo System & Memory Cleanup Methods (13–28)

| # | Method | What It Cleans / Reclaims | Elevation |
|---:|---|---|---|
| 13 | **System Files** | Delivery Optimization `.etl` logs, Windows Update DataStore logs, `catroot2` logs, and old `.pf` Prefetch files | Admin |
| 14 | **Log Files** | USO `.etl` logs, `Windows\Logs`, `debug`, `Panther`, IIS `LogFiles`, WebCache logs, and AppData `.log` files | Standard |
| 15 | **Office Cache** | Microsoft `MSOCache` and Office `OfficeFileCache` (`15.0` / `16.0`) | Standard |
| 16 | **Installed Leftover** | `Downloaded Installations` folders and Windows Installer `.msp` / `.tmp` leftovers | Standard |
| 17 | **Move Virtual Memory** | Inspects `pagefile.sys` and lets you relocate Virtual Memory to another drive with sufficient space | Standard / UI |
| 18 | **Help Files** | Legacy `Windows\Help\Windows` documentation files | Admin |
| 19 | **System Dump Files** | `Windows\Minidump`, `LiveKernelReports` (`.dmp`), and `MEMORY.DMP` | Admin |
| 20 | **System Backup** | Volume Shadow Copies / System Restore Points (`System Volume Information`) via `vssadmin` | Admin |
| 21 | **System Update Cache** | `ServicePackFiles` and `SoftwareDistribution\DataStore` caches | Admin |
| 22 | **Windows Defender** | Microsoft Defender `Support` and `LocalCopy` temporary folders | Admin |
| 23 | **Diagnostic Data** | `Windows\diagnostics\system` logs/dumps and `PerfLogs\System\Diagnostics` | Standard |
| 24 | **Thumbnail Cache** | Windows Explorer thumbnail database caches (`thumbcache*.db`) | Standard |
| 25 | **Driver Backup** | Superseded third-party driver packages in Windows `DriverStore\FileRepository` via `pnputil` | Admin |
| 26 | **Windows.~BT** | Hidden `$WINDOWS.~BT` Windows feature-upgrade leftover folder | Admin |
| 27 | **winSxS** | Reclaimable Windows Component Store (`WinSxS\Backup` & `WinSxS\Temp`), cleaned via `DISM /StartComponentCleanup` | Admin |
| 28 | **Memory Cleanup** | Reclaims standby lists, modified page lists, working sets, and system file cache in RAM via `NtSetSystemInformation` | Admin |

> **macOS & Linux Edition (`src/Cleany.CrossPlatform`):** Cleany's Avalonia UI edition scans and cleans **13 native Unix categories** — Trash, Temporary files, Browser caches, App caches, GPU Shader caches, Log files, Crash reports, Package caches (`Homebrew`, `apt`/`npm`/`pip`/`NuGet`/`Cargo`), Thumbnail cache, Old installers (`.dmg`, `.pkg`, `.deb`, `.rpm`, `.AppImage`), Big downloads, Unplayed Steam games, and **RAM Memory Cleanup** — plus the interactive **Space Map**.

## Space Map & Background Checks

- **Space Map:** Drill down folder by folder across any drive and inspect the largest files on your system.
- **Background Checks (Windows):** Optional tray mode, startup toggle, low-space alerts, and weekly cache checks stored locally in `%LOCALAPPDATA%\Priexo\settings.json`.

<p align="center">
  <img src="docs/shots/05-space-map.png" alt="Space map" width="49%">
  <img src="docs/shots/07-done.png" alt="Done screen" width="49%">
</p>

## Privacy & Safety

- **Read-only scan:** Nothing is deleted until you explicitly click *Clean up*.
- **Hard-blocked system & personal folders:** Documents, Desktop, Pictures, Videos, Music, Downloads (root), user home, Windows, and Program Files can never be wiped ([`FileOps.Guard`](src/Priexo/Core/FileOps.cs)).
- **No symlink or junction traversal:** Prevents redirect attacks inside scan targets.
- **No network access or telemetry:** Runs 100% offline. Local diagnostics stay in `%LOCALAPPDATA%\Priexo\crash.log`.

## Build From Source

Requires the [.NET 10 SDK](https://dotnet.microsoft.com/download).

```bash
# Windows (WPF — full 28-method engine)
dotnet run --project src/Priexo
dotnet run --project src/Priexo -- --demo
dotnet test tests/Priexo.Tests -c Release

# Cross-Platform (Avalonia — Windows / macOS / Linux)
dotnet run --project src/Cleany.CrossPlatform
```

Release builds:

```bash
# Windows single-file exe
dotnet publish src/Priexo -c Release -r win-x64 --self-contained -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true -o dist/publish

# macOS (Apple Silicon & Intel) & Linux (x64)
dotnet publish src/Cleany.CrossPlatform -c Release -r osx-arm64 --self-contained -p:PublishSingleFile=true -p:EnableCompressionInSingleFile=true -o dist/publish-osx-arm64
dotnet publish src/Cleany.CrossPlatform -c Release -r osx-x64 --self-contained -p:PublishSingleFile=true -p:EnableCompressionInSingleFile=true -o dist/publish-osx-x64
dotnet publish src/Cleany.CrossPlatform -c Release -r linux-x64 --self-contained -p:PublishSingleFile=true -p:EnableCompressionInSingleFile=true -o dist/publish-linux-x64
```

## Project Layout

```text
src/Priexo/                  Windows WPF application (28 cleanup methods, tray monitor, Space Map)
src/Cleany.CrossPlatform/    Cross-platform Avalonia UI application (macOS & Linux)
tests/Priexo.Tests/          Unit tests
tests/Priexo.DesktopChecks/  Desktop lifecycle verification
installer/                   Windows Inno Setup script (cleany.iss)
packaging/                   Windows MSIX manifest & build helper
```

## ☕ Support Cleany ♥

- **PayPal:** [https://www.paypal.me/bvsnarayana](https://www.paypal.me/bvsnarayana)

**OR**

<p>
  <img src="assets/qr.png" width="240" alt="Scan to pay with any UPI app">
</p>

## License

[MIT](LICENSE)
