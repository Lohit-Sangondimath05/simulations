# FSM Sequence Detector Studio

Interactive browser-based Finite State Machine (FSM) sequence detector simulator for **Mealy** and **Moore** state machines.

Part of [`Lohit-Sangondimath05/simulations`](https://github.com/Lohit-Sangondimath05/simulations).

## Features

- **Mealy & Moore models** using exact subset construction and optional partition-refinement **DFA minimization**
- **Multiple sequence detection** — configure up to 6 target patterns simultaneously (including simultaneous detections on the same clock cycle)
- **Wildcard (`X`) support** — use `X` inside target patterns to match either `0` or `1`
- **Overlapping & Non-Overlapping modes** with visual overlapping match brackets beneath the input bit tape
- **Clean Notation controls**
  - State naming styles: `S0, S1`, `q0, q1`, `A, B`
  - Output formats: `Auto`, `Tags (P1, P2)`, `One-hot (10 / 01)`, `Binary (0 / 1)`
  - Toggle parallel edge merging (`0,1`), prefix hints, and DFA minimization
- **4 synchronized interactive views**
  - **State Diagram:** Draggable SVG nodes, zoom/fit controls, obstacle-aware edge routing, node/badge/label repulsion, and live active-state/transition highlighting
  - **Decision Tree:** Planar **State Expansion Tree** (`↺` reset / `↻` reuse reference pills with zero crossing lines) and **Pattern Prefix Trie (`0` / `1` / `X`)** showing shared prefixes and dashed wildcard branches
  - **Table & Waveform:** State transition & output table, SVG timing waveform (`CLK`, `Input x`, `Next St`, `Output z`), and clickable cycle-by-cycle trace
  - **Compare 4 Modes:** Side-by-side comparison of Mealy/Moore × Overlapping/Non-Overlapping state and match counts
- **Light / Dark theme toggle** (automatically follows OS preference and persists selection)
- **Export:** Download the active diagram or waveform as **SVG** or **2× PNG**

## Presets Included

| Preset | Highlights |
| --- | --- |
| `101` | Classic sequence detector (overlapping vs. non-overlapping) |
| `1011` | 4-bit overlap behavior |
| `1X1` | Wildcard don't-care bit `X` matching both `0` and `1` |
| `101, 110` | Multi-sequence detection with shared prefix `1` |
| `101, 01X` | Simultaneous multi-sequence + wildcard detection |
| `111` | Consecutive overlapping detections |

## Usage

Open `index.html` directly in any modern browser — no build step or dependencies to install.

1. Pick a preset or enter custom target patterns using `0`, `1`, and `X`.
2. Choose **Mealy / Moore** and **Overlapping / Non-Overlapping**.
3. Enter a binary test input stream (`0` and `1`) or click **Random**.
4. Click **Play**, step cycle by cycle, or click any bit cell on the input tape to inspect transitions across all views.

## Folder Structure

```text
fsm-sequence-detector-studio/
├── index.html   # Self-contained interactive simulator (light & dark themes)
├── README.md    # Documentation & usage guide
└── LICENSE      # MIT License
```

## License

MIT — see [LICENSE](./LICENSE).
