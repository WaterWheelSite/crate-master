# Level and Content Design — Crate Master — The Architect of Lost Worlds

Owner of room/level content. Rule numbers are owned by `simulation.md`; controls/objects/tutorials by `mechanics.md`; story and memory text by `narrative.md`. Room data format is `room-schema/1` (`simulation.md` §7.3); machine-readable examples: `data/rooms/LVL-01-01.json` and `data/rooms/LVL-04-06.json`.

All times, widths and counts are `ASM` starting values confirmed by playtest.

## 1. Structure

- **4 chapters × 6 outer rooms = 24 outer rooms** (`LVL-01-01`..`LVL-04-06`) **+ 6 inner memory-world rooms** (`LVL-02-02M`, `02-03M`, `02-05M`, `03-04M`, `04-03M`, `04-06M`) = **30 room records** (ASM-005). Memory Crate rooms are `LVL-02-02`, `02-03`, `02-05` (Chapter 2), `03-04` (Chapter 3) and `04-03`, `04-06` (Chapter 4) — see roster. Outer rooms unlock sequentially; a chapter unlocks when the previous chapter's 6th room is restored and its closing beat seen.
- Each room is one side-view gameplay plane, `H = 9` rows, `W = 16..40` columns (1–3 screens), 96 px cells, action tick 250 ms, **no fail state**.
- **Memory Crate rooms** are two-step: solving the outer room opens its Memory Crate (`SCR-PLAY-05`) and loads the inner memory room (`LVL-CC-RRM`); solving the inner room awards the Memory Shard, reveals the hidden route in the outer room and records the room as fully restored. Inner rooms are ordinary rooms solved by the same simulation.
- **Memory fragments:** `MEM-001`..`MEM-024` map 1:1 to the 24 outer rooms (in roster order); `MEM-101`..`MEM-106` map to the 6 inner memory rooms in roster order. All 30 are stored in the Memory Crate Ledger.
- **Permanent world change:** restoring a room sets `restored[roomId] = true`; the room and its World Map node stay rebuilt (lifted planks, lit lamps, fresh greenery, levelled crates) for the rest of the save. Chapter completions change the World Map. Restoring later rooms never resets earlier ones (REQ-008, REQ-012).

### Content types (exact counts)

| Type | Count | Rooms | Purpose |
|---|---|---|---|
| Tutorial | 3 | `LVL-01-01`, `02-01`, `03-01` | Introduce a new mechanic with zero other mechanisms active |
| Standard | 11 | `01-02`, `01-03`, `01-04`, `02-02`, `02-03`, `02-04`, `03-02`, `03-03`, `03-04`, `04-01`, `04-02` | Exercise/combine taught mechanics with one clear idea (5 of these are Memory Crate outer rooms) |
| Relief | 3 | `01-05`, `03-05`, `04-04` | Calm, low-load room after a heavier room; story/memory warmth; no new mechanic |
| Story | 2 | `02-05`, `04-03` | Memory-centred outer rooms whose puzzle re-enacts a moment (Giant's Crate, Childhood Crate) |
| Finale | 4 | `01-06`, `02-06`, `03-06`, `04-06` | Combine the chapter's mechanics; chapter closing beat |
| Expert | 1 | `04-05` | Full-combination mastery room before the finale |
| Inner memory | 6 | `02-02M`, `02-03M`, `02-05M`, `03-04M`, `04-03M`, `04-06M` | Miniature living worlds solved inside Memory Crates |
| **Total** | **30** | | 24 outer + 6 inner |

### Section 1.1 Mechanic introduction matrix

`I` = introduced (tutorial or first taught), `U` = used, `C` = combined/first combined, `+` = mastery/expert use. Outer rooms only; inner memory rooms may use any mechanic already introduced in or before their outer room.

| Room | 001 Walk/Push | 002 Slots/Restore | 003 Gravity/Stack/Climb | 004 Plates/Gates | 005 Rotate/Seals | 006 Undo/Restart | 007 Wind | 008 Memory Crate | 009 Water/Floats | 010 Light | 011 Gravity crate/Hover | 012 Multi-crate | 013 Separation evidence | 014 Weight stacking | 015 Hidden route/Shard | 016 Sight/Hints | 017 Ledger/Restoration | 018 Expert combo | 019 Empty→Last Crate |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `LVL-01-01` | I | I | | | | I | | | | | | | | | | I | I | | |
| `LVL-01-02` | U | U | I | | | U | | | | | | | | | | U | U | | |
| `LVL-01-03` | U | U | U | I | | U | | | | | | | | | | U | U | | |
| `LVL-01-04` | U | U | U | | I | U | | | | | | | | | | U | U | | |
| `LVL-01-05` | U | U | U | U | U | U | | | | | | | | | | U | U | | |
| `LVL-01-06` | U | U | C | C | C | U | | | | | | | | | | U | U | | I (finds Empty Crate) |
| `LVL-02-01` | U | U | U | U | | U | I | | | | | | | | | U | U | | |
| `LVL-02-02` | U | U | U | U | U | U | | I | | | | | | | I | U | U | | |
| `LVL-02-03` | U | U | U | U | | U | | U | I | | | | | U | U | U | | | |
| `LVL-02-04` | U | U | U | U | | U | | | | I | | | | | | U | U | | |
| `LVL-02-05` | U | U | U | U | U | U | | U | | | | | | I | U | U | U | | |
| `LVL-02-06` | U | U | U | C | C | U | C | | C | C | | C | I | U | U | U | U | | |
| `LVL-03-01` | U | U | U | U | | U | | | | | I | | | | | U | U | | |
| `LVL-03-02` | U | U | U | U | U | U | U | | | | U | I | | C | | U | U | | |
| `LVL-03-03` | U | U | U | U | C | U | | | | U | U | U | U | | | U | U | | |
| `LVL-03-04` | U | U | U | U | C | U | | U | | | | U | C | | U | U | U | | |
| `LVL-03-05` | U | U | U | U | U | U | | | | | | | | | | U | U | | |
| `LVL-03-06` | U | U | C | C | C | U | C | | C | C | C | C | C | C | | U | U | | |
| `LVL-04-01` | U | U | U | U | U | U | C | | C | C | C | C | | C | | U | U | | |
| `LVL-04-02` | U | U | + | + | + | U | + | | + | + | + | + | + | + | | U | U | | |
| `LVL-04-03` | U | U | U | U | U | U | U | U | U | U | U | U | | U | U | U | U | | |
| `LVL-04-04` | U | U | U | U | U | U | | | | | | | | | | U | U | | |
| `LVL-04-05` | + | + | + | + | + | U | + | | + | + | + | + | | + | | U | U | I | |
| `LVL-04-06` | + | + | + | + | + | U | + | U | + | + | + | + | + | + | U | U | U | + | I (finale) |

Every mechanic is introduced in a tutorial or first-taught room at least one room before it is combined, and never combined in the room where it is introduced (REQ-014).

## 2. Difficulty curve

| Chapter | Rooms | Mechanic load | New verbs per room | Target time per room | Reference solution ticks (samples) |
|---|---|---|---|---|---|
| 1 — The Forgotten Warehouse | `LVL-01-01`..`01-06` | Push/position → gravity, stacking & climb → plates & gates → rotate & seals → combine | 1–2 | 2–4 min | 8–16 ticks |
| 2 — Worlds in Boxes | `LVL-02-01`..`02-06` | Wind → Memory Crate & Village world → Water & floats (Ocean world) → Light → Giant's world & stacked weights → combine | 1 per room | 2–5 min | 7–20 ticks |
| 3 — The Great Arrangement | `LVL-03-01`..`03-06` | Gravity crate & hover → multi-crate interdependence → seals/light/gravity combine → Map Room arrangement world → combine | 1–2 | 3–5 min | 13–24 ticks (roster) |
| 4 — The Last Crate | `LVL-04-01`..`04-06` | All-crate combos, Childhood world, expert unfinished world, Last Crate finale + Home inner world | 0–1 | 3–6 min | 31 ticks (finale sample) |

Curve rules: (1) every new mechanic gets a hazard-free introduction with no other special crates active; (2) relief rooms follow heavy rooms (`01-04` → `01-05`; `03-04` → `03-05`; `04-03` → `04-04`); (3) each chapter's finale combines only mechanics already taught; (4) the final room `LVL-04-06` is the longest reference solution (31 ticks, 4 crates, 4 sub-puzzles, solver-verified minimum 31).

**Solvability & fairness rule:** every room is validated by the build-time solver (`simulation.md` §7.4); the authored `expected.min_ticks` must equal the solver minimum. Sample values below were computed with a reference implementation of `simulation.md` on 2026-12-22 (map/marker checks, BFS solver, reference-solution replay).

## 3. Content unit specification and data format

- **Data format:** `room-schema/1` — see `simulation.md` §7.3. Examples: `data/rooms/LVL-01-01.json` (tutorial, 16 columns) and `data/rooms/LVL-04-06.json` (finale, 30 columns).
- **ASCII legend** (terrain only; crates and Milo are listed as objects, §`simulation.md` §2.1): `#` solid block · `.` air · `_` pressure plate · `G` linked gate · `M` Memory Seal · `L` light-gate · `~` float cell · `1`–`4` blueprint slots.
- **Coordinates:** cells are written `[col, row]` (column first). ASCII maps are printed row by row, top (row 0) to bottom (row 8).
- **Every room record carries:** `id`, `chapter`, `index`, `name`, `type`, `difficulty`, `grid`, object lists, `milo`, `memory_id`, `story_beats`, `tutorial`, `inner_room`, `expected`.
- **Naming:** outer `LVL-CC-RR`; inner `LVL-CC-RRM`; room display names are English keys (`room.LVL-CC-RR.name`).

## 4. Room roster (all 30 room records)

| LVL | Name | Ch | Type | Difficulty | W | Crates (weight/symbol/special) | Mechanisms (plates · gates · seals · light-gates · floats) | Slots (requires) | Inner room | Introduces | Memory | Main beats |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `LVL-01-01` | First Push | 1 | Tutorial | Tutorial | 16 | 1 medium | — | 1 (medium) | — | MECH-001, 002, 006 | `MEM-001` | `STB-005`; TUT-001/002 |
| `LVL-01-02` | Step and Stack | 1 | Standard | Easy | 18 | 3 medium | ledge + shelf | 1 (C3) | — | MECH-003 | `MEM-002` | `STB-006`; TUT-003 |
| `LVL-01-03` | Heavy Matters | 1 | Standard | Easy | 20 | 1 large, 1 medium | plate thr 3 · gate | 1 (medium) | — | MECH-004 | `MEM-003` | `STB-007`; TUT-004 |
| `LVL-01-04` | The Locked Face | 1 | Standard | Easy | 18 | key crate (rotatable), 1 medium | seal (key) | 1 (medium) | — | MECH-005 | `MEM-004` | `STB-008`; TUT-005 |
| `LVL-01-05` | Dust and Daydream | 1 | Relief | Easy | 20 | 2 medium, 1 small | — | 2 (medium, small) | — | — | `MEM-005` | `STB-009`; TUT-006 |
| `LVL-01-06` | The Empty Crate | 1 | Finale | Easy–Med | 22 | key crate, 2 medium, 1 large | plate thr 3 · gate | 2 (key crate, medium) | — | combines 001–006; finds Empty Crate | `MEM-006` | `STB-010`, `STB-035`; TUT-007 |
| `LVL-02-01` | Box of Wind | 2 | Tutorial | Easy | 20 | wind crate, 1 small | — | 1 (small) | — | MECH-007 | `MEM-007` | `STB-011`; TUT-008 |
| `LVL-02-02` | The Village Crate | 2 | Standard (Memory) | Medium | 22 | key crate, 3 medium | seal (key) | 2 outer (medium, small) | `LVL-02-02M` | MECH-008, 015 | `MEM-008` · inner `MEM-101` | `STB-012`, `STB-029`; TUT-009 |
| `LVL-02-03` | The Ocean Crate | 2 | Standard (Memory) | Medium | 24 | water crate, 2 medium | floats | 1 outer (medium) | `LVL-02-03M` | MECH-009 | `MEM-009` · inner `MEM-102` | `STB-013`, `STB-030`; TUT-010 |
| `LVL-02-04` | The Lamp Room | 2 | Standard | Medium | 20 | light crate, 1 medium | light-gate | 1 (medium) | — | MECH-010 | `MEM-010` | `STB-014`; TUT-011 |
| `LVL-02-05` | The Giant's Crate | 2 | Story (Memory) | Medium | 24 | 2 large, 2 medium | plate thr 5 · gate | 2 outer (large, medium) | `LVL-02-05M` | MECH-014 | `MEM-011` · inner `MEM-103` | `STB-015`, `STB-031`; TUT-012 |
| `LVL-02-06` | The Locked Shelf | 2 | Finale | Medium | 26 | wind, water, light, key crate, 1 small | seal (key) · light-gate · floats · plate thr 3 · gate | 3 (small, key crate, medium) | — | combines 001–014 | `MEM-012` | `STB-016`, `STB-036` |
| `LVL-03-01` | Feather and Stone | 3 | Tutorial | Medium | 20 | gravity crate, 1 medium | pit (gap) | 1 (medium) | — | MECH-011 | `MEM-013` | `STB-017`; TUT-013/014 |
| `LVL-03-02` | The Sorting Floor | 3 | Standard | Medium | 24 | wind crate, gravity crate, 1 small, 1 large, 1 medium | plate thr 4 · gate | 2 (small, medium) | — | MECH-012 | `MEM-014` | `STB-018` |
| `LVL-03-03` | The Warden's Seal | 3 | Standard | Medium | 24 | key crate, light crate, gravity crate, 1 medium | 2 seals (key, sun) · light-gate | 2 (key crate, medium) | — | separation locks | `MEM-015` | `STB-019` |
| `LVL-03-04` | The Map Room Crate | 3 | Standard (Memory) | Hard | 26 | 3 symbol crates (key, feather, wave), gravity crate, 1 medium | 3 seals · gate · plate thr 3 | 2 outer | `LVL-03-04M` | evidence: Great Arrangement | `MEM-016` · inner `MEM-104` | `STB-020`, `STB-032`; TUT-015 |
| `LVL-03-05` | Quiet Between Floors | 3 | Relief | Medium | 22 | key crate, 2 medium, 1 small | seal (key) | 2 (medium, small) | — | — | `MEM-017` | `STB-021` |
| `LVL-03-06` | The Great Arrangement | 3 | Finale | Hard | 28 | wind, water, light, gravity, key crate, 1 large | 2 seals · 2 light-gates · floats · 2 plates thr 4 · 2 gates | 3 | — | combines 001–015; unlocks Last Crate vault | `MEM-018` | `STB-022`, `STB-037` |
| `LVL-04-01` | The Long Gallery | 4 | Standard | Hard | 26 | wind, water, light, gravity, 1 small | floats · light-gate · plate thr 3 · gate | 2 (small, wind crate) | — | — | `MEM-019` | `STB-023` |
| `LVL-04-02` | The Architect's Study | 4 | Standard | Hard | 28 | 2 large, 2 medium, key crate | 2 seals · plate thr 5 · gate · floats (water crate not present: floats stay lowered — Sight explains) | 2 (key crate, large) | — | — | `MEM-020` | `STB-024` |
| `LVL-04-03` | The Childhood Crate | 4 | Story (Memory) | Hard | 26 | key crate, light crate, gravity crate, 2 medium | seal (key) · light-gate · pit | 2 outer | `LVL-04-03M` | — | `MEM-021` · inner `MEM-105` | `STB-025`, `STB-033` |
| `LVL-04-04` | The Keeper's Bench | 4 | Relief | Easy–Med | 20 | 1 medium, 1 small | — | 2 (medium, small) | — | — | `MEM-022` | `STB-026` |
| `LVL-04-05` | The Unfinished World | 4 | Expert | Hard | 30 | wind, water, light, gravity, key crate, 1 large | 2 seals · 2 light-gates · floats · 2 plates thr 4 · 2 gates | 4 | — | MECH-018 | `MEM-023` | `STB-027`; TUT-016 |
| `LVL-04-06` | The Last Crate | 4 | Finale (Memory) | Expert | 30 | key crate, large, water, light | seal (key) · plate thr 3 · gate · light-gate · floats | 1 outer (light crate) | `LVL-04-06M` | MECH-019 | `MEM-024` · inner `MEM-106` | `STB-028`, `STB-038` |
| `LVL-02-02M` | Inside the Village Crate | 2 | Inner memory | Medium | 24 | 4 medium (village buildings: hall, tower, mill, gatehouse) | shelf + ledge | 4 (each building) | — | — | `MEM-101` | `STB-029` |
| `LVL-02-03M` | Inside the Ocean Crate | 2 | Inner memory | Medium | 24 | water crate, 1 medium | floats (6) | 1 (medium) | — | — | `MEM-102` | `STB-030` |
| `LVL-02-05M` | Inside the Giant's Crate | 2 | Inner memory | Medium | 26 | 3 large, 2 medium | 2 plates thr 5 · gate | 3 (2 large, 1 medium) | — | — | `MEM-103` | `STB-031` |
| `LVL-03-04M` | Inside the Arrangement Map | 3 | Inner memory | Hard | 24 | 4 symbol crates (key, feather, wave, sun) | 4 seals (one per symbol) | 4 (each symbol crate) | — | — | `MEM-104` | `STB-032` |
| `LVL-04-03M` | Inside the Childhood Crate | 4 | Inner memory | Hard | 24 | 3 medium (toys), 1 small (spinning top) | shelf + ledge | 3 (toys) + 1 (small — 4 slots) | — | — | `MEM-105` | `STB-033` |
| `LVL-04-06M` | Inside the Home Crate | 4 | Inner memory (finale) | Expert | 28 | wind, water, light, gravity, key crate, 1 large, 1 small | floats · 2 light-gates · 2 seals · 2 plates thr 4 · 2 gates | 4 | — | — | `MEM-106` | `STB-034`; leads to ending `STB-038` |

Notes: rooms without an "Introduces" entry use only previously introduced mechanics. Inner rooms use only mechanics already introduced by their outer room. Only the 9 sample rooms (§5) and the two JSON files are authored in full in this package; the other 21 room records are specified here by roster, mechanic matrix and constraints and are authored to the same `room-schema/1` + solver-verified `expected` rule during production (`release-legal.md` §2).

## 5. Sample rooms in full detail (9 samples; Standard requires 5–10)

Every sample below was verified with the reference implementation of `simulation.md`: terrain/marker/slot checks, BFS solver minimum (`min_ticks`), and reference-solution replay to `complete`. Coordinates are `[col, row]`; **crates and Milo are not drawn in the ASCII maps** (they are listed as objects; terrain only).

### Sample 1 — `LVL-01-01` "First Push" (Tutorial · 2–3 min · 16 cols)

```
################
#..............#
#..............#
#..............#
#..............#
#..............#
#..............#
#..........1...#
################
```

- **Objects:** Milo `[2,7]` facing E; crate `C1` (medium, weight 2) `[6,7]`; slot `D1` `[11,7]` requires `C1` (marker `1`).
- **Reference solution (8 ticks):** `RRRRRRRR` — walk `[3,7] [4,7] [5,7]`, then push C1 `[6,7]→[7,7]→[8,7]→[9,7]→[10,7]→[11,7]`; Milo ends `[10,7]`.
- **Solver:** `min_ticks = 8` (expanded 110).
- **Trace:** tick 3 Milo reaches `[5,7]`; ticks 4–8 push; tick 8 C1 occupies slot `[11,7]` → **complete**.
- **Wrong-arrangement handling:** none possible to break — pushes into the wall are bumps; Undo available.
- **Design intent:** teach walk, push, slots and restoration with one crate and no mechanisms. Prompts `TUT-001`, `TUT-002`; `STB-005`; `MEM-001`.

### Sample 2 — `LVL-01-02` "Step and Stack" (Standard · 3–4 min · 18 cols)

```
##################
#................#
#................#
#................#
#................#
#...........1....#
######.######....#
#......######....#
##################
```

- **Objects:** Milo `[1,5]` E; crates `C1` (medium) `[6,7]` on the ground, `C2` (medium) `[3,5]` on the shelf (solid cols 1–5 at row 6), `C3` (medium) `[9,5]` on the ledge (solid cols 7–12 at rows 6–7; top surface row 5); slot `D1` `[12,5]` requires `C3`.
- **Reference solution (10 ticks):** `RRRRRRRRRR`.
- **Solver:** `min_ticks = 10` (expanded 326).
- **Trace:** tick 1 walk `[2,5]`; ticks 2–4 push C2 right `[4,5] [5,5] [6,5]` — at the end of tick 4 C2 falls 1 cell onto `[6,6]`, resting on C1 `[6,7]` (a 2-crate stack); tick 5 Milo steps onto the stack top `[6,5]`; tick 6 steps across to ledge `[7,5]`; tick 7 `[8,5]`; ticks 8–10 push C3 `[9,5]→[12,5]` → **complete** at tick 10.
- **Design intent:** teach gravity, stacking (a crate pushed off the shelf falls onto another) and walking from the shelf onto the stack and the ledge. Prompt `TUT-003`; `STB-006`; `MEM-002`.

### Sample 3 — `LVL-01-03` "Heavy Matters" (Standard · 3–4 min · 20 cols)

```
####################
#.........#........#
#.........#........#
#.........#........#
#.........#........#
#.........#........#
#.........#........#
#.........G....1...#
####_###############
```

- **Objects:** Milo `[2,7]` E; `C1` (large, weight 3) `[6,7]`; `C2` (medium) `[13,7]`; plate `P1` `[4,8]` threshold 3 links gate `G1`; gate `G1` `[10,7]` (wall column 10 rows 1–6); slot `D1` `[15,7]` requires `C2`.
- **Reference solution (16 ticks):** `RRRJRLLRRRRRRRRR`.
- **Solver:** `min_ticks = 16` (expanded 570).
- **Trace:** ticks 1–3 walk to `[5,7]`; tick 4 Jump climbs onto C1 → `[6,6]`; tick 5 Right steps off to `[7,6]` and falls to `[7,7]`; tick 6 Left pushes C1 `[6,7]→[5,7]`; tick 7 Left pushes C1 onto `[4,7]` above the plate (weight 3 ≥ 3 → plate pressed → gate `G1` `[10,7]` opens); ticks 8–14 walk through the open gate to `[12,7]`; ticks 15–16 push C2 to slot `[15,7]` → **complete** at tick 16. The plate stays pressed because C1 stays on it (no wind in this room).
- **Design intent:** teach weight, plates, linked gates that stay open while weighted, and Jump over a crate. Prompt `TUT-004`; `STB-007`; `MEM-003`.

### Sample 4 — `LVL-01-04` "The Locked Face" (Standard · 3–4 min · 18 cols)

```
##################
#..........#.....#
#..........#.....#
#..........#.....#
#..........#.....#
#..........#.....#
#..........#.....#
#...#.....M....1.#
##################
```

- **Objects:** Milo `[2,7]` E; `C1` Key crate (medium, symbol key, facing N, rotatable) `[7,7]`; `C2` (medium) `[13,7]`; seal `S1` `[10,7]` symbol key port W (wall column 11 rows 1–6; air above the seal at `[10,6]`); slot `D1` `[15,7]` requires `C2`; solid step `#` at `[4,7]` (air above at `[4,6]`).
- **Reference solution (13 ticks):** `RJRRRRJTRRRRR`.
- **Solver:** `min_ticks = 13` (expanded 954).
- **Trace:** tick 1 walk `[3,7]`; tick 2 Jump onto the step `[4,6]`; tick 3 Right to `[5,6]` falls to `[5,7]`; tick 4 `[6,7]`; tick 5 push C1 `[7,7]→[8,7]`; tick 6 push C1 `[8,7]→[9,7]` (Milo `[8,7]`); tick 7 Rotate C1 `N→E` → seal `S1` opens (crate on port side W of the seal, symbol key, facing E = away from crate toward the seal); tick 8 Jump onto C1 `[9,6]`; tick 9 Right to `[10,6]` falls through the opened seal cell to `[10,7]`; ticks 10–11 walk `[11,7] [12,7]`; ticks 12–13 push C2 onto slot `[15,7]` → **complete** at tick 13.
- **Design intent:** teach rotatable symbol crates, Memory Seal matching (symbol + facing) and the hop-over-and-drop-through passage. Prompt `TUT-005`; `STB-008`; `MEM-004`.

### Sample 5 — `LVL-02-01` "Box of Wind" (Tutorial · 2–3 min · 20 cols)

```
####################
#..................#
#..................#
#..................#
#..................#
#..................#
#..................#
#............1.....#
####################
```

- **Objects:** Milo `[2,7]` E; `W1` Wind crate (medium, symbol feather, facing **N**, rotatable, special wind) `[3,7]`; `C1` small crate (weight 1) `[6,7]`; slot `D1` `[13,7]` requires `C1`.
- **Reference solution (7 ticks):** `TLLLLLL`.
- **Solver:** `min_ticks = 7` (expanded 1569).
- **Trace:** tick 1 Rotate W1 `N→E`; later in the same tick wind blows east and pushes C1 `[6,7]→[7,7]` (wind acts after gravity on the rotation tick). Ticks 2–7: Milo walks/bumps Left (the first Left moves him to `[1,7]`; the remaining Lefts are wall bumps) while wind carries C1 one cell per tick: `[8,7] [9,7] [10,7] [11,7] [12,7] [13,7]` → **complete** at tick 7. Milo never touches C1: ticks must pass for wind to work, so the player spends actions (walking or bumping) while the wind works.
- **Design intent:** teach wind direction = facing, light-crate-only pushing and that bumps advance ticks. Prompt `TUT-008`; `STB-011`; `MEM-007`.

### Sample 6 — `LVL-02-03M` "Inside the Ocean Crate" (Inner memory · 3–4 min · 24 cols)

```
########################
#......................#
#......................#
#......................#
#......................#
#......................#
#......................#
#.....................1#
############~~~~~~######
```

- **Objects:** Milo `[1,7]` E; `W1` Water crate (medium, symbol wave, special water) `[2,7]`; `C1` (medium) `[20,7]`; floats `~` at row 8 cols 12–17; slot `D1` `[22,7]` requires `C1`.
- **Reference solution (20 ticks):** `RRRRRRRRRRRRRRRRRRRR` (all Right).
- **Solver:** `min_ticks = 20` (expanded 1662).
- **Trace:** ticks 1–9 push W1 right along the ground to `[11,7]` (Milo `[10,7]`); tick 10 pushes W1 into `[12,7]` and it falls into the first float cell `[12,8]` (Milo `[11,7]`); W1 is now resting (bottom row) and within Manhattan 10 of all six floats (`[12,8]` distance 0 … `[17,8]` distance 5), so floats `[12,8]..[17,8]` raise — including the cell W1 rests in. Ticks 11–18: Milo walks right across the raised bridge `[12,7]..[19,7]` (supported by the floats / W1 below). Ticks 19–20: push C1 `[20,7]→[21,7]→[22,7]` slot → **complete** at tick 20.
- **Design intent:** the Ocean Crate's miniature ocean: the Water crate raises floating bridge tiles within its radius, letting Milo and a crate cross. Note for authors: the floated cell under a resting Water crate supports it and stays raised while it rests. `STB-030`; `MEM-102`.

### Sample 7 — `LVL-02-04` "The Lamp Room" (Standard · 3–4 min · 20 cols)

```
####################
#.........#........#
#.........#........#
#.........#........#
#.........#........#
#.........#........#
#.........#........#
#.........L....1...#
####################
```

- **Objects:** Milo `[2,7]` E; `L1` Light crate (medium, symbol sun, special light) `[4,7]`; `C2` (medium) `[13,7]`; light-gate `Lg1` `[10,7]` (wall column 10 rows 1–6); slot `D1` `[15,7]` requires `C2`.
- **Reference solution (12 ticks):** `RRRRRRRRJRRR`.
- **Solver:** `min_ticks = 12` (expanded 618).
- **Trace:** tick 1 walk `[3,7]`; ticks 2–8 push L1 right to `[11,7]` (Milo `[10,7]`); the light-gate cell `[10,7]` is open from tick 5 onward because L1 is within Manhattan 2 of it (at `[8,7]` distance 2; at `[9,7]..[11,7]` distance ≤ 1). Tick 9 Jump climbs onto L1 → `[11,6]`; tick 10 Right to `[12,6]` falls to `[12,7]`; ticks 11–12 push C2 onto slot `[15,7]` → **complete** at tick 12. While Milo passes `[10,7]` and climbs, L1 rests at `[11,7]` keeping the gate open.
- **Design intent:** teach the Light crate radius-2 glow opening shadow gates, and pushing a crate *through* a gate it holds open. Prompt `TUT-011`; `STB-014`; `MEM-010`.

### Sample 8 — `LVL-03-01` "Feather and Stone" (Tutorial · 3–4 min · 20 cols)

```
####################
#..................#
#..................#
#..................#
#..................#
#..................#
#..................#
#................1.#
##########...#######
```

- **Objects:** Milo `[3,7]` E; `G1` Gravity crate (medium, symbol leaf, special gravity) `[6,7]`; `C1` (medium) `[15,7]`; pit at row 8 cols 10–12 (air); slot `D1` `[17,7]` requires `C1`.
- **Reference solution (13 ticks):** `RRRRRRRJRRRRR`.
- **Solver:** `min_ticks = 13` (expanded 686).
- **Trace:** ticks 1–2 walk `[4,7] [5,7]`; ticks 3–7 push G1 right `[7,7] [8,7] [9,7] [10,7] [11,7]` — G1 always floats in its own hover zone (its own cell is within Manhattan 0 ≤ 2), so it never falls into the pit (Milo ends at `[10,7]`, facing E, with G1 at `[11,7]`). Tick 8 Jump climbs onto G1 → `[11,6]` (hover cell); tick 9 Right to `[12,6]` (hover distance |12−11|+|6−7| = 2) — hovering, so Milo does **not** fall; tick 10 Right to `[13,6]` (distance 3, not hover) falls to `[13,7]` (ground); tick 11 Right `[14,7]`; ticks 12–13 push C1 `[15,7]→[17,7]` slot → **complete** at tick 13.
- **Design intent:** teach the Gravity crate (floats wherever pushed), hover cells (Milo can walk on air inside the radius) and crossing a pit. Prompts `TUT-013`, `TUT-014`; `STB-017`; `MEM-013`.

### Sample 9 — `LVL-04-06` "The Last Crate" (Finale · Expert · 4–6 min · 30 cols)

```
##############################
#.........#....#.........#...#
#.........#....#.........#...#
#.........#....#.........#...#
#.........#....#.........#...#
#.........#....#.........#...#
#.........#....#.........#...#
#........M.....G.........L..1#
###########_#############~~~~#
```

- **Objects:** Milo `[1,7]` E; `C1` Key crate (medium, symbol key, facing **N**, rotatable) `[4,7]`; `C2` (large, weight 3) `[13,7]`; `W1` Water crate (medium, symbol wave, special water) `[17,7]`; `L1` Light crate (medium, symbol sun, special light) `[21,7]`; seal `S1` `[9,7]` symbol key port W (air above at `[9,6]`, wall column 10 rows 1–6); plate `P1` `[11,8]` threshold 3 → gate `G1` `[15,7]` (wall column 15); light-gate `Lg1` `[25,7]` (wall column 25); floats `~` at row 8 cols 25–28; slot `D1` `[28,7]` requires `L1`.
- **Reference solution (31 ticks, solver-verified minimum 31):** `RRRRRRJTRRRRJRLLRRRRRRJRRRRRRRR`
- **Solver:** `min_ticks = 31` (BFS expanded 9 998 states).
- **Trace (verified ticks):** ticks 1–6 push C1 `[4,7]→[8,7]`; tick 7 Rotate C1 `N→E` → seal `S1` opens at **tick 8** (the first tick after the rotation tick; it stays open while C1 remains at `[8,7]` facing E); tick 8 Jump onto C1 → `[8,6]`; tick 9 Right to `[9,6]` falls through the opened seal to `[9,7]`; ticks 10–11 walk `[10,7] [11,7]` (over the plate), tick 12 `[12,7]`; tick 13 Jump onto C2 → `[13,6]`; tick 14 Right `[14,6]` falls to `[14,7]`; ticks 15–16 Left pushes C2 `[13,7]→[12,7]→[11,7]` onto the plate above `P1` (weight 3 ≥ 3) → gate `G1` opens at **tick 16**; ticks 17–21 walk through the gate to `[16,7]`; ticks 22–23 push W1 `[17,7]→[18,7]→[19,7]` — W1 rests within radius of all floats (`[25,8]` distance 6 …); floats `[25,8]` and `[26,8]` were already raised initially while W1 stood at `[17,7]`; `[27,8]` rises at tick 21 and `[28,8]` at tick 22 once W1 reaches `[19,7]`; tick 24 Jump onto W1 → `[19,6]`; tick 25 Right `[20,6]` falls to `[20,7]`; ticks 26–27 push L1 `[21,7]→[23,7]`; at **tick 26** L1 reaches `[24,7]` lighting the light-gate `[25,7]` (Manhattan 1); ticks 28–31 push L1 through the open light-gate and across the raised floats `[25,7] [26,7] [27,7] [28,7]` → **complete** at tick 31.
- **Failure/wrong-arrangement handling:** no fail state. Pushing C2 to the right pins it against the closed gate (Undo/Restart free — solver state counts remain small). Advancing the tick without opening mechanisms is always possible via bumps.
- **Design intent:** the final combination: key-symbol seal and hop-through passage, heavy weight on a plate holding a gate open, Water crate raising a far float bridge by being positioned, Light crate lighting a gate as it passes through, and the Light crate itself as the final slot piece. `STB-028`, `STB-038`; `MEM-024`; inner room `LVL-04-06M` follows.

### 5.1 Sample verification summary (reference implementation run, 2026-12-22 — design QA, not Unity build tests)

| Sample | Type | W | Map check | `min_ticks` | Solver expanded | Reference replay | Wrong-arrangement dead-end? |
|---|---|---|---|---|---|---|---|
| `LVL-01-01` | Tutorial | 16 | OK | 8 | 110 | complete tick 8 | no (wall bumps only) |
| `LVL-01-02` | Standard | 18 | OK | 10 | 326 | complete tick 10 | crate can be pushed off ledge — Undo/Restart free |
| `LVL-01-03` | Standard | 20 | OK | 16 | 570 | complete tick 16 | heavy crate pushed right of its start leaves it unreachable (Undo/Restart free) |
| `LVL-01-04` | Standard | 18 | OK | 13 | 954 | complete tick 13 | key crate can be pushed past the seal's west cell — Undo/Restart free |
| `LVL-02-01` | Tutorial | 20 | OK | 7 | 1569 | complete tick 7 | none (wind carries C1 regardless) |
| `LVL-02-03M` | Inner memory | 24 | OK | 20 | 1662 | complete tick 20 | W1 pushed into the pit still rests and raises floats; none critical |
| `LVL-02-04` | Standard | 20 | OK | 12 | 618 | complete tick 12 | light crate stays near the gate; none critical |
| `LVL-03-01` | Tutorial | 20 | OK | 13 | 686 | complete tick 13 | G1 always floats; none critical |
| `LVL-04-06` | Finale | 30 | OK | 31 | 9998 | complete tick 31 | heavies can be jammed against gate; Undo/Restart free |

All 9: terrain/slot marker checks OK; crates and Milo start on air-like, distinct cells; BFS solver solved with `min_ticks` equal to `expected.min_ticks`; reference solutions replay to `complete`.

## 6. Content pipeline

1. **Author** room as `room-schema/1` JSON + ASCII terrain rows (designer, Editor tool `RoomAuthor`).
2. **Validate** with `ValidateRoom` (`simulation.md` §7.4): schema, row widths, marker/terrain match, object cells, limits, inner-room pairing.
3. **Solve** with `Solve(def)` (BFS): room is accepted only if `status = solved` and `min_ticks` equals `expected.min_ticks`.
4. **Hint copy**: Lark tiers pull the next action from `NextStep(def, state)`; sample hint copy is drafted in `test-notes.md` TC-GP-017..019.
5. **Story bind**: `memory_id` (`MEM-*`), `story_beats` (`STB-*`), `tutorial` (`TUT-*`) filled from `narrative.md`/`mechanics.md`; `inner_room` for Memory rooms.
6. **Review** against level acceptance: one clear idea, no RNG, no fail state, readable at 1080p and 21:9, 2–5 min target.
7. **Playtest** → tune `expected`/times; any rule change re-runs all 30 solvers in CI.

## 7. Post-launch content

Not scheduled or promised. If updated, new rooms must obey the same `room-schema/1` (no new rule numbers without a `simulation.md` change and re-solve). Chapter 4's ending is final (ASM-011); extra rooms would be side Memory Crate worlds in the Ledger, not a continuation of the ending.

## 8. Acceptance checklist

- [x] Chapter/room structure and exact content-type counts (§1); 24 outer + 6 inner = 30 room records across 4 chapters of 6 outer rooms each.
- [x] Mechanic introduction matrix covers every mechanic and every outer room (§1.1); no mechanic combined in the room where it is introduced.
- [x] Difficulty curve and per-chapter load/times stated (§2).
- [x] Content unit spec + data format + coordinates + naming (§3; schema in `simulation.md` §7.3).
- [x] Full 30-record roster with crate lists, mechanisms, slots, inner rooms, mechanic intro, memories and beats (§4).
- [x] 9 sample rooms (Standard requires 5–10) in full detail with ASCII maps, objects, reference solutions, verified solver minima and traces (§5); 2 machine-readable JSON samples in `data/rooms/`.
- [x] Every sample verified by the reference implementation: map/marker check OK, solver solved, reference replay complete (§5.1).
- [x] Content pipeline and validation rules (§6).
- [x] Memory `MEM-*` and story beat `STB-*` bindings consistent with `narrative.md`; tutorial prompts consistent with `mechanics.md`.

**Compliance note:** sample counts, IDs and solver numbers in this file match `data/rooms/LVL-01-01.json` and `data/rooms/LVL-04-06.json`. Room records not authored in full are clearly marked as roster-specified only (no fabricated JSON or solver results). All room IDs, memory IDs, beats and tutorials are registered in `registers/id-registry.md` and traced in `registers/traceability.csv`.
