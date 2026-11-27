# AM GAMING HUB

A fast, console-style **Android TV & Controller Emulator Launcher** built with Kotlin and Jetpack Compose. Organize your emulators, scan your internal storage ROM library, browse clean game titles with box art thumbnails, and launch games directly into the mapped emulator.

**Package ID:** `com.amdevelopers.amgaminghub`  

---

## Features

- **Smooth Startup Preloading**  
  Displays a sleek startup loading screen while asynchronously indexing your emulator database, installed apps, icons, and ROM folders in the background.
- **Controller & Android TV First UI**  
  PS5-inspired dark dashboard with D-pad, analog joystick, and Leanback TV support.
- **Direct ROM & Emulator Launching**  
  Clicking a game launches it straight into its mapped emulator by system folder, custom platform, and extension priority rules (`.zip`, `.7z`, `.iso`, `.cso`, `.chd`, `.gba`, `.gbc`, `.nds`, `.md`, `.gg`, `.a26`, `.n64`, `.sfc`, `.nes`, and more).
- **In-App System Browser & Smart Search**  
  Clicking an emulator card opens its game folder directly inside the app, showing full resolved game titles (e.g., `mslug.zip` → *Metal Slug: Super Vehicle-001*), box art thumbnails, and a fast on-screen search keyboard.
- **Built-In Internal Storage Folder Explorer**  
  Choose any ROM directory on Internal Storage, automatically generate system subfolders (`NEOGEO`, `MAME`, `PSP`, `PS2`, `PS1`, `MD`, `GG`, `ATARI`, `GBA`, etc.), and configure RetroArch cores & MAME4droid launch modes.
- **Built-In GitHub Releases Auto-Updater**  
  Check for new versions directly from [GitHub Releases](https://github.com/AMB4324/AM-Gaming-Hub/releases), download APK updates with live progress, and install directly on-device.

---

## Supported Systems & Emulators

Includes built-in detection and launch integration for popular Android emulators including:
- **Arcade & Neo Geo:** MAME4droid (`0.139u1` & `2024`), Neo.emu, FBNeo, RetroArch
- **PlayStation:** PPSSPP, DuckStation, ePSXe, AetherSX2 / NetherSX2
- **Nintendo:** Dolphin (GameCube / Wii), Citra / Lime3DS, DraStic / melonDS, mGBA / My Boy! / Pizza Boy, Mupen64Plus FZ, Snes9x EX+
- **Sega & Atari:** MD.emu, PicoDrive, MasterGear, Stella / Atari800 / Handy, Flycast, YabaSanshiro
- **Custom Platforms:** Add any custom system code and map it to any installed Android emulator app.

---

## Installation

1. Open the [**Latest Release**](https://github.com/AMB4324/AM-Gaming-Hub/releases/latest) on GitHub.
2. Download the `.apk` file from **Assets**.
3. Open the downloaded `.apk` on your Android phone, tablet, or Android TV device (allow **Install unknown apps** if prompted).
4. On first launch, grant **All Files Access** so the hub can scan your ROM folders directly from Internal Storage.
5. Open **Settings → Choose Default ROMs Folder** to select your ROMs folder.

---

## Folder Structure Tip

Organize ROMs inside your chosen root folder (for example `/storage/emulated/0/ROMs/`):

```text
ROMs/
├── NEOGEO/    (place neogeo.zip BIOS + .zip games here)
├── MAME/
├── PSP/
├── PS1/
├── PS2/
├── GBA/
├── MD/
├── GG/
└── ATARI/
```

---

## Updating the App

Inside **AM GAMING HUB**, tap the **Updates** icon in the top bar (or open **Settings → Check for App Updates**) to automatically fetch, download, and install new releases from `AMB4324/AM-Gaming-Hub`.
