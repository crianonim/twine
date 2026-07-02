# twine

**Purpose:** Interactive-fiction game "Life of Alex", authored as source-first Twine stories.

## Stack
Twee 3 (`.twee` source) compiled to Twine HTML, using the **SugarCube 2** story format (v2.37.x). Uses the T3LT VS Code twee-config (`t3lt.twee-config.yml`).

## Structure
- `lifeofalex/` — the main story.
  - `src/LifeOfAlex-2.twee` — Twee source (passages, `<<if>>`/`<<link>>`/`<<set>>` SugarCube macros, `StoryData` header with IFID + format).
  - `build/LifeOfAlex.html` — compiled playable story.
  - `include/` — shared assets/scripts.
- `lifeofalex-experiments/` — parallel scratch version with the same `src`/`build`/`include` layout.

## Run
Open `lifeofalex/build/LifeOfAlex.html` directly in a browser to play. To rebuild from source, compile the `.twee` with a Twee 3 compiler (e.g. `tweego`) targeting SugarCube 2, or import into the Twine editor.

## Status/Notes
Personal IF project (2025). Source-controlled at the `.twee` level; the HTML is the compiled artifact.
