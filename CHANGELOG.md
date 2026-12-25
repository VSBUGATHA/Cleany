# Changelog

## 0.2.0

- **New `Platinum+` Tab (Windows).** Added a dedicated second tab in the top navigation bar (`Cleaner` | `Platinum+`) with **Pink** (selected) and **Yellow** (unselected) high-contrast tab indicators, keeping the original `Cleany` disk & memory cleaner completely intact.
- **Platinum+ Optimizer (Select Mode).** Integrated offline embedded **Platinum+ Optimizer v10.0** with two launch modes:
  - **`[1] Quick Optimization` (Recommended):** Automatic setup for less experienced users. Prompts for confirmation (Administrator elevation, System Restore Point, auto-reboot warning) and launches elevated PowerShell directly into Quick Optimization.
  - **`[2] Advanced Mode`:** Maximum control and flexibility for experts. Opens the interactive Platinum+ Advanced Mode wizard directly in elevated PowerShell.
- **Platinum Cleaner (`Run PlatinumCleaner Now`).** Live status viewer and one-click execution directly inside Cleany:
  - Shows live deployment status (`Installed (Standard / FiveM)`, `Paused`, or `Not Installed`), `Last User Run`, `Last System Run`, `Cleaner Task`, and `StoreGuard Task`.
  - **`[1] Execute PlatinumCleaner & StoreGuard Now`** clears the 20-hour cooldown (`last_run.txt`), runs `PlatinumCleaner.ps1`, clears `sys_clean.txt`, triggers the `\Platinum_StoreWuAutoStop` SYSTEM task (or falls back to `PlatinumStoreGuard.ps1`), and displays real-time activity logs inside the app.
- **Offline Embedded Script.** Bundled `platinum.ps1` compressed as an offline embedded resource (`Cleany.platinum.ps1.gz`) so both Optimizer modes work without fetching remote scripts at runtime.
- **Title Bar Layout Fix.** Switched the header to a clean 3-column grid so the `ADMIN` badge never clips or overlaps the tab switcher.

## 0.1.5

- **Hibernation file.** Priexo now shows the hidden `hiberfil.sys`, often 6–16 GB, and can turn hibernation off through Windows' own `powercfg` with one admin prompt. Fast Startup turns off with it, and you can turn it back on from Settings at any time.
- **Game launcher caches.** Priexo now clears the built-in browser caches of Battle.net, the EA app, Ubisoft Connect, Riot Client and GOG Galaxy. Only Chromium cache folders are touched, never logins or game files.
- **Simplified Chinese.** Priexo now speaks 简体中文 on Simplified Chinese Windows. Thanks to [@amaoo](https://github.com/amaoo) ([#5](https://github.com/krezio/priexo/pull/5)).

## 0.1.4

- **Safer cleanup with junctions and symlinks.** Priexo now checks where every file really lives before deleting it, and skips anything reached through a junction, symlink or mount point anywhere in the path, not just inside the cleaned folder. The check and the delete use the same open file handle, so the path can't be swapped in between. Thanks to [@Anchoder](https://github.com/Anchoder) for the detailed report ([#4](https://github.com/krezio/priexo/issues/4)).
- **Clear message when Priexo can't start.** Instead of Windows' "unknown hard error", Priexo now says what went wrong and saves the details to `%LOCALAPPDATA%\Priexo\crash.log`, so problems can be reported and fixed. The file stays on your PC.

## 0.1.3

- **Russian translation.** Priexo now follows your Windows language and speaks Russian as well as English. Thanks to [@KVGeorgich](https://github.com/KVGeorgich) ([#2](https://github.com/krezio/priexo/pull/2), [#3](https://github.com/krezio/priexo/pull/3)).
- **Recycle Bin option.** In Settings, choose to send old installers and big downloads to the Recycle Bin instead of deleting them, so you can get them back. Caches are still deleted, since apps rebuild them.
- **More app caches.** Priexo now finds the Spotify, Epic Games Launcher and new Microsoft Teams caches. Spotify offline downloads are left alone.
- **Sharper look.** Badges and pill buttons no longer have distorted corners. Thanks to [@spoonkuh](https://github.com/spoonkuh) ([#1](https://github.com/krezio/priexo/pull/1)).
- The warning about Windows Update files now wraps on narrow windows.

## 0.1.2

- **Settings window.** Choose whether Priexo starts with Windows and how it checks in the background.
- **Low disk space alerts.** Optional background check that lets you know when a drive is running low.
- **Weekly cache check.** Optional reminder when at least 1 GB of temp files and app caches could be cleared. Nothing is deleted without you reviewing it.
- Only one copy of Priexo runs at a time; opening it again brings the existing window forward.
- The Settings window now shows the Priexo version.
- Clearer wording throughout the app.

## 0.1.1

- New graphite look for the app.
- Updated screenshots and demo.

## 0.1.0

- First release: scan, plain-English results, space map, biggest files and share card.
