# GAME-DESIGN — Crate Master — The Architect of Lost Worlds

## 0. Document control

| Field | Value |
|---|---|
| Game | Crate Master — The Architect of Lost Worlds |
| Slug / repository | `crate-master` · `https://github.com/WaterWheelSite/crate-master` (private) · local `C:\Work\crate-master` |
| Package version | **1.0.0** (Standard preset, ASM-001) · 2026-12-22 |
| Output root | `C:\Work\crate-master\.docs\gameplan\` |
| Status | Gates 1, 2, 3, 5 **complete**; Gate 4 = **HOLD — awaiting prototype test results** (`OQ-012`, DEC-014); Gate 6 = **HOLD — verification pending** (DEC-015) |
| Registers | `registers/requirements.md` (26), `assumptions.md` (16 — Confirmed by user 2026-12-22, DEC-022), `decision-log.md` (22), `open-questions.md` (12: `OQ-001`..`OQ-011` resolved by DEC-022, `OQ-012` open/HOLD), `risk-register.md` (16: 15 open, `RSK-015` closed by DEC-022), `policy-register.md` (10 · URLs checked 2026-12-22 HTTP 200), `id-registry.md`, `traceability.csv` (327 rows) |
| Mode | One-go mode per user instruction ("proceed until the design and implementing plan is generated"); Checkpoints 1–3 delivered in one response |
| Master document rule | This file is the complete single master summary rebuilt after every gate/batch. Rule numbers, text and full tables are owned by the section files it references. |
| Evidence honesty | No Unity build exists. Design-QA on 2026-12-22 used a reference implementation of `simulation.md` (9 sample rooms: terrain/marker checks, BFS solver minima equal to expected, reference replay complete), JSON checks and URL reachability checks — these are **design-time checks, not build tests or playtests** (DEC-021). |

### Document map

`profile.md` · `module-activation.md` · `reuse-register.csv` · `mechanics.md` · `simulation.md` · `reward-map.md` · `ethics-audit.md` · `levels.md` (+ `data/rooms/LVL-01-01.json`, `LVL-04-06.json`) · `narrative.md` · `screens-and-ui.md` · `art-assets.md` · `animation-audio.md` · `analytics-privacy.md` · `technical-plan.md` · `accessibility-localization.md` · `test-notes.md` · `release-legal.md` · `asset-engine.md` · `deliverable-manifest.md` · `PROGRESS.md` · `registers/*`.

---

## 1. Executive summary

**Crate Master — The Architect of Lost Worlds** is a story-driven 2.5D side-scrolling crate-pushing puzzle adventure. You are **Milo**, a young travelling builder whose missing father left him a spiral-key necklace — and who finds an empty crate carrying the same symbol. Milo can push, stack, rotate and combine the ancient **Memory Crates** in which a vanished world was packed away piece by piece. Rebuilding each room's blueprint slots restores a dead place permanently; the special **Memory Crates** open into miniature living worlds Milo can step inside and arrange; and the story reveals the crates were deliberately separated — because his father, the Architect, packed the world away to save it from the grey erasure called **the Unmaking**, leaving the Empty Crate — the **Last Crate** — for Milo to rebuild the world gradually and remembered.

- **Core rule:** deterministic 250 ms **action-tick** crate grid (H = 9, W 16–40, 96 px cells): walk, single-crate push, bottom-up gravity and stacking, Jump/climb 1–2 cells, rotate rotatable symbol crates, pressure plates & linked gates, Memory Seals, light-gates, floating bridges (Water), wind streams, hover zones (Gravity), blueprint slots and slot-based completion. **No fail state, no timers, no lives**; free unlimited Undo and Restart; solver-verified rooms.
- **Core loop:** Read → Plan → Act (move/push/jump/rotate, free Undo) → Resolve (one action tick) → Consequence (slots fill, the place visibly rebuilds, memory revealed) → Next.
- **Content:** 4 chapters × 6 outer rooms (24) + 6 inner memory-world rooms = **30 room records**, 30 memories, 39 story beats, 4 named characters (Milo, Lark, Elias, the Unmaking), ending + epilogue.
- **Scope:** 18 screens, 146 asset IDs (144 prompt-backed + 2 OFL fonts), 127 animations, 60 base SFX / 84 outputs, 14 music tracks, 7 haptics, 30 consent-gated analytics events, 115 test cases.
- **Business model (ASM-003):** premium one-off; no ads, IAP, live ops or retention systems. Platforms (ASM-002): mobile landscape (Android/iOS) + desktop. Audience 13+ family-safe (ASM-004).

---

## 2. Game Profile (owner: `profile.md`)

- **Player fantasy:** Milo — a young travelling builder with his father's necklace and a gift for moving, stacking, turning and combining Memory Crates.
- **Player promise:** *"Some people build worlds with bricks. Milo rebuilds forgotten worlds with the things they left behind."*
- **Needs served:** Competence (crate physics, weights, symbols, special crates), Relatedness/restoration awe (dead rooms visibly rebuilt; miniature memory worlds; a father's story), Curiosity (the empty crate, the separated crates, the Unmaking). Needs intentionally not targeted: competitive/social comparison, FOMO/streaks, gambling-style rewards, spending-driven status, twitch reflex.
- **Thank You Test:** the player will be glad tomorrow because each room gave a calm, fair crate-arrangement puzzle with free Undo and no timers, rooms visibly rebuilt, memory worlds felt earned, and they could stop cleanly after any room with nothing to buy (`ethics-audit.md` ETH-028).
- **Classification (axes):** puzzle (primary) + adventure, narrative · level session grouped by chapter · 4 chapters of handcrafted rooms with 6 inner memory worlds · 2.5D · side-scrolling side view, horizontal follow, cinematic transitions · stylised atmospheric underground warehouse/vault art, 3D-styled Milo, wooden and magical crates, layered environments, miniature worlds, atmospheric lighting, cinematic transformations · hybrid pre-rendered 3D-styled sprites on layered 2D stage, VFX magic (ASM-015) · direct grid control (ASM-010) · character-led linear cinematic narrative with restoration-triggered memory vignettes and inner worlds · layered complexity · mobile landscape first + desktop secondary (ASM-002) · premium one-off (ASM-003) · small team, 12–16 weeks (ASM-014) · **Standard** preset (ASM-001).
- **Experience Hypothesis:** "For curious puzzle-adventure players aged 13+ who enjoy satisfying systems and atmospheric worlds, Crate Master — The Architect of Lost Worlds delivers the feeling of being a young builder who rebuilds a forgotten world crate by crate — pushing, stacking, rotating and arranging Memory Crates, and stepping inside miniature worlds — through weight, symbol, wind, water, light and gravity crate puzzles that visibly restore dead places and reveal a father's story, and succeeds if, in a prototype playtest with 5 target players, at least 4 of 5 understand the goal of each of the first two rooms unaided, at least 4 of 5 can explain without prompting that their crate arrangement visibly rebuilt the room (restoration comprehension), at least 4 of 5 want to play the next room, median enjoyment is at least 4/5 and median perceived fairness is at least 4/5, with zero crashes or P0 blockers."
- **Prototype (smallest useful):** one wide greybox room P1 "The Dusty Shelf" (~2 screens, 3–5 min) + one reconstruction/memory moment: medium, light and heavy crates, a 1-cell ledge, a pressure plate linked to a gate, a rotatable key crate and a Memory Seal, blueprint slots, free Undo, Sight, Lark hint, bloom and memory vignette (`test-notes.md` §5). **Gate 4 outcome: `HOLD — awaiting prototype test results` (OQ-012).**

---

## 3. Module Activation Report (owner: `module-activation.md`)

**19 ACTIVE / 4 NOT APPLICABLE / 0 BLOCKED.**

| Status | Modules |
|---|---|
| ACTIVE (19) | Profile · Mechanics & interaction · UI & screens · Player experience · Prototype & validation · Reuse audit · Technical architecture · Art & asset pipeline · QA & playtesting · Accessibility & localization · Ethics · Game feel & reward · Level & content design · Narrative & world · **Simulation & systems (crate grid)** · Animation & audio · Analytics & privacy · Release & legal · Asset prompts |
| NOT APPLICABLE (4) | **Progression & economy** — no currency/upgrades/shop in brief; linear unlock in `levels.md`; restored rooms, memories and shards are narrative/world state (ASM-016) · **AI & procedural** — 30 handcrafted room records; the Unmaking is authored story content, not an adaptive opponent · **Monetization & live ops** — premium one-off (ASM-003; OQ-002) · **Retention** — story-driven premium adventure; no daily loop/streaks/notifications |

Gate 2–3 update: `plumber-master` inspected and rejected as a gameplay base (DEC-006); reuse changed no module status. Open items that could change activation: OQ-002, OQ-001, OQ-010.

---

## 4. Narrative and world (owner: `narrative.md`)

**Premise:** in the world of Amble, people began to lose their memories — and with them, the places they built. The architect **Elias** built **Memory Crates** that hold a piece of the world safe from forgetting; he packed the world away and scattered the crates, and the world stopped: dust, crates and the slow grey **Unmaking** remained. Milo, a young travelling builder with his father's spiral-key necklace, finds an **empty crate** with the same symbol; it hums awake. He can move, push, stack, rotate and combine the crates, restore lost places, and step inside the **Memory Crates' living miniature worlds**. **The mystery:** the crates were deliberately separated and symbol-locked **so that the Unmaking could not finish the erasure of a world reassembled all at once** (Chapter 3: the Arrangement Ledger and the Map Room world). **The truth (Chapter 4):** Milo's father was **Elias, the Architect**, who packed the world away to save it from the Unmaking and left the Empty Crate — the **Last Crate** — for Milo to rebuild the world gradually, remembered by those who live in it. The Unmaking is a soft grey force of forgetting, never a monster, held back by remembering — never fought. Ending: the world is reopened crate by crate, districts relight, memory figures wave, the Unmaking stays quiet at the horizon; Elias's sentence completes: "Some people build worlds with bricks. Milo rebuilds forgotten worlds with the things they left behind."

**Cast (`CH-01`..`CH-04`):**

| ID | Character | Want | Limitation | Change |
|---|---|---|---|---|
| `CH-01` | **Milo** — young travelling builder; carries the spiral-key necklace | Find his missing father and understand the necklace; rebuild the world | Doubts he is a "real" builder; wants to put everything back the way it was | Becomes the Architect's son who rebuilds the world gradually and remembered |
| `CH-02` | **Lark** — carved wooden bird companion; hint/tutorial voice | Help Milo rebuild; see the world lit again | Speaks in chirps and half-remembered rhymes; hides that Elias carved it for Milo | Delivers Elias's last message at the ending; stays on Milo's shoulder |
| `CH-03` | **Elias, the Architect** — Milo's father; memory figure | Save the world from the Unmaking; keep Milo safe | Packed the whole world away in secret and hid the key with Milo instead of telling him | Admits the world must be rebuilt, not boxed; trusts Milo to finish the Unfinished World |
| `CH-04` | **The Unmaking** — presence/force; quiet grey forgetting | Finish what is forgotten — not evil | Drawn to complete unremembered places | Revealed as held back by remembering; outpaced, not destroyed |

**Chapters:** 1 The Forgotten Warehouse (first magics: push, stack, plates, seals; finds the Empty Crate); 2 Worlds in Boxes (wind; Village Crate, Ocean Crate, Light, Giant's Crate; "Separated, so it cannot be found whole"); 3 The Great Arrangement (Gravity crate, multi-crate vaults, the Map Room world proving the deliberate separation; vault door signed "E."); 4 The Last Crate (Childhood Crate, Keeper's Bench, Unfinished World, Last Crate finale + Home inner world; ending + epilogue). **Memories** `MEM-001..024` (outer) and `MEM-101..106` (inner) — 30 fragments with narration in `narrative.md` §4. **Beats** `STB-001..039` in `narrative.md` §5. No voice-over (ASM-012); all narration on-screen text.

---

## 5. Core mechanics and simulation (owners: `mechanics.md`, `simulation.md`, `reward-map.md`)

### 5.1 Board, action tick, cells

- One side-view gameplay plane; `H = 9` rows, `W = 16..40` columns (1–3 screens), 96 px cells; **action tick = 250 ms**; time advances only on player actions; cells written `[col, row]`.
- **Terrain (`CT-01..CT-08`):** `#` solid, `.` air, `_` pressure plate, `G` linked gate, `M` Memory Seal, `L` light-gate, `~` float cell, `1`–`4` blueprint slots. Crates and Milo are object lists (weights 1/2/3; symbols key/feather/wave/sun/leaf; special crates wind/water/light/gravity; Memory Crate pedestal). Limits: crates ≤ 5, slots 1–4, special crates ≤ 4 per room (ASM-009).

### 5.2 Rules the player experiences (exact rules `simulation.md` SIM-R01..R21)

- **Move & push (SIM-R03):** Left/Right; push a single crate one cell when grounded and the cell beyond is free (no chain push, no pull); pushing into air is allowed and gravity drops the crate; invalid actions are bumps that still advance the tick.
- **Jump/climb (SIM-R04):** jumps 1–2 cells onto the blocked cell Milo faces (crate or wall); requires grounded or hovering.
- **Rotate (SIM-R05):** turns the first rotatable adjacent crate clockwise (order facing → above → below → behind).
- **Gravity & stacking (SIM-R06/R07):** bottom-up 1 cell/tick; crates/Milo support each other; hovering cells exempt; weights 1/2/3, Milo = 1.
- **Plates & gates (SIM-R08/R09):** plate weight = contiguous crate stack above + Milo on top; pressed when ≥ threshold; linked gates open while all linked plates are pressed.
- **Memory Seals (SIM-R10):** open while the crate on the port side carries the matching symbol facing the seal.
- **Light (SIM-R11):** light-gates open within Manhattan 2 of a Light crate.
- **Water (SIM-R12):** floats raise (solid) within Manhattan 10 of a resting Water crate.
- **Wind (SIM-R14):** stream along the Wind crate's facing pushes the first weight-1 crate one cell/tick if free; medium/heavy/Milo/walls stop it.
- **Gravity crate (SIM-R13):** floats in place; hover cells within Manhattan 2 — crates don't fall there, Milo doesn't fall and can move/jump there.
- **Slots & completion (SIM-R15):** a slot is satisfied when its required crate occupies it at tick end (after gravity and wind); all slots = room complete. **No fail state.** **Inner memory rooms (SIM-R21):** outer completion opens the Memory Crate gateway; inner completion awards the Memory Shard and reveals the hidden route.

### 5.3 Action tick (exact order, `simulation.md` §4)

```text
1 Derive: solid/air, gates, seals, light-gates, floats, hover, plate weights
2 Apply action: L/R walk·push·bump | J jump/climb | T rotate
3 Derive
4 Gravity: bottom-up rows; each entity drops 1 cell if air below, free, not hovering
5 Derive
6 Wind: each Wind crate in ID order; optional single weight-1 push
7 Derive; tick := tick + 1; complete := all slots satisfied
```

Undo restores the previous `SimState` without advancing the tick; Restart resets to tick 0 (SIM-R16). Determinism: integer/enum rules, fixed orders, no RNG, state key = canonical Milo+crates (SIM-R19).

### 5.4 Controls (`CTRL-01..13`)

`CTRL-01` select/focus & inspect · `CTRL-02`/03 move left/right · `CTRL-04` jump/climb · `CTRL-05` push (walk into crate) · `CTRL-06` rotate adjacent rotatable crate (`R`) · `CTRL-07` Undo (`Z`) · `CTRL-08` Restart · `CTRL-09` Sight overlay (hold `Shift`/sticky) · `CTRL-10` Lark hint (`H`) · `CTRL-11` advance/skip story card · `CTRL-12` Pause (`Esc`) · `CTRL-13` pan camera (drag / `Q`,`E`). Touch uses an on-screen control pad (≥ 120 px buttons); no precision tapping of cells is required.

### 5.5 State machine (`SYS-001`..`SYS-015`)

`SYS-001` BOOT → `SYS-002` MENU → `SYS-003` MAP ⇄ `SYS-004` LEDGER; MAP → `SYS-005` ROOM_LOAD → (`SYS-013` chapter intro) → `SYS-006` ACTIVE → `SYS-007` RESOLVING (≤ 250 ms tick animation, buffer ≤ 2) → `SYS-006`; ACTIVE → `SYS-008` PAUSED; ACTIVE (outer complete with inner) → `SYS-009` MEMORY_GATEWAY → inner ROOM_LOAD or back; ACTIVE (all slots) → `SYS-010` RESTORING → `SYS-011` STORY_CARD → `SYS-012` ROOM_COMPLETE → Next/Map/Replay or `SYS-013` CHAPTER_CARD; `SYS-014` OVERLAY; `SYS-015` ERROR. There is no FAILED state.

### 5.6 Objects (`OBJ-001..022`) and mechanics (`MECH-001..019`)

- **Objects:** terrain (001), plate (002), gate (003), seal (004), light-gate (005), float (006), slot (007), small/medium/large crates (008–010), symbol faces (011/020), Empty/Key crate (012), Wind crate (013), Water crate (014), Light crate (015), Gravity crate (016), Memory Crate (017), Milo (018), Lark (019), blueprint ghost (021), Memory Shard (022).
- **Mechanics & first appearance:** walk/push (001), slots/restoration (002), gravity/stacking/climb (003), plates/gates (004), rotate/seals (005), Undo/Restart (006) `LVL-01-01`..`01-04`; wind (007) `02-01`; Memory Crate/inner worlds (008) & hidden route/shard (015) `02-02`; water/floats (009) `02-03`; light (010) `02-04`; weight stacking totals (014) `02-05`; gravity crate/hover (011) `03-01`; multi-crate interdependence (012) `03-02`; separation discovery (013) `03-03/03-04`; Sight & hints (016) all rooms; restoration & Ledger (017) `01-01`; expert combination (018) `04-05`; Empty→Last Crate (019) `04-06`.

### 5.7 Undo, hints, stuck help, tutorial

- **Undo** free/unlimited; **Restart** tick 0 (confirm only if ticks > 0). No fail copy, no penalty.
- **Sight overlay** shows weights, plate links, seal symbols/ports, radii (light/water/hover), wind streams, float states, slot requirements.
- **Lark hints** 3 tiers from solver `NextStep(def, state)`: nudge → highlight → ghost preview of the next action; free, unlimited, re-planned from the current state.
- **Stuck detection:** when the solver proves the current state cannot reach completion, a gentle one-time bubble appears ("This one can't be finished from here — Undo a step or Restart."); never modal, no auto-undo.
- **Tutorial prompts `TUT-001..016`** (`mechanics.md` §6): contextual Lark bubbles; tutorial rooms `LVL-01-01`, `02-01`, `03-01` plus first-taught rooms.

---

## 6. Levels and content (owner: `levels.md`; data `data/rooms/*.json`)

- **Structure:** 4 chapters × 6 outer rooms = 24 outer (`LVL-01-01`..`LVL-04-06`) + 6 inner memory rooms (`LVL-02-02M`, `02-03M`, `02-05M`, `03-04M`, `04-03M`, `04-06M`) = **30 room records**.
- **Outer types:** Tutorial 3 · Standard 11 · Relief 3 · Story 2 · Finale 4 · Expert 1 · Inner memory 6 = 30.
- **Memory Crate rooms:** `LVL-02-02` (Village → `02-02M`), `02-03` (Ocean → `02-03M`), `02-05` (Giant's → `02-05M`), `03-04` (Arrangement Map → `03-04M`), `04-03` (Childhood → `04-03M`), `04-06` (Last Crate → `04-06M` Home). Outer solved → gateway `SCR-PLAY-05` → inner room solved → hidden route + Memory Shard → fully restored.
- **Mechanic introduction matrix** in `levels.md` §1.1; roster with crates/mechanisms/slots/memories/beats in `levels.md` §4; no mechanic combined in its introducing room.

| Ch | Rooms | Focus | New mechanics | Sample rooms |
|---|---|---|---|---|
| 1 — The Forgotten Warehouse | `LVL-01-01`..`01-06` | Push → stacking/climb → plates/gates → rotate/seals → combine; finds the Empty Crate | 001–006 | `01-01`, `01-02`, `01-03`, `01-04` |
| 2 — Worlds in Boxes | `LVL-02-01`..`02-06` + inner `02-02M`, `02-03M`, `02-05M` | Wind; Memory Crates (Village, Ocean, Giant's); Light; stacked weights; finale | 007–010, 014, 015 | `02-01`, `02-03M`, `02-04` |
| 3 — The Great Arrangement | `LVL-03-01`..`03-06` + inner `03-04M` | Gravity crate/hover; multi-crate vaults; separation evidence (Map Room world) | 011–013 | `03-01` |
| 4 — The Last Crate | `LVL-04-01`..`04-06` + inner `04-03M`, `04-06M` | All-crate combos; Childhood world; Unfinished World; Last Crate finale + Home world | 018, 019 | `04-06` |

**Sample verification (reference implementation of `simulation.md`, 2026-12-22 — design QA, not Unity build tests):**

| Sample | Type | W | Map check | `min_ticks` | BFS states | Reference path |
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

(R = move right, L = move left, J = jump, T = rotate.) All 9: terrain/marker checks OK; crates and Milo start on air-like distinct cells; BFS solver solved with `min_ticks` equal to `expected`; reference solutions replay to `complete`. The other 21 room records are roster-specified only (no fabricated JSON or solver results) and must be authored and solver-verified before Beta.

---

## 7. Reward map and game feel (owner: `reward-map.md`)

- **Colour-combo ladder (5 steps):** 1 Spark `#FFC857` (action tick) → 2 Glow `#FFB347` (crate lands/stacks, plate pressed, gate opens, float rises, light-gate opens, hover step, slot filled) → 3 Flare `#FFD166` (seal matches, Memory Crate opens gateway) → 4 Payoff `#FFE066` (room restored reconstruction bloom; local white only) → 5 Milestone `#5CE1E6` (memory card recorded, hidden route & shard, chapter ceremony, ending/epilogue). Every step pairs colour with shape/glyph, pitch (C-major pentatonic G4→A4→C5→D5→E5), haptic/non-haptic backup, and a reduced-motion alternative; no step 4–5 back-to-back; quiet dip 200 ms before major cues.
- **20 rows `DM-001`..`DM-020`:** actions (001–004), small successes (005, 006, 009–012), state chains (007, 013), indirect cause (008), assist/undo (014, 015), payoff (016), milestones (017–020). No reward tied to payment or chance; no fail or penalty moment.

---

## 8. Screens and UI (owner: `screens-and-ui.md`)

- **18 screens:** `SCR-BOOT-01`; `SCR-MENU-01` Main Menu, `SCR-MENU-02` World Map, `SCR-MENU-03` Memory Crate Ledger; `SCR-SYS-01` Pause, `SCR-SYS-02` Settings, `SCR-SYS-03` Privacy & Consent, `SCR-SYS-04` Credits & Licences, `SCR-SYS-05` Dialog, `SCR-SYS-06` How to Play; `SCR-PLAY-01` Pre-Room Card, `SCR-PLAY-02` Gameplay Room + HUD, `SCR-PLAY-03` Story/Memory Card, `SCR-PLAY-04` Restoration Complete, `SCR-PLAY-05` Memory Crate Gateway (enter/return), `SCR-PLAY-06` Hint Popup (Lark), `SCR-PLAY-07` Chapter/Ending Card; `SCR-TUT-01` Tutorial Coach. **No fail screen** (no fail state). N/A screens: shop/IAP, ad/offer, daily/streak/event, leaderboard/social, cloud-save conflict, login/account, parent gate, rate-us (MVP), cutscene player, photo mode, fail/retry overlay.
- **HUD (SCR-PLAY-02):** top-left room name + chapter/inner tag; top-centre slot checklist (required crate + pips + tick); top-right Pause, Sight, Lark hint, Undo, Restart; bottom control pad ◀ Jump Rotate ▶ (≥ 120 px) with small "Undo: push C2 left" status; in-world weight plates (dots + numerals) on every crate, plate weight/threshold readout (3/3), symbol faces on compass rings, Sight overlay (links, seals, radii, wind streams, hover cells, slot ghosts), stuck chip, tutorial bubbles.
- **Design system:** 1920×1080 landscape reference, safe-area root, 16:9–21:9 mobile + 4:3–21:9 desktop, 7-case layout matrix at 100 %/150 % text; colour tokens (deep walnut `#0B0704`/`#140F0B`/`#1E1914`, parchment `#F6EEDC`, amber `#FFC857`, brass `#C99B3E`, pine `#C98B5A`, leaf `#8FD16A`, teal `#2E8C7F`, cyan `#5CE1E6`, success `#6EDB8F`, warning `#FFB454`, error `#FF7A7A`, focus `#7FD8FF`); **weight & symbol kit** (weights 1/2/3 dot plates + numerals; key/feather/wave/sun/leaf glyphs + colour-blind hexes + patterns + pitch); mechanism icons; typography **Bitter** (display) + **Lexend** (body), OFL 1.1; 2.5D look system (top-left 45° light, bevels 6–10 px, 3-layer depth, E1–E3 shadows, 4 px `#0D0906` outline, gradients, pressed travel, parallax 0.15/0.4/0.8/1.2, consistency & accessibility guards); 18 components; UI inventory `AST-UI-001..056` + `AST-MAP-001..008`; Unity scene/prefab plan.
- **System rules:** 300 ms nav debounce / 150 ms action debounce; auto-pause + save on background; no dark patterns; consent equal buttons; toasts never block.

---

## 9. Art direction and assets (owner: `art-assets.md`)

- **Pillars & adjectives:** "dusty boxes, warm worlds", "handcrafted everything", "small builder, tall shelves", "worlds inside boxes", "rebuilt, not restored"; **handcrafted, dusty-warm, storybook, curious, luminous**.
- **Representation:** hybrid 2.5D — 3D-styled Milo, Lark, Elias echo, Unmaking presence, crates, mechanisms and props pre-rendered to sprites (3D runtime fields N/A); layered 2D backgrounds (far/mid/near/foreground per chapter); VFX glow, portals, blooms; dry↔rebuilt prop atlases per chapter.
- **Per-chapter look:** Ch1 Forgotten Warehouse (walnut + dust → lit lamps, neat stacks, plants in paint cans) · Ch2 Shelf Cathedral (rosewood + copper + world-crate lights) · Ch3 Vault of the Great Arrangement (bronze + steel + brass rings → turning gears, glowing symbol rings) · Ch4 Deepest Vault (umber + indigo + warm gold; pale grey Unmaking mist only at far horizon).
- **Asset register — 146 asset IDs:** `AST-UI-001`..`056` (56) · `AST-MAP-001`..`008` (8) · `AST-CHAR-001`..`004` (4) · `AST-ENV-001`..`030` (30) · `AST-OBJ-001`..`024` (24) · `AST-VFX-001`..`018` (18) · `AST-STORE-001`..`004` + captured `AST-STORE-011`..`016` · `AST-FONT-001/002` (Bitter, Lexend; OFL). **144 prompt-backed + 2 source-only fonts.**
- **Production rules:** fixed top-left 45° light; 3–4 px `#0D0906` outline; gameplay sprites 15–20 % lighter than mid background; backgrounds ≤ 35 % saturation; content exclusions; TEMP-ASSET placeholder mapping `test-notes.md` §5. Budgets: UI atlas ≤ 8 MB, Map ≤ 16 MB, per-chapter ENV ≤ 24 MB, OBJ+VFX ≤ 12 MB, CHAR sheets ≤ 10 MB; ASTC/BC7; 2× sprites.

---

## 10. Animation, audio and haptics (owner: `animation-audio.md`)

- **Animation — 127 `ANM-*` IDs:** `ANM-UI-001..028`, `ANM-MAP-001..008`, `ANM-OBJ-001..024`, `ANM-CHAR-001..016` (Milo 8, Lark 4, Elias 1, Unmaking 1, villagers 2), `ANM-VFX-001..018`, `ANM-PLAY-001..007` (reconstruction bloom, memory vignette, chapter ceremony, hidden-route reveal, ending, room intro, ending reveal), `ANM-TUT-001..006`, `ANM-AMB-001..016`, `ANM-CAM-001..004`.
- **Reduced motion (§2.11):** ambient loops off; camera instant; action animations static ring outlines; particles/blooms/portal swirls replaced by static badges/portals; memory vignettes cross-fade; ending static plates; no information lost.
- **Photosensitivity (§2.12):** ≤ 3 flashes/s; no full-screen white flash; local flashes ≤ 140 ms (single bloom ≤ 0.6 s); portal slow rotation alpha ≤ 0.8; memory luminance ≤ 0.5 Hz; ambient twinkle ≤ 3 %; verified by `TC-A11Y-005`.
- **Audio direction:** "sawdust, wood and a music box" — marimba, celesta/music box, plucked harp, felt piano, soft accordion pad, clarinet-like woodwinds, warm strings, soft horn, choir pad; tactile wood creaks, crate thuds, brass compass tinkles; no buzzers, no lyrics, no VO.
  - **SFX:** 60 base / **84 variant outputs** — UI 16/23, OBJ 20/31, CHAR 8/12, VFX 12/13, MAP 4/5.
  - **Music:** 14 tracks — `MUS-001` main theme; `MUS-002..009` chapter exploration + rebuilt layers; `MUS-010` memory theme; `MUS-011` story underscore; `MUS-012` room stinger; `MUS-013` chapter ceremony; `MUS-014` ending.
  - **Haptics:** `HAP-001..007`.
  - **Mix:** groups Master/Music/SFX/UI; music −16 ± 1 LUFS, SFX peak ≤ −3 dBFS; ducking −12 dB story / −6 dB pause; sound-off play fully covered.

---

## 11. Technical plan (owner: `technical-plan.md`)

- **Baseline:** Unity 6000.3 LTS, URP + 2D Renderer/2D Lights, IL2CPP, Input System behind `GAME-INPUT-01` (PMInput pattern reused), TextMeshPro, JSON rooms `room-schema/1`, Unity Test Framework, Git LFS, `unity-publishing-pipeline` `CONFIGURE`.
- **Architecture:** `Game.Domain` (pure `CrateSim`: `InitState`, `ApplyAction`, `Derive`, `StateKey`) · `Game.Application` (`RoomSession` state machine, undo stack, `ProgressService`, `HintService`, `StuckService`, `TutorialService`, `ConsentService`) · `Game.Infrastructure` · `Game.Presentation` · `Game.Content` · `Game.Tests`. **Action-tick driver:** each action resolves the sim immediately, enters `SYS-007` ≤ 250 ms while VFX interpolates, buffers ≤ 2 inputs; Undo/Restart/Pause/Sight/Hint never advance the tick.
- **Save (v1, local only):** `schema_version`, profile/tutorial flags, `rooms_completed[]`, `restored_rooms[]`, `outer_solved[]`, `inner_solved[]`, `shards[]`, `memories_collected[]`, `beats_seen[]`, `chapters_restored[]`, `ending_seen`, `epilogue_seen`, `current_room_id`, settings (incl. reduced motion, high contrast, colour preset, sticky Sight, show weights, text size), consent; atomic temp+replace + `save.bak`; ≤ 64 KB; corruption fallback; migration chain; save on completions/settings/pause; unfinished rooms restart tick 0.
- **Determinism:** integers/enums/IDs only; fixed orders; state key = canonical Milo+crates; 100-run determinism on 20 scenarios across 2 devices; solver replay of all 30 rooms; cosmetic RNG seeded separate.
- **Performance budgets (ASM):** 60 FPS target / 30 floor; low-end Android ≤ 90 draw calls, ≤ 500 MB working memory, ≤ 140 MB install, cold start ≤ 3.5 s, room load ≤ 0.8 s, action resolve ≤ 250 ms, restart ≤ 0.5 s, GC 0 B steady state, texture memory ≤ 180 MB in room, VFX particles ≤ 120 live on low tier (`vfx_quality=low`); 30-min soak. Worst-case rooms `LVL-04-06`, `04-05`, `03-06`.
- **Platforms:** Android AAB (minSdk 26; target current required API at build); iOS IPA (iOS 15+); Windows/macOS standalone; landscape lock; lifecycle pause/save/duck; `POL-001..010`.
- **Build/release:** CI steps (compile → EditMode rules/determinism/BFS solver replay of 30 rooms/validator/save/analytics → PlayMode smoke → content validation → asset validation/no TEMP-ASSET → build → size check); debug menu in dev builds with strip proof `TC-BLD-001`; rollback via staged rollout pause/hotfix.

---

## 12. Accessibility and localization (owner: `accessibility-localization.md`)

- **16 areas (`TC-A11Y-001..016`):** contrast 4.5:1/3:1; colour-blind modes + High-distinction preset; colour never sole carrier (weight plates with dots + numerals, 5 symbol glyphs + names, mechanism icons, Sight radii); sound-off complete; reduced motion exact list; text 100 %/150 %; screen-reader labels/announcements; keyboard-only play with visible focus; touch targets ≥ 96 px (pad buttons ≥ 120 px); haptics toggle; high contrast mode; photosensitivity ≤ 3 flashes/s, no full-screen white flash; captions always on (no VO); **turn-based calm** (no timer/fail, Pause freeze, free Undo); accessible tutorial; pause/exit without progress loss; settings completeness.
- **Localization:** English only at launch (ASM-013); all strings keyed (`mem.*`, `stb.*`, `tut.*`, `hint.*`, `room.*`, `ui.*`, `state.*`, `symbol.*`, `gateway.*`); fonts Bitter + Lexend (OFL 1.1); 30–40 % expansion allowance; RTL N/A at launch with readiness note; no baked text except logo lockup. **Status:** specified; measurement on build = HOLD.

---

## 13. Analytics and privacy (owner: `analytics-privacy.md`)

- **Principles:** consent first — analytics **default off**, no event before explicit choice; declining changes nothing; no personal data; random resettable `install_id` only; offline queue cap 200 with dedupe/backoff; abstract wrapper only; no PII in logs; warning signs get design fixes.
- **Events:** 30 — `ANL-001..030` (sessions, tutorial, room start/complete/quit, actions, undo, restart, Sight, rotate, special first use, stuck state, slot fill, memory gateway, hidden route, hints, settings, consent, errors, save failures, story skip/complete, map, chapter, ending). Ad/IAP/notification/fail events explicitly do not exist.
- **KPIs with design actions:** onboarding, first-room completion, per-room win rate/actions vs solver minimum, undo rate, restarts, stuck-state rate, hint reliance, Sight usage, bump share, rotate usage, special-crate first-use rate, abandon rate, Memory Crate entry rate, inner-world completion, story skip rate, chapter/full completion, session length, crash-free, save failures, Thank You Test.
- **Safeguards:** flags/kill switches (`tutorial_enabled`, `hint_tier3_enabled`, `stuck_bubble_enabled`, `vfx_quality`, `analytics_enabled`); A/B tests limited to clarity/presentation with guardrails.

---

## 14. QA, validation and gate outcomes (owner: `test-notes.md`; `ethics-audit.md`)

- **Test cases:** **115** — UI 14 · INP 4 · GP 20 · DAT 3 · TUT 4 · SAV 6 · PRG 4 · PLT 4 · ERR 4 · ANI 8 · AUD 12 · A11Y 16 · ANL 6 · ETH 4 · PRF 4 · BLD 2. P0 regression smoke list (12 cases) in `test-notes.md` §1.8. Not executed on a build (HOLD).
- **Playtest protocol:** Round 1 greybox prototype P1 "The Dusty Shelf" (5 target players, restoration comprehension ≥ 4/5); Round 2 vertical slice (Chapter 1 + first two rooms of Ch2, 5–8 players); tasks, measures, privacy, iteration rule.
- **Ethics audit:** 34 rows `ETH-001..034` covering `EQ-01`..`EQ-21` — all **PASS at design level**, 0 open FIX; feature-absent PASS rows for ads/IAP/notifications/retention/fail-purchase; Thank You Test PASS (to be validated in playtest). Build re-audit pending.
- **Gate 4 outcome: `HOLD — awaiting prototype test results`** — no prototype build or playtest exists; blocking item **OQ-012** (DEC-014).
- **Gate 6 outcome: `HOLD — verification pending`** — no build; required verification order (prototype → content production with solver validation → build QA suite → Round 2 playtest → ethics/policy re-audit → store assets → sign-off) in `test-notes.md` §6 (DEC-015).

---

## 15. Release, legal and production (owner: `release-legal.md`; `registers/policy-register.md`)

- **Policy register:** `POL-001`..`POL-010` — Google Play policies/target API/data safety/store listing, Apple review guidelines/app privacy/product page, IARC, ESRB, PEGI; URLs HTTP 200 checked 2026-12-22; next review 2027-03-22 and on submission day.
- **Store & copy:** title/subtitle, short & long descriptions (truthful per `ETH-033`), keywords; generated store art `AST-STORE-001..004` + `AST-UI-001` icon + 6 captured screenshots `AST-STORE-011..016` with truthful captions; publish checklist (`POL-007/008`).
- **Age rating & privacy:** 13+ family-safe, not child-directed; no gore/horror/violence; Unmaking soft grey mist; IARC questionnaire; privacy policy outline + data inventory (optional analytics only, 24-month retention); no ads/IAP disclosures; licence register `LIC-001..015` (Bitter, Lexend OFL; Unity packages; pipeline; project-owned art/audio; `LIC-015` org pattern reuse); IP clearance plan (trademark/similarity search before submission; `the-last-architect` and `monster-mayhem` noted as different org titles).
- **Production plan:** MVP scope; ordered cut list (never cutting free Undo/Restart, accessibility, consent, story); out-of-MVP; post-launch backlog; definition of done; roles; milestones M0–M5 over 12–16 weeks (ASM-014); WBS/cadence/change control; budget assumptions; build-start gate; risk summary (16 `RSK` rows); sign-off table (pending); soft-launch 2–4 weeks with go/no-go gates; launch checklist; 90-day post-launch plan; incident process.

---

## 16. Reuse and asset engine (owners: `reuse-register.csv`, `asset-engine.md`)

- **Reuse audit (26 rows):** `WaterWheelSite/plumber-master` — gameplay rejected (`REBUILD`, DEC-006); reused patterns: `PMInput` dual-backend pointer polling, `PMSfx` placeholder SFX (greybox only, excluded from release), ASCII grid-rows level layout; `unity-publishing-pipeline` = `CONFIGURE`; `game-dev-unity-skills` and sibling repos = reference only; all game systems and assets `NEW`.
- **Asset engine:** `asset-engine.md` — **258 prompt rows** (160 visual: 56 UI + 8 MAP + 4 CHAR + 16 ANM-CHAR sheets + 30 ENV + 24 OBJ + 18 VFX + 4 STORE; 84 SFX variants; 14 MUS), **111 procedural animation rows**, **2 font source-only rows**, **6 captured-screenshot rows**; every visual prompt repeats the 2.5D look tokens, weight & symbol kit, avoid list and acceptance check; audio prompts state duration, BPM/key, length, loop, instruments and avoids.
- **Coverage audit result:** Missing = **0**, Prompt check failures = **0**, no `TEMP-ASSET` remains in the pack — **PASS**.

---

## 17. Registers snapshot

- **Requirements (`registers/requirements.md`, 26 — Confirmed):** `REQ-001` deterministic crate sim · `002` move/push/position crates · `003` stacking & climb · `004` weight/plates/gates · `005` rotate & symbol seals · `006` special crates wind/water/light/gravity · `007` spatial planning · `008` world reconstruction & persistence · `009` no fail, free Undo/Restart, Pause · `010` 4 chapters order, 24 outer + 6 inner rooms · `011` every room story/restoration/memory/world role · `012` world evolves & hidden routes · `013` deliberate separation & father truth + ending · `014` teach before test · `015` free truthful hints · `016` Memory Crate Ledger & inner worlds · `017` colour never sole signal + colour-blind mode · `018` photosensitivity + reduced motion · `019` sound-off complete · `020` readable HUD, Pause freeze · `021` save/resume + corruption fallback · `022` performance budgets · `023` no ads/IAP/purchase prompts · `024` consent-gated PII-free analytics · `025` rooms validated + solvable; hints match solver; samples match doc · `026` fair transparent rules, no hidden state, no unrecoverable state.
- **Assumptions (`registers/assumptions.md`, 16 — Confirmed by user 2026-12-22, DEC-022):** `ASM-001` Standard · `002` mobile landscape + desktop · `003` premium one-off · `004` 13+ · `005` 30 room records (24 outer + 6 inner) · `006` 10–20 min sessions · `007` action-tick, no fail state, free Undo/Restart, Pause · `008` 250 ms action tick, H=9, W 16–40, 96 px, integer logic · `009` colour + glyph/pattern/numerals, ≤ 5 crates, ≤ 4 slots, ≤ 4 special crates · `010` direct grid control + Sight · `011` single ending + epilogue · `012` no VO · `013` English-only launch · `014` small team 12–16 weeks · `015` hybrid 3D-styled sprites on 2D stage + VFX · `016` no currency/upgrades.
- **Decisions (`registers/decision-log.md`, 22):** `DEC-001` Standard preset · `002` output root · `003` repo creation · `004` title/slug · `005` classification axes · `006` reuse audit · `007` crate rule model · `008` room schema + JSON samples · `009` content scope/counts · `010` accessibility kit + fonts · `011` presentation counts · `012` UI screens · `013` asset set + coverage · `014` Gate 4 HOLD · `015` Gate 6 HOLD · `016` policy register · `017` analytics design · `018` fresh cast/story · `019` technical baseline · `020` production approach · `021` design-QA evidence level · `022` user confirmed all assumed defaults (resolves OQ-001..OQ-011, closes RSK-015).
- **Open questions (`registers/open-questions.md`, 12):** `OQ-001`..`OQ-011` **Resolved by DEC-022 (user kept assumed defaults, 2026-12-22)**; `OQ-012` Gate 4 prototype result **Open (HOLD)**.
- **Risks (`registers/risk-register.md`, 16 — 15 open with mitigations active; `RSK-015` closed by DEC-022):** `RSK-001` stacked rules · `002` dead-end frustration · `003` restoration feels cosmetic · `004` art scope · `005` 2.5D readability · `006` crate-sim edge cases · `007` VFX performance · `008` accessibility · `009` Unmaking tone/father reads as abandonment · `010` touch precision · `011` puzzle tuning · `012` world-state/save bugs · `013` licence/IP · `014` inner↔outer linking complexity · `015` assumed platform/business model wrong · `016` title collision & sibling naming.
- **Policy (`registers/policy-register.md`, 10):** `POL-001`..`POL-010` — checked 2026-12-22.
- **Other:** `registers/id-registry.md` · `registers/traceability.csv` (327 rows) · `deliverable-manifest.md` (27 deliverables: 23 Written, 4 N/A).

---

## 18. Traceability (`registers/traceability.csv`)

- **327 rows:** requirement 26, screen 18, level 30, memory_fragment 30, story_beat 39, character 4, control 13, object 22, mechanic 19, tutorial_prompt 16, reward 20, analytics_event 30, policy 10, sim_rule 21, animation 9, audio 7, asset 8, ethics 3, data 2.
- Every requirement links to design section, system/component, asset/data and test IDs; every `TC-*` referenced exists in `test-notes.md`; every `REQ/LVL/MEM/STB/CH/SCR/ANL/POL/SIM-R/AST/ANM/SFX/MUS/OBJ/MECH/CTRL/TUT` ID resolves in its owning file and `id-registry.md`.
- Sample rooms carry `Specified (design-QA verified 2026-12-22)` — reference implementation passed, not a Unity build test.

## 19. Deliverable manifest summary (owner: `deliverable-manifest.md`)

**27 deliverables — 23 Written, 4 N/A (`DEL-013` economy, `DEL-015` AI/procedural, `DEL-018` monetization, `DEL-019` retention), 0 Blocked, 0 Planned.** Package files: 31 in `.docs/gameplan/` (21 top-level incl. `asset-engine.md` and `reuse-register.csv`, 8 registers, 2 room JSONs).

## 20. Final self-check

### 20.1 Gate status

| Gate | Status | Evidence |
|---|---|---|
| Gate 1 — Understand (Checkpoint 1) | **Complete** | `profile.md`, `module-activation.md`, registers, manifest (commit `3d04464`) |
| Gate 2 — Reuse audit | **Complete** | `reuse-register.csv` (26 rows); `plumber-master` scripts inspected and rejected for gameplay; 3 org patterns reused; evidence cited |
| Gate 3 — Design (Batches A–D) | **Complete** | All 19 active modules' files written; acceptance checklists checked in each; N/A modules recorded with reasons |
| Gate 5 — Production plan & traceability (Checkpoint 2) | **Complete** | `traceability.csv` 327 rows; `asset-engine.md` coverage PASS; manifest all Written/N/A |
| Gate 4 — Prototype result | **HOLD — awaiting prototype test results** | No prototype build/playtest; protocol & criteria in `test-notes.md` §5; `OQ-012`; DEC-014 |
| Gate 6 — Release readiness & handoff | **HOLD — verification pending** | No build; verification order in `test-notes.md` §6; DEC-015 |

### 20.2 "Done when" checklist (SKILL)

- [x] Game Profile, classification (separate axes), Needs Profile and falsifiable Experience Hypothesis.
- [x] Module Activation Report — every catalog module has a status and reason (19 ACTIVE / 4 N/A / 0 BLOCKED).
- [x] Reuse audit grounded in real inspection of org repos including `plumber-master` scripts; no invented components.
- [x] Every always-on and active-module deliverable written (Standard preset); N/A deliverables marked with reason.
- [x] `simulation.md` owns the rule numbers; other files reference rather than restate; sample rooms and JSON verified by a reference implementation (design QA disclosed).
- [x] Full ethics audit (34 rows, `EQ-01`..`EQ-21`, all PASS at design; Thank You Test).
- [x] Reward map (20 rows) with timing, intensity, needs/principles, reduced-motion versions.
- [x] 9 sample rooms (Standard 5–10) with maps, objects, solutions, BFS solver minima and traces; 2 machine-readable JSON samples.
- [x] Narrative: premise, cast, 4 chapters, 30 memories, 39 beats, ending + epilogue, mystery boxes, visible world changes.
- [x] Screens & UI: 18 screens, tokens, typography, layout matrix, components, 2.5D look, asset inventory.
- [x] Art, animation, audio & haptics specs with IDs; weight & symbol kit; reduced motion; photosensitivity limits.
- [x] Technical plan: baseline, architecture, action-tick driver, undo stack, save incl. restored rooms/inner flags/shards, determinism, budgets, platforms, CI/build.
- [x] Accessibility & localisation with measurable rules and test IDs; analytics & privacy with consent default-off and 30 events; release/legal with policy register (`POL-001..010`, URLs checked 2026-12-22), store copy, licence register (`LIC-001..015`), production plan, risk summary.
- [x] `test-notes.md` with 115 test cases, coverage map, playtest protocol, prototype protocol, honest Gate 4/6 HOLD.
- [x] `asset-engine.md` mandatory final: 258 prompt rows, coverage audit PASS (Missing 0), no `TEMP-ASSET` in the pack.
- [x] `registers/traceability.csv` (327 rows) — Standard traceability level; all IDs resolve.
- [x] `GAME-DESIGN.md` rebuilt (v1.0.0); `PROGRESS.md`, manifest and registers current; `id-registry.md` complete.
- [x] No fabricated PASS: Gate 4 and Gate 6 recorded `HOLD`; design-QA runs labelled as such.
- [x] Committed to `WaterWheelSite/crate-master` with the user's git identity only (no Claude attribution).

### 20.3 Open items summary

| Item | Owner | Needed by | Notes |
|---|---|---|---|
| ~~`OQ-001`..`OQ-011` confirm assumed defaults~~ — **Resolved 2026-12-22: user kept defaults (DEC-022)** | — | Done | Any later change request triggers affected sections + ethics/analytics/legal re-checks |
| `OQ-012` Gate 4 prototype build + Round 1 playtest (5 players) | User / team | Before content production scales | Protocol `test-notes.md` §4–§5; outcome PASS/REVISE/HOLD/CANCEL |
| 21 remaining room records authored as `room-schema/1` + solver-verified | Designer / programmer | Beta (M3) | Roster & constraints in `levels.md` §4 |
| Unity port reproducing reference-implementation results (`TC-GP-001`, `TC-DAT-002`) | Programmer | Vertical slice | Reference implementation is design QA only |
| Build QA suite 115 TCs, accessibility measurement, device profiling | QA / programmer | Beta / RC | `test-notes.md` §1, §6 |
| Round 2 playtest (vertical slice) | Team | M4 | `test-notes.md` §4 |
| Ethics re-audit on build + policy re-verify (`POL-001..010`) at submission | Producer / legal reviewer | Submission | Next review 2027-03-22 |
| Trademark / similarity search; privacy policy URL live; ratings submitted; store screenshots captured | Producer | Submission | `release-legal.md` §3, §5.6 |
| Legal/privacy, accessibility and producer sign-off | User / reviewers | Gate 6 re-assessment | Sign-off table pending |

*End of GAME-DESIGN.md v1.0.0 — Crate Master — The Architect of Lost Worlds.*
