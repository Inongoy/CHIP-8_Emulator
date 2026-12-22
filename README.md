# CHIP-8 Emulator

A work-in-progress CHIP-8 emulator written in C++.

## Gameplay demo

In **Star Catch**, move the basket with **A** and **D** to catch eight falling stars. One miss ends the round. Press **S** to start or try again.

[![Star Catch gameplay showing a missed star followed by a winning round](docs/demo/gameplay.gif)](docs/demo/Star-Catch.mp4)

[Watch the full recording (MP4, 22 seconds)](https://github.com/Inongoy/CHIP-8_Emulator/raw/refs/heads/main/docs/demo/Star-Catch.mp4)

| Missed a star | Caught all eight |
| :---: | :---: |
| ![Miss screen with the restart prompt](docs/demo/miss.png) | ![You Win screen with the restart prompt](docs/demo/win.png) |

The recording uses automated keypresses and a local build with an SDL2 display fix. The entry point, display fix and Star Catch ROM used for the demo are not included in this checkout.

## Why I built it

I wanted to learn how a CPU works by writing a small one in software. CHIP-8 is a good first emulator because it has a tiny instruction set and 4 KB of memory.

## How it works

- The emulator loads the hexadecimal font at `0x50` and ROMs at `0x200`, where execution begins.
- Each call to `Cycle()` fetches a 16-bit opcode, advances the program counter and uses dispatch tables to select an instruction handler.
- Drawing instructions XOR sprites onto a 64 × 32 display and flag collisions. Star Catch uses the display to show the basket, falling stars and score.

## Project structure

| Path | Contents |
| --- | --- |
| `Source/Chip8.hpp` and `Source/Chip8.cpp` | CPU state, memory, instruction handlers, timers and ROM loading |
| `Source/Platform.hpp` and `Source/Platform.cpp` | SDL2 keyboard input and window setup, with OpenGL loaded through GLAD |
| `Source/Main.cpp` | Placeholder for the main loop |
| `docs/demo/` | Gameplay recording, animated preview and screenshots |

The project uses Visual Studio. Build files are still pending.
