# SparkPark

SparkPark is an **unofficial PC recompilation of PokéPark Wii: Pikachu's
Adventure** (Wii, USA, R8AE01). The game's PowerPC code is statically
recompiled into C and runs natively, with the Wii's hardware replaced
underneath it. There is no emulator: the game's own code runs, drawing with
Vulkan or OpenGL at high resolutions and frame rates, played with a keyboard
and mouse or a controller.

SparkPark is a fork of
**[PokePark Wiicompiled](https://github.com/MildRain479/PokePark-Wiicompiled)
by MildRain479** (CC0), which did the recompilation, the runtime and nearly
everything described below. SparkPark adds a one-time builder that checks
your disc and builds the game on your PC with one button, safe updates
(a one-click rebuild that backs up your saves first), and a few
quality-of-life additions: pausing in the background, holding + to skip a
movie, an FPS counter and screenshots. Planned: a right-stick
camera/pointer toggle, texture packs, Steam Deck/Linux, a mod loader and
Android. See [Credits](#credits).

SparkPark is unofficial. It is not affiliated with or endorsed by Nintendo,
Creatures Inc., GAME FREAK inc. or The Pokémon Company.

**Bring your own disc. This repository contains no game data**, and
SparkPark never distributes any: no disc files, and no recompiled or
compiled game code. You need your own copy of the game: the USA release,
**R8AE01, Rev 0**, as a full 1:1 dump. SparkPark checks it against the
original disc's Redump hash (SHA-1
`c9a6f7601fd54b5e21a0909084839d30874a9a37`). Another game, region or
revision, or a patched copy, is refused with the reason. A WBFS or
scrubbed copy gets a warning you can continue past, as those usually play
fine. An NKit ISO or an incomplete image is refused too. A Japanese
(R8AJ01) or European (R8AP01) disc is only used to make a language pack
(see [Language and audio](#language-and-audio)); the game itself always
runs from the USA disc. The game is recompiled and built on your PC, from your disc.

> **Alpha.** The download from [Releases](../../releases) is the one-time
> builder, not the game: it contains no game code, and SparkPark never
> ships any. The builder makes the game on your PC from your disc.

## Playing on Windows

1. Download the latest `SparkPark-v…-alpha.zip` from
   [Releases](../../releases) and unzip it anywhere.
2. Run `SparkPark.exe`.
3. **Upload ISO:** choose your disc image (ISO, RVZ, WBFS, WIA, CISO and
   the like). It's checked against the original disc (Redump, R8AE01
   Rev 0). Another game, region or revision, or a patched copy, is
   refused with the reason. A WBFS or scrubbed copy gets a warning you can
   build past (Esc or B picks another image instead).
4. **Build Recomp:** the builder extracts your disc, recompiles the game
   code and builds the game with the compiler bundled in the zip (no Visual
   Studio needed). About a minute on a fast PC, a few on a slower one.
5. **Play.** From then on `SparkPark.exe` goes straight into the game
   (hold Shift while starting it, or run `SparkPark.exe --rebuild`, to see
   the builder again).

### Updating

Unzip the new version (anywhere, or over the old folder) and run its
`SparkPark.exe`. It finds the game the older version built and offers
**Rebuild**: one click, from the disc files already extracted, so your
disc image isn't needed. Before rebuilding, your saves and settings are
copied to `backups\<date and time>` (the newest 10 are kept). **Restore a
save backup**, at the bottom of the builder, puts one back. Your saves are
never deleted.

The game also checks SparkPark's GitHub releases at start, and the save
files screen says when a newer one is out. Options > Display > Updates
opens the release page or turns the check off. Nothing is downloaded by
itself.

### Where things are kept

The game, your saves and settings are kept in `%LOCALAPPDATA%\SparkPark`
(or in a `data` folder beside `SparkPark.exe` if you put an empty
`portable.txt` there). Everything in it comes from your disc: never share
it. The zip's `README.txt` has the details.

**Requirements:** Windows 10 or 11 (64-bit), the Microsoft Edge WebView2
Runtime (part of Windows 11 and almost every Windows 10 PC), a graphics
card with Vulkan 1.3 (or OpenGL 3.3, used if Vulkan can't start), and about
2.5 GB of free disk space (0.4 GB for the
unzipped builder, about 2 GB for the game it builds).

## Android

Upstream's Android app is kept in the code unchanged, but SparkPark is
developed and tested on Windows only for now. See upstream's
[recomp/README.md](recomp/README.md#android) to build it.

## Steam Deck

Upstream's Windows build runs through Proton (untested so far). SparkPark's
builder hasn't been tried there yet: it shows its page with WebView2 and
builds with a bundled compiler, which may need extra steps under Proton.
Testing it is on the roadmap; until then, reports are welcome.

## Bringing over a save from a Wii or Dolphin

The game keeps its saves where a Wii does, in the same files, so a save
from your Wii or from Dolphin carries on where you left off: friends,
progress, attractions and photos.

**In the game.** On the save files screen, open **Options > Gameplay**:

- **Import Wii save** takes a Wii's `data.bin`, the files in Dolphin's
  save folder, or a zip of them, puts the save in place of the game's own
  (which is kept beside it as `data before import`) and starts the game
  again.
- **Export Wii save** writes your save as a zip of its files, the way
  Dolphin keeps them. Import it on another phone or PC, or unzip it into
  Dolphin's save folder (below).

The steps below do the same by hand.

**From a Wii.** A Wii copies saves to an SD card encrypted, so Dolphin
(free, [dolphin-emu.org](https://dolphin-emu.org)) is used to unpack it:

1. On the Wii, go to **Wii Options > Data Management > Save Data > Wii**,
   choose PokéPark Wii and **Copy** it to an SD card. It's saved as
   `private\wii\title\R8AE\data.bin` on the card.
2. In Dolphin, choose **Tools > Import Wii Save...** and pick that
   `data.bin`.
3. Carry on as from Dolphin, below.

**From Dolphin.**

1. In Dolphin, choose **File > Open User Folder**. The save is in
   `Wii\title\00010000\52384145\data` there.
2. Close the game if it's running, and keep a copy of its own save folder
   in case you want it back:
   - **Windows (SparkPark):** `game\R8AE01\nand\title\00010000\52384145\data`
     in `%LOCALAPPDATA%\SparkPark` (or in the `data` folder beside
     `SparkPark.exe` if you use `portable.txt`). SparkPark's builder also
     keeps copies of this folder in `backups`.
   - **Android:** `Android/data/io.github.pokeparkrecomp/files/R8AE01/nand/title/00010000/52384145/data`
     on the phone's storage. The phone's own Files app hides this
     folder, but other file managers, such as CX File Explorer, can open
     it (allow access to the folder when asked). Or connect the phone to
     a computer with a USB cable and choose **File transfer**, and it
     shows up there.

   Start the game once first if that folder isn't there yet.
3. Copy everything in Dolphin's `data` folder (`GD0` to `GD3`, `GWD`,
   `Pic0` to `Pic3`, `banner.bin`) into the game's `data` folder,
   replacing what's there.
4. Start the game; your save files are on the save files screen.

Saves go the other way too: copy the game's `data` folder into Dolphin's,
or unzip what **Export Wii save** writes there. On to a Wii from Dolphin,
right-click the game in Dolphin's list and choose **Export Wii Save**,
which writes a `data.bin` to copy to the SD card.

## Improvements over the Wii version

### Graphics

- **High resolution.** Renders at 1x to 6x the Wii's resolution, or to
  fit the window. 3x is pixel for pixel on a 1440p display.
- **High frame rates.** 30 fps (the game's own), 60 fps, or 120, 144,
  165 or 240 fps. Above 60, extra frames are interpolated between the
  game's, with every object, camera and light moving smoothly. The game
  still updates 60 times a second, so nothing speeds up.
- **Anti-aliasing.** 2x, 4x or 8x MSAA.
- **Anisotropic filtering.** 2x to 16x, for sharp ground and walls at
  an angle.
- **Aspect ratio.** 16:9 (the game's), its own 4:3, or 16:10 and 21:9
  ultrawide, which show more of the park above and below or at the
  sides. The HUD and menus stay at 16:9 in the middle.
- **Field of view.** 80% to 150% of the game's, in the park.
- **Texture packs.** Packs made for Dolphin work as they are: put the
  pack's folder in a `textures` folder beside the game (on Android, the
  `textures` folder beside `R8AE01`). Options > Display > Texture pack
  turns it off and on.
- **Vulkan and OpenGL renderers.** Vulkan is the default and the
  fastest. It falls back to OpenGL if Vulkan can't start.
- **Fullscreen** (borderless) or windowed, toggled with Alt+Enter.

### Controls

- **Keyboard and mouse**, with a **mouse-controlled camera** that turns
  and tilts the player camera, even while running.
- **Controllers**, with rumble (off, light, normal or strong). Upstream
  reads PlayStation, Switch and most other controllers through SDL3;
  SparkPark's builder doesn't include SDL3 yet, so on SparkPark it's
  Xbox-style (XInput) controllers for now.
- **Fully rebindable.** Each Wii Remote button has two keyboard or mouse
  slots and two controller slots.
- **Menus have buttons of their own.** Select, Back, A and B in the
  game's menus (the title, the save files, the PokéPark Pad) are bound
  apart from the park's, so a controller's B goes back while X still
  dashes. The minigames have their own set too, so the right trigger
  shoots in Rotom's and Rayquaza's. They're the last rows of Options >
  Keyboard and Controller.
- **Button prompts match your device.** The game's on-screen Wii Remote
  icons are redrawn as the key or button they're bound to, switching
  between keyboard and controller as you use them, with a PlayStation
  or Nintendo controller's own symbols when that's what you hold (or
  pick them in Options). The title screen,
  the minigames' instructions and Primeape's Iron Tail tip name your
  keys or buttons too, instead of telling you to shake or point the
  remote.
- **First person without a pointer.** The game's first-person view,
  which on the Wii needed the remote pointed at the screen, is a button
  (the right stick's click, or View on Android's touch controls).
- **Motion controls mapped.** The minigames' shaking, tilting, swinging
  and pointing are mapped to keys, the mouse and the sticks.
- **Gyro controls**, for a DualSense, DualShock 4, Switch controller or
  a handheld's own sensors: aim the minigames' pointer by turning the
  controller, and steer the flying, swimming, sliding and rolling
  minigames by tilting it (all but Rayquaza's, which is steered with the
  stick). The minigames' instructions then say what to tilt or turn.
  Both are off until turned on in Options > Controller. (They need
  SDL3, which SparkPark doesn't include yet.)
- A **Nintendo layout** setting, swapping A with B and X with Y.
- Camera speed (mouse and right stick apart), inverted camera up/down
  and left/right, and the sticks' dead zone.

### Gameplay options

Optional changes to the game's balance, all off (100%) by default:

| Setting | Choices |
|---|---|
| Text speed | 1x (the game's), 2x, 3x, or a page at once |
| Berries collected | 50% to 300% |
| Prices | free, 50%, 100% or 200% |
| Damage dealt | 50% to 300% |
| Damage taken | none, 50% to 300% |
| Chase speed | 50% to 150% of the speed of the Pokémon you chase |

### Language and audio

- **Japanese text and cries**, from your own Japanese disc (R8AJ01).
  In Options > Gameplay, choose Language pack and pick the Japanese
  disc image (.iso, .rvz, .wbfs and others). The game builds the pack
  while you play, in a few minutes, into the `languages` folder beside
  it (on Android, beside `R8AE01`). Then Options > Gameplay > Language
  switches the text, and Options > Audio > Cries language the Pokémon's
  voices. Both change at the next start. The menus' pictures with words
  on them (the title screen's buttons, the button bar) and the staff
  roll come from the Japanese disc too; the PokéPark Wii logo and the
  English localization's credits stay.
- **French, German, Italian and Spanish text**, from your own European
  disc (R8AP01), the same way: one disc image makes all four packs, one
  after another. French and German have their own cries too. The menus'
  pictures with words on them come from that disc; the staff roll stays
  the USA one (Europe's is in English too).
- In every language, the minigames' instructions say which keys, sticks
  or buttons to use (or what to tilt and turn, with gyro controls on)
  instead of how to move the Wii Remote.

  On a PC, `tools/recomp/langpack.py` builds the same packs from the two
  extracted discs:

  ```
  python tools/recomp/langpack.py R8AE01/disc/files <Japanese disc>/files languages/Japanese
  python tools/recomp/langpack.py R8AE01/disc/files <European disc>/files languages/French --pal=Fr
  ```

  (`--pal=Ge` makes German, `--pal=It` Italian and `--pal=Sp` Spanish.)
- **Volumes.** Options > Audio sets the music, the sound effects and
  the cries apart, from 0% to 100%.

### Quality of life

- **Faster start-up.** The title screen comes up about 3 s after launch
  instead of about 28 s.
- **An in-game Options menu.** It's in the PokéPark Pad (pause menu) and
  on the save files screen, in the game's own style. Changes apply
  immediately and are saved in `settings.ini`.
- **Save photos anywhere.** Copying photos to the SD card (from
  Misdreavus's album) asks for a folder, and the photos are saved
  there as JPEGs.
- **Skip movies.** Hold + for half a second to skip the opening or the
  ending movie (SparkPark shows a "Skipping" bar while you hold).
- **Autosave.** With Options > Gameplay > Autosave on, the game saves
  itself, as the PokéPark Pad's Save does, whenever you make a friend
  or enter another area. It's off by default.
- **Unlock all passwords.** One button on the Password screen gives that
  save file what all seven passwords give, and the game saves it.
- **Update check.** At start it asks GitHub whether a newer SparkPark
  release is out (SparkPark's own releases, never upstream's). If one is,
  the save files screen says so, and Options > Display > Updates opens its
  release page. Nothing is downloaded by itself, and the Updates setting
  turns the check off.
- Runs at 60 Hz to match PC displays (the Wii runs at 59.94 Hz).
- **Pauses in the background** (SparkPark). While another window is in
  front, the game stops, its sound goes quiet and it takes no input, then
  carries on where it was. The "Pause in background" setting turns it
  off.
- **Frame rate counter** (SparkPark): **F3**, or the "Show FPS" setting.
- **Screenshots** (SparkPark): **F12** saves a PNG in
  `Pictures\SparkPark`.

All of SparkPark's settings and keys are in Options (Display and
Gameplay) and in `settings.ini`. Turned off, each behaves as upstream
does.

## Default controls

| Wii Remote | In the park | Keyboard and mouse | Controller |
|---|---|---|---|
| D-pad | Move | WASD / arrow keys | D-pad / left stick |
| 2 | Jump, talk | Space / X | A |
| 1 | Dash | Left click / Z | X |
| A | Thunderbolt | Right click / Enter | B |
| B | Recenter camera | V / Left Ctrl | Y / right trigger |
| | Turn camera | Mouse | Right stick |
| + | PokéPark Pad | P | Start |
| - | Map | M | Back |
| | First person | Home / H | Right stick click |
| Shake | Iron Tail (in battles) | Q, Left Shift or E | LB or RB |
| Shake (minigames) | Running, swinging | Q and E by turns | LB and RB by turns |

In the menus, Select (2) and Back (1) are A and B on a controller. In
the minigames, A is the right trigger or B (it shoots) and B is Y or the
left trigger. On the keyboard both are the same keys as in the park.

In first person, the mouse or right stick looks around and - takes a
Photo. The same button leaves it, as does any other button but + and -.

While the window has focus, the mouse is captured for the camera. Esc
releases it, and a click captures it again.

<details>
<summary>Minigame controls</summary>

| Minigame | Keyboard and mouse | Controller |
|---|---|---|
| Absol's Hurdle Bounce, Bulbasaur's Daring Dash, Dusknoir's Speed Slam | Run: Q and E by turns | LB and RB by turns |
| Venusaur's Vine Swing, Tangrowth's Swing-Along | Swing: Q and E by turns, in time. Jump: Space | LB and RB. A |
| Blaziken's Boulder Bash | Swing: left click or Space. Recover: Q and E by turns | X or A. LB and RB |
| Gyarados' Aqua Dash, Empoleon's Snow Slide | Steer: A / D | Left stick |
| Pelipper's Circle Circuit, Salamence's Air Race | Steer: A / D. Climb and dive: W / S | Left stick |
| Rhyperior's Bumper Burn | Roll: WASD | Left stick |
| Rayquaza's Balloon Panic | As flying, then aim with the mouse and shoot with right click | Left stick, then right stick and RT |
| Rotom's Spooky Shoot-'em-Up | Aim: mouse. Shoot: right click | Right stick. RT |
| Bastiodon's Panel Crush | Buttons, as on the Wii | Buttons |

</details>

## Known issues

SparkPark (v0.4.0-alpha):

- **Tested on one PC so far.** Builds on slower PCs will take longer;
  please report how long yours took.
- **No SDL3 yet:** only Xbox-style controllers work, and gyro controls
  aren't available. Upstream's SDL3 support comes with a later release.
- **From a USB hard drive the disc check is slow** (it reads the whole
  image: about 2 minutes at 40 MB/s; the caption shows its progress). Copy
  the image to an SSD first for a faster start.
- **"Would you like to choose this Picture?"** starts on No: press left
  (d-pad, left stick or the arrow keys) before confirming.
- **The game window takes focus when it opens**, so anything you're typing
  elsewhere at that moment goes to the game. (While another window is in
  front, the game pauses and takes no input.)
- **Photos taken before upstream v0.1.1** (SparkPark v0.2.0-alpha and
  earlier) stay scrambled in the album; new photos are fine.
- **Entering a minigame with `RECOMP_ATTRACTION`** (a test switch) crashes
  on an early save, in upstream too. Playing the minigames normally isn't
  affected.

From upstream (the game port itself):

- **Graphics:** logic ops, z-textures, and lines and points aren't
  drawn yet (no area tested so far uses them).
- **Sound:** the Wii Remote speaker is silent. The game's own effects
  (such as reverb) are mixed in, but no area tested so far uses them, so
  that is untested.
- **Input:** no Wii Remote pointer or Nunchuk. The game is played
  sideways, so neither is needed for the main game.
- It has been tested on one PC, one phone and the AYN Thor, so problems
  on other hardware are likely: please report them.

## Building

Needs Windows 10 or 11, Visual Studio 2022 or 2026 with the C++ desktop
workload (the free Build Tools are enough), Python 3 and decomp-toolkit.
The [Vulkan SDK](https://vulkan.lunarg.com/) is optional: without it only
the OpenGL renderer is built, which works but is slower (see
`docs/PERFORMANCE.md`). The builder's release package needs it:
`builder/package.py stage` refuses to package an OpenGL-only runtime
unless given `--opengl-only`.

1. Get [decomp-toolkit](https://github.com/encounter/decomp-toolkit/releases)
   v1.6.2 and put it at `build/tools/dtk.exe`.
2. Check your disc image is the right one:
   ```
   build\tools\dtk.exe disc verify "<your disc image>"
   ```
   It should say `Redump: PokePark Wii - Pikachu's Adventure (USA)` and
   `SHA-1 : c9a6f7601fd54b5e21a0909084839d30874a9a37`, both ticked. If it
   doesn't, the image is another region or revision, NKit or scrubbed, or
   modified; make a 1:1 dump of your disc instead.
3. Extract your disc image, and put `main.dol` beside the extracted disc:
   ```
   build\tools\dtk.exe disc extract "<your disc image>" orig\R8AE01\disc
   mkdir orig\R8AE01\sys
   copy orig\R8AE01\disc\sys\main.dol orig\R8AE01\sys\
   ```
   `orig/` and `build/` are git-ignored. They hold your game data and what's
   built from it, so never commit or share them.
4. Recompile and build:
   ```
   python tools/recomp/recomp.py
   python tools/recomp/build.py --run test
   python tools/recomp/build.py --dist
   ```
   Without `--dist` you get a development build at `build/recomp/boot.exe`,
   which also has a debug settings menu (Backspace, or Back+Start on a
   controller) that can start any minigame. `--dist` puts `SparkPark.exe`
   and its files in `build/recomp/dist`.

**The program you build contains game code recompiled from your disc.
It's for you to play: never share or upload it.** For the same reason,
upstream's `build.py --public` (which assembles a `Releases/` folder) is
switched off in SparkPark; `--public-local-only` allows it for local tests.

How it works, and the environment variables for testing, are described
in [recomp/README.md](recomp/README.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Credits

- **SparkPark is based on
  [PokePark Wiicompiled](https://github.com/MildRain479/PokePark-Wiicompiled)
  by MildRain479**, released under CC0 1.0. The recompiler, the runtime,
  the renderers, the controls and the options all come from it.
- The function list (`config/R8AE01/symbols.txt`) and the decompiled
  sources in `src/` come from the
  [PokePark Wii decompilation](https://github.com/SephDB/pokepark-wii-decomp)
  by Seph De Busser and contributors.
- Disc images are read with
  [decomp-toolkit](https://github.com/encounter/decomp-toolkit) on
  Windows and [nod](https://github.com/encounter/nod) on Android, both by
  Luke Street and contributors (MIT or Apache-2.0; licenses in
  `recomp/assets`).
- The disc check follows [SparkPark](https://github.com/Dvrkie13/SparkPark)
  by Dvrkie13 (CC0).
- Button icons by [Icons8](https://icons8.com).

PokePark Wii is © Nintendo, Creatures Inc., GAME FREAK inc. and The
Pokémon Company. This project is not affiliated with or endorsed by them.

Released under CC0 1.0 (see `LICENSE`).
