# Chess Engine

A complete chess game in Python — full rules enforcement, a graphical board built
with pygame, and an AI opponent that searches with NegaMax and alpha-beta pruning.

![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![pygame](https://img.shields.io/badge/pygame-2.x-green)

## Features

- **Full legal move generation** — pins, checks, checkmate and stalemate detection
- **Special moves** — castling (king- and queen-side), en passant, pawn promotion (auto-queens)
- **AI opponent** — NegaMax search with alpha-beta pruning, depth 3, scored with
  material values plus piece-square tables so pieces prefer good squares
- **Non-blocking AI** — the search runs in a separate process, so the board stays
  responsive while the engine thinks
- **Move log panel** — numbered move history beside the board
- **Visual aids** — selected piece, legal destinations and the last move are highlighted; moves animate
- **Undo and reset** — step back through any number of moves, or start over

## Requirements

- Python 3.10 or newer
- pygame

```bash
pip install pygame
```

## Running

The game loads its piece images with paths relative to the working directory, so
run it from inside the `Chess` folder:

```bash
cd Chess
python ChessMain.py
```

## Controls

| Input | Action |
|---|---|
| Click a piece | Select it — legal destinations are highlighted |
| Click a destination | Make the move |
| Click the same square again | Deselect |
| `z` | Undo the last move (press twice to take back a full move pair) |
| `r` | Reset to a new game |

## Game modes

By default you play White against the AI. Two flags near the top of `main()` in
`Chess/ChessMain.py` control who plays each side:

```python
player_one = True   # True = human plays White, False = AI plays White
player_two = False  # True = human plays Black, False = AI plays Black
```

- Human vs AI — `True, False` (the default)
- Human vs human — `True, True`
- AI vs AI — `False, False`

## AI strength

Search depth is set by `DEPTH` in `Chess/ChessAI.py` (default `3`). Raising it
makes the engine stronger but slower — each extra ply multiplies the work, so
depth 4 and above can take several seconds per move.

## Project structure

```
Chess/
├── ChessMain.py      # Entry point: pygame loop, input handling, rendering
├── ChessEngine.py    # Game state, move generation, rules, undo history
├── ChessAI.py        # NegaMax + alpha-beta search and board evaluation
└── chess_photos/     # Piece sprites (PNG)
```

## Credits

Original work by [navdeepsr04](https://github.com/navdeepsr04/Chess_Engine).
