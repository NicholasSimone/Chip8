# Chip8

A CHIP-8 emulator written in Go. CHIP-8 is a tiny virtual machine from the 1970s that was used to make simple games easy to port between early home computers. This project runs those games on a modern machine, with a 64x32 display, sound, and a handful of classic ROMs included so you can play right away.

Graphics, input and audio are handled by [raylib](https://www.raylib.com/) through [raylib-go](https://github.com/gen2brain/raylib-go).

## Getting started

You'll need Go 1.19 or newer. raylib-go also needs a C compiler and a few platform libraries, so check the [raylib-go requirements](https://github.com/gen2brain/raylib-go#requirements) if the build complains.

```sh
git clone https://github.com/NickDeChip/chip8-go.git
cd chip8-go
go run ./cmd/chip8/main.go
```

Run it from the project root. The emulator loads ROMs and the beep sound using relative paths (`./roms/...` and `./assets/beep.wav`).

When it starts, it prints a numbered list of games in the terminal. Type a number, press Enter, and the game opens in a window.

## Included games

| # | Game | # | Game | # | Game |
| -- | ---- | -- | ---- | -- | ---- |
| 1 | 15PUZZLE | 9 | KALEID | 17 | SYZYGY |
| 2 | BLINKY | 10 | MAZE | 18 | TANK |
| 3 | BREAKOUT | 11 | MERLIN | 19 | TETRIS |
| 4 | BRIX | 12 | MISSILE | 20 | TICTAC |
| 5 | CONNECT4 | 13 | PONG | 21 | UFO |
| 6 | GUESS | 14 | PONG2 | 22 | VBRIX |
| 7 | HIDDEN | 15 | PUZZLE | 23 | WALL |
| 8 | INVADERS | 16 | SQUASH | 24 | WIPEOFF |

## Controls

The original CHIP-8 had a 16-key hex keypad (keys `0` to `F`). Here the 16 keys are laid out in order across the left side of your keyboard:

```
CHIP-8 key           Your keyboard

 0  1  2  3            1  2  3  4
 4  5  6  7            Q  W  E  R
 8  9  A  B            A  S  D  F
 C  D  E  F            Z  X  C  V
```

Every game uses the keys differently, so you may need to try a few to find out what does what.

Press **5** to switch the frame rate between 60 and 200 FPS. The current FPS is shown in the window title.

## Project layout

```
cmd/chip8/    the emulator (window, input, audio, game picker)
cmd/chip8c/   a small tool that turns a hex-text file into a binary ROM
pkg/cpu/      the CHIP-8 CPU, memory and opcode handling (with tests)
roms/         the bundled games
assets/       the beep sound
```

To run the CPU tests:

```sh
go test ./pkg/cpu/
```

## Work in progress

`chip8c` is the start of a small assembler/compiler. For now it only reads a file of hex digits (for example `6009 6109 D013`) and writes the decoded bytes to a file named `a`.
