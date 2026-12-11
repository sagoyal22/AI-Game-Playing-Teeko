<h1 align="center">Teeko — Adversarial Search Agent</h1>
<p align="center"><strong>Depth-limited minimax, heuristic board evaluation and legal move generation in a two-player strategy game.</strong></p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3-3776AB?logo=python&amp;logoColor=white" />
  <img alt="Algorithm" src="https://img.shields.io/badge/Algorithm-Minimax-2459A8" />
  <img alt="AI" src="https://img.shields.io/badge/AI-Adversarial%20Search-087E8B" />
  <img alt="Dependencies" src="https://img.shields.io/badge/Dependencies-Standard%20Library-56667A" />
</p>

## Overview

This project implements a Python game-playing agent for **Teeko**, a deterministic, two-player, zero-sum strategy game played on a 5 × 5 board. The AI evaluates candidate moves by anticipating an opponent's response and its own subsequent move, using depth-limited minimax and a custom pattern-based heuristic.

The project demonstrates classical AI: adversarial reasoning, recursive state-space search, legal successor generation and evaluation of non-terminal states. It does not use a trained neural network, reinforcement learning or external AI APIs.

The repository includes the agent and a playable command-line interface in [game.py](game.py).

## Game rules

<p align="center">
  <img src="./docs/teeko-board.svg" alt="Six Teeko boards illustrating placement, movement, horizontal, vertical, diagonal and square winning patterns" width="900" />
</p>

*Original documentation illustration based on the rules implemented in the source; not a screenshot.*

| Phase | Legal actions |
| --- | --- |
| Drop phase | Alternately place a piece on an empty square until eight pieces are present, or a player wins earlier |
| Move phase | Move one of the player's four pieces to an empty neighboring square, including diagonals |

A player wins by forming any four consecutive pieces horizontally, vertically or diagonally, or by occupying all four cells of a 2 × 2 square. The game checks for a win after each turn, including during the drop phase.

## Agent architecture

```mermaid
flowchart TD
    A["Current 5 × 5 board"] --> B["Count occupied cells"]
    B --> C{"Fewer than 8 pieces?"}
    C -->|Yes| D["Generate placement successors"]
    C -->|No| E["Generate movement successors"]
    D --> F["Minimax search"]
    E --> F
    F --> G{"Terminal or depth limit?"}
    G -->|Terminal| H["Exact win / loss score"]
    G -->|Depth limit| I["Pattern heuristic"]
    G -->|Neither| J["Alternate MAX / MIN"]
    J --> G
    H --> K["Back up scores"]
    I --> K
    K --> L["Select highest-valued root move"]
    L --> M["Random choice among tied moves"]
    M --> N["Apply move to actual board"]
```

## Algorithms

### 1. State representation and legal successor generation

The board is represented as a nested list of 25 cells containing `'b'`, `'r'` or a space character. The agent randomly selects its color during initialization and tracks the other color as its opponent.

The `succ(state, piece)` method detects the phase by counting occupied cells:

- **Placement:** enumerate every empty board cell.
- **Movement:** for every piece belonging to the player, enumerate the eight adjacent directions, retaining only in-bounds, empty destinations.

Every candidate board is generated with `copy.deepcopy()`, preserving the original state during recursive exploration. The successor list contains both the resulting board and the move needed to reach it.

Moves use zero-indexed row and column coordinates, with the destination first:

```python
[(2, 1)]          # Drop at B2
[(1, 3), (2, 2)]  # Move from C2 to D1
```

### 2. Exact terminal-state detection

The `game_value()` function checks both players for all supported winning configurations. The returned score is always from the AI's perspective.

| Terminal status | Score |
| --- | ---: |
| AI wins | +1 |
| Opponent wins | -1 |
| No winner | 0 |

The complete set of candidate winning configurations follows directly from the board dimensions:

| Configuration | Count |
| --- | ---: |
| Horizontal lines | 10 |
| Vertical lines | 10 |
| Down-right diagonals | 4 |
| Up-right diagonals | 4 |
| 2 × 2 boxes | 16 |
| **Total** | **44** |

These are combinatorial counts, not empirical game statistics. Terminal checking can stop early when a winning configuration is found.

### 3. Custom heuristic evaluation

When the search reaches its cutoff without a winner, the agent estimates board favorability by scanning the 44 candidate configurations for each player.

A pattern is ignored if it contains an opposing piece. For each player, the heuristic retains the largest number of that player's pieces in any uncontested winning configuration.

Let $M$ be the AI's best uncontested pattern count and $O$ be the opponent's best uncontested pattern count:

```math
h(s)=\frac{M-O}{4}
```

For non-terminal states the heuristic lies between -0.75 and +0.75, while terminal states receive exact scores of -1 or +1.

| Best AI pattern | Best opponent pattern | Heuristic |
| ---: | ---: | ---: |
| 3 | 1 | +0.50 |
| 3 | 2 | +0.25 |
| 2 | 2 | 0.00 |
| 1 | 3 | -0.50 |

The examples demonstrate the scoring formula; they are not measured outcomes from a tournament. The heuristic rewards progress toward an uncontested win and accounts for the opponent's strongest immediate pattern.

### 4. Depth-limited minimax

The agent uses alternating maximizing and minimizing recursion. MAX selects the best outcome for the AI, while MIN assumes the opponent selects the outcome least favorable to the AI.

The configured cutoff is `max_depth = 3`. Root candidates are evaluated by calling `min_value(successor, 1)`, so the search considers **three plies** in total: the AI's candidate move, the opponent's reply, and the AI's next move.

```mermaid
flowchart TD
    R["MAX · depth 0 · choose A: 0.25"] --> A["MIN · depth 1 · A: 0.25"]
    R --> B["MIN · depth 1 · B: -0.25"]
    A --> A1["MAX · depth 2 · 0.50"]
    A --> A2["MAX · depth 2 · 0.25"]
    B --> B1["MAX · depth 2 · 0.75"]
    B --> B2["MAX · depth 2 · -0.25"]
    A1 --> L1["0.50"]
    A1 --> L2["0.00"]
    A2 --> L3["0.25"]
    A2 --> L4["-0.25"]
    B1 --> L5["0.75"]
    B1 --> L6["0.50"]
    B2 --> L7["-0.25"]
    B2 --> L8["-0.50"]
    classDef chosen fill:#d1fae5,stroke:#087e65,color:#144c3c;
    class A,A2,L3 chosen;
```

*Illustrative search tree with example heuristic leaf values. Actual nodes and scores depend on the current board.*

The minimizing player makes move A preferable to move B even though B contains an individually attractive continuation. This is the central purpose of adversarial search: consider the opponent's best counterplay, rather than simply selecting the most optimistic future.

Terminal states are evaluated immediately. At the cutoff or when no successors exist, non-terminal states use the heuristic. If several root moves have the same maximum score, the agent randomly chooses among them.

### 5. Search complexity

For branching factor $b$ and depth $d$, conventional minimax requires up to $O(b^d)$ node evaluations. This implementation does not use alpha-beta pruning, memoization or a transposition table.

On an empty board, the three-ply placement search has a directly calculable tree:

| Ply | Candidate nodes |
| --- | ---: |
| 1 | 25 |
| 2 | 25 × 24 = 600 |
| 3 | 25 × 24 × 23 = 13,800 |
| **Total generated successor nodes** | **14,425** |

No four-piece win is possible within those first three placements. These are theoretical opening-tree counts for the current algorithm, not a timing benchmark or a count of unique positions. Repeated positions can be visited through different move sequences.

The successor lists materialize copied boards at each expanded node, adding allocation and memory costs. The depth cutoff limits the search effort but does not guarantee globally optimal play.

## Implementation map

| Function | Role |
| --- | --- |
| `make_move()` | Evaluate root candidates and select a maximum-scoring move |
| `succ()` | Generate phase-appropriate legal successors |
| `game_value()` | Check exact terminal conditions |
| `heuristic_game_value()` | Compare the strongest uncontested patterns |
| `max_value()` / `min_value()` | Recursive adversarial search |
| `opponent_move()` | Validate an opponent move against the internal board |
| `place_piece()` | Apply a validated placement or relocation |
| `print_board()` / `main()` | Command-line game interaction |

## Run locally

Python 3 is the only requirement. The implementation imports the standard-library `copy` and `random` modules; no additional packages are required.

```bash
git clone https://github.com/sagoyal22/AI-Game-Playing-Teeko.git
cd AI-Game-Playing-Teeko
python game.py
```

Black plays first; the AI's color is selected randomly. The terminal displays columns A–E and rows 0–4.

During placement, enter a coordinate such as `B3`. During movement, enter a source and then a destination when prompted.

### Use the agent programmatically

```python
from game import TeekoPlayer

agent = TeekoPlayer()
move = agent.make_move(agent.board)
agent.place_piece(move, agent.my_piece)
agent.print_board()
```

This example calls the agent directly on an empty board. In a complete game, alternate turns and stop when `game_value()` indicates a winner.

## Repository structure

```text
AI-Game-Playing-Teeko/
├── game.py                Game engine, minimax agent and CLI
├── docs/
│   └── teeko-board.svg    Original board-rule illustrations
└── README.md
```

## Current limitations and possible extensions

- Three-ply minimax is a bounded search, not a proof of optimal play. Alpha-beta pruning and move ordering could allow deeper searches.
- The heuristic considers only the single strongest uncontested pattern for each player, so it does not distinguish all simultaneous threats, positional advantages or long-term plans.
- Equivalent board states are not cached, and repeated game positions are not tracked for draws.
- The command-line sample driver has no draw or repetition termination and may fail on malformed short input; more robust input validation would improve it.
- Random tie-breaking can produce different choices for equally scored moves.
- No automated test suite or measured win-rate benchmark is included. This documentation is based on source inspection and derived algorithmic counts, not an executed tournament or performance measurement.

## Skills demonstrated

Adversarial search · Minimax · Heuristic design · Game theory · Recursive algorithms · State-space modeling · Computational complexity · Python

Developed by [Saniya Goyal](https://github.com/sagoyal22).
