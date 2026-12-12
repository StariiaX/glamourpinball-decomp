# Glamour Pinball: a reimplementation in C + SDL2

An unofficial, fan-made reimplementation of **Glamour Pinball**, the 2004 pinball game for Nokia Series 40 phones. The original J2ME game was reverse-engineered (decompiled and studied), and its logic was rewritten by hand in C with SDL2 so it runs natively on a desktop.

**Status:** playable start to finish. Windows is the main target. The code also builds on Linux and macOS.

> **No game files are included.** You need your own copy of the original game (see [Required game file](#required-game-file)). The port reads the table art, collision map, sprites, sounds, music and text from it at runtime.

## Required game file

The port was written and checked against this exact build:

| | |
|---|---|
| File | `GlamourPinball_s40v2.jar` |
| MIDlet version | 0.6 |
| Size | 107,074 bytes |
| SHA-1 | `75e03e254212be11871b1a40fa5b75b394300b32` |
| SHA-256 | `b66c9f7cdb9f1a1eff036b6d15ba5821046d14b4ac3f32cea9f3549aa8e1104a` |

Other builds of the game (for other Nokia models) may differ and are not tested. You can check your file with `sha1sum` (Linux/macOS) or `certutil -hashfile GlamourPinball_s40v2.jar SHA1` (Windows).

## Playing

1. Download the build for your system from **Releases** and unzip it.
2. Give it your JAR, any of these ways:
   - drag the `.jar` onto the game window,
   - put it next to the program as `GlamourPinball.jar` (or `GlamourPinball_s40v2.jar`), or
   - run `GlamourPinball path/to/your.jar`.

   The game remembers it after the first time.
3. Choose **New game** and press **Space** to launch.

| Action | Keyboard (default) | Phone keys | Gamepad |
|---|---|---|---|
| Left flipper | `Z` | `1`, `7` | LB |
| Right flipper | `M` | `3`, `9` | RB |
| Launch | `Space` | `5` | A |
| Nudge left / right | `Left` / `Right` | `4` / `6` | D-pad |
| Nudge up | `Up`, `Down` | `2`, `8` | D-pad |
| Menu / pause | `Esc` | | Start |
| Full screen | `F11`, `Alt+Enter` | | |

**Settings → Controls** lets you remap every keyboard action. The phone number keys always keep working. The in-game "Press … to shoot" hint and the instructions use whatever keys you've chosen.

The menus work with the **mouse**: hover to highlight, left-click to choose, right-click to go back, and scroll to move through the instructions. Arrow keys, Enter and Esc work too.

**Settings:**
- **View:** the original scrolling 128×128 phone screen, or the whole table
- **Motion:** smooth 30 fps, or the original frame rate
- **Sound**, **full screen** and **controls**

### Cheat codes

As in the original, you type them on the number keys while the menu is open:

| Keys | Effect |
|---|---|
| `548464` | No ball loss / no tilt (toggle) |
| `5854876` | Extra ball |
| `7529626` | "Lift": key 5 pushes the ball up (toggle) |
| `3262366` | Complete L‑O‑B‑B‑Y |
| `5225768` | J‑A‑C‑K‑P‑O‑T: light every ramp arrow and the jackpot |

### Platform notes

- **Windows:** the release zip contains `GlamourPinball.exe` and `SDL2.dll`. Keep them in the same folder. The Windows build was cross-compiled and hasn't been tested on every setup yet, so please open an issue if it doesn't start.
- **macOS:** the app isn't signed by Apple. The first time, right-click it and choose **Open**.
- **Linux:** the build uses your system's SDL2. Install it with `sudo apt install libsdl2-2.0-0` on Debian/Ubuntu, or `sudo dnf install SDL2` on Fedora.

## How it was made

This is a reimplementation, not a recompilation. It does not translate or embed the original bytecode.

1. **Decompiling.** The original `.jar` was inspected with `javap` and decompiled with [Vineflower](https://github.com/Vineflower/vineflower). The code is obfuscated, so classes, methods and fields were renamed by hand as their jobs became clear.
2. **Understanding.** The physics, collision map, target lines, lamps, scoring rules, modes and cheat codes were worked out from the decompiled source, then cross-checked by running the original logic and comparing results.
3. **Rewriting.** The game logic was rewritten in C, keeping Java's exact 32-bit integer behaviour. A seeded bot plays full games, and the traces were compared frame by frame against an earlier JavaScript version of the port, so the physics stay identical.
4. **Sound.** The original's sound effects are Nokia Smart Messaging ringtones and its music is MIDI. The ringtone decoder and a small MIDI synth were written from scratch. Instrument settings were fitted against recordings of the original running on a Nokia 7260 and in J2ME Loader.

### Original internals, in short

- **Collision map (`i2.b`):** one byte per pixel of the 172×314 table. Bits 7–5 are the upper layer's height, bits 4–2 the lower layer's, and bits 1–0 are flags (bumper, target, slingshot). A pixel only counts as a wall when it's 2+ height steps above the ball, which is what makes the ramps work.
- **Flippers:** each frame, 28×19 masks (`p*.m`) are copied straight into the collision map, so to the physics a flipper is just part of the walls. The kick comes from a sweep-triangle test.
- **Physics:** 22.10 fixed point, gravity +57 per tick, top speed 6 px/tick. Collision normals are the sum of a 13×13 offset table over the solid pixels around the ball. It runs at 30 ticks per second.
- **Rules:** 14 groups of one-way target lines drive S‑K‑Y, L‑O‑B‑B‑Y, B‑A‑R, the floors, nine ramp arrows, the hotel trick and Hotel mode, the jackpot and the outlanes.

## Building from source

You need a C99 compiler, CMake 3.16+ and SDL2 2.0.14 or newer. There are no other dependencies: the ZIP, DEFLATE and PNG decoders are built in.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/GlamourPinball path/to/GlamourPinball_s40v2.jar
```

- **Windows:** install [MSYS2](https://www.msys2.org/), open the *UCRT64* shell, run `pacman -S mingw-w64-ucrt-x86_64-{gcc,cmake,ninja,SDL2}`, then build with `-G Ninja` and copy `SDL2.dll` next to the `.exe`.
- **Linux:** `sudo apt install build-essential cmake libsdl2-dev`
- **macOS:** `brew install cmake sdl2`

Pushing a tag such as `v1.0.0` makes GitHub Actions build all three platforms and attach them to a release (`.github/workflows/build.yml`).

`GlamourPinball --self-test <folder> your.jar` plays a full game with a simple bot and saves screenshots. It works headless with `SDL_VIDEODRIVER=offscreen SDL_AUDIODRIVER=dummy`.

## Source layout

| File | What it is |
|---|---|
| `src/game.c` | The game: physics step, flippers, rules, lamps, modes, tilt, end-of-ball bonus, HUD messages. A close port of the original main class. |
| `src/tables.c` | Numeric tables from the original code (contact normals, lamp layout, target lines, flipper geometry, sound priorities). |
| `src/jar.c` | ZIP reader, DEFLATE decoder and PNG decoder. |
| `src/audio.c` | Nokia Smart Messaging ringtone decoder (the `s0`–`s34` effects), a small MIDI synth for the music, and the SDL mixer. |
| `src/font.c`, `src/font_data.c` | Bitmap font for the HUD and menus. |
| `src/main.c` | Window, rendering, menus, input, settings and high scores. |

## Differences from the original

- Pressing a flipper doesn't shift the lit S‑K‑Y lanes. The original's lane change is still in the code (`laneChange` in `game.h`) but turned off.
- Sound effects are matched to the game running in J2ME Loader. Effects that don't set a pitch range play an octave lower, and notes fade in and ring out briefly instead of starting and stopping dead.
- The instructions page reuses the title song.
- You can remap the keyboard controls, and the menus work with a mouse.

## Not done yet

- The animated demo on the original instructions page
- Arabic, Persian and Urdu text: the built-in font covers Latin languages only, so those systems get English
- Testing on real Linux and macOS machines

## License

The code in this repository is released under the **MIT License** (see `LICENSE`). That covers only the code written for this port. It does not cover Glamour Pinball or any of its assets.

## Credits and legal

This is a fan project for preservation and study. It is not affiliated with or endorsed by Nokia or the original developers. All rights to Glamour Pinball and its assets remain with their owners. This repository contains no game files and needs a copy of the game you own.

- Decompiler: [Vineflower](https://github.com/Vineflower/vineflower)
- Window, input, audio and rendering: [SDL2](https://www.libsdl.org/) (zlib license)
- HUD font: DejaVu Sans Bold rasterized to a bitmap (Bitstream Vera license; DejaVu changes are public domain)
- Sound reference recordings: a Nokia 7260 video and J2ME Loader screen recordings
