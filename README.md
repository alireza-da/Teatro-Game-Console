# Teatro-Game-Console

**Teatro** — "Theater of Games" — is a mini game console written in C for Windows. It runs in the console terminal and lets you install, play, and manage small text-map-based games, with user profiles, high scores, music, and console settings.

> Created by **A & A Entertainment-Gaming Team**  
> Produced & Manufactured in IR-Shiraz, Shiraz University  
> Background music: *"Lines of Code"* by Trevor Lentz

---

## Features

- **Console menu interface** — Install, Games, Profiles, Console Settings, Exit (arrow-key navigation)
- **Game installation** — Install custom games from map + rule text files into the `Games/` folder
- **User profiles** — Register, log in, and track high scores per profile (stored in `Profiles/`)
- **Console settings** — Toggle graphics (High/Low), music (On/Off), and set refresh time
- **Custom game engine** — Tile-based maps with walls, solid/movable blocks, death blocks, targets, objects, pickups, bullets, enemies (AI), gravity, and rain hazards
- **Audio** — Background music and sound effects via SDL2_mixer
- **Replay system** — Record and replay game frames

---

## Project Structure

```
Teatro-Game-Console/
├── CMakeLists.txt          # CMake build script (C14)
├── README.md               # This file
├── src/                    # All C source and headers
│   ├── menu.c              # Main menu, install, games, console settings, main()
│   ├── game_engine.c       # Core game loop, rendering, input, collisions
│   ├── update.c            # Character/AI/bullet/raindb/gravity updates
│   ├── intro.c             # Startup logo animation and splash screen
│   ├── Login.c             # User login / profile authentication
│   ├── ProfileMaker.c      # Profile registration
│   ├── ProfileLoader.c     # Profile loading and high-score updates
│   ├── print_map.c         # Map rendering helpers
│   ├── readandwritefiles.c # Map/rule file parsing and game installation
│   ├── AI.c                # Opponent AI
│   ├── varsandincs.h       # Global variables, SDL2 includes, color defines
│   ├── functions.h         # Function declarations and Bullet struct
│   └── icon.rc / icon.o    # Windows application icon resource
├── .github/
│   └── workflows/          # CI workflows
├── build/                  # CMake build output (created when you build)
├── Games/                  # Installed games (created at runtime)
├── Profiles/               # User profile files (created at runtime)
├── Music/                  # Required audio files (MP3/WAV)
└── game-list.txt           # List of installed games (created at runtime)
```

---

## Prerequisites

Teatro targets **Windows** and depends on:

| Dependency | Purpose |
|------------|---------|
| **SDL2** (`SDL2/SDL.h`) | Audio initialization |
| **SDL2_mixer** (`SDL2/SDL_mixer.h`) | Music & sound effect playback |
| **Windows SDK** (`windows.h`, `conio.h`) | Console cursor/color/title control (MSVC) |
| **CMake ≥ 3.9.1** | Build configuration |
| **C compiler** | MSVC (Visual Studio) or MinGW GCC |

> ⚠️ SDL2 is **not** included in this repository. You must install the SDL2 and SDL2_mixer development libraries before the project will compile.

### Audio files required

The program loads music/sound effects from the `Music/` folder at runtime:

- `Music/Lines of Code.mp3` — background music
- `Music/TV-static-sound-effects.mp3` — intro static
- `Music/selectsound.wav` — menu selection
- `Music/lose.wav`, `Music/win.wav` — game outcomes
- `Music/Explosion.wav`, `Music/hitmarker_2.wav`, `Music/Laser_Shoot.wav` — in-game effects

Place these files in a `Music/` folder next to the executable before running.

---

## Build Instructions

### 1. Install SDL2 & SDL2_mixer

You need the SDL2 and SDL2_mixer development libraries. Make sure these are on your compiler's include/link path:

- `SDL2/SDL.h`
- `SDL2/SDL_mixer.h`
- SDL2 and SDL2_mixer import libraries (`.lib` / `.a`)

On this system, SDL2 core is available via the VulkanSDK at:

- Includes: `C:\VulkanSDK\1.4.309.0\Include`
- Libs: `C:\VulkanSDK\1.4.309.0\Lib\SDL2.lib`, `SDL2main.lib`
- DLL: `C:\VulkanSDK\1.4.309.0\Bin\SDL2.dll`

> ⚠️ **SDL2_mixer is NOT installed on this machine.** You will need to install the SDL2_mixer development package separately (e.g. via vcpkg: `vcpkg install sdl2-mixer`) before the project will compile.

### 2. Configure with CMake

From the repository root (adjust paths to match your SDL2 install):

```powershell
cmake -S . -B build `
  -DCMAKE_C_FLAGS="/I C:\VulkanSDK\1.4.309.0\Include" `
  -DCMAKE_EXE_LINKER_FLAGS="/LIBPATH:C:\VulkanSDK\1.4.309.0\Lib SDL2.lib SDL2main.lib"
```

### 3. Build

```powershell
cmake --build build
```

The executable will be produced as `build/teatro.exe` (Debug) or `build/Debug/teatro.exe` / `build/Release/teatro.exe` depending on configuration.

---

## Running

Run the built executable from the repository root (so relative paths to `Music/`, `Games/`, and `Profiles/` resolve correctly):

```powershell
.\build\Debug\teatro.exe
```

Use the **arrow keys** to navigate the menu and **Enter** to select. Press **Esc** to go back / exit menus.

---

## Build Check (this environment)

Build was completed successfully in this workspace with **CMake 4.0.3 + Visual Studio 2022 (MSVC)**.

1. **SDL2 + SDL2_mixer installed** via [vcpkg](https://vcpkg.io) (`sdl2` and `sdl2-mixer` packages, `x64-windows` triplet).
2. CMake configuration succeeded with vcpkg include/lib paths.
3. **Build succeeded** — `build\Debug\teatro.exe` produced (warnings only, no errors).

```
cmake -S . -B build `
  -DCMAKE_C_FLAGS="/I <vcpkg-root>\installed\x64-windows\include" `
  -DCMAKE_EXE_LINKER_FLAGS="/LIBPATH:<vcpkg-root>\installed\x64-windows\lib SDL2.lib SDL2_mixer.lib"
cmake --build build
```

**Runtime:** The executable was tested successfully — it launches, plays the intro animation, and reaches the main menu. It requires the `Music/` folder with audio files for sound:

- `Music/Lines of Code.mp3` — background music
- `Music/TV-static-sound-effects.mp3` — intro static
- `Music/selectsound.wav`, `Music/lose.wav`, `Music/win.wav`, `Music/Explosion.wav`, `Music/hitmarker_2.wav`, `Music/Laser_Shoot.wav` — sound effects

This repo includes a `generate_audio.py` script that creates placeholder WAV files for all the `.wav` sound effects (menu beep, win/lose tones, explosion, hitmarker, laser). MP3 files (background music, intro static) are not generated — place your own MP3s in `Music/` or replace them with WAVs and update the filenames in `menu.c`/`intro.c` accordingly.

The program is **Windows-only** and must be run from the repository root so relative paths to `Music/`, `Games/`, and `Profiles/` resolve correctly.

Copy all required DLLs next to the executable before running:

```powershell
copy <vcpkg-root>\installed\x64-windows\bin\SDL2.dll build\Debug\
copy <vcpkg-root>\installed\x64-windows\bin\SDL2_mixer.dll build\Debug\
copy <vcpkg-root>\installed\x64-windows\bin\ogg.dll build\Debug\
copy <vcpkg-root>\installed\x64-windows\bin\vorbis.dll build\Debug\
copy <vcpkg-root>\installed\x64-windows\bin\vorbisenc.dll build\Debug\
copy <vcpkg-root>\installed\x64-windows\bin\vorbisfile.dll build\Debug\
copy <vcpkg-root>\installed\x64-windows\bin\wavpackdll.dll build\Debug\
.\build\Debug\teatro.exe
```

Press any key to skip the intro animation, then use arrow keys to navigate the menu and Enter to select.

---

## Controls (in-game)

Controls are defined per-game in the rule file (keys `up`, `down`, `left`, `right`, `attack`, `put`, `Exit`). Typical gameplay:

- Arrow keys / configured keys — move the character
- Attack key — shoot a bullet
- Put key — place an object (limited by `put_limit`)
- Esc — pause / exit

Game elements (configured via the rule file):
- `character` — the player
- `opp` — opponent/enemy
- `target` — goal to reach
- `rpoint` — score pickup
- `solidblock` / `wall` — immovable obstacles
- `moveblock` — pushable block
- `deathblock` — instant hazard
- `object` — pushable object
- `bullet` — projectile

---

## Notes

- This is a **Windows-only** console application due to its use of `conio.h`, `windows.h`, and Windows console API calls.
- The original `CMakeLists.txt` references `include_directories(include)` but the headers live in `src/`; compilation works because source files include their local headers with `"functions.h"` / `"varsandincs.h"`.
- SDL2 audio initialization happens in `main()` (`SDL_Init(SDL_INIT_AUDIO)` + `Mix_OpenAudio`), so SDL2 must be present for the program to even start.

---

## License

All licenses go to **A & A** (as noted in the program's intro screen).
