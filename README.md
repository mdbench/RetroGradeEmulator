# RetroGradeEmulator
RetroGradeEmulator is a lightweight, single-file, deployable web application that lets users play retro video game ROMs directly from a browser. Originally forked from the Emul8Me Project, it has expanded into an offline-capable, IndexedDB-backed emulation studio supporting the full suite of EmulatorJS cores—including **NES, SNES, N64, Game Boy / GBC / GBA, Nintendo DS, Virtual Boy, PlayStation (PSX), PSP, Sega Genesis / Mega Drive, Master System, Game Gear, Sega CD, 32X, Saturn, Arcade (FBNeo / MAME 2003), Atari (2600, 5200, 7800, Lynx, Jaguar), Panasonic 3DO, PC Engine / PC-FX, Neo Geo Pocket, WonderSwan, Commodore 64, Amiga, and MS-DOS**.

---

![RetroGradeEmulator](https://raw.githubusercontent.com/mdbench/RetroGradeEmulator/master/demo.png)

---

## Why do we need it?
Browsers have become state-of-the-art applications. Many apps available on app stores can be made with wider compatibility for fractions of the code-base and energy—without installation friction, platform lock-in, or external server dependencies.

## Features
- **Full EmulatorJS Core & Format Support:** Automatically detects system cores from file extensions (`.nes`, `.sfc`, `.smc`, `.n64`, `.z64`, `.v64`, `.gb`, `.gbc`, `.gba`, `.nds`, `.vb`, `.bin`, `.cue`, `.chd`, `.iso`, `.cso`, `.pbp`, `.md`, `.gen`, `.32x`, `.sms`, `.gg`, `.zip`, `.a26`, `.a52`, `.a78`, `.lnx`, `.j64`, `.jag`, `.pce`, `.ngp`, `.ngc`, `.ws`, `.wsc`, `.d64`, `.prg`, `.t64`, `.tap`, `.adf`, `.lha`) alongside a manual core selector and a built-in fallback canvas runtime.
- **Persistent IndexedDB ROM Vault & Library Drawer (`☰`):** Stores uploaded and downloaded ROM binaries locally in the browser (`RetroGradeVaultDB`), complete with real-time search, alphabetical tag filtering, and right-click context actions to play, rename, tag, or delete titles.
- **Custom Legal Homebrew ROM Stores:** Connect user-provided HTTP/HTTPS JSON catalog feeds (including Homebrew Hub `entries` schemas), import local `.json` catalog files, or paste raw JSON directly—with zero preloaded commercial ROM sources.
- **Animated SVG Intro & Synthesized Audio:** Features a multi-piece vector controller assembly sequence paired with Web Audio API swish and tuning-fork chime synthesis.

## Supported Systems & Extensions
| System / Core | Supported File Extensions |
| :--- | :--- |
| **NES / Famicom** | `.nes`, `.fds`, `.unf` |
| **SNES / Super Famicom** | `.sfc`, `.smc` |
| **Nintendo 64** | `.n64`, `.z64`, `.v64` |
| **Game Boy / Color / Advance** | `.gb`, `.gbc`, `.gba` |
| **Nintendo DS / Virtual Boy** | `.nds`, `.vb` |
| **PlayStation / PSP** | `.bin`, `.cue`, `.chd`, `.iso`, `.cso`, `.pbp` |
| **Sega Consoles & Handhelds** | `.md`, `.gen`, `.sms`, `.gg`, `.32x`, `.cue`, `.chd`, `.iso` |
| **Arcade (FBNeo / MAME 2003)** | `.zip` |
| **Atari (2600 / 5200 / 7800 / Lynx / Jaguar)** | `.a26`, `.a52`, `.a78`, `.lnx`, `.j64`, `.jag`, `.bin` |
| **NEC / Bandai / SNK / 3DO** | `.pce`, `.ngp`, `.ngc`, `.ws`, `.wsc`, `.iso`, `.chd`, `.cue` |
| **Home Computers (C64 / Amiga / MS-DOS)** | `.d64`, `.prg`, `.t64`, `.tap`, `.adf`, `.lha`, `.zip` |

## Due-Outs
- On-screen virtual gamepad overlay for mobile and touch-screen devices
- Save-state export/import backup bundles in IndexedDB
- Multi-disc playlist management (`.m3u`) for PlayStation, Sega CD, and Saturn

## Want to contribute?
Send me a pull request.