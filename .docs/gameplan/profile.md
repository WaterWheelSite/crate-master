# Game Profile — Crate Master — The Architect of Lost Worlds

Schema: `schemas/game-profile.schema.json`
Profile version: 1.0 (Gate 1) · Date: 2026-12-22

## Identity
- Working title: **Crate Master — The Architect of Lost Worlds**
- One-line concept: A story-driven 2.5D side-scrolling crate-pushing puzzle adventure in which **Milo** — a young travelling builder who finds an empty crate carrying the same spiral-key symbol as the necklace his missing father left him — pushes, stacks, rotates and arranges magical **Memory Crates** to rebuild a forgotten world that was packed away piece by piece — including the miniature living worlds stored inside the special crates — and discovers why his father, the Architect, packed the world away to save it.
- Source material / reference: User brief "Crate Master — The Architect of Lost Worlds" (FACT-USER, 2026-12-22). No other source material supplied.
- Repository: `WaterWheelSite/crate-master` (private, created 2026-12-22; DEC-003). No pre-existing repo for this game existed in the organisation: 77 org repos checked (FACT-PROJECT); similarly named repos `monster-mayhem` (different block-sliding casual puzzle), `the-last-architect` (different title sharing the word "Architect"), `construction-builder`, `bridge-builder`, `gearbox-kingdom` and `number-shift` are other titles, not this game.
- Profile version: 1.0
- Status: profile (Gate 1 — delivered; superseded by v1.0.0 full package see `GAME-DESIGN.md`; Gate 1 file kept as record in git history)

## Experience

### Player Needs Profile (owner: `references/player-experience-principles.md`)
- Primary player types: **mastery seeker** (reading a room of crates — weights, stacks, plates, symbols, special crates — and finding the arrangement that clicks) and **builder / restorer** (arranging crates to rebuild broken structures and watching dead places come back alive).
- Secondary player types: **explorer** (what is inside each Memory Crate? why was the world packed away?) and **narrative-immersed / caring player** (a boy, his father's necklace, and memory worlds that hold his father's clues).
- Top three needs served:
  1. **Competence** — solving a room by understanding crate physics, weight, stacking, symbols and special crate properties (Research: self-determination; Heuristic: flow).
  2. **Relatedness / care + restoration awe** — rebuilding lost places and entering miniature living memory worlds that hold Milo's father's story (Limited/Heuristic: narrative transportation; Heuristic: ownership).
  3. **Curiosity** — the mystery of the empty crate's symbol, the separated crates, and why the world was packed away (Heuristic).
- Needs intentionally not targeted: competitive leaderboards/social comparison, FOMO or streak pressure, gambling-style variable rewards, spending-driven status, twitch reflex mastery.
- Why this player chooses this game: crate-pushing is the verb, but every correct arrangement **rebuilds a real place** — slot placements visibly restore structures, bridges and machines — and the most important crates open into **miniature worlds you can literally step inside and arrange**. It is rebuilding a forgotten world with the things its people left behind.
- Thank You Test sentence: *"The player will be glad tomorrow that they played because each room gave them a fair, calm crate-arrangement puzzle with a free Undo, whose solution visibly rebuilt a dead place, the miniature memory worlds felt earned and moving, and they could stop cleanly after any room with nothing to buy and nothing to hurry for."* (`ETH`, re-checked in `ethics-audit.md`)

### Core experience
- Player fantasy: you are **Milo** — a young travelling builder with his father's necklace and a gift for moving, stacking, turning and combining the ancient Memory Crates.
- Player promise: *"Some people build worlds with bricks. Milo rebuilds forgotten worlds with the things they left behind."*
- Core action: Read the room (crates, weights, ledges, slots, plates, gates, seals, special crates), then **walk, push, jump/climb, rotate** crates — and in Memory Crates **step into the miniature world inside** — until every blueprint slot is correctly filled and the room's lost place is rebuilt.
- Core rule (summary; authoritative model in `simulation.md`): deterministic action-per-tick grid simulation (250 ms per action tick, `H = 9`, `W = 16..40`, 96 px cells). Milo moves left/right on the grid, pushes one crate at a time, hops/climbs 1–2 cells onto adjacent crates or walls, and rotates rotatable symbol crates. Crates fall one cell per tick when unsupported and stack; heavier crates press pressure plates that open linked gates; rotatable symbol crates matching a Memory Seal's symbol and facing open the seal; **Wind** crates push light crates along their facing; **Water** crates raise floating bridge cells within a radius; **Light** crates open light-gates within a radius; **Gravity** crates create hover zones where crates float and Milo can walk on air. A room is restored when every blueprint slot holds its required crate. There is **no fail state** — Undo (free) and Restart are always available.
- Core loop: **Read** the room (crate weights, symbols, slots, mechanisms, special crates) → **Plan** the arrangement (which crate moves first, what gets stacked, what stays on a plate) → **Act** (walk, push, jump/climb, rotate; Undo free) → **Resolve** (one action tick: push, gravity, wind, plate/gate/seal/float/light evaluation) → **Consequence** (slots fill, mechanisms wake, the room visibly rebuilds; or Undo and try another arrangement) → **Next decision**. In Memory Crate rooms the loop repeats **inside** a miniature world, and solving it opens a hidden route in the real world.
- Win condition: Room — every blueprint slot is filled by its required crate at the end of an action tick. The room plays its reconstruction bloom and is restored permanently for the save. Memory-pair rooms: the outer room rebuilds, the Memory Crate opens (`SCR-PLAY-05`), Milo enters the inner memory room (`LVL-CC-RRM`); solving the inner room reveals the outer room's hidden route and records the room as fully restored. Chapter — all rooms restored plus the chapter closing beat. Game — the final Memory Crate (`LVL-04-06M`) is arranged, Milo learns his father's reason for packing the world away, the world's crates open one by one, and the ending + epilogue plays.
- Fail condition: **None.** There are no hazards, timers, lives or penalty states. A wrong arrangement simply does not fill the slots; the player uses **Undo** (free, unlimited, restores the previous state, not counted as a tick) or **Restart room** (tick 0, confirm only if ticks > 0). Lark hints (3 tiers, solver-backed) and a gentle "stuck" nudge (after 45 s idle or 2 consecutive Undos) help without shame.
- Session length (target): 10–20 minutes = 2–5 rooms plus one memory beat (ASM-006).
- Intended emotional / cognitive experience: dusty quiet curiosity → focused "arrangement" concentration → the "aha" when a stack, plate or symbol clicks and something opens → warmth and awe as a dead warehouse or miniature world comes alive → growing mystery about the empty crate's symbol → tender understanding and hope in Chapter 4 when Milo learns his father packed the world away to save it, and that it must be rebuilt by the people who remember it.
- Natural stopping point: the end of every restored room (Restoration Complete overlay, memory fragment saved to the Memory Crate Ledger, next room preview), the end of every inner memory room and the end of every chapter (memory beat).

## Classification (keep axes separate)

| Axis | Value | Source |
|---|---|---|
| Experience / genre (primary) | puzzle | FACT-USER ("Puzzle Adventure") |
| Secondary genre influences | adventure, narrative | FACT-USER ("Story-Driven", "Adventure") |
| Session model | level session, grouped into chapter sittings | ASM-006 |
| Content structure | 4 chapters containing handcrafted rooms (levels), including 6 inner memory-world rooms | FACT-USER (4 chapters); ASM-005 |
| Dimension | 2.5D | FACT-USER |
| Camera | side-scrolling side view; horizontal follow across multi-screen rooms, parallax staging, cinematic transitions | FACT-USER ("side-scrolling"); ASM-008 |
| Art style | stylised, atmospheric underground warehouse & vault world; 3D-styled expressive character; beautifully designed wooden and magical crates; layered environments; miniature worlds; atmospheric lighting; cinematic environmental transformations | FACT-USER |
| Asset representation | hybrid: 3D-styled pre-rendered Milo, crates, mechanisms and props as sprites on layered 2D side-view stage planes; magical glows/particles/portals via VFX | ASM-015 |
| Interaction model | direct grid manipulation: walk left/right, push crates, jump/climb (1–2 cells), rotate rotatable crates, Undo, Sight overlay, Lark hints | FACT-USER (move, push, rotate, stack, combine); ASM-010 (OQ-004) |
| Narrative model | character-led linear cinematic (chapter beats + memory vignettes revealed by restoration and by entering Memory Crates) | FACT-USER; ASM-011 |
| Complexity | layered (push & position → gravity, stacking & climbing → plates, gates & weight → rotate & symbol seals → special crates wind/water/light/gravity → inner memory worlds → multi-crate spatial planning & world reconstruction) | FACT-USER |
| Platform | mobile first (iOS + Android, landscape, touch); secondary desktop (Windows/macOS) mouse + keyboard | ASM-002 (OQ-001) |
| Input | touch; mouse + keyboard | ASM-002 |
| Business model | premium one-off purchase; no ads, no IAP, no live ops | ASM-003 (OQ-002) |
| Production scale | small (small team, 24 outer rooms + 6 inner memory rooms) | ASM-005, ASM-014 |
| Preset (Prototype / Standard / Full) | **Standard** | ASM-001 (OQ-003) |

## Audience and constraints
- Intended audience / age band: 13+ teen and adult puzzle-adventure players; content family-safe, reading age 11+ (ASM-004; OQ-008). Not designed for young children in this package.
- Age / safety considerations: abandoned warehouse/vault atmosphere, "forgotten memories" and "the Unmaking" (a grey erasure force) — tone must stay warm, mysterious and hopeful, never horror or gore; the Unmaking is a quiet force of forgetting held back by remembering and rebuilding, never fought. No fail state and free Undo keep frustration low. Photosensitivity from magical glows, blooms and portal effects is a P0 safety consideration (REQ-018). No purchases in-game under ASM-003.
- Accessibility needs: crate weights, symbols, plates, gates, seals and special-crate areas readable by colour-independent glyphs + numerals + patterns (colour never the only signal); **no timed pressure** (turn-based actions, no fail, free Undo); pause is always available (Pause menu); photosensitivity-safe flash limits; reduced-motion mode for blooms, portals, particles, parallax and memory transformations; full sound-off play (visual weight readouts, link lines, glyphs, text); text-size 150 %; ≥ 48 dp touch targets; high contrast; screen-reader labels on menus, HUD and the grid. Exact measurable rules owned by `accessibility-localization.md`.
- Team / skills: small team — 1 game designer, 1 Unity programmer, 1–2 artists (2.5D/3D stylised + VFX), contract composer/SFX (ASM-014; OQ-006).
- Time / budget constraints: 12–16 weeks to content-complete for Standard scope (ASM-014; OQ-006).
- Technical constraints: Unity (URP 2D Renderer/2.5D lighting); **deterministic action-tick crate-grid simulation** on one side-view gameplay plane (pure `Step(state, action)` function, BFS-solver-validated); rooms up to 3 screens wide with horizontal camera scroll; mobile memory/GPU budgets; save/resume including restored-room flags, inner-memory completion and Memory Ledger; all content data-driven and solvability-checked (ASM-008).
- Reuse opportunities: FACT-PROJECT — the `WaterWheelSite` organisation hosts `game-dev-unity-skills` (game-dev research/spec/skill copies) and `unity-publishing-pipeline` (build/release orchestrator); sibling game repos (`laser-escape`, `conveyor-jam`, `pipe-rescue` public; `number-shift` public; `gearbox-kingdom`, `monster-mayhem`, `the-last-architect` and others private) are design-package repos; **`WaterWheelSite/plumber-master` contains actual Unity C# scripts** (`PM_Core.cs`, `PM_Flow.cs`, `PM_Board.cs`, `PM_Plumber.cs`, `PM_Game.cs`, `PM_HowTo.cs` and `PM_Art.cs`) for a casual pipe-connect game and is inspected again in Gate 2 for reusable small patterns (pointer input abstraction, runtime placeholder audio, ASCII grid level-layout convention). No local project assets exist beyond this package.

## Experience Hypothesis
"For curious puzzle-adventure players aged 13+ who enjoy satisfying systems and atmospheric worlds, Crate Master — The Architect of Lost Worlds delivers the feeling of being a young builder who rebuilds a forgotten world crate by crate — pushing, stacking, rotating and arranging Memory Crates, and stepping inside miniature worlds — through weight, symbol, wind, water, light and gravity crate puzzles that visibly restore dead places and reveal a father's story, and succeeds if, in a prototype playtest with 5 target players, at least 4 of 5 understand the goal of each of the first two rooms unaided, at least 4 of 5 can explain without prompting that their crate arrangement visibly rebuilt the room (restoration comprehension), at least 4 of 5 want to play the next room, median enjoyment is at least 4/5 and median perceived fairness is at least 4/5, with zero crashes or P0 blockers."

## Risks and unknowns
- The one thing that must be fun: **the arrangement "click"** — reading a room's crates and weights, finding the order of pushes, stacks and rotations that makes plates press, seals match and slots fill, and seeing a dead place rebuild itself as the direct result of your arrangement. If the pushing feels like a chore (dead ends, backtracking), rules are muddy, or the rebuilding feels like a cutscene bolted on after a Sokoban puzzle, the game fails.
- Largest design risk: stacking crate verbs (push + gravity + stacking + climbing + plates + rotating seals + four special crates + inner worlds) into rules that overwhelm or make rooms trial-and-error; and dead-end frustration in a fail-free push puzzle (mitigated by free Undo, small rooms, solver-backed hints). (RSK-001..005)
- Largest technical risk: a deterministic multi-rule crate simulation (gravity, stacking weight, wind chains, hover zones, float radius, seals) that stays deterministic, BFS-solvable and performant with animated water/portal/bloom VFX on mobile. (RSK-006, RSK-007)
- Assumptions (`ASM`): ASM-001..ASM-016 (see `registers/assumptions.md`).
- Open questions (`OQ`): OQ-001..OQ-012 (see `registers/open-questions.md`).

Key assumptions summary:
- ASM-001 Standard preset · ASM-002 mobile landscape + desktop · ASM-003 premium one-off · ASM-004 audience 13+ · ASM-005 4 chapters × 6 outer rooms (24) + 6 inner memory-world rooms = 30 room records, 2–5 min each · ASM-006 session 10–20 min · ASM-007 deterministic action-tick rooms; **no fail state** (no hazards, no timers, no lives): wrong arrangements simply don't fill slots; Undo (free, unlimited, not a tick) and Restart room (tick 0) always available; Pause always available · ASM-008 fixed 250 ms action tick grid (H=9, W 16–40, 96 px cells), integer logic, pure `Step(state, action)`; rooms 1–3 screens wide · ASM-009 crate weights, symbols, mechanisms and special-crate areas coded by colour + glyph/pattern/numerals; ≤ 5 crates active per room, ≤ 4 blueprint slots per room, ≤ 4 special crates per room · ASM-010 direct grid control: Left/Right walk & push, Jump/climb, Rotate adjacent rotatable crate, Undo, Sight overlay, Lark hints, Restart · ASM-011 single authored ending + epilogue · ASM-012 no voice-over, Milo/Lark bubbles & chimes + on-screen text · ASM-013 English-only launch · ASM-014 small team, 12–16 weeks · ASM-015 hybrid 3D-styled pre-rendered sprites on layered 2.5D stage; magical glows/portals via VFX · ASM-016 no currency/upgrades/shop; Memory Crate Ledger / Memory Shards are narrative collection.

## Smallest prototype
- Smallest prototype that tests the fun and the two risks: a Unity 2.5D greybox vertical slice of **one wide room (P1 "The Dusty Shelf", ~2 screens, ~3–5 minutes) plus one miniature memory moment**, placeholder art (`TEMP-ASSET`):
  - **Room P1 "The Dusty Shelf":** a dusty warehouse shelf room with a slot to fill, a pushable medium crate, a light and a heavy crate, one pressure plate linked to a gate, a 1-cell ledge and one rotatable key-symbol crate in front of a Memory Seal. The player walks, pushes a crate (sees it slide and click), hops onto a crate, pushes the heavy crate onto the plate to open the gate, rotates the key crate to match the seal, and fills the blueprint slot; completing the room plays a short reconstruction bloom (shelf lamps light, crates settle into a rebuilt structure, palette warms) and a 2-line memory vignette; Undo, Restart and Lark hint are available throughout. Tests pushing, gravity/stacking/climbing, weight/plate/gate, rotate/seal, slot restoration, memory reveal, Undo and the restoration bloom.
  - Includes the full minimal flow: room load, pre-room card, gameplay with Undo/Restart/Sight/hint, Restoration Complete summary with memory fragment card, back to map, settings (reduced-motion/sound-off/text size).
- Success criteria (see `references/quality-gates-and-validation.md` Gate 4; all thresholds `ASM`):
  - ≥ 4 of 5 target players understand the goal of the room unaided (observation, not prompting).
  - ≥ 4 of 5 want to play the next room.
  - Median enjoyment ≥ 4/5; median perceived fairness ≥ 4/5.
  - ≥ 4 of 5 can explain, unprompted, that their crate arrangement rebuilt the room / revealed its memory (restoration comprehension — added criterion for this game).
  - Zero crashes, zero P0 blockers; input-to-feedback ≤ 100 ms observed/measured on the minimum target device class.
- Test method: moderated think-aloud playtest with 5 target players (13+, puzzle/adventure players), observation notes + 5-point enjoyment/fairness scale + short free-recall questions about the restoration and memory; participant consent, guardian consent for minors, no personal data stored (`test-notes.md`).
