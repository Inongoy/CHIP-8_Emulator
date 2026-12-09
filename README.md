# CHIP-8 Emulator

A CHIP-8 emulator written in C++. It is a work in progress and it does not build or run yet.

## Why I built it

I wanted to learn how a CPU works by writing a small one in software. CHIP-8 is a good first emulator because it has a tiny instruction set and 4 KB of memory.

## What exists so far

All of this is in `Source/Chip8.cpp`:

- The constructor sets the program counter to `0x200`, where ROMs start.
- The built-in hex font (characters 0 to F) is loaded into memory at `0x50`.
- A random number generator is seeded from the system clock.
- Opcode dispatch tables are set up for the CHIP-8 instruction families (`0x0`, `0x8`, `0xE`, `0xF` and the single-opcode groups).
- `LoadROM` reads a ROM file into memory from `0x200`.
- `Cycle` fetches a 16-bit opcode, advances the program counter, runs the matching handler through the tables, and counts down the delay and sound timers.

## Not done yet

- `Source/Chip8.hpp` is empty, so the `Chip8` class is not declared and the project does not compile.
- The individual opcode handlers (`OP_00E0`, `OP_Dxyn` and the rest) are referenced in the tables but not written.
- `Source/Main.cpp` and `Source/Platform.cpp` are empty, so there is no window, display output, keyboard input or sound.
- `Source/Platform.hpp` currently holds a copy of the font and constants, not a platform layer.

My next steps are to write the header, implement the opcode handlers, and add a platform layer for graphics and input.

## Built with

C++ in Visual Studio (the `.gitignore` is the Visual Studio one). There are no build files in the repo yet.

## Project structure

```
Source/Chip8.cpp      emulator core: memory, fonts, ROM loading, fetch/decode/execute
Source/Chip8.hpp      empty for now
Source/Main.cpp       empty for now
Source/Platform.cpp   empty for now
Source/Platform.hpp   constants and font data, to be replaced
```
