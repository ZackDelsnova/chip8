# Chip 8 emulator

## original

<https://austinmorlan.com/posts/chip8_emulator/>

orignal repo - <https://code.austinmorlan.com/austin/2019-chip8-emulator>

## keybinds

keyboard | CHIP-8 key (hex)
--- | ---
1 | 0x1
2 | 0x2
3 | 0x3
4 | 0xC
q | 0x4
w | 0x5
e | 0x6
r | 0xD
a | 0x7
s | 0x8
d | 0x9
f | 0xE
z | 0xA
x | 0xB
c | 0x0
v | 0xF

## Requirments

- msvc compiler
- cmake
- ninja
- ROMs

## Running

```bash
    cmake -S . -B build -G Ninja
    cmake --build build
    build\chip8.exe <scale> <delay> <ROM>
```
