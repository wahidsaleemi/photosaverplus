# PhotoSaverPlus

A lightweight, standalone Windows photo slideshow screensaver (`PhotoSaverPlus.scr`) inspired by the built-in Windows *Photos* screensaver, with multi-folder support, resolution filtering, favorites/exclusions, and a modern dark-studio Settings UI.
<img width="684" height="966" alt="image" src="https://github.com/user-attachments/assets/54acf0ab-2732-4c3e-bcb9-112c536ef61a" />


## Features
- **Native Windows Screen Saver Integration:** Works directly inside Windows *Screen Saver Settings* (configurable Wait timer, live miniature Preview, Settings dialog, and logon-screen resume).
- **Up to 10 Picture Locations:** Add, browse, or remove up to 10 folders, with optional recursive subfolder scanning (supports NTFS symlinks and junctions).
- **Precise Speed Control:** Set slide duration directly in **seconds** (`1`–`3600`) via slider, quick presets (`3s`–`60s`), or exact numeric entry.
- **Quality & Resolution Filter:** Filter by `All Sizes`, `480p`, `540p`, `720p HD`, `1080p FHD`, `1440p QHD`, `4K UHD` (orientation-agnostic for both portrait and landscape photos), or **Custom** strict minimum `Width × Height`.
- **Favorites & Exclusions:**
  - Press **`F`** during playback to favorite/unfavorite the current picture without dismissing the screensaver.
  - Press **`X`** during playback to exclude the current picture and immediately advance without dismissing.
  - Standard mouse movement, mouse clicks, or any other key dismisses immediately.
  - Filter by *Show only favorited pictures* and *Don't show excluded pictures*, or restore pictures anytime via **Manage Lists**.
- **Configurable Multi-Monitor Display:** Choose *Independent* (unique photo per monitor), *Mirror* (same photo everywhere), or *Primary Only*.
- **Fast Cached Indexing:** Saves a local index and image metadata cache under `%LocalAppData%\PhotoSaverPlus\` for instant Settings startup and `< 1 ms` filter updates, with a **Refresh** button to rescan on demand.
- **Minimalist On-Screen Footer:** Compact, low-profile overlay showing the filename, pixel dimensions, and file size (bottom-left) plus `F` / `X` status indicators (bottom-right).

## Installation (Windows 10 / 11)
1. Download `PhotoSaverPlus.scr` and `install.ps1` (and optionally `uninstall.ps1`) from the [Releases](../../releases) page into the same folder.
2. Open a normal (non-Administrator) PowerShell window in that folder and run:
   ```powershell
   .\install.ps1
   ```
   This prompts once for Administrator permission to copy `PhotoSaverPlus.scr` into `C:\Windows\System32`, then opens Windows *Screen Saver Settings* non-elevated so you can select **PhotoSaverPlus**, configure your **Wait** period, preview it, and open **Settings**.

### Quick Local Test (Without Installing)
```powershell
.\PhotoSaverPlus.scr /c         # Open Settings
.\PhotoSaverPlus.scr /windowed  # Preview slideshow in a window
```

### Uninstall
```powershell
.\uninstall.ps1                 # Removes PhotoSaverPlus.scr from System32
.\uninstall.ps1 -RemoveData     # Also deletes %LocalAppData%\PhotoSaverPlus
```
