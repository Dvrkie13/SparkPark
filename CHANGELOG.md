# Changelog

SparkPark is a fork of [PokePark Wiicompiled](https://github.com/MildRain479/PokePark-Wiicompiled) by MildRain479 (CC0). The game port itself is upstream's work: the static recompiler, the runtime and hardware replacement, the Vulkan and OpenGL renderers, audio, controls, minigame motion mappings, the in-game Options menu and the quality-of-life features.

This changelog lists what SparkPark adds on top. SparkPark never distributes game data or code built from it: its download is a builder that makes the game on the player's PC from their own disc.

## v0.4.1-alpha — 2026-12-02

### Added
- **SDL3 controllers.** The release now carries SDL's official `SDL3.dll` (SDL 3.4.20, the MinGW-w64 build, zlib license), and the builder copies it beside the game. Upstream's SDL3 support (v0.1.8 and v0.2.0) now works in SparkPark: PlayStation, Switch, 8BitDo and most other controllers over USB or Bluetooth, their own button prompts, rumble, and gyro aiming and steering (Options > Controller, off by default). Without the DLL the game still reads Xbox controllers through XInput.
- The runtime library is built with SDL3's headers (`SPARKPARK_SDL3` in `build_player.py`); `package.py stage` takes `--sdl3` and refuses to stage without it unless `--no-sdl3` is given.

### Changed
- SparkPark's DLL is SDL's own MinGW build, which needs only Windows' DLLs, so no `vcruntime140.dll` is shipped (upstream's, from the Vulkan SDK, needs it).

To update: unzip v0.4.1 and run its `SparkPark.exe`; it offers **Rebuild** from the disc files already extracted, backing up your saves first.

## v0.4.0-alpha — 2026-12-02

Everything upstream has through **PokePark Wiicompiled v0.2.0-beta**, delivered through SparkPark's builder.

### From upstream (merged, not re-implemented)
- **v0.1.5-beta:** aspect ratios (4:3, 16:9, and 16:10 / 21:9 that show more, HUD kept 16:9 in the middle); Dolphin texture packs; autosave (off by default); photos copied from Misdreavus's album saved as JPEGs to a folder of your choice; hold + for half a second to skip the opening or ending movie.
- **v0.1.6-beta:** smoother park (identical objects share their prepared draws); Wii save import/export in Options > Gameplay; the title in about 3 s; lava heat haze fixed; NKit and incomplete images refused with the reason.
- **v0.1.7-beta:** sound through WASAPI, following the default output device; one press swings in Blaziken's Boulder Bash.
- **v0.1.8-beta:** a faster pointer in the aiming minigames. (Its SDL3 controller support isn't in SparkPark's builder yet: see below.)
- **v0.2.0-beta:** languages (Japanese, French, German, Italian, Spanish) made in the game from the player's own JP or EU disc; minigame instructions that name your keys; music, effects and cries volumes; a controls overhaul (menus and minigames bound apart, PlayStation/Nintendo prompts, a Nintendo layout, camera speed, invert X, dead zone); the ending movie's hang fixed.

### Added
- **The builder puts `tools\dtk.exe` beside the game**, so its language-pack import (upstream's) can read your JP/EU disc.
- **The builder runs upstream's file check first:** an NKit ISO or an image cut short is refused, as in the game's own import.
- **Translations** for SparkPark's own Options rows.

### Changed
- **SparkPark's Widescreen setting and its hold + to skip are replaced by upstream's** aspect ratio and hold + to skip. A v0.3 `settings.ini` with `widescreen = 0` opens in 4:3. The "Skipping" bar now follows upstream's half-second hold.
- **Pause in background** works with upstream's WASAPI sound (silence while paused) and stops SDL3 rumble too.
- The player build links `uuid` (the save import's and photo folder's dialogs).
- `.gitignore` covers texture packs, language packs, texture dumps and save backups (all game data).

### Removed
- `recomplauncher.json` (upstream v0.2.0's RecompLauncher manifest): it points at upstream's releases, which hold a program with game code in it.

### Not yet in SparkPark
- **SDL3** (PlayStation, Switch and 8BitDo controllers, and gyro): upstream ships the Vulkan SDK's `SDL3.dll` and `vcruntime140.dll`. SparkPark's builder doesn't include them yet, so the game uses XInput (Xbox-style controllers).

## v0.3.0-alpha — 2026-11-09

Everything upstream has through **PokePark Wiicompiled v0.1.4-beta**, delivered through SparkPark's builder, plus safe updating and roadmap Batch 1. Measurements are in `docs/PERFORMANCE.md`.

### From upstream (merged, not re-implemented)
- **v0.1.1-beta:** fog; indirect texturing (both renderers: Gyarados' Aqua Dash's water ripples and refracts); the game's own audio effects mixed in, reverb among them; in-game photos saved correctly (photos taken before this stay scrambled); an update check (SparkPark points it at its own releases, below).
- **v0.1.2-beta:** first-person view on HOME (right-stick click, Home / H), looked around with the right stick or mouse, `-` taking a photo; Rhyperior's Bumper Burn up/down fixed; a disc image check (SparkPark's builder now uses it, below).
- **v0.1.3-beta:** stutter fixes (the game thread kept on the fastest core, no stalls on blur effects, shader compiles or graphics-memory growth); the title screen's "Please Press" shows the key or button bound to 2.
- **v0.1.4-beta:** an "Unlock all passwords" button on the password screen; Iron Tail from either shake key, and Primeape's tip naming them. Its dual-screen PokéPark Pad is Android-only: not in the Windows builder.

### Added
- **Rebuild on update.** When a new version finds a game an older one built, the builder opens on **Rebuild**. It works from the disc files already extracted (checked complete, `main.dol` checked), so no disc image is needed; if they're missing, it asks for the disc again. `build.json` now records the image, its hash and the check's result.
- **Save backups.** Before any build over a save, the save (`game\R8AE01\nand`) and `settings.ini` are copied to `backups\<date_time>`; the newest 10 are kept. **Restore a save backup** on the builder page puts one back, backing up the current save first. Saves are never deleted.
- **One disc check for every platform** (upstream's `disc_verify.c`): another game, region or revision is refused with the reason; a WBFS or scrubbed image gets a warning the player can build past or go back from (Esc / B); a patched `main.dol` is refused after extracting.
- **SparkPark's version** in one place (`recomp/runtime/sparkpark_version.h`), for the builder and the update check.

### Roadmap Batch 1
- **Profiling for developers:**
- **Profiling for developers:**
    - `docs/PERFORMANCE.md`: how to measure (upstream's `RECOMP_FPS` and `RECOMP_PROFILE`), the baseline, and before/after numbers for each change.
    - `SPARKPARK_DEBUG_INFO=1` gives the player-path build symbols for the profiler.
    - The profiler's split now counts the indirect-call lookup, the paired-single helpers and the FIFO decoder's loops in their kind.
- **Vulkan in the builder's runtime.** `build_player.py runtime` builds upstream's Vulkan renderer in when the Vulkan SDK is present. It compiles SparkPark's shaders to SPIR-V on the developer side; players need no SDK.
  - In the park it cuts the CPU's work per frame from about 24 ms to about 7 ms, and holds 60 fps where OpenGL managed about 36.
  - `builder/package.py stage` refuses an OpenGL-only runtime unless `--opengl-only` is given.
  - `NOTICES.txt` lists the Vulkan headers (MIT).
- **Settings** (Options and `settings.ini`; off means upstream's behaviour):
  - **Widescreen** (on): the game's own 16:9 mode, or 4:3; from the next start. `RECOMP_WIDESCREEN` still overrides it.
  - **Pause in background** (on): while another window is in front, the game pauses with its clock stopped, its sound held, rumble off and no input taken.
  - **Show FPS** (off, F3): a frame rate counter in the top-left corner.
  - **Hold + to skip movies** (on): holding + skips a movie such as the 56 s opening, with a "Skipping" bar while held.
- **F12 screenshots,** saved as PNG in `Pictures\SparkPark` without the counter or the skip bar.

### Changed
- **The update check** (upstream's) asks SparkPark's own releases, pre-releases included, never upstream's (whose releases hold a program with game code in it). It still only opens the release page; nothing is downloaded.
- The game clock's pause (`ppc_timebase_pause`) now works on Windows too, not only Android.
- The player build links `winhttp` (the update check).

### Removed
- SparkPark's own `disc_verify.c` and `recomp/tests/test_disc_verify.cpp`, replaced by upstream's check (which credits SparkPark's) and its tests.

## v0.2.0-alpha — 2026-11-04

The first SparkPark release players can use. Its one download, `SparkPark-v0.2.0-alpha.zip`, is a **one-time builder**: it contains no game code and nothing from the disc. The game itself is still upstream's port; see the top of this file.

### Added
- **The one-time builder** (`SparkPark.exe`, `builder/`). It is the design in `docs/launcher/sparkpark-launcher.html`, shown through WebView2, with its one button wired to real steps:
  - **Upload ISO → Checking disc… (with progress).** The Redump check from v0.1.0, with the reason shown on the sign if it fails.
  - **Build Recomp → Building… N%.** It extracts the disc (dtk), recompiles the game code (upstream's recompiler, on embedded Python), and compiles and links it with the bundled llvm-mingw against a prebuilt runtime library. A failed build shows the reason and **Retry Build**.
  - **Play.** Every later start goes straight into the game. Hold Shift or use `--rebuild` to see the builder again.
  - It works with the mouse, Enter/Space or a controller's A button.
  - Data is kept in `%LOCALAPPDATA%\SparkPark`, or beside the builder with `portable.txt`.
  - The Baloo 2 font is bundled (SIL OFL), with nothing loaded from the internet.
- **Building without Visual Studio** (`tools/sparkpark/build_player.py`). The runtime is prebuilt as a library from a header made from the public function list alone, so it holds no game code. The player's PC compiles only the code recompiled from their own disc.
- **`builder/audit.py`.** It proves a release zip holds no game code or disc data (see `docs/PROGRESS.md`, phase 3).
- `README.txt`, `NOTICES.txt` and a `licenses` folder in the zip, covering every bundled component.

### Changed
- `boot.c` includes `<mmsystem.h>`, needed by mingw-w64 for `timeBeginPeriod`.
- The README describes the builder download.

## v0.1.0-alpha — 2026-11-03

First SparkPark pre-release, **source only**: build it yourself from your own disc. Based on upstream at [`f98b708`](https://github.com/MildRain479/PokePark-Wiicompiled/commit/f98b708669abac389f943de288ef2190bc03c2f7) ("An Android app, and Vulkan made faster everywhere").

### Added
- **Full disc verification.** On first run, before anything is extracted, the disc image is checked against the Redump dump of PokéPark Wii (USA), R8AE01 Rev 0 (CRC32 `26e533d5`, SHA-1 `c9a6f7601fd54b5e21a0909084839d30874a9a37`).
  - Upstream checked only the 6-byte game ID.
  - A failed check says why: not a disc image, another game, the wrong region (Europe, Japan, Korea, Taiwan), the wrong revision, an NKit/scrubbed/trimmed image, or a modified one.
  - It works for every format decomp-toolkit reads (ISO, RVZ, WIA, WBFS, CISO…). See `recomp/boot/disc_verify.c`.
  - 13 unit checks in `recomp/tests/test_disc_verify.cpp`.
- **A guard in `build.py`.** `--public` assembles a release folder whose exe contains game code recompiled from your disc. It now refuses and explains why, unless `--public-local-only` is given for local testing. `--dist` and `--android` remind you not to share what they build.
- **Docs:**
  - `docs/ARCHITECTURE.md`: how the port reads the disc, where the recompiled code lives, the runtime by area, the build pipeline, and where SparkPark's builder and pointer work hook in.
  - `docs/BUILDER-PLAN.md`: research for building on the player's PC without Visual Studio (toolchains, licenses, sizes, build time, options).
  - `docs/PROGRESS.md`: the development log.
  - `CLAUDE.md`: the project brief.

### Changed
- **Rebrand to SparkPark** (Windows side): the program is `SparkPark.exe` (`build.py --dist`); the window and frame-rate titles, the Vulkan application name, message boxes, the first-run window and the `settings.ini` header say SparkPark.
- **README** rewritten for SparkPark:
  - an unofficial PC recompilation, credited to upstream;
  - bring your own disc (R8AE01 Rev 0, verified by hash);
  - building on Windows with Visual Studio 2022 or 2026 (OpenGL works without the Vulkan SDK);
  - known issues;
  - a built program must never be shared.

  Now clean UTF-8.
- `.gitignore` gains SparkPark's rules for disc images, extracted files, saves and dumps, appended after upstream's.

### Unchanged on purpose
- Upstream's license (CC0 1.0), credits and third-party notices (decomp-toolkit, nod, the PokePark Wii decompilation, Icons8).
- Upstream's Android code. SparkPark is developed and tested on Windows only for now.
