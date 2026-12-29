# QueensMate

A chess game and chess engine project built with **Godot 4.8**.

---

## Current Progress

QueensMate is currently in its **initial setup and scene-scaffolding stage**. The Godot project, visual assets, and base scene hierarchy are in place; gameplay logic and the chess engine have not been implemented yet.

### Completed

- **Godot Project & Repository Configuration**
  - Configured [`project.godot`](project.godot) for **Godot 4.8** (`GL Compatibility` renderer, `1920×1080` viewport with `canvas_items` / `expand` stretch, pixel-crisp `default_texture_filter=0`).
  - Added Godot-appropriate [`.gitignore`](.gitignore), [`.gitattributes`](.gitattributes) (LF line endings), and [`.editorconfig`](.editorconfig).
- **2D Chess Assets (`assets/`)**
  - **PNGs (`assets/png/`)**: Individual sprites for all 12 white and black pieces (`{white,black}_{pawn,rook,knight,bishop,queen,king}.png`), `tile_dark.png`, `tile_light.png`, and board sprites (`Brown and white chess board sprite.png`, `cheeseboard-for-gaming-free-png.webp`).
  - **Spritesheet (`assets/spritesheet/`)**: `pieces_spritesheet_512.png` (6×2 grid of 512×512 cells).
  - **SVGs (`assets/svg/`)**: Vector sources for all pieces, tiles, and `chess set.svg`.
  - All Godot `.import` metadata files are tracked to preserve resource UIDs.
- **Base Scenes (`scenes/`)**
  - [`scenes/main.tscn`](scenes/main.tscn): Root `main` (`Node2D`) with `Camera2D` and `CanvasLayer`.
  - [`scenes/board.tscn`](scenes/board.tscn): `board` (`Sprite2D`) with child nodes for `pieces` (12 piece `Sprite2D` nodes: `bpw`, `bkn`, `bbs`, `brk`, `bqu`, `bkg`, `wpw`, `wkn`, `wbs`, `wrk`, `wqu`, `wkg`), `dots` (`Node2D` for legal move indicators), and `turn` (`Sprite2D`).

### Planned / Not Yet Implemented

- [ ] Board state representation (bitboards or mailbox array) & FEN parsing
- [ ] Legal move generation (including castling, en passant, and promotion)
- [ ] Check, checkmate, stalemate, and draw detection
- [ ] Player input (click/drag piece movement & legal move dot highlights)
- [ ] Chess engine / AI (evaluation, minimax/alpha-beta search)
- [ ] UI & HUD (turn indicator, captured pieces, move list, clocks, menus)
- [ ] Audio effects & polish

---

## Project Structure

```text
queens-mate/
├── assets/
│   ├── png/            # Individual piece, tile, and board sprites (+ .import)
│   ├── spritesheet/    # 512px piece spritesheet (+ .import)
│   ├── svg/            # Vector sources (+ .import)
│   ├── LICENSE.txt     # CC0 1.0 license for Little Chess assets
│   └── README.md       # Asset pack documentation
├── scenes/
│   ├── board.tscn      # Chessboard, piece placeholders, move dots, turn node
│   └── main.tscn       # Root scene (Camera2D + CanvasLayer)
├── .editorconfig
├── .gitattributes
├── .gitignore
├── project.godot
└── README.md
```

---

## Getting Started

1. Install **Godot 4.8** (or compatible Godot 4.x).
2. Clone the repository:
   ```bash
   git clone https://github.com/Dev-Das-03/QueensMate.git
   ```
3. Open `project.godot` in the Godot Editor.

---

## Credits

- **Chess Piece & Tile Assets**: *Little Chess* by [gexclash](https://github.com/gexclash) — licensed under **CC0 1.0 Universal (Public Domain)** (see [`assets/LICENSE.txt`](assets/LICENSE.txt)).
