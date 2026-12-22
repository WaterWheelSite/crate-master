# Simulation and Systems — Crate Master — The Architect of Lost Worlds

Owner of the crate-grid rule model (ASM-007, ASM-008, ASM-009). `mechanics.md` describes what the player experiences; **this file is authoritative** for every cell rule, movement, push, gravity, stacking, wind, water, light, gravity-crate, plate, gate, seal, slot and completion rule. Room data format is `room-schema/1` (§7.3; examples in `data/rooms/LVL-01-01.json`, `data/rooms/LVL-04-06.json`).

All numbers are `ASM` starting values confirmed by playtest; the model has **no randomness** (no RNG, no physics engine, no float state in the rules — integers and enums only).

Conventions: a cell is `[col, row]` (x, y); `row 0` is the top row, `col 0` the left column. Grid `H = 9` rows (fixed), `W = 16..40` columns (1–3 screens, 96 px cells). One **action tick** = **250 ms**; time advances only when the player acts. Sides are `N, E, S, W`; `OPP` is the opposite side; clockwise facing cycle is `N → E → S → W → N`. Priority orders are always fixed: crates in definition/ID order; bottom-up rows for gravity; facing → above → below → behind for rotation.

---

## 1. Purpose and scope

The simulation answers, for each player action: (1) where Milo and every crate end up after the action, gravity and wind; (2) which mechanisms are active (plates pressed, gates open, seals open, light-gates open, floats raised, hover cells); (3) whether every blueprint slot is filled (room complete). It also defines the deterministic state that Undo restores. It owns:

- terrain cells, air-like vs solid-like classification;
- Milo walk, push, jump/climb, rotate;
- crate gravity, stacking, weights, symbols, facings and special properties (wind, water, light, gravity);
- pressure plates, linked gates, Memory Seals, light-gates, float cells, hover zones, blueprint slots;
- inner memory-room linkage (sim runs on each grid independently);
- completion and Undo semantics.

Out of scope here: presentation (`animation-audio.md`, `art-assets.md`), camera, UI (`screens-and-ui.md`), story (`narrative.md`), save format (`technical-plan.md`).

---

## 2. World model

### 2.1 Cell inventory and ASCII symbols

| Symbol | Cell type | ID | Behaviour | Editable |
|---|---|---|---|---|
| `#` | Solid block / wall / ground | `CT-01` | Solid-like: blocks Milo and crates, supports from above, blocks wind streams | no |
| `.` | Air | `CT-02` | Air-like: passable when no crate occupies it | no |
| `_` | Pressure plate (floor tile) | `CT-03` | Solid-like floor with a plate (`plates[]`: threshold, gate link) | no |
| `G` | Linked gate | `CT-04` | Solid-like while closed; air-like while its linked plate(s) are pressed | no |
| `M` | Memory Seal | `CT-05` | Solid-like while unmatched; air-like while a matching symbol faces it from its port side | no |
| `L` | Light-gate | `CT-06` | Solid-like while unlit; air-like while a Light crate is within Manhattan 2 | no |
| `~` | Float cell (floating bridge plank) | `CT-07` | Air-like while lowered; **solid-like while raised** (resting Water crate within Manhattan 10) | no |
| `1`–`4` | Blueprint slot (air cell marker) | `CT-08` | Air-like goal cell; slot requires a specific crate id (`slots[]`) | no |

Out-of-bounds cells: left/right/below are treated as solid `#`; above row 0 is treated as `#` (ceilings are authored at row 0).

**Dynamic objects (defined in JSON object lists, not drawn in the ASCII rows; they occupy air-like cells):**

| Object | ID | Fields | Notes |
|---|---|---|---|
| Milo | `OBJ-018` | `cell [col,row]`, `facing E|W` | Player. Weight 1 on plates. Starts on an air-like cell |
| Wooden crate | `OBJ-008/009/010` | `id`, `cell`, `weight` 1/2/3 (`small`=1 light, `medium`=2, `large`=3 heavy), `pushable` (default true) | Plain crates |
| Symbol crate | `OBJ-011` | `id`, `cell`, `weight`, `symbol` ∈ {`key`,`feather`,`wave`,`sun`,`leaf`}, `facing N|E|S|W`, `rotatable` | Visible symbol face; rotatable ones can be turned |
| Empty Crate (Key crate) | `OBJ-012` | symbol `key`, rotatable | Milo's father's key crate |
| Wind crate | `OBJ-013` | symbol `feather`, `special:"wind"`, rotatable (facing = wind direction) | Pushes light crates (§3.8) |
| Water crate | `OBJ-014` | symbol `wave`, `special:"water"` (not rotatable) | Raises floats (§3.9) |
| Light crate | `OBJ-015` | symbol `sun`, `special:"light"` (not rotatable) | Opens light-gates (§3.10) |
| Gravity crate | `OBJ-016` | symbol `leaf`, `special:"gravity"` (not rotatable) | Creates hover cells (§3.11) |
| Memory Crate | `OBJ-017` | room-level gateway (outer room) | Opens when the outer room is restored (§7.4) |
| Pressure plate | `OBJ-002` | `id`, `cell`, `threshold` 1–4, `gate` id | Cell `_` |
| Linked gate | `OBJ-003` | `id`, `cell` | Cell `G` |
| Memory Seal | `OBJ-004` | `id`, `cell`, `symbol`, `port N|E|S|W` | Cell `M` |
| Light-gate | `OBJ-005` | `id`, `cell` | Cell `L` |
| Float cell | `OBJ-006` | from grid `~` | — |
| Blueprint slot | `OBJ-007` | `id`, `cell`, `requires` crate id, `marker` digit | Cell `1`–`4` |

Room limits (validator, ASM-009): crates ≤ 5, blueprint slots 1–4, special crates ≤ 4, plates 0–3, gates 0–3, seals 0–3, light-gates 0–2.

**Symbols (`symbol` faces, colour + glyph + name — never colour only):** `key` (spiral), `feather` (three-bar feather), `wave` (double wave), `sun` (disc with rays), `leaf` (two-lobe leaf). **Weights:** weight 1 = one dot + numeral 1 (small light crate), weight 2 = two dots + 2 (medium), weight 3 = three dots + 3 (large heavy).

### 2.2 Static, dynamic and derived data

- **Static** (room definition): grid rows, plate thresholds/links, gate/seal/light-gate cells, slot requirements, crate static properties (weight, symbol, special, rotatable), Milo start cell/facing.
- **Dynamic** (`SimState`): `tick`; Milo `cell` + `facing`; per crate `cell` + `facing`; `complete`.
- **Derived every step** (never stored): solid-like classification, gate/seal/light-gate/float/hover states, plate weights and pressed state.

---

## 3. Cell and object rules

### 3.1 Solid-like vs air-like (`SIM-R01`)

A cell is **solid-like** when it blocks Milo/crates and supports from above; otherwise it is **air-like** (passable when empty):

| Cell | Solid-like when |
|---|---|
| `#`, `_` | always |
| `G` | gate closed (not all linked plates pressed) |
| `M` | seal closed (not matched) |
| `L` | light-gate closed (unlit) |
| `~` | float raised |
| `.`, slot `1`–`4` | never |
| `G` open, `M` open, `L` open, `~` lowered | never (air-like) |

Out-of-bounds cells are solid-like. A crate or Milo may occupy an air-like cell; solid-like cells never contain a crate or Milo.

### 3.2 Grounded and hovering (`SIM-R02`)

- Milo is **grounded** when the cell directly below him is solid-like **or** contains a crate.
- A cell is **hovering** when its Manhattan distance to any Gravity crate's cell is ≤ 2 (`|Δcol| + |Δrow| ≤ 2`).
- Milo is **hovering** when his own cell is a hovering cell.

### 3.3 Move left / right and push (`SIM-R03`)

Action `L` (facing := `W`, direction −1) or `R` (facing := `E`, direction +1). The action is valid only if Milo is grounded or hovering at his current cell. Let `T = (col + d, row)`:

1. `T` air-like and empty → Milo moves to `T` (if `T` is unsupported after he arrives, gravity §3.6 drops him at the end of the same tick).
2. `T` air-like and contains crate `CR` → **push** if Milo is grounded and the cell beyond `B = (col + 2d, row)` is in bounds, air-like, contains no crate and is not Milo's cell: `CR` moves to `B`, Milo moves to `T`. (Pushing into an unsupported `B` is allowed; gravity drops the crate at tick end. No chain pushes: a crate in `B` blocks the push. Crates are only pushed horizontally.)
3. `T` solid-like → invalid.
4. Otherwise invalid.

Invalid actions are **bumps**: the tick still advances (Milo stays, facing still updates), so time can always pass without changing the board.

### 3.4 Jump / climb (`SIM-R04`)

Action `J` while grounded or hovering. Let `fd = +1` if Milo faces `E`, `−1` if `W`. Let `s1 = (col+fd, row)`, `up1 = (col+fd, row−1)`, `up2 = (col+fd, row−2)`. The jump is valid only if `s1` is **blocking** (solid-like or contains a crate):

- if `up1` is in bounds, air-like and empty of crates → Milo climbs onto `up1` (1-cell climb);
- else if `up1` is blocking (solid-like or a crate) and `up2` is in bounds, air-like and empty of crates → Milo hops onto `up2` (2-cell climb, e.g., onto a 2-crate stack or a 2-high wall);
- else invalid (bump).

Milo can climb at most **2 cells high** relative to his feet. Jump does not push crates.

### 3.5 Rotate (`SIM-R05`)

Action `T` while grounded or hovering. Candidate cells in fixed order: (1) the cell Milo faces `(col+fd, row)`, (2) above `(col, row−1)`, (3) below `(col, row+1)`, (4) behind `(col−fd, row)`. The **first candidate containing a rotatable crate** (crate with `rotatable: true`) is rotated clockwise: `N→E→S→W→N`. If none is rotatable, the action is a bump. Non-rotatable crates (water, light, gravity, plain) and plain crates never rotate.

### 3.6 Gravity (`SIM-R06`)

After the action, gravity is resolved **bottom-up** (rows from bottom `H−1` up to `0`). Entities (all crates in ID order, then Milo) are processed at their row; an entity at `(col, row)`:

- does nothing if `row + 1` is out of bounds or the cell below is solid-like;
- does nothing if the cell below is occupied by a resting entity (processed earlier at a lower row and did not move) — crates and Milo support each other;
- does nothing if its **own cell** is a hovering cell (hovering crates float; hovering Milo floats);
- otherwise moves down exactly **1 cell** (the vacated cell becomes empty immediately, so an entity stacked above can follow in the same tick).

Consequences: crates fall 1 cell/tick until supported; a pushed crate that leaves a ledge drops in the same tick; a stack of crates falls as a column, one cell per tick; Milo pushed/stepped into air falls 1 cell/tick.

### 3.7 Stacking and weight (`SIM-R07`)

Crates stack vertically (a crate rests on a crate below). Stack height is limited only by the room. Weight classes: small = 1, medium = 2, large = 3. **Milo has weight 1.** Weight of any contiguous vertical stack of crates directly above a cell = sum of the crates' weights; Milo standing on the stack's top adds 1. Stacking matters three ways: total weight on a plate (§3.12), 2-high stacks are climbable with Jump (§3.4), and stacks can bridge gaps or reach high slots.

### 3.8 Wind crates (`SIM-R14`)

After gravity, each **Wind crate** (in crate ID order) blows in its `facing` direction. Stream scanning from the cell adjacent to the Wind crate outward along `facing`:

- out of bounds → stream ends;
- cell solid-like → stream ends;
- cell contains Milo → stream ends (Milo holds on);
- cell air-like and empty → continue;
- cell contains a crate `X` → if `X.weight === 1` and `X` is pushable and the next cell `N2` along `facing` is in bounds, air-like, empty and not Milo's cell → `X` moves to `N2`; in all cases the stream ends at `X`.

At most one light crate is pushed per Wind crate per tick. Rotating a Wind crate changes the direction pushed on that same tick (rotation happens in the action, wind after gravity). Wind never moves Milo, medium (weight 2) or heavy (weight 3) crates; those crates block the stream.

### 3.9 Water crates and float cells (`SIM-R12`)

A Water crate is **resting** when the cell directly below it is solid-like `#`/`_`, a closed barrier (`G`/`M`/`L` closed), or another crate (not a lowered/raised float, not empty). A float cell `~` is **raised** (solid-like) while at least one resting Water crate is within Manhattan distance ≤ 10 (`|Δcol| + |Δrow| ≤ 10`) of the float cell; otherwise it is lowered (air-like). Floats are evaluated from positions only, so moving the Water crate (or making it hover on a Gravity crate / mid-air) lowers floats outside its radius. Floats raised become walkable bridges and support crates pushed onto them.

### 3.10 Light crates and light-gates (`SIM-R11`)

A Light-gate `L` is **open** (air-like) while at least one Light crate (anywhere, resting or not) is within Manhattan distance ≤ 2 of the gate cell; otherwise closed (solid-like). Glow is not blocked by walls (pure Manhattan rule).

### 3.11 Gravity crates and hover cells (`SIM-R13`)

Hover cells = all cells within Manhattan distance ≤ 2 of any Gravity crate's cell (including the crate's own cell). Effects: (a) crates in hover cells do not fall (§3.6); (b) Milo in a hover cell does not fall and is treated as grounded for move/jump/rotate; (c) a Gravity crate is always in its own hover zone, so it floats wherever it is pushed (even over a pit). Hover cells are previewed in Sight (`CTRL-09`).

### 3.12 Pressure plates (`SIM-R08`)

For each plate cell `(c, r)`: scan upward from `(c, r−1)` summing the weights of the contiguous stack of crates; after the stack, if Milo occupies the next cell above (the cell on top of the highest crate, or `(c, r−1)` if the stack is empty) add 1. The plate is **pressed** when `weight ≥ threshold`. Examples: threshold 3 — a large crate (3) alone presses; a medium crate (2) + Milo (1) standing on it presses; three small crates stacked press.

### 3.13 Linked gates (`SIM-R09`)

Each gate `G` has one or more plates whose `gate` equals the gate id (validator requires ≥ 1). The gate is **open** (air-like) while **all** its linked plates are pressed; otherwise closed (solid-like). A closed gate is a support (crates/Milo can stand on top); an open gate is an empty air cell.

### 3.14 Memory Seals (`SIM-R10`)

Each seal `M` has a `symbol` and a `port` side. The seal is **open** (air-like) while the cell on its port side (`seal.cell + dir(port)`) contains a crate whose `symbol` equals the seal's symbol **and** whose `facing` equals `OPP[port]` (the crate's symbol face points toward the seal); otherwise closed (solid-like). Removing or rotating the crate closes it again. Every symbol crate (key, feather, wave, sun, leaf) can match a seal of its own symbol if it has a facing; Wind crates' facing doubles as wind direction.

### 3.15 Blueprint slots and completion (`SIM-R15`)

A slot is **satisfied** when the crate whose `id === slot.requires` occupies the slot cell at the end of the tick (after gravity and wind). Slots do not block anything (air-like). The room is **complete** at the end of a tick when every slot is satisfied. Completion is never undone within the attempt; there is **no fail state** (`complete` is the only terminal flag).

### 3.16 Inner memory rooms (`SIM-R21`)

Inner memory rooms (`LVL-CC-RRM`) are ordinary room records solved by the same simulation. Progress flow (owned by `GAME-PROGRESS-01`): solving the outer room restores it and opens its Memory Crate (`SCR-PLAY-05`); the player enters the inner room; solving the inner room awards the Memory Shard, records the room as fully restored, and reveals the hidden route in the outer room (visual bloom + shard; no extra simulation rule).

---

## 4. Action tick (exact order)

`Step(state, action)` — one action tick (250 ms) (`SIM-R16`, `SIM-R17`):

```text
1  D := Derive(room, state)                       # solid-like cells, gates, seals, light-gates, floats, hover, plate weights
2  Apply action with D:
     L/R: facing update; walk / push / bump (§3.3)
     J:   jump/climb if grounded or hovering (§3.4) else bump
     T:   rotate first rotatable adjacent crate in order (§3.5) else bump
3  D := Derive(room, state)                       # positions changed by the action
4  Gravity: bottom-up rows; each entity drops 1 cell if air-like below, not occupied, and not in a hover cell (§3.6)
5  D := Derive(room, state)
6  Wind: for each Wind crate in ID order: stream & optional single light-crate push (§3.8)
7  D := Derive(room, state)
8  tick := tick + 1; complete := all slots satisfied (§3.15)
```

- Every player input (L, R, J, T) advances the tick by 1, valid or bump. **Undo** is a meta-action: it restores the previous `SimState` from the undo stack and does **not** advance the tick and is not counted by the solver. **Restart** resets to tick 0.
- Derived states (`Derive`) are pure functions of positions (and static room data) evaluated in the order: hover cells (from Gravity crates) → light-gates (from Light crates) → Memory Seals (from crate symbol/facing) → float raised (from resting Water crates) → solid-like classification → plate weights → gates (from plates). Gates and plates do not depend on floats or hover; the order is fixed so the result is unique (`SIM-R18`).
- A crate that is pushed into a slot and stays there satisfies the slot on that same tick (completion is checked after gravity and wind).
- Pause freezes the game: no action is accepted, nothing changes.

Worked tick (LVL-01-01, push): Milo `[5,7]` facing E, crate C1 `[6,7]`, air `[7,7]` → step 2 pushes C1 to `[7,7]`, Milo `[6,7]`; step 4 gravity: C1 below `[7,8]` is `#` → stays; Milo below `[6,8]` `#` → stays; step 8 complete false.

---

## 5. Worked examples

### 5.1 `LVL-01-01` "First Push" (tutorial)

Grid 16×9: floor row 8, walls col 0 & 15, ceiling row 0, slot `1` at `[11,7]`. Milo `[2,7]` facing E; crate C1 (weight 2) at `[6,7]`; slot D1 `[11,7]` requires C1.

Reference solution: `R×8` (8 ticks). Ticks 1–3 walk `[3,7] [4,7] [5,7]`; ticks 4–8 push C1 `[7,7] [8,7] [9,7] [10,7] [11,7]`, Milo ends `[10,7]`; on tick 8 C1 occupies slot `[11,7]` → **complete**. Solver minimum: **8 ticks**; actions are forced (only right is useful).

### 5.2 `LVL-04-06` "The Last Crate" (finale, expert)

Grid 30×9. Terrain highlights: seal `M` at `[9,7]` (port W, symbol key) with wall column 10 rows 1–6; gate `G` at `[15,7]` with wall column 15 rows 1–6; light-gate `L` at `[25,7]` with wall column 25 rows 1–6; plate `_` at `[11,8]` (threshold 3 → gate G1); float cells `~` at row 8 cols 25–28; slot `1` at `[28,7]` requires L1.
Objects: Milo `[1,7]` E; C1 Key crate (key, rotatable, facing N) `[4,7]`; C2 large crate (weight 3) `[13,7]`; W1 Water crate (wave) `[17,7]`; L1 Light crate (sun) `[21,7]`.

Reference solution (31 ticks, solver-verified minimum 31): `RRRRRRJTRRRRJRLLRRRRRRJRRRRRRRR`
1. Push C1 `[4,7]→[8,7]` (6 R), rotate C1 to face E (T) → seal `M` `[9,7]` opens.
2. Jump onto C1 and drop through the opened seal into `[9,7]` (J, R with gravity fall).
3. Walk to `[12,7]`, hop over C2 to `[14,7]`, push C2 left twice onto `[11,7]` above the plate (weight 3 ≥ 3) → gate `G` `[15,7]` opens.
4. Walk through the gate; push W1 to `[19,7]` (so every float `[25,8]..[28,8]` is within Manhattan ≤ 10: to `[28,8]` = 9 + 1 = 10 ✓ → floats raise).
5. Hop over W1 to `[20,7]`; push L1 right through the raised bridge and the opened light-gate (L1 at `[24,7]` lights gate `[25,7]` at distance 1; at `[25,7]` and beyond it stays within distance ≤ 2) until L1 reaches slot `[28,7]` → **complete**.

Mechanism state along the way (observed in the reference run): seal opens at tick 8 and stays open while C1 stays at `[8,7]` facing E; gate opens at tick 16 while C2 rests on the plate at `[11,7]`; floats `[25,8],[26,8]` are already raised initially (W1 `[17,7]` is within radius of them) and `[27,8]` rises at tick 21, `[28,8]` at tick 22 once W1 reaches `[19,7]`; light-gate opens at tick 26 (L1 at `[24,7]`); complete at tick 31.

### 5.3 Sample verification summary (reference implementation, 2026-12-22 — design QA, not Unity build tests)

| Sample | Type | W | Map check | `min_ticks` | Solver expanded | Reference path |
|---|---|---|---|---|---|---|
| `LVL-01-01` | Tutorial | 16 | OK | 8 | 110 | `RRRRRRRR` |
| `LVL-01-02` | Standard | 18 | OK | 10 | 326 | `RRRRRRRRRR` |
| `LVL-01-03` | Standard | 20 | OK | 16 | 570 | `RRRJRLLRRRRRRRRR` |
| `LVL-01-04` | Standard | 18 | OK | 13 | 954 | `RJRRRRJTRRRRR` |
| `LVL-02-01` | Tutorial | 20 | OK | 7 | 1569 | `TLLLLLL` |
| `LVL-02-03M` | Inner memory | 24 | OK | 20 | 1662 | `RRRRRRRRRRRRRRRRRRRR` |
| `LVL-02-04` | Standard | 20 | OK | 12 | 618 | `RRRRRRRRJRRR` |
| `LVL-03-01` | Tutorial | 20 | OK | 13 | 686 | `RRRRRRRJRRRRR` |
| `LVL-04-06` | Finale | 30 | OK | 31 | 9998 | `RRRRRRJTRRRRJRLLRRRRRRJRRRRRRRR` |

All 9 samples: terrain/slot marker checks OK, crate/Milo start cells air-like and non-overlapping, BFS solver solved with `min_ticks` equal to the authored `expected.min_ticks`, reference solutions replay to `complete`. The BFS explored at most 9 998 states (`LVL-04-06`), well inside the solver budget.

---

## 6. Edge cases and limits

- **Stacking weight with Milo:** Milo standing on a crate above a plate adds weight 1 (medium 2 + Milo 1 = 3 presses a threshold-3 plate) — an intended alternate solution in some rooms.
- **Crate pushed into air:** allowed; falls 1 cell/tick until supported or hovering (Gravity crate).
- **Crate on a slot that then falls off:** slot becomes unsatisfied before completion only if the crate leaves before the completion tick; once complete, the room ends.
- **Wind crate in a hover cell:** it may float; its wind still blows (wind does not require resting).
- **Water crate hovering or mid-air:** not resting → raises no floats (radius only from resting Water crates).
- **Float raised under a crate:** a crate resting on a raised float is supported; if the float lowers (Water crate moved), the crate becomes unsupported and falls 1 cell/tick.
- **Light-gate in a wall column:** gates/seals/light-gates are authored in the single gap of a partition wall; opening turns the gap into an air cell.
- **Milo and crates support each other** (a crate can rest on Milo's head; Milo never stands in a crate's cell).
- **Chain push:** not allowed (beyond crate must be air-like and empty).
- **Rotation when two rotatable crates are adjacent:** fixed order facing → above → below → behind (documented; rooms avoid ambiguous cases).
- **Bump actions** advance the tick (used by the player to let wind carry a light crate while Milo stays put; the solver may use L/R/J/T bumps only as listed actions).
- **Undo** restores the exact previous `SimState` (positions, facings, tick), unlimited and free; it is not part of the solver's tick count.
- State-space bounds for solver: `maxNodes 900 000`, `maxDepth 70` for samples (roster rooms ≤ 120); a room that hits the limit fails validation.

---

## 7. State, action, room schema, determinism and solver

### 7.1 `SimState`

```text
SimState:
  tick: int
  milo: { cell: [col,row], facing: "E"|"W" }
  crates: { crateId: { cell: [col,row], facing: "N"|"E"|"S"|"W" } }   # facing only meaningful for rotatable crates
  complete: bool
```

State key for the solver: Milo `row,col,facing` + for each crate (sorted by ID) `id:row,col` + facing when the crate is rotatable.

### 7.2 `Action`

| Action | Key/touch | Rule |
|---|---|---|
| `L` move_left | `←` / `A` / on-screen ◀ | facing W; walk / push / bump (§3.3) |
| `R` move_right | `→` / `D` / on-screen ▶ | facing E; walk / push / bump (§3.3) |
| `J` jump (climb) | `↑` / `W` / Jump | climb 1–2 cells in facing direction (§3.4) |
| `T` rotate | `R` / Rotate | rotate first rotatable adjacent crate clockwise (§3.5) |

Meta (not ticks): `Undo` (`Z`), `Restart` (menu), `Pause` (`Esc`), `Sight` (`Shift` hold / toggle), `Hint` (`H`).

### 7.3 `RoomDefinition` (`room-schema/1`)

```jsonc
{
  "schema": "room-schema/1",
  "id": "LVL-01-01", "chapter": 1, "index": 1, "name": "First Push",
  "type": "tutorial|standard|relief|story|finale|expert|inner",
  "difficulty": "tutorial|easy|medium|hard|expert",
  "grid": { "h": 9, "w": 16, "rows": ["…9 strings of length w…"] },
  "milo": { "cell": [2, 7], "facing": "E" },
  "crates": [{ "id": "C1", "cell": [6, 7], "weight": 2, "size": "small|medium|large",
               "symbol": "key|feather|wave|sun|leaf", "facing": "N|E|S|W",
               "special": "wind|water|light|gravity", "rotatable": true, "pushable": true }],
  "plates": [{ "id": "P1", "cell": [11, 8], "threshold": 3, "gate": "G1" }],
  "gates": [{ "id": "G1", "cell": [15, 7] }],
  "seals": [{ "id": "S1", "cell": [9, 7], "symbol": "key", "port": "W" }],
  "light_gates": [{ "id": "Lg1", "cell": [25, 7] }],
  "slots": [{ "id": "D1", "cell": [28, 7], "requires": "L1", "marker": "1" }],
  "memory_id": "MEM-024", "story_beats": ["STB-028", "STB-038"], "tutorial": [],
  "inner_room": "LVL-04-06M",
  "expected": { "min_ticks": 31, "reference_solution": [{ "tick": 0, "action": "move_right" }] }
}
```

- `cell` is always `[col, row]`. Object cells must be air-like at start and distinct (crates, Milo); slot `marker` digits must equal the slot's cell character in `grid.rows`.
- `inner_room` is `null` except on Memory Crate outer rooms, where it names the inner memory room id (`LVL-CC-RRM`, chapter and room matching the outer room).
- `expected` is an authored claim; the build-time solver must reproduce `min_ticks` or the room fails validation (REQ-025).

### 7.4 Validator, solver, hints and determinism (GAME-ROOM-01, GAME-SOLVER-01; SIM-R19, SIM-R20)

`ValidateRoom(def)` checks: schema version; `H = 9`, `W` in 16..40, row widths; legal symbols; slot markers match `rows`; plate/gate/seal/light-gate cells match their terrain characters; object cells in bounds, air-like at start, no overlaps; limits (crates ≤ 5, slots 1..4, special ≤ 4, plates/gates ≤ 3, seals ≤ 3, light-gates ≤ 2); every gate has ≥ 1 linked plate; `inner_room` pairing valid; solver result: `status = solved`, `min_ticks = expected.min_ticks`, reference solution replays to complete.

`Solve(def)`: breadth-first search over `SimState` keys (each of `L, R, J, T` costs 1 tick); returns shortest action sequence. Bounds: `maxNodes 900 000`, `maxDepth` 70 (samples) / 120 (roster). Hint tiers use `NextStep(def, state)` from the current state (BFS from current state to completion — rooms are small; cache the initial search and recompute on demand): Tier 1 Nudge names the next action/object; Tier 2 Highlight outlines the next cell(s); Tier 3 Show the next step plays a ghost preview of the next action. Hints are free, unlimited, truthful, and always available — even from a state the player created by mistake, the solver re-plans from the current state (Undo is always possible, so a hint always exists: at worst "Undo, then …").

---

## 8. Acceptance checklist

- [x] World model, grid, cell inventory, dynamic objects, symbols and weights defined (§2).
- [x] Every cell and object rule specified exactly (SIM-R01..R15, §3).
- [x] Exact action-tick algorithm with fixed order (§4).
- [x] Stacking weight, gravity, wind, water floats, light, hover, plates, gates, seals, slots, completion and inner-room linkage specified (§3–§4, SIM-R21).
- [x] Two sample rooms hand-traced and solver-verified; 9 samples verified in a reference implementation (§5).
- [x] Edge cases and limits listed (§6).
- [x] `SimState`, `Action`, `RoomDefinition` schema and validator/solver/hint contracts written (§7).
- [x] Determinism guarantee: no RNG, no floats in rules, fixed iteration orders (`SIM-R19`).

**Compliance note:** `simulation.md` owns all rule numbers; `mechanics.md`, `levels.md`, `reward-map.md`, `screens-and-ui.md`, `animation-audio.md`, `test-notes.md` and `technical-plan.md` reference this file rather than restating rules. Design QA on 2026-12-22 used a reference implementation of this file (scratch tool, not committed) on the 9 sample rooms and both JSON files: map checks OK, BFS solver minima equal expected, reference solutions replay to completion — **design-time checks, not Unity build tests** (`TC-GP-001`, `TC-DAT-002` must reproduce in Unity). No randomness or float state exists in the rules.
