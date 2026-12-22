# Mechanics and Interaction — Crate Master — The Architect of Lost Worlds

Owner of the player-facing rules, controls, state machine, objects, tutorial and mechanics list. **System rules and numbers are owned by `simulation.md`** — this file refers to it rather than restating rules. Owner references: `references/dimension-and-camera-guide.md`, `references/game-feel-and-reward.md`, `references/player-experience-principles.md`, `references/ethics.md`.

All values are `ASM` starting values unless marked otherwise.

---

## 1. Core loop and play layers

**Core loop:** **Read** the room (crates, weights, symbols, slots, plates, gates, seals, special crates, ledges) → **Plan** the arrangement (which crate moves first, what stacks, what holds a plate or seal) → **Act** (walk, push, jump/climb, rotate; free Undo) → **Resolve** (one action tick: push, gravity, wind, mechanisms) → **Consequence** (slots fill, the place visibly rebuilds; memory revealed) → **Next decision**. Memory Crate rooms repeat the loop **inside** a miniature world.

**Promise served:** *"Some people build worlds with bricks. Milo rebuilds forgotten worlds with the things they left behind."*

### Play layers

| Layer | What the player does | Pacing |
|---|---|---|
| **Layer 1 — Observe** | Reads the room: crate weights (dots + numeral), symbol faces, slot checklist, plates and their linked gates, seals and their symbols, special crate areas, ledges and gaps | Free, no timer |
| **Layer 2 — Act** | Walks, pushes one crate at a time, hops/climbs onto crates and walls, rotates rotatable symbol crates; Undo is free | Player-paced action ticks (250 ms each) |
| **Layer 3 — Arrange** | Sequences pushes so crates fall and stack, weights press plates (and stay), symbols face seals, wind carries light crates, water raises a bridge, light opens a gate, gravity lets crates float | Player-paced; Undo/Restart always |
| **Layer 4 — Restore** | When every slot holds its crate the room plays its reconstruction bloom: structure rebuilds, lamps light, palette warms, memory vignette plays | 1.5–5 s ceremony, skippable after 0.8 s |
| **Layer 5 — Memory worlds & story** | In Memory Crate rooms Milo opens the crate, enters the miniature world inside, solves it, and a hidden route opens in the real world; Memory Crate Ledger entries and chapter beats carry the mystery | Between rooms |

### Second-by-second loop (first room, `LVL-01-01`, 0–20 s)

| Time | What happens |
|---|---|
| 0–2 s | Pre-room card `SCR-PLAY-01`: "First Push", goal icons ("Place the crate on the blueprint slot") |
| 2–5 s | Room loads; Milo stands at the left; Lark flutters up; TUT-001 points at the crate ("Push crates by walking into them…") |
| 5–12 s | Player presses Right: Milo walks (dust puffs, `DM-001`), then pushes C1 — crate slides one cell with a wooden scrape, `DM-002` |
| 12–18 s | Five pushes; each push gives a crisp tick; on the 5th push the crate snaps into the blueprint slot (`DM-005` slot-lock glow) |
| 18–21 s | Reconstruction bloom sweeps the shelf (lamps light, planks snap back into place, palette warms), memory vignette `MEM-001` (2 lines), Restoration Complete card `SCR-PLAY-04` |
| 21 s+ | Back to map or Next room |

### Minute-by-minute loop

Read a 2–5 minute room → plan which crate goes where → 8–30 actions with 0–3 Undos → completion ceremony and memory (15–35 s) → map node rebuilds and the World Map shelf changes → next room. Weight/symbol/special rooms add a planning beat: "I have to hold this plate open and also bring the key crate through the gate — in what order?"

### Session loop

10–20 minutes = 2–5 rooms plus one memory beat (ASM-006). Natural stopping points: after any Restoration Complete card and after any chapter card. No daily loop, no energy, no streak, no notification (retention `N/A`).

---

## 2. Controls (`CTRL-01`..`CTRL-13`)

Input model (ASM-010): **direct grid control** — Left/Right walk and push, Jump climbs, Rotate turns the adjacent rotatable crate, Undo is free, Sight previews weights/links/radii, Lark hints. Touch and mouse share the same intents; keyboard full parity. Every action input advances exactly one 250 ms action tick (invalid input = bump).

| ID | Control | Touch / mouse | Keyboard | Rules and edge cases |
|---|---|---|---|---|
| `CTRL-01` | Select / focus & inspect cell | Tap a cell | Arrows/Tab move focus; F1 toggles focus ring | Inspect label reads the cell (crate weight/symbol, plate threshold, gate link, seal symbol/port, slot). Focus ring outline + corner ticks `AST-VFX-018`; hit areas ≥ 96 px |
| `CTRL-02` | Move left | ◀ pad button; or tap the cell immediately left of Milo (step/push that way); `A` | `←` / `A` | Walk, push (§`simulation.md` §3.3) or bump; sets facing W; 150 ms debounce |
| `CTRL-03` | Move right | ▶ pad button; or tap the cell immediately right of Milo; `D` | `→` / `D` | Walk, push or bump; sets facing E |
| `CTRL-04` | Jump / climb | Jump button (↑ icon) | `↑` / `W` | Climbs 1–2 cells in facing direction onto an adjacent crate/wall (SIM-R04); invalid = bump |
| `CTRL-05` | Push crate | Walk into it with ◀/▶ | same | Push is automatic on moving into a pushable crate with an empty cell beyond (SIM-R03); no chain push; no pull |
| `CTRL-06` | Rotate adjacent rotatable crate | Rotate button (⟳ icon) | `R` | Turns the first rotatable adjacent crate clockwise (facing → above → below → behind; SIM-R05); no tap-target ambiguity |
| `CTRL-07` | Undo (free) | Undo button (↶) | `Z` / `Backspace` | Restores the previous `SimState`; does not advance tick; unlimited; disabled only at tick 0; history stack in memory (≤ 200 states, ASM) |
| `CTRL-08` | Restart room | Restart in Pause / HUD menu | — | Tick 0 initial state; confirm dialog only if ticks > 0; no penalty |
| `CTRL-09` | Sight overlay | Hold Sight button (eye icon) or toggle sticky in Settings | Hold `Shift` | Overlays: crate weights, plate weight/threshold and link lines to gates, seal symbol+port and required facing, light/water/gravity radius on the grid, wind stream path, hover cells, float raise state, slot requirements. Never advances a tick |
| `CTRL-10` | Hint (Lark) | Lark button | `H` | Cycles hint tiers 1→3 (§7); free, unlimited, solver-backed |
| `CTRL-11` | Advance / skip story or memory card | Tap card / Skip | `Space` / `Enter` | Skip available after 0.4 s; first skip reveals full text |
| `CTRL-12` | Pause menu | Pause button / `Esc` | `Esc` | Opens `SCR-SYS-01`: Resume, Restart room, Settings, How to Play, Back to map; freezes everything |
| `CTRL-13` | Pan camera | Drag empty background / pan arrows | `Q` / `E` or mouse wheel | Horizontal scroll in rooms wider than the viewport, clamped to room bounds; drag threshold 24 px; never pans when starting on a control button |

---

## 3. Rules (summary; authoritative system model in `simulation.md`)

### 3.1 Board model

- One side-view gameplay plane on a grid of `H = 9` rows and `W = 16..40` columns (1–3 screens wide, horizontal scroll), 96 px cells (ASM-008).
- **Action tick = 250 ms**; time advances only when the player acts (L, R, Jump, Rotate). Undo/Restart/Pause/Sight/Hint do not advance ticks. No physics engine; no RNG.
- Every room has 1–4 blueprint slots; crates ≤ 5; special crates ≤ 4; no fail state.

### 3.2 Rules the player experiences (full cell-state tables and step order in `simulation.md` §3–§4)

1. **Crates move when pushed one at a time.** Milo walks into a crate to push it one cell (no chain push, no pulling). Pushed off a ledge, it falls one cell per tick until it lands.
2. **Gravity and stacking.** Crates fall straight down 1 cell/tick; they stack on ground, plates, closed gates, raised floats and each other; Milo and crates can rest on each other.
3. **Climb.** Jump hops Milo up 1–2 cells onto the crate or wall he faces (climbing a 1-high crate, a 2-crate stack or a 2-high ledge). Jump never pushes.
4. **Weight.** Small crates weigh 1, medium 2, large 3; Milo weighs 1. A pressure plate is pressed while the contiguous crate stack above it (plus Milo on top) reaches its threshold; pressed plates open their linked gates; gates close again if the weight leaves.
5. **Rotate & symbols.** Rotatable symbol crates (key, wind/feather, and seal crates) turn clockwise with Rotate. A Memory Seal opens while a crate on its port side carries the matching symbol and points its face at the seal.
6. **Wind crates** blow along their facing (rotatable): the first small (weight 1) crate in the stream is pushed one cell per tick if the next cell is free; medium/heavy crates, walls and Milo stop the stream.
7. **Water crates**: while resting (supported), every float cell within Manhattan distance 10 rises into a solid floating bridge; moving the Water crate away lowers floats outside its reach.
8. **Light crates**: light-gates within Manhattan distance 2 open.
9. **Gravity crates** float in place and create hover cells within Manhattan distance 2: crates there do not fall, and Milo can walk/hop across hover cells as if on ground.
10. **Blueprint slots** are filled when the required crate occupies the slot cell at a tick's end. All slots filled = room restored. No fail: wrong arrangements simply don't complete; Undo and Restart are free.

### 3.3 Win, fail and resolution

- **Complete** at the end of the action tick in which every blueprint slot holds its required crate (after gravity and wind). State enters `SYS-010 RESTORING`: reconstruction bloom, lamps light, memory vignette (`MEM-*`), then `SYS-012 ROOM_COMPLETE`.
- **Memory Crate rooms:** outer completion → `SCR-PLAY-05` Memory Crate gateway → inner room `LVL-CC-RRM` → inner completion → hidden route + Memory Shard → room fully restored (single `ROOM_COMPLETE` summary after the inner room, with the inner memory card).
- **Fail:** none. There are no hazards, timers, lives or penalties. Any wrong arrangement is undone for free with Undo or Restart.
- **Stuck help:** if the solver detects after an action that the current state cannot reach completion (a "dead" arrangement), Lark gently shows a one-time bubble "This one can't be finished from here — Undo a step or Restart." (Sight shows the same state; never modal; free). After 45 s with no input, Lark's button pulses once and a tiny hint chip appears ("Stuck? Try Sight or Undo.").

### 3.4 State model and transitions (`SYS-001`..`SYS-015`)

| ID | State | Entered from | Exits to | Notes |
|---|---|---|---|---|
| `SYS-001` | BOOT (splash + load) | launch | `SYS-002` or `SYS-015` | Logo, load bar, save read/migration |
| `SYS-002` | MENU | BOOT, MAP, LEDGER, CHAPTER_CARD | MAP, LEDGER, `SYS-014` | Continue shows current chapter/room |
| `SYS-003` | MAP (World Map) | MENU, ROOM_COMPLETE, CHAPTER_CARD, PAUSED | `SYS-005`, `SYS-004`, `SYS-002` | 4 chapter districts; rooms unlock sequentially; rebuilt (restored) rooms show lifted planks, lamps, greenery |
| `SYS-004` | LEDGER (Memory Crate Ledger) | MAP, MENU, ROOM_COMPLETE | MAP, MENU | 30 entries (`MEM-001..024` outer + `MEM-101..106` inner worlds); locked entries show a closed crate; replay collected vignettes; hidden routes/shards listed |
| `SYS-005` | ROOM_LOAD (pre-room card) | MAP room, next room | `SYS-006`; `SYS-013` for chapter intro; `SYS-011` for entry beat | Card lists room name, slot count, new mechanic icon |
| `SYS-006` | ACTIVE (awaiting player action) | ROOM_LOAD, SYS-007, SYS-008 | SYS-007, SYS-008, SYS-010, SYS-014 | Each action input → `SYS-007` for the tick animation; Undo/Restart/Sight/Hint available |
| `SYS-007` | RESOLVING (tick animation) | ACTIVE (on action) | ACTIVE (after ≤ 250 ms animation) | Input buffered (max 2) and executed in order; presentation interpolates; simulation already resolved |
| `SYS-008` | PAUSED | ACTIVE, SYS-007 | ACTIVE (resume), ROOM_LOAD (restart), `SYS-014`, MAP (confirm), LEDGER | Freezes input; undo history preserved |
| `SYS-009` | MEMORY_GATEWAY (enter/return Memory Crate) | ACTIVE (outer complete with inner_room) | SYS-005 (inner), SYS-010 (outer after inner) | Short portal sequence; skippable; see `SCR-PLAY-05` |
| `SYS-010` | RESTORING | ACTIVE (all slots filled) | `SYS-011` → `SYS-012`; or `SYS-009` (outer with inner) | Non-interactive bloom; skippable after 0.8 s |
| `SYS-011` | STORY_CARD (memory/story overlay) | RESTORING, ROOM_LOAD, CHAPTER_CARD | back to caller | Memory card with narration and vignette; first skip reveals full text; replay in Ledger |
| `SYS-012` | ROOM_COMPLETE | RESTORING + memory | `SYS-005` (Next), MAP, ROOM_LOAD (Replay) | Facts only: slots filled, ticks, undos, hints used, memory badge |
| `SYS-013` | CHAPTER_CARD | ROOM_LOAD (chapter first room), ROOM_COMPLETE (chapter last room) | `SYS-005`/`SYS-006`, MAP, `SYS-011` | Chapter intro/closing/ending/epilogue |
| `SYS-014` | OVERLAY / POPUP | any menu/active state for Settings, Consent, Credits, How to Play, hint popup, stuck chip, dialogs | back to caller | Settings/Consent/Credits/How-to-play; modal dialogs trap focus |
| `SYS-015` | ERROR | BOOT/save failure, corrupted save fallback | `SYS-002` (recovered), `SYS-014` | Plain-language dialog; backup restore; never loses collected memories if backup valid |

Chapter intro: first room of a chapter → `SYS-013` (intro) → `SYS-005` → `SYS-006`. The game never auto-advances into a room.

### 3.5 Edge cases

- **Input during tick animation:** up to 2 buffered actions execute in order after `SYS-007` finishes; the buffer clears on Pause/Undo.
- **Undo during a full stack fall:** Undo restores the exact previous `SimState` (before the last action), never replays physics.
- **Undo after a Memory Gateway:** history is per room; entering an inner room starts a fresh history; returning to the outer room continues from its solved state (outer solved is kept).
- **Rotate with no rotatable crate adjacent:** bump (tick advances, nothing changes).
- **Walking off a ledge:** Milo moves onto the edge cell and falls 1 cell/tick at tick end until grounded or hovering.
- **Crate pushed onto a slot and later pushed off:** the slot is satisfied only while the crate occupies it; the room completes on the tick all slots are satisfied.
- **Wind crate rotated then bumped:** bumps advance ticks, so wind pushes light crates each tick while the player waits.
- **Water crate moved on/off a ledge:** resting requires solid support beneath; a hovering Water crate raises no floats.
- **Inner room already solved:** replaying an outer Memory Crate room skips straight to `ROOM_COMPLETE` (memory replay available in Ledger).
- **Same crate id in separate rooms:** crate ids (`C1`, `W1`, …) are room-scoped.
- **All rooms always undoable:** no action can permanently lose; Undo stack is in memory only (not saved); on relaunch an unfinished room restarts from tick 0.

### 3.6 Restart and quit

- **Restart room** (Pause → Restart): confirm only if ticks > 0; resets to tick 0 initial state; undo stack cleared.
- **Back to map from Pause:** confirmation "Leave this room? Your progress in it is not saved. Rooms you restored stay restored." Restored rooms, inner-memory flags, shards and memories are saved immediately on completion.
- **Quit app mid-room:** next launch resumes at the Map; the in-progress room restarts at tick 0.

---

## 4. Objects, mechanisms, fixtures (`OBJ-001`..`OBJ-022`)

| ID | Object | Symbol | Brief in-world role | Interaction / behaviour | First seen |
|---|---|---|---|---|---|
| `OBJ-001` | Solid block / wall / ground | `#` | Warehouse shelves, stone floors, partition walls | Solid; supports; blocks wind | all rooms |
| `OBJ-002` | Pressure plate | `_` | Brass floor scale; presses under weight | Threshold 1–4; links to a gate (SIM-R08) | `LVL-01-03` |
| `OBJ-003` | Linked gate | `G` | Wooden counterweight shutter that rises while its plate is weighted | Solid/air by linked plates (SIM-R09) | `LVL-01-03` |
| `OBJ-004` | Memory Seal | `M` | Round symbol-lock door; opens when a matching symbol face looks at it | Symbol + port (SIM-R10) | `LVL-01-04` |
| `OBJ-005` | Light-gate | `L` | Shadow shutter that slides open in a Light crate's glow | Opens within Manhattan 2 of a Light crate (SIM-R11) | `LVL-02-04` |
| `OBJ-006` | Float cell | `~` | Floating wooden pontoon tile over water | Raises into a walkable bridge within Manhattan 10 of a resting Water crate (SIM-R12) | `LVL-02-03` |
| `OBJ-007` | Blueprint slot | `1`–`4` | Glowing chalk outline where a specific crate must be rebuilt into place | Goal; satisfied when its crate sits there | `LVL-01-01` |
| `OBJ-008` | Small crate (light, weight 1) | (object) | Tiny pine crate; wind can carry it | Wind-movable | `LVL-02-01` |
| `OBJ-009` | Medium crate (weight 2) | (object) | Standard travelling-builder crate | Push/pull rules | `LVL-01-01` |
| `OBJ-010` | Large crate (heavy, weight 3) | (object) | Iron-banded heavy crate; presses plates alone | Weight 3 | `LVL-01-03` |
| `OBJ-011` | Symbol crate (rotatable) | (object) | Crate with a brass compass ring and a symbol face | Rotate with CTRL-06; seals | `LVL-01-04` |
| `OBJ-012` | Empty Crate / Key crate | (object) | The strange empty crate with the spiral symbol matching Milo's necklace | Symbol `key`; rotatable | `LVL-01-04` (first sealed lock); story focus `LVL-01-06` |
| `OBJ-013` | Wind crate | (object) | Slatted crate with a feather face; blows along its facing | Special wind (SIM-R14) | `LVL-02-01` |
| `OBJ-014` | Water crate | (object) | Blue-banded crate with a wave face; raises floating bridges | Special water (SIM-R12) | `LVL-02-03` |
| `OBJ-015` | Light crate | (object) | Lantern crate with a sun face; opens light-gates | Special light (SIM-R11) | `LVL-02-04` |
| `OBJ-016` | Gravity crate | (object) | Floating crate with a leaf face; makes hover zones | Special gravity (SIM-R13) | `LVL-03-01` |
| `OBJ-017` | Memory Crate | (object) | Large ornate living crate containing a miniature world | Opens on outer restoration → inner room | `LVL-02-02` |
| `OBJ-018` | Milo | (object) | Young travelling builder; player character | Avatar (weight 1) | `LVL-01-01` |
| `OBJ-019` | Lark | (object) | Small carved wooden bird companion | Hint/tutorial voice | `LVL-01-01` |
| `OBJ-020` | Symbol face kit | glyph | Five symbol faces: key, feather, wave, sun, leaf | Colour + glyph + name | `LVL-01-04` |
| `OBJ-021` | Blueprint ghost | (overlay) | Chalk outline on slots (Sight shows required crate) | Read-only | `LVL-01-01` |
| `OBJ-022` | Memory Shard | (collectible) | Glowing shard revealed by solving an inner memory world (hidden route) | Awards on inner completion | `LVL-02-02` |

---

## 5. Physics and determinism

No physics engine; the only "physics" is the discrete crate grid of `simulation.md`. Nothing in the rules uses floats, random numbers or real time; all rules are integer/enum and deterministic (`SIM-R19`). Crate slides, falls, wind streaks and Milo hops interpolate between action ticks and never alter state. Input during an animation is buffered (≤ 2) and applied in order.

---

## 6. Tutorial and onboarding (`TUT-001`..`TUT-016`)

Tutorials are contextual, non-blocking prompts from **Lark** (speech bubble anchored to the relevant cell or control, one sentence). Each prompt appears the first time its room or situation occurs; the player may act immediately. Tutorial rooms introduce one mechanic with no other mechanisms active. Prompts are replayable from How to Play (`SCR-SYS-06`).

| ID | Room | Prompt text | Triggers when |
|---|---|---|---|
| `TUT-001` | `LVL-01-01` | "Push crates by walking into them — hold ◀ or ▶." | Room start, pointing at the crate |
| `TUT-002` | `LVL-01-01` | "A crate on a blueprint slot rebuilds part of the world. Fill every slot." | Room start, pointing at the slot |
| `TUT-003` | `LVL-01-02` | "Crates fall and stack. Hop up onto a crate with Jump (↑)." | Room start, pointing at the shelf edge |
| `TUT-004` | `LVL-01-03` | "Heavy crates press plates. Pressed plates open their gates — and hold them open." | Room start, pointing at the plate |
| `TUT-005` | `LVL-01-04` | "Rotatable crates have a turning ring. Press Rotate (R) next to one to face its symbol at a seal." | Room start, pointing at the key crate |
| `TUT-006` | `LVL-01-05` | "Stuck? Undo (Z) is always free. Take your time." | Room start |
| `TUT-007` | `LVL-01-06` | "Look at the symbol on your necklace… and on that crate." | Room start |
| `TUT-008` | `LVL-02-01` | "Rotate the Wind crate to aim its wind. Wind carries small crates one step at a time." | Room start, pointing at the Wind crate |
| `TUT-009` | `LVL-02-02` | "A Memory Crate holds a living world. Rebuild it, and a hidden route opens here." | Room start, pointing at the Memory Crate |
| `TUT-010` | `LVL-02-03` | "A resting Water crate raises floating bridges within its reach. Sight shows the circle." | Room start, pointing at the Water crate |
| `TUT-011` | `LVL-02-04` | "Light crates open shadow gates near them. Stand close and Sight shows the glow." | Room start, pointing at the Light crate |
| `TUT-012` | `LVL-02-05` | "Giant things need giant weight. Stack crates on plates to reach a total." | Room start |
| `TUT-013` | `LVL-03-01` | "A Gravity crate floats wherever it is pushed. Crates and Milo can hover in its circle." | Room start, pointing at the Gravity crate |
| `TUT-014` | `LVL-03-01` | "Hop onto the Gravity crate and keep walking — Hover cells carry you." | First time Milo stands on a Gravity crate |
| `TUT-015` | `LVL-03-04` | "Some locks need the symbol to face the right way. Rotate, then leave the crate in place." | Room start, pointing at a seal |
| `TUT-016` | `LVL-04-05` | "Everything you've learned, together. Use Sight whenever a room gets busy." | Room start |

Prompts are text + glyph, never audio-only, shown in the chosen language (English at launch, ASM-013). Soft nudges: tapping a non-rotatable crate with Rotate shows a muted click and once-per-profile "That crate doesn't turn." Optional sticky Sight toggle in Settings.

---

## 7. Hints, assists and undo

- **Lark hints (`MECH-016`, CTRL-10, `DM-014`)**: three tiers, free, unlimited, never blocking, computed from the current state by the solver (`simulation.md` §7.4):
  - Tier 1 — **Nudge**: names the next action (e.g., "Push the heavy crate left onto the plate.").
  - Tier 2 — **Highlight**: outlines the next cell(s) and the action.
  - Tier 3 — **Show the next step**: ghost preview of the next action and the resulting state via Sight.
  Tapping Lark again advances the tier; reset to 1 at room start. Usage is counted on the Room Complete card (fact only).
- **Sight overlay (`CTRL-09`)** is always available, no cost: weights, plate thresholds + link lines, seal symbol/port + required facing, light/water/gravity radii, wind stream, hover cells, float states, slot requirements.
- **Undo (`CTRL-07`)** is free and unlimited (not a tick); **Restart** (tick 0) is free (confirm if ticks > 0).
- **Stuck detection:** if the current state cannot reach completion, Lark shows a gentle one-time bubble and the HUD offers "Undo" highlighted; the solver re-plans from the current state for hints (at worst "Undo, then …").
- **Idle nudge:** after 45 s without input or 2 consecutive Undos, Lark's button pulses once and a chip appears: "Stuck? Try Sight or Undo."

---

## 8. Failure and recovery

There is no failure state in this game. Recovery situations are:

| Situation | What the player sees | What they can do |
|---|---|---|
| Wrong arrangement / stuck | Slots not filled; Lark stuck bubble when the solver says the state is dead | Undo (free, unlimited), Restart (tick 0), Lark hints, Sight |
| Idle 45 s | Small chip "Stuck? Try Sight or Undo."; Lark pulse once | Any action, hint, Sight |
| Leaving a room mid-way | Confirmation dialog "Leave this room? Your progress in it is not saved." | Stay / Leave to map (restored rooms remain restored) |
| App interrupted | Save on pause and on completion; next launch resumes at the Map | Continue |
| Save corrupted | Recovery dialog `SYS-015`; backup restore attempted; if backup invalid, Start fresh with plain explanation | Continue / Start fresh |

No copy blames the player, mentions time wasted, or offers a purchase. Undo and Restart are always the same buttons in the same place.

---

## 9. Mechanic list and rationale (`MECH-001`..`MECH-019`)

Needs: Competence (C), Autonomy (A), Relatedness (R). Principles and evidence strengths follow `references/player-experience-principles.md` (Research / Limited / Heuristic).

| ID | Mechanic | What the player does | Introduced | Need / principle / evidence | Why it is in the game |
|---|---|---|---|---|---|
| `MECH-001` | Walk & push crates | Walks left/right; pushes one crate per move into free cells | `LVL-01-01` | Competence; immediate cause→effect; Heuristic | The core verb: tactile pushing with a crisp slide-and-thunk |
| `MECH-002` | Blueprint slots & restoration | Fills blueprint slots with required crates; the room rebuilds | `LVL-01-01` | Competence; clear goal + visible reward; Heuristic | Turns pushes into "rebuilding the world" |
| `MECH-003` | Gravity, stacking & climb-up | Uses falling crates, stacks and Jump (1–2 cells) to reach heights | `LVL-01-02` | Competence; spatial reasoning; Heuristic | "Stack crates to reach elevated locations" |
| `MECH-004` | Plates & linked gates | Presses plates with weight (crates, stacks, Milo) to open/hold gates | `LVL-01-03` | Competence; cause→effect with a held state; Heuristic | "Heavy crates hold mechanisms in place" |
| `MECH-005` | Rotate & symbol seals | Turns rotatable crates so their symbol faces a matching Memory Seal | `LVL-01-04` | Competence; orientation insight; Heuristic | The "rotate" verb and the father's necklace symbol |
| `MECH-006` | Undo & Restart comfort | Undoes freely; restarts room | `LVL-01-01` (taught 01-05) | Autonomy; no shame; Heuristic | Keeps push puzzles calm and forgiving; no dead-end frustration |
| `MECH-007` | Wind crate | Rotates a Wind crate to aim its stream; wind carries small crates along | `LVL-02-01` | Competence; indirect causation; Heuristic | First "environmental property" crate |
| `MECH-008` | Memory Crate & inner worlds | Opens a Memory Crate; enters the miniature world; solves it to open a hidden route | `LVL-02-02` | Relatedness, Curiosity, Competence; Limited (narrative transportation) | The twist: "every crate contains a forgotten world" |
| `MECH-009` | Water crate & float bridges | Keeps a Water crate resting near floats to raise bridges | `LVL-02-03` | Competence; spatial radius insight; Heuristic | Second special crate; Ocean Crate theme |
| `MECH-010` | Light crate & light-gates | Brings a Light crate within reach of shadow gates | `LVL-02-04` | Competence; Heuristic | Third special crate; light vs shadow |
| `MECH-011` | Gravity crate & hover zones | Pushes the floating Gravity crate; crosses hover cells; hovers crates in mid-air | `LVL-03-01` | Competence; creative transport; Heuristic | Fourth special crate; lets crates be placed in mid-air |
| `MECH-012` | Multi-crate interdependence | Moves one crate to enable another (hold a gate, keep a seal, carry a bridge) | `LVL-03-02` | Competence; planning; Heuristic | "Moving one crate may change the entire puzzle" |
| `MECH-013` | Deliberate separation discovery | Reads the arrangement evidence: symbol-locked doors and the Arrangement Map world | `LVL-03-03`, `LVL-03-04` | Curiosity; mystery; Heuristic | Chapter 3 reveal: the crates were separated on purpose |
| `MECH-014` | Weight stacking totals | Combines crates (and Milo on top) to reach plate thresholds | `LVL-03-02` | Competence; arithmetic insight; Heuristic | Deeper use of weight beyond "one heavy crate" |
| `MECH-015` | Hidden route & Memory Shard | Solving an inner world reveals the outer hidden route and shard | `LVL-02-02` | Relatedness, Curiosity; Limited | Connects inside and outside puzzles |
| `MECH-016` | Sight overlay & Lark hints | Holds Sight to preview rules; asks Lark for hint tiers | all rooms | Autonomy support; no shame; Limited / Heuristic | Ensures no dead ends and respects pace |
| `MECH-017` | Restoration & Memory Ledger | Restores rooms permanently; collects memories (`MEM-*`), beats, shards | `LVL-01-01` | Relatedness, Curiosity, Ownership; Limited / Heuristic | The "why": rebuilding a forgotten world and remembering its people |
| `MECH-018` | All-crate expert combination | Solves the unfinished world with wind, water, light, gravity, weights and seals together | `LVL-04-05` | Competence; mastery; Heuristic | Expert room before the finale |
| `MECH-019` | The Empty Crate becomes the Last Crate | Places the key-symbol Empty Crate as the final arrangement; ending | `LVL-04-06` | Relatedness, closure; Limited | Pays off the intro crate, the necklace and the father's story |

---

## 10. Prototype acceptance criteria (Gate 4)

The smallest prototype is one wide room P1 "The Dusty Shelf" plus one memory-restoration moment (`profile.md` §Smallest prototype; protocol in `test-notes.md` §5). It passes when, in a moderated 5-player playtest with target players (13+, puzzle/adventure):

- ≥ 4 of 5 understand the goal of the room unaided (observation, no prompting);
- ≥ 4 of 5 want to play the next room;
- median enjoyment ≥ 4/5 and median perceived fairness ≥ 4/5;
- **restoration comprehension:** ≥ 4 of 5 explain unprompted that their crate arrangement rebuilt the room / revealed its memory;
- zero crashes and zero P0 blockers; input-to-feedback ≤ 100 ms observed/measured on the minimum target device class.

Outcome recorded at Gate 4 as `HOLD — awaiting prototype test results` (OQ-012) until a real test is run; see `test-notes.md` §5 and `PROGRESS.md`.

---

**Compliance note:** rule numbers and step order live in `simulation.md`; reward sequencing in `reward-map.md`; screens/controls layout in `screens-and-ui.md`; measurable accessibility rules in `accessibility-localization.md`. All 13 controls, 22 objects, 15 states, 16 tutorial prompts and 19 mechanics are registered in `registers/id-registry.md` and traced in `registers/traceability.csv`. No mechanic requires payment, luck or time pressure.
