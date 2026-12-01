**English** | [Español](README_ES.md)

# Red Two VR

PC VR version of the **Star Wars: Rogue Squadron II – Rogue Leader** (GameCube) recompilation.

Based on version 1.4 of Red Two: https://github.com/gminustwo/red_two/releases/tag/v1.4

**No game data is included**: you need your own disc image of the USA release (`GSWE64`,
revision 0), both for the downloads and for your own build.

**Download**: the Windows zip is on the [Releases](../../releases) page. Unzip it anywhere and run
`red_two.exe`; if it can't find the disc, the launcher asks for it (a `GSWE64.rvz` next to
`red_two.exe` is found by itself). The zip is portable (everything of yours stays in its `user`
folder) and brings the Visual C++ runtime with it.

## Video

[![Watch the video](https://img.youtube.com/vi/utCDfpDxA8A/0.jpg)](https://www.youtube.com/watch?v=utCDfpDxA8A)

## Virtual reality

- A headset with OpenXR running before you start: Virtual Desktop, Quest Link or SteamVR.
- The launcher's **VR** tab > **Play in VR** starts in the headset; `red_two.exe --no-xr` starts
  on the monitor.
- Flight in stereo 3D with head tracking and the HUD at a fixed distance; menus, the hangar and
  cutscenes on a virtual screen.
- **Resolution** (VR tab): what is rendered per eye, from Low (1728) to Godlike (3200), or the
  headset's own; the eyes reach the headset at full resolution.
- **Refresh rate** of the headset: 72, 80, 90 or 120 Hz, with the game at its own frame rate.
- **Haptics** on both Touch controllers: lasers faint, torpedoes hard, damage by the size of the
  hit, and a long rumble when your craft blows up.

A gamepad is NOT required; you can play using the Quest/Pico 4 controls.

### Touch controls

![Rogue Leader controls](docs/Rogue%20Leader%20controls.png)

| Control | In flight |
|---|---|
| A | fire lasers |
| B | fire torpedoes (hold 2 s: skip a cutscene) |
| X | cockpit view |
| Y | cockpit view with the targeting computer (press to turn it on and off); in menus, audio description |
| Right grip + right stick up / down | move the camera closer |
| Left grip + left stick | give orders to your squadron (the d-pad) |
| Left stick | move/aim|
| Triggers | throttle and brake |

## Spanish

Red Two VR can be played in Spanish (texts, menus and radio voices) with the pieces extracted from
your own disc of the Spanish release (`GSWS64`), in a `red_two_es` folder next to the USA disc:

```
red_two.exe --extract-spanish <your GSWS64 disc image> red_two_es
```

It writes `frontendSP.bin`, `resDir_rows.bin`, `staticGame_sp.bin`, `text_Spanish.bin`,
`voiceDir.bin` and `r2voice.vdy` (about 132 MB). Then, in the launcher: GAME > Game language >
Español. GAME > Language puts Red Two's own menus in Spanish.

## Building (Windows)

Requirements: Visual Studio 2022 Build Tools (C++), CMake 3.25+, Ninja, clang-cl (LLVM).

```powershell
# 1. Build: recompiles the game straight from your disc image (RVZ, WIA, ISO or GCM)
powershell -ExecutionPolicy Bypass -File tools\build.ps1 -Disc "<your Rogue Leader.rvz>"

# 2. Run
build\windows\red_two.exe --disc "<your Rogue Leader.rvz>"
```

Without `--disc` the game takes the disc chosen in the launcher before (F1 > GAME > Game disc),
else looks for `orig\GSWE64.iso`, `orig\GSWE64.rvz`, `GSWE64.rvz`, `GSWE64.iso` and any GSWE64
image next to the program or in the user folder, else the launcher asks for it.
`tools\rvz.py` (Python + libzstd) can still extract a disc or convert it to ISO.

The code generated from your disc ends up in `build/` and is yours alone: never share it.

`tools\make_release_win.ps1` packs a build into `build\RedTwo-windows-x64.zip` (the program, its
symbols, DLLs, a readme) for your own use on another PC.

### Playing

- The VR mod is oriented to play with quest/pico controllers. You can use Gamepads too. 
 
- **Cutscenes** (F1, GAMEPLAY): with Skippable cutscenes on, hold B for 2 seconds in the opening
  crawl or a cutscene to skip it
  
- **Loading**: Fast loading (Gameplay, on) reads the disc at SSD speed instead of the GameCube
  drive's 3 MB/s. The disc image is read ahead of the game on a thread of its own, so it can sit on
  a hard disk or a network drive without the game stuttering while it streams music and voices.
- **Where your files are**: on Windows a `user` folder next to `red_two.exe` (the zip has one)
  holds settings, the memory card, save states, logs, texture packs, codes and the shader cache,
  so the folder can live anywhere (another drive, a NAS). An install that has no `user` folder
  but an older `%APPDATA%\Red Two` keeps using that one; create `user` to make it portable (its
  first start copies the settings, controls and memory card over).
- **Cheats** (F1 > Cheats): invincibility, infinite lives, infinite bombs, perfect mission
  stats (the results screen says 0:01, every enemy destroyed, 100% accuracy, no friendlies or
  lives lost and 100% targeting computer efficiency, and the medal is awarded for those), and
  all craft (every craft a mission allows waits in its hangar). **Passcodes**: the game's own
  unlocks without typing codes - all missions, all tech upgrades, ace mode, art gallery, music
  hall, documentary, audio commentary, credits, black and white - kept in the game's save as
  if the codes had been entered.
- **Reset game**, **Back to launcher** and **Quit to desktop** are on the menu's first tab, GAME.
- **Mods** (F1, MODS tab): texture packs in Dolphin's format go in the user folder's
  `textures\` (a `GSWE64` folder inside, exactly as in Dolphin's
  `Load\Textures`; `.dds` and `.png`, mip files and wildcards work), or stay wherever you unpacked
  them: MODS -> Texture pack folder opens a folder browser (d-pad / stick, A opens, X goes up, B
  back) - pick the pack's folder (the one holding `GSWE64`, or `GSWE64` itself), e.g. in Downloads
  or on an SD card. The Texture pack folder row shows how many textures loaded from it, and says
  why when there are none (an archive still to unpack, images not named `tex1_...`). The IMPORT
  FROM DOLPHIN rows are only about copying things from Dolphin. Back + D-pad up (F9) turns the
  texture packs off and on again at once, to compare (rebindable in Controls). Gecko / Action
  Replay codes and
  patches go in the user folder's `codes.ini` (Dolphin's GameSettings format) and can be switched
  in the menu. The game is recompiled ahead of time, so codes that change its code (Gecko C2
  "insert ASM", writes into code) cannot work; the menu marks them as not supported.
- **Importing from Dolphin**: MODS -> IMPORT FROM DOLPHIN, or
  `red_two.exe --import-dolphin[=saves,textures,codes] --console`. Red Two finds Dolphin's user
  folder (AppData, Documents, a portable install, the registry, a custom Load folder in
  `Dolphin.ini`) and brings over this game's newest save (from GCI folders or `.raw` cards; the
  previous card is kept in `saves\backup`, and the game restarts), its texture packs (copied) and
  its codes (with their on/off states). `R2_DOLPHIN_DIR=<User folder>` points it elsewhere.
- **Shaders** (F1, DISPLAY -> PERFORMANCE): "Prepare shaders at start" (on) compiles every shader
  the game has used on this device before it starts; off, the game starts at once and objects may
  pop in while their shaders compile. "Ubershaders" (on) draws not-yet-compiled objects with a
  generic shader instead of skipping them.
- **Sound** (F1, AUDIO): the game mixes for Dolby Pro Logic II. **Speakers**: Automatic follows
  the system's speaker setup; Stereo sends the encoded mix for a receiver's Pro Logic II decoder;
  5.1 and 7.1 give the rear its own speakers (7.1 splits it into side and back pairs). Keep the
  game's own sound setting (Options > Sound Settings) on STEREO. **Audio buffer** (normal, large,
  huge): a larger one if the sound is choppy. `R2_NO_AUDIO=1` runs without sound.
- Every session writes a log to the user folder's `logs`,
  also when another program starts Red Two (RecompLauncher, a terminal): that program gets a copy
  of it as well. `--console` shows it in a console window on Windows.

## Credits

Red Two is gminustwo's [recompilation](https://github.com/gminustwo/red_two). Some features come
from ZeDctr's [Red Two Plus](https://github.com/ZeDctr/red_two_plus) fork:
hold-to-skip cutscenes, the documentary's speed fix, seeking and pause menu, Switch button
prompts, the memory card's first save, pausing the audio commentary, the mouse in the game's menus,
cinematic bars and faster audio catch-up. Rendering is [Aurora](https://github.com/encounter/aurora)'s.

## Legal

Red Two is released under the [MIT License](LICENSE). It covers this repository's own code
only, not the game's code that a build (and the prebuilt downloads) contain in recompiled form.

This repository contains no code or assets from the game. Star Wars and Rogue Leader are
trademarks of Lucasfilm Ltd.; GameCube is a trademark of Nintendo. This project is not
affiliated with or endorsed by them.
