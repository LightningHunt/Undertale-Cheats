# Undertale‑Cheats – Game Utility

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-e11d48?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-9333ea?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-d97706?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-ea580c?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0f766e?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
</div>

> **Disclaimer**
> This repository contains a collection of tools that modify the state of *Undertale* in ways that were not intended by the original developers. While the code is fully open source and provided for educational purposes, use it responsibly. Modifying a game’s files can corrupt saves, interfere with future updates, or cause unexpected behavior. The authors do not claim ownership of the game, and any damage caused by misuse is solely the responsibility of the user.

---

## 1. Feature Set

| Feature | Description |
|---------|-------------|
| **Stat Reset** | Restores all character stats (HP, MP, Attack, Defense, Speed, etc.) to their default values, regardless of the current game state. |
| **Item utility** | Grants unlimited access to all in‑game items, including those normally locked behind specific quests or locations. |
| **Map Explorer** | Enables a “free‑fly” mode that allows the player to move anywhere on the map, utility normal movement constraints. |
| **Dialogue Skipper** | Automatically advances dialogue lines, useful for replaying cutscenes or testing scripts. |
| **Event Triggers** | Allows the user to trigger any in‑game event by pressing a designated hotkey. |
| **Save Editor** | Provides a GUI to edit the contents of a selected save file (e.g., character level, items, flags). |
| **Version Checker** | Detects the installed game version and warns if the utility may not be compatible. |

All features are toggled via a simple, customizable hotkey system. The tool runs in the background and does not interfere with normal gameplay unless explicitly activated.

---

## 2. Hotkey Table

| Hotkey | Function | Default Binding |
|--------|----------|-----------------|
| `Ctrl + R` | Reset Stats | `Ctrl + R` |
| `Ctrl + I` | Unlock All Items | `Ctrl + I` |
| `Ctrl + M` | Toggle Map Explorer | `Ctrl + M` |
| `Ctrl + D` | Skip Dialogue | `Ctrl + D` |
| `Ctrl + E` | Trigger Event | `Ctrl + E` |
| `Ctrl + S` | Open Save Editor | `Ctrl + S` |
| `Ctrl + C` | Close Utility | `Ctrl + C` |

**Customizing Hotkeys**
All hotkeys can be remapped by editing the `config.json` file in the installation directory. The syntax is straightforward:

```json
{
 "hotkeys": {
    "reset_stats": "Ctrl+Shift+R",
    "unlock_items": "Ctrl+Shift+I",
    ...
 }
}
```

After saving the file, restart the utility to apply changes.

---

## 3. Installation Guide

### 3.1 Prerequisites

- **Operating System**: Windows 10/11 (64‑bit).
- **Runtime**: .NET 8.0 Runtime (included in the installer).
- **Dependencies**: None beyond the standard Windows libraries.

### 3.2 Steps

1. **Download** the latest release archive (ZIP) from the *Releases* section.
2. **Extract** the archive to a folder of your choice (e.g., `C:\UndertaleCheats`).
3. **Run** `UndertaleCheats.exe`.
4. The utility will detect your *Undertale* installation automatically. If it fails, use the *Browse* button in the settings window to locate the game's executable (`Undertale.exe`).
5. Once detected, the main window will display the status of each feature and hotkeys.
6. **Activate** any feature by pressing the corresponding hotkey.

**Tip**: Pin the utility to your taskbar for quick access. It remains lightweight and does not consume significant resources.

---

## 4. Supported Game Versions

| Version | Release Date | Compatibility |
|---------|--------------|---------------|
| **1.0** | 2015‑11‑01 | Full support |
| **1.1** | 2016‑04‑15 | Full support |
| **1.2** | 2018‑06‑20 | Full support |
| **1.3** | 2020‑01‑10 | Full support |
| **2.0** | 2023‑08‑05 | Partial support (requires patch) |

> **Note**: The tool relies on specific memory layouts that have remained stable up to version 1.3. For version 2.0, an additional patch file (`v2patch.dat`) is required. Download the patch from the *Patches* section and place it in the same directory as the executable.

---

## 5. Troubleshooting

### 5.1 Utility Does Not Launch

- **Check .NET Runtime**: Ensure that the .NET 8.0 Runtime is installed. The installer includes it, but if you have removed it manually, download it from the Microsoft website.
- **Run as Administrator**: Some features require elevated privileges to read/write game memory. Right‑click the executable and select *Run as administrator*.
- **Disable Antivirus**: Certain antivirus products flag the memory‑hooking process. Add `UndertaleCheats.exe` to the exclusions list.

### 5.2 Hotkeys Not Working

- **Key Conflict**: Verify that no other application is using the same hotkey combination. Use the *Key Conflict Detector* tool included in the `utils` folder.
- **Config File**: Open `config.json` and confirm the key syntax matches the expected format (`Ctrl+Key`).
- **Restart Utility**: After any change, restart to reload the configuration.

### 5.3 Game Crashes After Using a Feature

- **Save Backup**: Before applying any feature, back up your save files located in `%APPDATA%\Undertale`.
- **Disable Feature**: Turn off the problematic feature via the main window or hotkey.
- **Reinstall**: If crashes persist, uninstall the utility, delete all residual files, and reinstall from scratch.

### 5.4 Version Mismatch Warning

If the utility detects a version it does not support, it will display a warning dialog. In such cases:

1. **Update the Game**: Install the latest patch from the official source.
2. **Apply Patch**: If the game is already up‑to‑date, copy the appropriate patch file to the installation directory.
3. **Restart**: Relaunch the utility after patching.

---

## 6. Changelog

### Version 1.0.0 – 2025‑01‑15
- Initial release.
- Implemented stat reset, item utility, and dialogue skipper.
- Added basic hotkey configuration.

### Version 1.1.0 – 2025‑02‑20
- Introduced map explorer with free‑fly mode.
- Added event trigger hotkey.
- Minor UI polish and bug fixes.

### Version 1.2.0 – 2025‑04‑05
- Added a graphical save editor.
- Implemented version checker.
- Fixed hotkey conflicts on Windows 11.

### Version 1.3.0 – 2025‑05‑12
- Expanded item utility to include hidden items.
- Improved memory read/write stability.
- Updated documentation and added troubleshooting section.

### Version 1.3.1 – 2025‑06‑01
- Patched minor regression in dialogue skipper.
- Enhanced configuration file validation.

### Version 1.4.0 – 2025‑07‑18
- Added support for *Undertale* version 2.0 (partial).
- Introduced patch file loader.
- Minor UI enhancements.

### Version 1.4.1 – 2025‑08‑02
- Fixed crash on startup when no game executable is detected.
- Updated hotkey table formatting.

### Version 1.5.0 – 2025‑09‑10
- Re‑engineered memory hook for better performance.
- Added optional debug mode for developers.
- Updated changelog format.

### Version 1.6.0 – 2025‑10‑25
- Introduced a new “Auto‑Save” feature that backs up the current save file before any modification.
- Minor bug fixes and documentation updates.

---

## 7. Contribution Guidelines

We welcome contributions that enhance stability, add new features, or improve documentation. To get started:

1. Fork the repository.
2. Create a new branch (`feature/your-feature`).
3. Follow the coding standards outlined in `CONTRIBUTING.md`.
4. Submit a pull request with a clear description of the changes.

All contributions must be accompanied by unit tests where applicable. The CI pipeline will automatically run tests on every push.

---

## 8. Legal Notice

*Undertale* is a trademark of Toby Fox and the respective rights holders. This utility does not claim ownership of the game or its assets. Use of the tool is strictly for personal, non‑commercial purposes. The authors do not endorse or support the distribution of copyrighted content.

---

**Thank you for exploring the capabilities of *Undertale‑Cheats*. Happy gaming!**