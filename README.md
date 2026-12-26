
# Stackline-DOS-3.0

**A classic falling-block puzzle game for DOS, featuring single-player gameplay and competitive two-player matches.**

Developed by Michael Mangine, Stackline was originally created for GlyphJet OS before being adapted into a standalone DOS game using 16-bit x86 assembly language.

Stackline brings classic falling-block puzzle gameplay to the DOS platform with colorful ASCII-style graphics, retro visuals, responsive keyboard controls, and local multiplayer competition.

## Features

- Classic falling-block puzzle gameplay
- Single Player Mode
- Two-player Head to Head Matchup
- Competitive 100-line race
- Side-by-side multiplayer playing fields
- Independent scores, levels, and line counters
- Identical starting piece sequences for both players
- Next-piece previews
- Increasing difficulty
- Colorful VGA text-mode graphics
- Pause, restart, and rematch functionality
- Standalone 16-bit x86 assembly executable
- Compatible with DOSBox and DOSDeck
- No external libraries or QuickBASIC runtime required
- Lightweight executable under 9 KB

## What's New in Version 3.0

Stackline DOS 3.0 introduces local competitive multiplayer while preserving the original single-player experience.

- New startup game selection menu
- Head to Head multiplayer mode
- First player to clear 100 lines wins
- Automatic winner and draw detection
- Independent keyboard controls for both players
- Dual playing fields with buffered rendering
- Automatic board reset when a multiplayer participant tops out
- Multiplayer rematch functionality
- Original retro ASCII graphics preserved

## Screenshots<img width="1106" height="750" alt="single-player" src="https://github.com/user-attachments/assets/f71336c9-b362-47ff-92f3-e1d62310512c" />
<img width="940" height="562" alt="main-menu" src="https://github.com/user-attachments/assets/0dd63d22-1f11-4477-a06c-f45cf48b4d57" />
<img width="1280" height="804" alt="head-to-head" src="https://github.com/user-attachments/assets/3f5dc9c1-2088-4d58-8498-176461d65486" />


## Game Modes

### Single Player Mode

Arrange falling blocks on a traditional 10-column by 20-row playing field. Complete horizontal lines to clear blocks, increase your score, and advance through progressively faster levels.

The game increases in speed every ten completed lines. Gameplay continues until the blocks reach the spawn area.

### Head to Head Matchup

Challenge another player in a competitive local multiplayer match using a shared keyboard.

Both players receive the same starting random piece sequence and play on independent boards.

The first player to complete 100 lines wins the match. If both players reach 100 lines on the same game tick, the match ends in a draw.

If a player tops out before completing 100 lines, their board is cleared while their accumulated score and completed lines are preserved.

## Keyboard Controls

### Single Player

| Action | Keyboard |
|---|---|
| Move Left | Left Arrow / A |
| Move Right | Right Arrow / D |
| Rotate | Up Arrow / W |
| Soft Drop | Down Arrow / S |
| Hard Drop | Spacebar |
| Pause / Resume | P |
| Restart | R |
| Main Menu | M |
| Quit | Q / Esc |

### Head to Head Multiplayer

| Action | Player 1 | Player 2 |
|---|---|---|
| Move Left | Left Shift | Left Arrow |
| Move Right | X | Right Arrow |
| Soft Drop | Z | Down Arrow |
| Rotate | A | Right Shift |
| Hard Drop | Spacebar | Right Alt |

### Shared Multiplayer Controls

| Action | Keyboard |
|---|---|
| Pause / Resume | P |
| Restart Match | R |
| Main Menu | M |
| Quit | Q / Esc |

Mac users can use the right Option key for Player 2's hard drop if the emulator maps it to Right Alt.

## System Requirements

- DOS-compatible operating environment
- 386-compatible x86 processor or emulator
- VGA-compatible display
- 80 × 25 color text-mode support
- PC-compatible keyboard

### Intended Platforms

- MS-DOS
- FreeDOS
- DOSBox
- DOSBox Staging
- DOSDeck
- Compatible DOS virtual machines

Mac, Windows, and Linux users can play Stackline through a compatible DOS emulator.

## Download and Installation

1. Visit the Releases section of this GitHub repository.
2. Download `Stackline-DOS-3.0.zip`.
3. Extract the ZIP archive into a folder.
4. Open your preferred DOS emulator.
5. Mount the extracted game folder.
6. Run `STACKLIN.EXE`.

### Running with DOSBox

Launch DOSBox and enter the following commands, replacing the example path with your extracted game folder:

```dos
mount c "/path/to/Stackline-DOS-3.0"
c:
STACKLIN.EXE
```

### Running with DOSDeck on macOS

1. Open DOSDeck.
2. Select the extracted Stackline folder as the C: drive.
3. Select `STACKLIN.EXE` as the executable.
4. Leave launch arguments blank.
5. Set CPU cycles to automatic.
6. Launch the game.

Keyboard controls are recommended for multiplayer mode.

## Repository Contents

| File | Description |
|---|---|
| STACKLIN.EXE | Compiled DOS executable |
| STACKLIN.S | 16-bit x86 assembly source code |
| SOURCE.TXT | Readable copy of the source code |
| BUILD.SH | Optional Linux build script |
| README.TXT | Original game documentation |
| TESTS.TXT | Software verification details |

## Building from Source

Stackline DOS 3.0 is written in 16-bit x86 assembly using GNU assembler Intel syntax.

The included build script requires:

- Linux-compatible shell environment
- GNU Binutils
- Python 3

To build the executable, run:

```bash
chmod +x BUILD.SH
./BUILD.SH
```

The compiled game uses the DOS MZ executable format.

## Technical Specifications

| Specification | Details |
|---|---|
| Programming Language | 16-bit x86 Assembly |
| Executable Format | DOS MZ EXE |
| Graphics | VGA Color Text Mode |
| Display | 80 × 25 |
| Playing Field | 10 × 20 per player |
| Players | 1–2 |
| Multiplayer | Local Shared Keyboard |
| Multiplayer Objective | 100 Lines |
| Executable Size | 8,942 Bytes |
| Audio | Silent |
| External Dependencies | None at runtime |

## Testing and Compatibility

Version 3.0 has undergone instruction-level testing covering menu navigation, keyboard controls, independent player movement, line clearing, multiplayer victories, draws, board resets, pause, rematch, and single-player gameplay.

Live DOSBox and MS-DOS compatibility testing was not completed during the original creation of this build. Keyboard modifier support may vary between emulators and physical keyboards.

## Troubleshooting

- Keep the executable filename as `STACKLIN.EXE`.
- Make sure the correct game folder is mounted.
- Click inside the DOSBox window to capture keyboard input.
- Check the emulator's keyboard mapper if modifier keys do not respond.
- Use an external full-size keyboard if simultaneous multiplayer key presses are not recognized.

## About the Project

Stackline was originally developed for GlyphJet OS as an independently created falling-block puzzle game.

The DOS edition continues the project with a focus on retro computing, assembly language programming, minimal hardware requirements, and classic arcade-style entertainment.

## Credits

**Michael Mangine**

- Game development
- Assembly language programming
- Stackline project
- GlyphJet OS project

**Alexey Pajitnov**

- Creator of the original Tetris game in 1984
- Inspiration for falling-block puzzle gameplay

## Disclaimer

Stackline is an independently developed Tetris-inspired game. It is not an official Tetris product and is not affiliated with, sponsored by, or endorsed by the Tetris rights holders.

## GitHub Topics

`dos` `ms-dos` `freedos` `dosbox` `retrogaming` `assembly` `x86` `16-bit` `puzzle-game` `falling-blocks` `multiplayer` `glyphjet-os` `ascii-game` `retro-computing`

---

**Stackline DOS 3.0 – Head to Head Edition**

*Two players. Two boards. One hundred lines. One winner.*

Developed by Michael Mangine.
