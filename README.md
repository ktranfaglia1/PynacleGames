# Pynacle Games

**Six classic games hand-coded in Python with Qt, most with AI opponents or solvers.**

[Download the games at pynaclegames.org](https://pynaclegames.org) · [Website source](https://github.com/ktranfaglia1/PynacleGamesWebsite)

Pynacle Games is a collection of desktop games written without a game engine: every board, rule, animation and AI is implemented directly in Python on top of PyQt5 or PySide6. The project started in Salisbury University's HONR 312 and MATH 390 courses and has two aims. One was to build clean, consistent game interfaces. The other was to explore how search algorithms and heuristics can play, solve or tune each game.

## The games

| Game | Highlights | AI / algorithms |
|---|---|---|
| **15-Puzzle** (`SlidingPuzzle/`) | Generates only solvable boards (checked by inversion count); timer; animated step-by-step solution | **A\* search** with a scaled Manhattan-distance heuristic finds a solution path from any position |
| **Snake** (`Snake/`) | Green, silver, gold and purple apples worth different points; saved high scores | None |
| **Tic-Tac-Toe** (`TicTacToe/`) | Local two-player mode or play against a bot | Three bot levels: random (Easy), win/block rules (Medium), and win/block plus center, corner and side priorities (Hard) |
| **2048** (`TwentyFortyEight/`) | Smooth tile rendering; high scores; an AI player you can watch; move history saved to CSV | A **heuristic AI** scores each move by empty cells, monotonicity, merge potential and smoothness. Its weights were tuned with a **grid search** and then **simulated annealing** (`Optimize_2048*.py`); the tuned AI averages over 20,000 points per game. |
| **Connect Four** (`ConnectFour/`) | Animated piece drops; local two-player mode; four bot levels | **Alpha-beta minimax** with memoized positions (Zobrist-style hashing), search depth that grows from early game to late game (up to 4 plies on Hard and 6 on Master), center-first move ordering, and fork detection |
| **Chess** (`Chess/`) | SVG board; legal-move highlighting; move history; undo; board flip | Two players on one machine; rules and move validation come from [`python-chess`](https://python-chess.readthedocs.io/) |

### Tuning the AIs

Two games include scripts that measure and improve their AI rather than just play.

- **2048:**
  - `Optimize_2048.py` runs a coordinate-wise grid search over the evaluation weights.
  - `Optimize_2048_V2.py` perturbs all the weights at once and uses simulated annealing to escape local optima.
  - The results are in `optimized_results*.txt`. `PlotMoveHistory.py` charts score against move number with matplotlib.
- **Connect Four:**
  - `BotPlay.py` plays the bots against each other (for example, the original against the optimized Hard/Master bots) and logs the results to the `Connect_four_simulation_*.txt` files.
  - `Optimization.txt` explains the changes behind the stronger bots: dynamic depth, selective memoization, phase-aware column ordering, fork detection, and row-weighted evaluation.
  - `OriginalConnectFour.py` keeps the pre-optimization version for comparison.

## Running from source

Each game is self-contained in its own folder with its own `requirements.txt`. You need Python 3.9 or newer.

```bash
cd ConnectFour            # or SlidingPuzzle, Snake, TicTacToe, TwentyFortyEight, Chess
pip install -r requirements.txt
python ConnectFour.py
```

- Chess uses PySide6 and `python-chess`; every other game uses PyQt5.
- Prebuilt executables for Windows and Linux are on [pynaclegames.org](https://pynaclegames.org/downloads), so you don't need Python just to play.

## Repository structure

```
├── SlidingPuzzle/      # Game 1: 15-Puzzle with an A* solver
├── Snake/              # Game 2: Snake with special apples and high scores
├── TicTacToe/          # Game 3: Tic-Tac-Toe with three bot levels
├── TwentyFortyEight/   # Game 4: 2048 with a heuristic AI and weight-tuning scripts
├── ConnectFour/        # Game 5: Connect Four with minimax bots and bot-vs-bot testing
└── Chess/              # Game 6: two-player Chess built on python-chess
```

## Tech stack

- **Python** throughout
- **PyQt5** and **PySide6** for the GUIs and rendering
- **python-chess** for chess rules
- **matplotlib** for analysis plots
- Packaged as standalone executables for Windows and Linux (macOS is not currently supported)

## Author

**[Kyle Tranfaglia](https://github.com/ktranfaglia1)**: design and development. Salisbury University, HONR 312 and MATH 390.

## License

[MIT](LICENSE)
