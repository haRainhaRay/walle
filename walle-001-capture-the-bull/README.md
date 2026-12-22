# Capture the Bull

A standalone browser implementation of **Capture the Bull**, a traditional South Asian asymmetric hunt board game played on a 5×5 Alquerque grid. Ships as a single self-contained HTML file (`index.html`) with built-in local AI, sound effects, move history, and both **1 Bull (Classic)** and **2 Bulls (Bagh Guti)** variants.

## Quick Start & Hosting

No build tools, Node.js, or backend server are required.

- **Play locally:** Open `walle-001-capture-the-bull/index.html` directly in any modern browser (or launch it from the root [walle gallery](../index.html)).
- **Host on a static site:** Deployed directly as part of the root `walle` Cloudflare Pages site at `/walle-001-capture-the-bull/`, or upload `index.html` standalone to any static web host.
- **External dependency:** The page loads Tailwind CSS (`3.4.17`) from `cdn.tailwindcss.com` for styling. All game logic, SVG board rendering, AI search, and Web Audio synthesis run 100% locally in the browser with zero API calls.

## Game Variants

Switch variants anytime in the **Game Mode** panel:

| Variant | Starting Bulls | Starting Buffaloes | Bull Selection | Herd Win Condition |
| :--- | :--- | :--- | :--- | :--- |
| **1 Bull (Classic)** | 1 Bull on `C3` | 20 Buffaloes (4 stacks of 5 on `B2`, `D2`, `B4`, `D4`) | Legal moves display automatically on the Bull's turn | Immobilize the Bull (0 legal moves) |
| **2 Bulls (Bagh Guti)** | 2 Bulls on `A3` and `E3` | 20 Buffaloes (4 stacks of 5 on `B2`, `D2`, `B4`, `D4`) | Click either Bull to select it (auto-selects if only one can move) | Immobilize **both** Bulls (0 combined legal moves) |

## Board & Rules

### Board Geometry
The board is a 5×5 grid with columns `A`–`E` and rows `1`–`5`. Horizontal and vertical lines connect every adjacent node, while diagonal lines exist only along the main cross (`A1–E5`, `E1–A5`) and the edge-midpoint diamond (`C1–A3–C5–E3–C1`). Only even-parity intersections (`(col + row) % 2 === 0`, shown as larger wooden pegs) permit diagonal movement and diagonal jumps; all other intersections are strictly orthogonal.

### Movement & Captures
- **Turn order:** The Bull side moves first; turns then alternate between Bull(s) and Buffaloes.
- **Buffaloes (Herd):** Move one single Buffalo per turn one step along a drawn line onto an adjacent empty intersection. Once a Buffalo leaves its starting stack, it cannot stack onto another Buffalo.
- **Bull(s):** Move one step along a drawn line onto an adjacent empty intersection, or capture by jumping over an adjacent Buffalo along a straight drawn line to the empty intersection directly behind it.
- **Multi-jump chains:** After a capture, the same Bull may continue chaining additional jumps in the same turn (or stop early via **Finish Turn**). To prevent infinite loops without artificially blocking valid geometric loops, the Bull tracks **undirected jump routes** (`from–to`) within the turn: it cannot trace or reverse the same jump route twice in one chain, though it may pass through a previously visited intersection from a new line.
- **House Rule — Allow Jumping Stacked Buffaloes:** Configurable in the **House Rules** tab. Enabled by default (jumping a stack captures 1 Buffalo from it); turn it off to protect stacks of 2+ Buffaloes from capture.

### Win Conditions
- **Bull(s) win** by capturing all 20 Buffaloes (or leaving the Herd with no legal moves).
- **Buffaloes win** by trapping every Bull on the board so none have a legal step or capture.

## Features & Controls

- **Game Modes:** Play local pass-and-play (**2 Players**), **Play Bull** against the AI Herd, or **Play Herd** against the AI Bull(s).
- **AI Difficulty:** Toggle between **Casual** and **Smart** in single-player modes.
- **Animated Captures:** AI multi-jump chains animate hop-by-hop (480 ms per hop) so every capture along the path is easy to follow.
- **Undo & Move History:** Step back turns with **Undo** and inspect full algebraic move notation in the **History** tab.
- **Audio Feedback:** Synthesized Web Audio sound effects for piece selection, steps, captures, and victories, with a **Sound** mute toggle in the header.

## Local AI Architecture

Both Bull and Herd AI run locally in JavaScript with no network requests or external models:

- **Board Representation:** Compact flat `Int8Array(25)` encoding for fast move generation and evaluation.
- **Search Engine (Smart mode):** Iterative-deepening Alpha-Beta Minimax with a transposition table, capped at a 350 ms time budget / 180,000 nodes per move and up to 12 hops per capture chain.
- **Evaluation Heuristics:** Weighs material captures, Bull mobility and flood-fill reachable territory, trap penalties for cornered Bulls, and a spread bonus in **2 Bulls (Bagh Guti)** mode to keep the two Bulls coordinated rather than clustered together.

## Cultural & Historical Context

**Capture the Bull** belongs to the South Asian family of asymmetric hunt games played on the 5×5 Alquerque board:

- **[Bagh Guti](https://ludii.games/details.php?keyword=Bagh%20Guti)** (documented in Karwi, India, 1906): 2 tigers starting on opposite edge midpoints against 20 goats in four stacks of 5, with multi-jump captures taking one goat per stack and a win condition of capturing all 20.
- **[Sher-Bakar](https://grokipedia.com/page/sher_bakar)** (documented in Punjab, 1926): 2 tigers on `A3` and `E3` against 19 goats arranged in four stacks on `B2`, `D2`, `B4`, and `D4`.
- **[Bagh-Chal](https://en.wikipedia.org/wiki/Bagh-chal)** (Nepal): 4 tigers starting on the four corners against 20 goats placed one by one from off-board, using single jumps only with tigers winning at 5 captures.
