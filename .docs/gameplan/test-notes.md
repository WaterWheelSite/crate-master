# QA, Test Cases and Playtesting — Crate Master — The Architect of Lost Worlds

Owner module: `modules/qa-and-playtesting.md`. Gate definitions, prototype pass thresholds, P0–P3 priority and release rules are owned by `references/quality-gates-and-validation.md`. Requirements: `registers/requirements.md`; traceability: `registers/traceability.csv`; preset rules: `references/classification-and-module-routing.md`; system rules: `simulation.md`.

Preset: **Standard**. Traceability level: core requirements (Gate 5). Simulators: **N/A — no economy and no ads exist (ASM-003)**.

Legend: Type `M` manual, `A` automated, `B` both. Platforms: `AND` Android, `iOS`, `DESK` Windows/macOS desktop. All TCs are **not yet executed on a build** — this document is the test design; Gate 4/6 outcomes are `HOLD` (see §6–§7). The reference implementation of `simulation.md` ran the sample-room checks in §1.3 on 2026-12-22 as design QA (results recorded in `levels.md` §5.1); those are **not** Unity build test results.

## 1. Test cases

### 1.1 UI, navigation and screens (`TC-UI-*`, 14)

| TC ID | REQ ID(s) | Entity IDs | Steps | Expected result | Type | Priority |
|---|---|---|---|---|---|---|
| `TC-UI-001` | REQ-010, REQ-020 | SCR-BOOT-01, SCR-MENU-01..03, SCR-SYS-01..06, SCR-PLAY-01..07, SCR-TUT-01 | Launch; visit every screen via its documented path (`screens-and-ui.md` §1); press Back from each | Every screen opens with specified layout, elements and states; Back closes top popup then parent; Android back in room opens Pause; Map→Card→Back→Ledger→Back returns to correct parent | B | P0 |
| `TC-UI-002` | REQ-012, REQ-021 | SCR-PLAY-02, SCR-PLAY-04, SCR-MENU-02 | Enter LVL-01-01; Pause → Back to Map (confirm); complete LVL-01-01; relaunch app | Leave confirm shown; room restarts tick 0 on re-entry; rebuilt room stays rebuilt and map node rebuilt after relaunch | M | P0 |
| `TC-UI-003` | REQ-009, REQ-013 | SCR-MENU-01/02, SCR-PLAY-04, SCR-SYS-01 | Rapidly double-tap every navigation button (Continue, node, Begin, Back, Pause, Next Room) 5× within 300 ms; also mash the action pad | Exactly one navigation per press burst; action inputs buffered ≤ 2 during resolve and never skipped/corrupted | M | P1 |
| `TC-UI-004` | REQ-020, REQ-021 | SCR-PLAY-02, SCR-SYS-01 | Background the app / Home / switch app mid-room; wait 30 s; return | Auto-pause (`SYS-008`), input frozen, state saved atomically, audio ducked; resume returns to exact state; input re-enabled after 150 ms | M | P0 |
| `TC-UI-005` | REQ-020 | SCR-SYS-05 | Press Android back / Esc in gameplay, in Pause, on Main Menu, on gateway overlay; dismiss dialogs with both choices | Gameplay → Pause; Pause → Resume; Main Menu → Exit confirm; gateway Back = "Not yet"; dialog default choice is the safe one | M | P1 |
| `TC-UI-006` | REQ-020, REQ-023 | SCR-SYS-01..05, SCR-PLAY-06 | Open Pause → Settings → Consent/How to Play; open hint popup; trigger storage dialog | Only topmost modal accepts input; focus trapped and restored on close; toasts never block input; only one dialog at a time | M | P1 |
| `TC-UI-007` | REQ-017..020, REQ-023 | SCR-SYS-02, SCR-SYS-03 | Change every setting; force-quit and relaunch; Reset defaults | Every change applies and persists; defaults documented (Music 70 %, SFX 85 %, Haptics on mobile/off desktop, Reduced motion off, High contrast off, Colour preset default, Sticky Sight off, Show weights ON, Text 100 %, Tutorials on) | M | P1 |
| `TC-UI-008` | REQ-017 | SCR-MENU-01..03, SCR-PLAY-01..07, SCR-SYS-01..06 | Measure every interactive bound (editor layout report) | All interactive elements ≥ 96 × 96 px at 1080p with ≥ 8 px gaps; control pad buttons ≥ 120 × 120 px; primary actions lower third | A | P1 |
| `TC-UI-009` | REQ-017, REQ-018 | All 18 screens | Capture every screen at 7 matrix cases (1920×1080, 2340×1080 notch, 2400×1080 punch-hole, 2520×1080, 2560×1600, 2048×1536, 1280×720) × text 100 % and 150 % | No overlap/clipping; actions reachable; safe-area respected; letterbox outside 16:9–21:9 uses `--bg-deep`; checklist rows and memory cards scroll | B | P1 |
| `TC-UI-010` | REQ-018 | SCR-MENU-01..03, SCR-SYS-01..06, SCR-PLAY-01..07 | Complete navigation and one full sample room using keyboard only | Logical focus order; visible `#7FD8FF` focus ring; no trap outside modals; every action reachable incl. move/jump/rotate/undo/restart/sight/hint; room solved keyboard-only | M | P1 |
| `TC-UI-011` | REQ-023, REQ-024 | SCR-SYS-03, SCR-MENU-01 | First launch: observe consent dialog; compare buttons; tap "Don't share"; relaunch; reopen from Settings; tap "Share usage data" | Two buttons identical size/component; dialog skippable; choice saved; declining leaves content identical; change in Settings works | M | P0 |
| `TC-UI-012` | REQ-016 | SCR-MENU-03 | Open Ledger before any completion; then with 3 memories + 1 inner world; select, Replay, switch to Beats tab, Back | Empty state shows 30 closed crates + line; locked entries show no spoilers; collected entries show vignette + title + lines; inner entries tagged "Inside the crate"; Replay quiet (no new collection events); Beats tab lists `STB-*` | M | P2 |
| `TC-UI-013` | REQ-010, REQ-011 | SCR-PLAY-04, SCR-PLAY-07 | Complete a room; complete a Memory Crate room fully; complete a chapter; finish LVL-04-06M; rewatch ending | Room Complete shows truthful facts (slots N/N, actions = ticks, undos, hints, memory/shard badges); chapter closing card after last room; ending shows once and is rewatchable | M | P1 |
| `TC-UI-014` | REQ-014 | SCR-SYS-06, SCR-TUT-01 | How to Play → enable tips again; enter LVL-01-01; finish tutorial | 6 pages show every mechanic glyph; prompts reappear; progress/memories unchanged; prompts stop again | M | P2 |

### 1.2 Input (`TC-INP-*`, 4)

| TC ID | REQ ID(s) | Entity IDs | Steps | Expected result | Type | Priority |
|---|---|---|---|---|---|---|
| `TC-INP-001` | REQ-002 | CTRL-02..06 | Tap ◀ ▶ Jump Rotate 5× rapidly each; hold a pad button 1 s; repeat with mouse and keyboard (←→ ↑ R) | Each press resolves exactly one action tick after 150 ms debounce; hold repeats one action per 150 ms after 400 ms; held button never fires two actions in one tick | M | P0 |
| `TC-INP-002` | REQ-002, REQ-015 | CTRL-07, CTRL-08, CTRL-10 | Tap Undo at tick 0 and after pushes; tap Restart with ticks > 0; tap Lark 3 times | Undo disabled at tick 0; Undo restores previous state (no tick advance); Restart asks confirm only when ticks > 0 then resets to tick 0; hint tiers cycle 1→3 | M | P0 |
| `TC-INP-003` | REQ-020 | CTRL-09, CTRL-12, CTRL-13 | Hold Sight during play and while paused; drag the background in a wide room; press Q/E; open Pause | Sight shows weights, links, radii, streams, hover cells without advancing a tick; sticky Sight persists; drag threshold 24 px never fires an action; pan clamped; Pause freezes input | M | P1 |
| `TC-INP-004` | REQ-020, REQ-015 | CTRL-01, CTRL-11 | Tap cells to inspect; press Space/Enter on a memory card; skip after 0.4 s; lock a map node tap | Inspect label reads crate/mechanism/slot; first skip reveals full text; card skip works after 0.4 s; locked node soft-shakes with toast | M | P1 |

### 1.3 Gameplay, simulation rules, levels and tutorial (`TC-GP-*` 20, `TC-DAT-*` 3, `TC-TUT-*` 4)

| TC ID | REQ ID(s) | Entities IDs | Steps | Expected result | Type | Priority |
|---|---|---|---|---|---|---|
| `TC-GP-001` | REQ-001, REQ-022 | GAME-SIM-01 | Run 100 replays each of 20 scenarios (9 sample rooms + synthetic stack-weight-with-Milo, wind chain, hover crate, float radius boundary, seal facing, push-into-air, chain-push rejection, bump, multi-fall column, gate-open support, light radius boundary) on ≥ 2 device classes | Identical tick count, state key sequence and completion tick on all 100 runs and across devices | A | P0 |
| `TC-GP-002` | REQ-002 | MECH-001, OBJ-008..010, SIM-R03 | Walk; push a crate; push into a crate backed by a wall; push into a second crate; push a crate off a ledge into air; bump into a wall | Single-cell push only; no chain push; pushed crate into air falls 1 cell/tick; wall/blocked/2nd-crate push = bump (tick advances, nothing moves); facing updates | A | P0 |
| `TC-GP-003` | REQ-003 | MECH-003, SIM-R04/R06/R07 | Jump facing a 1-high crate, a 2-crate stack, a 2-high wall, a 3-high stack, open air; walk off a ledge; stand on crates; crate on Milo's head | 1-cell climb onto blocked facing cell; 2-cell climb when up1 blocked and up2 air; 3-high fails (bump); jumps require grounded or hovering; walking off ledge falls 1 cell/tick; crates/Milo support each other | A | P0 |
| `TC-GP-004` | REQ-005 | MECH-005, SIM-R05 | Rotate adjacent rotatable crates; rotate with two adjacent (order facing→above→below→behind); rotate non-rotatable crates | Facing cycles N→E→S→W; first rotatable candidate in order turns; non-rotatable = bump | A | P0 |
| `TC-GP-005` | REQ-004 | MECH-004/014, SIM-R08/R09 | Place weight 1, 2, 3 and stacked crates and Milo on plates of thresholds 1–4; remove weight | Plate weight = contiguous crate stack above + Milo on top (1); pressed iff weight ≥ threshold; linked gate open iff all linked plates pressed; gate closes when weight leaves | A | P0 |
| `TC-GP-006` | REQ-005 | MECH-005, SIM-R10, OBJ-004 | Push/rotate a matching symbol crate to a seal's port side facing it; mismatch symbol; wrong facing; remove crate; hop over crate and drop through opened seal | Seal opens only when symbol matches and crate facing = opposite(port); closes otherwise; drop-through works (air above seal cell); no way to bypass seal over the top when wall is authored | A+B | P0 |
| `TC-GP-007` | REQ-006 | MECH-007, SIM-R14, OBJ-013 | Rotate wind crate; place small, medium, heavy crates, Milo and walls in stream; put two wind crates in line; bump to advance ticks | Wind pushes only weight-1 crate one cell per tick if next cell free; medium/heavy/Milo/wall/closed barrier stop stream; at most 1 crate per wind crate per tick; rotation takes effect same tick | A | P0 |
| `TC-GP-008` | REQ-006 | MECH-009, SIM-R12, OBJ-006/014 | Place resting Water crate at radius 9, 10, 11 from floats; place it mid-air/hovering; place on raised float cell | Floats at Manhattan ≤ 10 raise, 11 stays lowered; hovering/mid-air Water crate raises nothing; float under a resting Water crate raises and supports it; moving Water crate lowers out-of-range floats and crates on them fall | A | P0 |
| `TC-GP-009` | REQ-006 | MECH-010, SIM-R11, OBJ-005 | Place Light crate at Manhattan 2, 3 from light-gate; behind walls; moving through gate | Gate opens at ≤ 2, closed at 3; walls irrelevant (pure Manhattan); crate passing through gate cell keeps it open (distance 0) | A | P0 |
| `TC-GP-010` | REQ-006 | MECH-011, SIM-R13, OBJ-016 | Push Gravity crate over a pit; step Milo through hover cells; push a crate into hover air; leave hover radius | Gravity crate floats in own hover zone; hovered crates don't fall; hovered Milo doesn't fall and can move/jump; leaving radius falls; Manhattan 2 boundary exact | A | P0 |
| `TC-GP-011` | REQ-008 | MECH-002, SIM-R15, OBJ-007 | Occupy slot with required crate, wrong crate, two crates, crate falling off slot; complete last slot | Slot satisfied only when its required crate occupies the cell at tick end (after gravity and wind); wrong crate does not satisfy; room completes only when all slots satisfied | A | P0 |
| `TC-GP-012` | REQ-003, REQ-004, REQ-006 | SIM-R17/R18 | Multi-effect tick: push a crate off a ledge onto a plate (gate opens same tick), wind pushing a light crate into a slot, stacked column falling | Tick order fixed: derive → action → derive → gravity (bottom-up) → wind (ID order) → completion; completion evaluated after wind; derived state consistent | A | P0 |
| `TC-GP-013` | REQ-009 | MECH-006, CTRL-07, SYS-006/007 | Undo repeatedly after mixed actions (push, fall, rotate, gateway); undo at tick 0; undo after 50 actions | Each Undo restores exact previous SimState (positions, facings, tick) in ≤ 1 frame; free and unlimited; disabled at tick 0; stack cap 200 (ASM) behaviour verified | A+B | P0 |
| `TC-GP-014` | REQ-009 | CTRL-08, SCR-SYS-05 | Restart at tick 0; restart with ticks > 0; restart after inner-world return | Confirm only when ticks > 0; state resets to tick 0 initial; undo stack cleared; no penalty; restored other rooms unchanged | A+B | P0 |
| `TC-GP-015` | REQ-020 | CTRL-09, CTRL-12, SYS-008, SCR-PLAY-06 | Pause mid-room and attempt actions; open Sight, Hint, Settings, How to Play from Pause and from ACTIVE | Pause freezes input; tick counter unchanged across pause; Sight/hint/Settings/How-to-play never advance ticks; resume continues exact state | A+B | P0 |
| `TC-GP-016` | REQ-026, REQ-015 | StuckService, SCR-PLAY-02, SCR-PLAY-06 | Create a dead state on purpose (e.g., jam a heavy crate against a closed gate in a test room); wait for solver check; request hints from that state | Gentle one-time stuck bubble appears ("…can't be finished from here — Undo a step or Restart.") with Undo highlighted; never modal; hint tier 1 says Undo then next step; no false positive on a solvable state | A+B | P0 |
| `TC-GP-017` | REQ-015 | MECH-016, SCR-PLAY-06 | Tap Lark 3 times in LVL-01-03, 02-03M, 04-06; perform hinted action | Tier 1 names next action; tier 2 highlights next cells; tier 3 ghost-previews next action; free/unlimited/no timer; tier resets on room start | M | P0 |
| `TC-GP-018` | REQ-012, REQ-016 | SCR-PLAY-05, GAME-PROGRESS-01, ANM-PLAY-004 | Complete outer LVL-02-02 → gateway: choose "Not yet", re-open from map; then "Enter the memory"; solve inner; return | Deferral keeps gateway available; Enter loads inner room; inner complete plays hidden-route reveal + shard; outer shows fully restored; shard recorded once; replay skips inner if solved | A+B | P0 |
| `TC-GP-019` | REQ-025 | GAME-SOLVER-01, LVL-* (30 room records) | Run `Solve(def)` on every room in CI | `status = solved` for all 30; solver `min_ticks` equals authored `expected`; reference solution replays to `complete`; room limits valid; total EditMode suite < 20 s (ASM) | A | P0 |
| `TC-GP-020` | REQ-015, REQ-025 | GAME-SOLVER-01 | From mid-solution and erroneous states, call `NextStep(def, state)` and perform indicated action(s) until complete | Following tier-2 hints solves each sample room from its current state; hints remain valid after player mistakes (solver re-plans) | A | P0 |
| `TC-DAT-001` | REQ-025 | GAME-ROOM-01, data/rooms/*.json | Load JSON; corrupt fixtures: bad width, unknown symbol, slot marker mismatch, crate on solid, overlapping objects, gate with no plate, orphan inner_room, negative threshold | Valid rooms load; each corrupt fixture rejected with specific validation error and `ERR-ROOM-001` | A | P0 |
| `TC-DAT-002` | REQ-025 | LVL-01-01, 01-02, 01-03, 01-04, 02-01, 02-03M, 02-04, 03-01, 04-06 | Validate all 9 samples: terrain/marker checks, solver, reference replay | All map checks OK; solver values equal `levels.md` §5.1 table (8, 10, 16, 13, 7, 20, 12, 13, 31); replay completes at stated ticks | A | P0 |
| `TC-DAT-003` | REQ-011, REQ-012 | LVL-*, MEM-*, STB-*, TUT-* | Validate every room's `memory_id`, `story_beats`, `tutorial`, `inner_room` and every package ID against `id-registry.md` | All references resolve; 24 outer ↔ 24 memories, 6 inner ↔ 6 inner memories; 39 beats; 0 orphans; 0 duplicates | A | P0 |
| `TC-TUT-001` | REQ-014 | TUT-001..016, SCR-TUT-01, ANM-TUT-001..006 | Play tutorial and first-introduction rooms; observe prompts | Each prompt appears once at its trigger; never modal/blocking; fades after taught action or 12 s; replayable from How to Play; text matches `mechanics.md` §6 | M | P0 |
| `TC-TUT-002` | REQ-014 | TUT-001..015 | Enter each tutorial/first-taught room; follow prompt only | Mechanic learned with no other special crates active; room completable using only the taught mechanic | M | P0 |
| `TC-TUT-003` | REQ-014, REQ-015 | Rotate button, non-rotatable crates | Press Rotate beside a non-rotatable crate (water/light/gravity/plain) | Muted click + once-per-profile "That crate doesn't turn."; bump only, no error dialog | M | P2 |
| `TC-TUT-004` | REQ-014 | SCR-SYS-06 | Open How to Play; page through 6 pages at 150 % text | Each page shows its mechanics with the same glyphs as the HUD; readable/scrollable at 150 %; keyboard navigable | M | P2 |

### 1.4 Save, progress and lifecycle (`TC-SAV-*` 6, `TC-PRG-*` 4, `TC-PLT-*` 4, `TC-ERR-*` 4)

| TC ID | REQ ID(s) | Entity IDs | Steps | Expected result | Type | Priority |
|---|---|---|---|---|---|---|
| `TC-SAV-001` | REQ-021 | GAME-SAVE-01 | Force-kill app during a save write (fault-injection); relaunch | `save.tmp` ignored; previous save + backup intact; no partial state | A+M | P0 |
| `TC-SAV-002` | REQ-021 | GAME-SAVE-01 | Simulate storage full / IO error on save | Previous save and backup untouched; `SCR-SYS-05` storage message; game continues in memory; `ANL-023` if consented | A+M | P1 |
| `TC-SAV-003` | REQ-021 | GAME-SAVE-01 | Corrupt `save.json`; launch; then corrupt both main and backup | Main corrupt → backup restored; both corrupt → safe reset dialog, no crash, `ERR-SAVE-002` logged | A+M | P0 |
| `TC-SAV-004` | REQ-021 | GAME-SAVE-01 | Load v1 fixture save in v2 build; run migration | All fields mapped; new fields defaulted (`sticky_sight = false`); version bumped; round-trip | A | P1 |
| `TC-SAV-005` | REQ-021 | GAME-SAVE-01 | Trigger 20 rapid state changes; kill within 300 ms; relaunch | Debounced saves never corrupt; last completed atomic save loads with all rebuilt rooms, shards and memories | A+M | P1 |
| `TC-SAV-006` | REQ-021 | GAME-SAVE-01 | Background app mid-room; kill process; relaunch | Progress up to last completed room intact; in-progress room restarts tick 0; settings/consent intact | M | P1 |
| `TC-PRG-001` | REQ-010 | GAME-PROGRESS-01, SCR-MENU-02 | Try opening LVL-01-02..04-06; complete LVL-01-01; check map; complete chapter 1 | Locked rooms show lock + toast; LVL-01-02 unlocks after 01-01; sequential unlock; chapter 2 unlocked only after 01-06 + closing card | A+M | P0 |
| `TC-PRG-002` | REQ-008, REQ-012 | GAME-PROGRESS-01 | Rebuild LVL-01-01, 02-03 fully; relaunch; replay both | Rebuilt rooms load in rebuilt palette with rebuilt map nodes; replaying or restarting other rooms never resets rebuilt flags; chapter map rebuilds after chapter complete | M | P0 |
| `TC-PRG-003` | REQ-012, REQ-016 | GAME-PROGRESS-01, SCR-MENU-03 | Collect memories and shards; open Ledger; replay one; New Game confirm | `memories_collected` has one entry per restored memory; `shards` has one per solved inner world; replay doesn't duplicate; New Game double confirm resets all flags | M | P1 |
| `TC-PRG-004` | REQ-013 | GAME-PROGRESS-01 | Complete LVL-04-06M; relaunch | `ending_seen`, `epilogue_seen` saved; map shows Restored World; ending rewatchable | M | P1 |
| `TC-PLT-001` | REQ-022 | PlatformLifecycle, SYS-008 | Receive call/notification mid-room; return | Audio ducks/suspends/restores; game auto-pauses; no action passed during interruption | M | P1 |
| `TC-PLT-002` | REQ-022 | PlatformLifecycle | Android hardware back from room, Pause, overlays, Main Menu | Back rules per `TC-UI-005`; exit confirm on Main Menu | M | P1 |
| `TC-PLT-003` | REQ-022 | PlatformLifecycle | Trigger low-memory warning | Pools trimmed, non-current chapter assets unloaded, no crash or state loss; next room load recovers | M | P1 |
| `TC-PLT-004` | REQ-018, REQ-020 | PlatformLifecycle | Desktop: Alt-Tab mid-room; resize window; quit from menu | Focus loss → Pause + duck; resize re-runs CanvasScaler without clipping; quit confirm; no save loss | M | P1 |
| `TC-ERR-001` | REQ-021 | SCR-SYS-05, ErrorBus | Trigger each fault fixture (invalid room JSON, missing clip, missing UI target, storage full) | Friendly plain-language dialog with safe primary; no raw exception text; `ERR-*` logged sanitized; game remains navigable | A+M | P1 |
| `TC-ERR-002` | REQ-021 | ErrorBus | Scan log output files | No file paths, save blobs, personal data or stack traces in release logs | A | P2 |
| `TC-ERR-003` | REQ-021 | SCR-SYS-05 | Corrupt room file in staging; launch that room | Error dialog, previous screen reachable, `ERR-ROOM-001` recorded | A+M | P2 |
| `TC-ERR-004` | REQ-021 | ErrorBus | Storage-full retry then Continue | Retry writes save and closes dialog; Continue plays on with in-memory state; no data loss | M | P2 |

### 1.5 Animation, audio and haptics (`TC-ANI-*` 8, `TC-AUD-*` 12)

| TC ID | REQ ID(s) | Entity IDs | Steps | Expected result | Type | Priority |
|---|---|---|---|---|---|---|
| `TC-ANI-001` | REQ-018 | ANM-* (127 IDs) | Automated audit: every `ANM` ID in `animation-audio.md` has an implementation/user; every `DM` row's visual IDs exist; every `AST-VFX` has an `ANM-VFX` | Zero missing; zero orphan IDs; frame counts/sheet sizes match | A | P1 |
| `TC-ANI-002` | REQ-008 | ANM-PLAY-001/002, DM-016 | Complete LVL-01-01, 02-01, 03-01, 04-06 | Bloom plays 1800 ms with peak 600 ms; planks lift, lamps light, palette sweeps dusty→rebuilt; memory card after bloom; skippable after 0.8 s | M | P1 |
| `TC-ANI-003` | REQ-002, REQ-003 | ANM-OBJ-001..004, ANM-CHAR-001..005, DM-001..005 | Push, rotate, jump, land 10× rapidly | Animations start ≤ 100 ms, never desync from sim state; final pose matches state; no queued stale tween | M | P1 |
| `TC-ANI-004` | REQ-018, REQ-021 | ANM-CAM-001..004 | Enter wide rooms LVL-04-06, 02-03M; pan; trigger event nudge and memory push-in | Camera clamps to room with HUD margins; no gameplay cell hidden behind weights/checklist/pad; nudge ≤ 2 px; reduced motion → instant framing | M | P1 |
| `TC-ANI-005` | REQ-018 | ANM-AMB-001..016, animation-audio §2.11 | Toggle reduced motion; compare all ambient loops, transitions, sheets | Reduced motion disables ambient loops, camera motion, slow-mo, particles, sheet loops, portal swirl; static cues cover every state | M | P0 |
| `TC-ANI-006` | REQ-006, REQ-026 | ANM-OBJ-007/010..014, DM-007..011 | Trigger seal, wind, float, light-gate, hover events | Each mechanism visibly changes state with its named animation; no state change without a visible cue | M | P0 |
| `TC-ANI-007` | REQ-008, REQ-013 | ANM-PLAY-002/004/005, ANM-CHAR-013..016 | Play memory cards from each chapter + hidden-route reveal + ending | Figures fade in/loop gently; no horror; text readable; skip works after 0.4 s; Unmaking shown as soft grey band only | M | P1 |
| `TC-ANI-008` | REQ-018 | ANM-VFX-001..018 | Trigger each colour-combo step 1–5 | Particle counts/durations per `reward-map.md`; no step 4–5 back-to-back; step-4 white local only | M | P1 |
| `TC-AUD-001` | REQ-019 | SFX-* (60 base / 84 outputs), MUS-* (14), HAP-* (7) | Automated audit of `animation-audio.md` vs audio assets | Every SFX base + variant, MUS track/layer and HAP defined; zero missing; prompts in `asset-engine.md` | A | P0 |
| `TC-AUD-002` | REQ-019 | SFX-* | Trigger all SFX categories | Every SFX plays its specified sound; variants cycle; 2–4 % pitch variation; push scrape pitch scales with crate weight | M | P1 |
| `TC-AUD-003` | REQ-019 | MUS-* | Measure loudness on device | Music −16 ± 1 LUFS; SFX peak ≤ −3 dBFS; true peak ≤ −1 dBTP | M | P1 |
| `TC-AUD-004` | REQ-019 | MUS-002..009, MUS-010 | Enter dusty room, rebuild, enter rebuilt room; trigger memory | Exploration track plays with rebuilt layer crossfaded; memory ducks bed −12 dB and plays `MUS-010`; crossfade 600 ms | M | P1 |
| `TC-AUD-005` | REQ-019 | MUS-012..014, SFX-VFX-004/005 | Complete room/chapter/ending | Stinger/ceremony/ending play once; quiet dip 200 ms before DM-007/013/016/018/019/020; return to exploration track | M | P1 |
| `TC-AUD-006` | REQ-019 | Mixers | Set Music 0 %, SFX 100 %; SFX 0 %, Music 100 % | Independent; 0 % silent; no clipping at 100 % | M | P1 |
| `TC-AUD-007` | REQ-022 | AudioManager, PlatformLifecycle | Background app; call interruption; return | Audio suspends/ducks within 100 ms and restores; no stuck loops | M | P1 |
| `TC-AUD-008` | REQ-022 | GAME-AUDIO-01 | Trigger many cues at once; force missing-clip fixture | Voice pool capped at 16 with priority; oldest stolen; missing clip silent + `ERR-AUDIO-001`, no exception | A+M | P2 |
| `TC-AUD-009` | REQ-019 | HAP-001..007 | Trigger each DM with haptics ON vs OFF | Patterns match §3.3; toggle works and persists; no haptic-only info | M | P2 |
| `TC-AUD-010` | REQ-019 | SCR-PLAY-02, REQ-019 | Master volume 0 / device silent: complete LVL-01-01 and LVL-02-01 | All information readable: weight plates + numerals, slot checklist, stuck chip, undo state, Wind vane arrows, Sight stream | M | P0 |
| `TC-AUD-011` | REQ-019 | Low-end speaker | Play LVL-01-03 (thunk/gate), LVL-02-01 (wind) on low-end phone speaker | Cues audible on phone speaker (HPF 120 Hz applied to music/ambience); no distortion | M | P2 |
| `TC-AUD-012` | REQ-019 | SFX-VFX-007 | Play chapter 3/4 intro and ending | Unmaking hush neutral and gentle, never ominous/buzzer; matches ethics ETH-002 | M | P1 |

### 1.6 Accessibility and localization (`TC-A11Y-*`, 16)

| TC ID | REQ ID(s) | Entity IDs | Steps | Expected result | Type | Priority |
|---|---|---|---|---|---|---|
| `TC-A11Y-001` | REQ-017 | screens-and-ui §5 tokens | Automated contrast scan on every token pair and in-app text pair | Text ≥ 4.5:1 (large/essential ≥ 3:1); non-text controls ≥ 3:1; every element has a non-colour cue | A | P0 |
| `TC-A11Y-002` | REQ-017 | weight & symbol kit, mechanism icons | Protanopia/deuteranopia/tritanopia simulation on gameplay captures; toggle Colour preset | Weights, symbols, mechanisms, radii distinguishable by glyph/numeral/pattern in all simulations; High-distinction hexes used when toggled | A+M | P0 |
| `TC-A11Y-003` | REQ-017 | Gameplay screenshots | Greyscale conversion test of key frames (weights, symbols, plate/gate/seal/float states, slot) | Every state still distinguishable with colour removed | M | P1 |
| `TC-A11Y-004` | REQ-019 | sound-off variants | Sound off: complete tutorial + LVL-02-01 | All information available visually; no sound-only info | M | P0 |
| `TC-A11Y-005` | REQ-018 | ANM-VFX-*, ANM-PLAY-001/004/005 | Captured footage of LVL-04-06 bloom, portal swirl, hidden-route reveal, memory wash, ending; automated flash-rate analysis | ≤ 3 flashes/s everywhere; no full-screen white flash; local flashes ≤ 140 ms except single bloom ≤ 0.6 s | A | P0 |
| `TC-A11Y-006` | REQ-018 | reduced-motion list | Toggle reduced motion ON; play LVL-01-01, 03-01, 04-06, memory card | No camera motion, particles, portal swirl, slow-mo; static alternatives per §2.11; fully playable | M | P0 |
| `TC-A11Y-007` | REQ-017, REQ-020 | GAME-LOCALIZATION-01 | Pseudo-localization (expand 35 %, bracket glyphs) on all screens | No clipping/overlap; layouts adapt; missing-key fallback shows key + logs | A+M | P1 |
| `TC-A11Y-008` | REQ-017 | text size 150 % | Visit all 18 screens; memory cards; slot checklist; hint popup | No clipping; all actions reachable; scrollable panels scroll; tutorial bubbles readable | M | P0 |
| `TC-A11Y-009` | REQ-018 | String keys | Audit strings for baked text, hard-coded literals, plural keys | All player-facing strings from keys; no baked text except logo lockup; plurals via keys | A | P1 |
| `TC-A11Y-010` | REQ-017 | Screen reader labels | TalkBack/VoiceOver on: navigate menu, map, ledger, gameplay, settings, consent; push a crate; press plate; fill slot; trigger stuck | Every control announces label + role + state; cells expose crate/mechanism/slot descriptions; dynamic announcements for slots/stuck/restored | M | P1 |
| `TC-A11Y-011` | REQ-018, REQ-020 | Keyboard controls | Desktop: solve LVL-01-01 and LVL-03-01 keyboard-only; navigate all menus | All actions reachable; logical focus; visible focus ring; no trap outside modals; keyboard-only solve works | M | P1 |
| `TC-A11Y-012` | REQ-017, REQ-020 | Touch targets | Mobile: measure hit areas (editor report + touch test) | All targets ≥ 96 × 96 px; pad buttons ≥ 120 × 120 px; gaps ≥ 8 px; one-hand reach for primary actions | A+M | P1 |
| `TC-A11Y-013` | REQ-019 | Haptics toggle | Toggle haptics on/off | Independent toggle; no information lost without haptics | M | P2 |
| `TC-A11Y-014` | REQ-017 | High contrast toggle | Toggle high contrast; play one room, open map/menu | Outlines ≥ 4 px; panels flat; text contrast ≥ 7:1; states clearer | M | P1 |
| `TC-A11Y-015` | REQ-019 | Captions / text alternatives | Play all memories with sound off; inspect captions setting | All narration on-screen text with speaker names; captions always on (toggle disabled with note); every SFX has visual substitute | M | P1 |
| `TC-A11Y-016` | REQ-020, REQ-026 | Turn-based calm | Attempt to find any timer/hazard; play LVL-03-04 and 04-06 slowly; pause mid-resolve; undo repeatedly | No timer, countdown or fail state exists; time advances only on action; Pause freezes instantly; Undo always restores; stuck bubble non-blocking and never auto-undo | A+M | P0 |

### 1.7 Analytics, privacy and ethics (`TC-ANL-*` 6, `TC-ETH-*` 4)

| TC ID | REQ ID(s) | Entity IDs | Steps | Expected result | Type | Priority |
|---|---|---|---|---|---|---|
| `TC-ANL-001` | REQ-024 | GAME-ANALYTICS-01, GAME-CONSENT-01, SCR-SYS-03 | Fresh install, `RecordingAnalyticsAdapter`: play tutorial and a room without answering consent; then "Don't share" and play more | Zero events before choice; zero events after decline; game 100 % functional | A | P0 |
| `TC-ANL-002` | REQ-024 | ANL-001..030 | Consent granted; trigger every `ANL` event | Each fires once with required params and dedupe key; no unlisted events; snake_case names; version 1 | A | P1 |
| `TC-ANL-003` | REQ-024 | Consent withdrawal | Consent granted with queued events → withdraw in Settings | Queue deleted; no further events; `consent_changed` recorded locally | A+M | P0 |
| `TC-ANL-004` | REQ-024 | Offline queue | Consent granted, offline: generate 250 events; reconnect | Oldest capped to 200; batches ≤ 20 with backoff; duplicates discarded | A | P1 |
| `TC-ANL-005` | REQ-024 | PII audit | Inspect every event payload and log for PII fields | No names/emails/IDs beyond random `install_id`; no location/device model; no free text | A | P0 |
| `TC-ANL-006` | REQ-024 | ANL-008/010/016/017/018/025 | Consented run of LVL-03-01 and LVL-02-02M with one deliberate undo and one restart | `undo_used`, `restart_used`, `special_first_use`, `memory_hidden_route_revealed` params match sim ticks; `room_complete` actions = ticks | A | P1 |
| `TC-ETH-001` | REQ-009, REQ-023 | Ethics audit, release-legal | Review build against `ethics-audit.md` ETH-001..034: no ads/IAP/purchase prompts; undo/stuck copy; consent defaults; no dark patterns | All rows PASS on build; zero open FIX; any deviation blocks release | M | P0 |
| `TC-ETH-002` | REQ-009, REQ-023 | DM-014/015, SFX-VFX-007, SCR-PLAY-02 | Review undo/stuck flow, audio tone, copy | Gentle, blame-free copy; no purchase/ad element; Unmaking hush neutral | M | P0 |
| `TC-ETH-003` | REQ-009, REQ-026 | No-fail model | Review hazards/timers/fail states | None exist; free Undo/Restart verified; no RNG; solver proves rooms solvable | A+M | P0 |
| `TC-ETH-004` | REQ-018 | Story/art content | Review story, memories, art against ASM-004 tone rules | Family-safe; no gore/horror; the Unmaking is a soft grey mist, never a monster; father's choice framed lovingly; no IP misuse | M | P1 |

### 1.8 Performance, build and regression (`TC-PRF-*` 4, `TC-BLD-*` 2)

| TC ID | REQ ID(s) | Entity IDs | Steps | Expected result | Type | Priority |
|---|---|---|---|---|---|---|
| `TC-PRF-001` | REQ-022 | Budgets | Measure cold start → Menu, room load, action resolve, restart on minimum device | Cold start ≤ 3.5 s (low-end); room load ≤ 0.8 s; resolve ≤ 250 ms; restart ≤ 0.5 s | M | P0 |
| `TC-PRF-002` | REQ-022 | Budgets | Worst-case rooms LVL-04-06, 04-05, 03-06: profile FPS, draw calls, GC, memory, VFX particle counts on 5-device matrix | 60 FPS target, floor 30; draw calls ≤ 90 low-end; GC 0 B steady state; memory ≤ budget; `vfx_quality=low` path measured | M | P0 |
| `TC-PRF-003` | REQ-001, REQ-022 | Determinism on device | Replay 20 scenarios on low-end Android + desktop; compare state keys | Identical sequences across devices (with `TC-GP-001`) | A | P0 |
| `TC-PRF-004` | REQ-022 | Soak | 30-minute continuous play loop; 20-minute battery/thermal check | No leaks; FPS stable ≥ 55 (low tier ≥ 45); memory growth ≤ 10 %; throttling recorded | M | P1 |
| `TC-BLD-001` | REQ-022, REQ-023 | Cheats, TEMP-ASSET | Release IL2CPP build: scan metadata/strings for cheat symbols; scan assets for `TEMP-ASSET` | Cheat symbols absent; no `TEMP-ASSET` in release; cheat gesture disabled | A | P0 |
| `TC-BLD-002` | REQ-022 | ID/reference validation | Run ID/reference script over all package data, strings, assets, events | Zero missing references; all `STB/MEM/MUS/ANM/SFX/SCR/AST/ANL/TC` IDs resolve; release build hash recorded | A | P1 |

**P0 regression smoke list (run on every build, 12 cases):** Boot→Menu (`TC-UI-001`); Room card→ACTIVE→Complete (`TC-UI-002`); move/push + tick resolve (`TC-INP-001`, `TC-GP-002`); determinism (`TC-GP-001`); undo/restart (`TC-GP-013`, `TC-GP-014`); plate/gate (`TC-GP-005`); seal (`TC-GP-006`); wind (`TC-GP-007`); gravity hover (`TC-GP-010`); solver replay all rooms (`TC-GP-019`); save kill (`TC-SAV-001`); no events before consent (`TC-ANL-001`); cheats stripped + no `TEMP-ASSET` (`TC-BLD-001`).

## 2. Coverage map (Standard: core requirements + entity coverage)

| Area | TCs | Covered entities |
|---|---|---|
| UI / navigation / screens | `TC-UI-001`..`TC-UI-014` | All 18 `SCR-*` screens, overlays, back paths, debounce, layout matrix, ledger, room complete, gateway, chapter/ending |
| Input / controls | `TC-INP-001`..`TC-INP-004` | `CTRL-01`..`CTRL-13` |
| Gameplay rules / simulation | `TC-GP-001`..`TC-GP-020` | All 22 `OBJ-*`, `MECH-001`..`MECH-019`, cell rule tables, gravity, wind, water/floats, light, hover, plates, gates, seals, slots, undo/restart, pause, stuck detection, hints, gateway flow, solver |
| Content validation | `TC-DAT-001`..`TC-DAT-003`, `TC-GP-019` | All 30 room records, 9 samples, 24 outer + 6 inner memories, 39 `STB-*`, `CH-01..04`, `data/rooms/*.json` |
| Tutorial | `TC-TUT-001`..`TC-TUT-004` | `TUT-001`..`TUT-016`, `SCR-TUT-01`, `SCR-SYS-06` |
| Save / progress / lifecycle / errors | `TC-SAV-001`..`TC-SAV-006`, `TC-PRG-001`..`TC-PRG-004`, `TC-PLT-001`..`TC-PLT-004`, `TC-ERR-001`..`TC-ERR-004` | Save schema, migration, unlock order, outer/inner flags, shards, ledger, ending flag, `ERR-*` catalog, `ANL-023` |
| Animation | `TC-ANI-001`..`TC-ANI-008` | All 127 `ANM-*` IDs (audit in `TC-ANI-001`), 16 character sheets, colour combo, ambient, camera, reduced motion |
| Audio / haptics | `TC-AUD-001`..`TC-AUD-012` | All 60 base SFX / 84 variant outputs, 14 `MUS-*`, 7 `HAP-*`, mixer, loudness, sound-off, focus |
| Accessibility / localization | `TC-A11Y-001`..`TC-A11Y-016` | All measurable rules in `accessibility-localization.md`; weight & symbol kit; turn-based calm; strings/keys; fonts; pseudo-loc; text scaling |
| Analytics / privacy / ethics | `TC-ANL-001`..`TC-ANL-006`, `TC-ETH-001`..`TC-ETH-004` | All 30 `ANL-*` events, consent, queue, PII audit, ethics build/copy/playtest |
| Performance / build / regression | `TC-PRF-001`..`TC-PRF-004`, `TC-BLD-001`..`TC-BLD-002`, smoke list | Budgets, determinism on device, soak, cheats strip, TEMP-ASSET absence, ID references |
| Simulators | `N/A — no economy or ads exist (ASM-003)` | — |
| Ads / IAP | `N/A — no ads, no IAP (ASM-003)` | — |

**Totals:** 14 + 4 + 20 + 3 + 4 + 6 + 4 + 4 + 4 + 8 + 12 + 16 + 6 + 4 + 4 + 2 = **115 test cases**.

**Traceability:** `registers/traceability.csv` links requirement → design/system/component/asset/data/test for core requirements and entity families.

## 3. Techniques, automation, device matrix and evidence

- **Techniques:** requirement-based tests; boundary-value analysis (hover/light radius 2 vs 3, water radius 10 vs 11, jump height 2 vs 3, plate thresholds 1–4, flash 3/s, touch 96 px, text 150 %, save 64 KB, queue 200, action tick 250 ms, ≤ 5 crates, ≤ 4 slots); equivalence partitioning (crate weights, symbols, mechanism states, special crates); state-transition testing (`SYS-001`..`SYS-015`); decision tables for cell rules (`simulation.md` §3) and consent; negative/error-path tests (corrupt save, invalid room, missing clip, unsolvable fixture, overlapping objects); 4 exploratory charters (1: "try to break gravity/wind/hover/stack order with multi-effect ticks"; 2: "try to soft-lock with undo/pause/background/gateway spam"; 3: "play fully sound-off, reduced-motion and 150 % text through a full chapter"; 4: "try to get data out before consent / find PII in logs").
- **Automated (EditMode):** `CrateSim` rule tests, determinism 100×, `GAME-SOLVER-01` replay of all 30 rooms, room validator fixtures, save migration, analytics recorder adapter, contrast scan script, ID/reference validation script.
- **Automated (PlayMode):** UI flow smoke, session state machine, undo/restart/pause/gateway/restoring, input intents via fake input, audio recorder, reduced-motion flag effects on drivers.
- **Manual:** feel, audio balance, animation polish, tutorial clarity, visual accessibility (colour-blind, high contrast, flash review), device compatibility, playtest sessions, store assets.
- **Device matrix (5):** Low Android (2 GB RAM), Mid Android, High Android, iPhone (iOS 15+), Desktop Windows 10 (plus macOS 12+ where available). Web browsers: `N/A — no web target at launch (ASM-002)`. Layout matrix adds 7 resolutions (`TC-UI-009`).
- **Evidence storage:** every run records `build version+build number`, device/OS, date, TC ID, result (PASS/FAIL/BLOCKED), notes/screenshot/log path in `test-runs/<date>-<build>.md` in the project QA folder (not committed to design package); defects get `BUG-<NNN>` IDs in the project issue tracker.

## 4. Playtest protocol

Gate pass thresholds are owned by `references/quality-gates-and-validation.md` (5 target players; ≥ 4/5 understand goal unaided, ≥ 4/5 want more, median enjoyment ≥ 4/5, median fairness ≥ 4/5, no crashes/P0 — plus this game's added **restoration comprehension** criterion ≥ 4/5).

| Element | Specification (Standard preset) |
|---|---|
| Rounds | **2 rounds**: Round 1 = greybox prototype (5 target players; room P1 "The Dusty Shelf" as described in `profile.md` §Smallest prototype); Round 2 = vertical slice (Chapter 1 full + first two rooms of Chapter 2, 5–8 players; Standard preset reduces from Full's additional rounds — reason: small-team premium puzzle game with the two key unknowns already covered by Round 1 and the vertical slice) |
| Participants | 5–8 per round matching Player Needs Profile (13+ puzzle-adventure players, mixed puzzle familiarity); include at least 2 testers who play sound-off / reduced motion / text 150 % |
| Consent | Written/recorded consent for adults; guardian consent + age-appropriate assent for minors under 18; no recording of minors without guardian consent; notes stored without personal data (participant codes P1..P8) |
| Round 1 tasks | First 30 s (open app → first push); solve P1 unaided; react to the reconstruction bloom and memory vignette; recall what they think rebuilt the room; try Undo after a wrong push; use Sight; stop when they feel done; optional sound-off attempt |
| Round 2 tasks | First 30 s; tutorial prompts `TUT-001`–`TUT-009`; stacking room (`LVL-01-02`); plate room (`LVL-01-03`); seal room (`LVL-01-04`); wind room (`LVL-02-01`); Village Crate outer + inner world (`LVL-02-02`/`02-02M`); one stopping-point observation after Room Complete; Settings check (reduced motion, text 150 %, colour preset); sound-off on one room |
| Observe | Task success, time to first meaningful action, hints used, undos/restarts before win, sight usage, time per room, confusion points (where they hesitate or ask questions), whether they can explain the goal, stopping behaviour, comments on crates, rebuilding, memory worlds and Milo's story, frustration comments on stuck states |
| Measure | First-try success, room time vs expected, session length, enjoyment 1–5, want-to-play-again yes/no, Thank You Test yes/no, perceived fairness 1–5, goal comprehension yes/no, **restoration comprehension yes/no** ("what did your crate arrangement do for the room and its people?"), comfort with fewer-undo play 1–5, usability notes; accessibility pass (sound-off, reduced motion) |
| Privacy | Anonymous participant codes only; no names/emails in stored notes; recordings deleted after notes unless consent covers them; minors handled per guardian consent |
| Iteration rule | Any failed threshold gets a design fix (logged `DEC` if it changes a rule/number) and a re-test with at least 3 new or returning testers before content production scales; a prototype **CANCEL** stops production and returns to concept review |

## 5. Prototype scope, protocol and placeholders (Gate 4)

- **Smallest useful prototype:** Unity 2.5D greybox vertical slice of **one wide room P1 "The Dusty Shelf" (~2 screens, ~3–5 min) plus one miniature memory moment**, placeholder art (`TEMP-ASSET`), minimal flow: `SCR-BOOT-01` → `SCR-MENU-01` → `SCR-PLAY-01` card → `SCR-PLAY-02` room (P1) → reconstruction bloom → `SCR-PLAY-03` memory card → `SCR-PLAY-04` Room Complete → back to map; includes Undo, Restart, Sight, Lark hint stub (text), Pause.
  - **P1 "The Dusty Shelf"** (greybox; ≈ `LVL-01-03` + `LVL-01-04` compressed into one wide room): a dusty warehouse shelf with a blueprint slot, a medium crate, a light crate and a heavy crate, one pressure plate linked to a gate, a 1-cell ledge and one rotatable key-symbol crate in front of a Memory Seal. Completing the room plays a reconstruction bloom (lamps light, planks lift back, palette warms) and a 2-line memory vignette. Tests pushing, gravity/stacking/climbing, weight/plate/gate, rotate/seal, slot restoration, memory reveal, Undo, Sight and the restoration bloom.
  - **Prototype acceptance criteria:** core mechanic explainable & playable; goal/rules/feedback/consequence clear; win/undo/restart/pause/exit paths work; the one thing that must be fun (the arrangement "click" + visible rebuilding) is tested first; every mechanic has Psych Rationale & edge cases; no unsupported feature included; Gate 4 passes.
- **Placeholders (`TEMP-ASSET-*`) and replacement mapping** —

| Temp ID | Placeholder (greybox) | Final asset(s) | Replacement timing |
|---|---|---|---|
| `TEMP-ASSET-001` | Terrain blocks (flat) | `AST-OBJ-001`, `AST-OBJ-023` | Vertical slice |
| `TEMP-ASSET-002` | Ch1 background panels | `AST-ENV-001`..`004` | Vertical slice |
| `TEMP-ASSET-003` | Milo capsule greybox | `AST-OBJ-018`, `AST-CHAR-001`, `ANM-CHAR-001`..`008` | Vertical slice |
| `TEMP-ASSET-004` | Lark capsule greybox | `AST-OBJ-019`, `AST-CHAR-002`, `ANM-CHAR-009`..`012` | Vertical slice |
| `TEMP-ASSET-005` | Small / medium / large crate boxes | `AST-OBJ-008`..`010` | Vertical slice |
| `TEMP-ASSET-006` | Key crate / Empty Crate box | `AST-OBJ-012`, `AST-OBJ-011` | Vertical slice |
| `TEMP-ASSET-007` | Plate / gate flat boxes | `AST-OBJ-002`, `AST-OBJ-003` | Vertical slice |
| `TEMP-ASSET-008` | Memory Seal flat disc | `AST-OBJ-004`, `ANM-OBJ-007` | Vertical slice |
| `TEMP-ASSET-009` | Blueprint slot flat outline | `AST-OBJ-007`, `AST-OBJ-020`, `AST-VFX-017` | Vertical slice |
| `TEMP-ASSET-010` | Weight stamp flat numerals | `AST-OBJ-022`, `AST-UI-017` | Vertical slice |
| `TEMP-ASSET-011` | Wind / water / light / gravity crates flat | `AST-OBJ-013`..`016` | Content production (Ch2–3) |
| `TEMP-ASSET-012` | Light-gate / float flat tiles | `AST-OBJ-005`, `AST-OBJ-006` | Content production (Ch2) |
| `TEMP-ASSET-013` | Memory Crate pedestal flat | `AST-OBJ-017`, `AST-VFX-010` | Content production (Ch2) |
| `TEMP-ASSET-014` | UI buttons / panels flat | `AST-UI-005`..`013`, `AST-UI-041` | Vertical slice |
| `TEMP-ASSET-015` | Push dust / land dust flat | `AST-VFX-005`, `AST-VFX-006`, `ANM-OBJ-001/002` | Vertical slice |
| `TEMP-ASSET-016` | Symbol face glyphs flat | `AST-UI-018..022`, `AST-OBJ-011` | Vertical slice |
| `TEMP-ASSET-017` | Slot checklist row flat | `AST-UI-041`..`043`, `AST-UI-050` | Vertical slice |
| `TEMP-ASSET-018` | Bloom wash flat tint | `AST-VFX-008`, `AST-VFX-009`, `AST-VFX-015`, `ANM-PLAY-001` | Vertical slice |
| `TEMP-ASSET-019` | Memory wash flat tint | `AST-ENV-007`, `AST-VFX-016`, `ANM-PLAY-002` | Vertical slice |
| `TEMP-ASSET-020` | Portal swirl flat disc | `AST-VFX-010`, `ANM-OBJ-018`, `ANM-PLAY-004` | Content production (Ch2) |
- **Prototype test protocol:** 5 target players (13+), moderated think-aloud, tasks: (1) open app and make first push within 30 s; (2) solve P1 unaided; (3) react to & recall the reconstruction and memory vignette ("what did your crate arrangement do for the room and its people?"); (4) make a wrong push → use Undo; (5) open Sight and find one mechanism explanation; (6) "Would you be glad tomorrow that you played?"; (7) 5-point enjoyment and fairness scales; (8) optional sound-off attempt. Observe & measure per §4. **Pass criteria:** §4 thresholds + restoration comprehension ≥ 4/5 + no crashes/P0; input-to-feedback ≤ 100 ms observed on minimum device class. **Outcome values:** PASS / REVISE / HOLD / CANCEL.
- **Gate 4 outcome: `HOLD — awaiting prototype test results`** — no prototype build has been produced or tested in this session; no participant data exists. Open item recorded as **OQ-012**. The design fix/retest plan is §4 iteration rule.

## 6. Release-gate (Gate 6) assessment — release readiness

| Gate 6 criterion (`references/quality-gates-and-validation.md`) | Status | Evidence / required verification |
|---|---|---|
| No open P0/P1 defects | **HOLD** | No build exists yet; run full TC suite on build |
| Build, save/load, upgrade paths validated | **HOLD** | `TC-SAV-001`..`006`, `TC-BLD-001`..`002`, `TC-PRF-*` pending build |
| Target aspect ratios, input modes, device classes tested | **HOLD** | `TC-UI-009`, `TC-INP-*`, device matrix §3 pending |
| Accessibility and localization requirements met | **HOLD** | `TC-A11Y-001`..`016`, `TC-AUD-010`, `TC-AUD-011` pending build |
| Privacy, consent, age rating, platform policies reviewed | **HOLD** | Policy rows `POL-001`..`POL-010` re-verify at build; `TC-ANL-*`, `TC-ETH-*` pending build; age rating questionnaire to submit |
| Analytics/monetization tested if included | **HOLD** | Analytics: `TC-ANL-001`..`006`; monetization N/A (none exists) |
| Performance/memory budgets met | **HOLD** | `TC-PRF-001`..`004` pending device profiling |
| Store/portal assets and metadata ready | **HOLD** | `release-legal.md` §3 plan ready; art prompts in `asset-engine.md`; capture screenshots from release build |
| Ethics audit all PASS or FIX closed | **PASS (design) / HOLD (build)** | `ethics-audit.md` 34 rows all PASS at design level, 0 open FIX; build verification `TC-ETH-001..004` pending |
| Traceability meets Standard level | **PASS (design)** | `registers/traceability.csv` created Gate 5 (core requirements + entity families) |
| Deliverable manifest items Written or N/A | **PASS** | `deliverable-manifest.md` |
| `asset-engine.md` coverage audit | **PASS** | Zero missing prompts (coverage audit in `asset-engine.md`) |

**Gate 6 outcome: `HOLD — verification pending`.** Release is not claimed. Required verification order: (1) prototype build + Round 1 playtest (OQ-012) → Gate 4 outcome; (2) content production with room validation (`TC-DAT-*`, `TC-GP-019`); (3) build QA suite (`TC-UI/INP/GP/SAV/PRG/ANI/AUD/A11Y/ANL/PRF/PLT/BLD/ERR/ETH`); (4) Round 2 playtest; (5) ethics re-audit on build + policy re-verify; (6) store assets/screenshots; (7) sign-off.

## 7. Acceptance checklist

- [x] Every requirement has priority, acceptance criterion and verification method (`registers/requirements.md`).
- [x] Coverage meets the Standard preset traceability level (core requirements + entity families; §2, `traceability.csv`).
- [x] Every test area that applies has actual test cases, not just headings (§1); ads/IAP/economy N/A with reason.
- [x] Simulators have explicit pass criteria and run counts per preset, or N/A (`N/A — no economy or ads`).
- [x] Playtest rounds, participants, tasks, measures, privacy and iteration rules are set (§4).
- [x] Device matrix and evidence storage are defined (§3).
- [x] Regression smoke list exists (§1.8).
- [ ] Release gate criteria from `references/quality-gates-and-validation.md` met — **HOLD — verification pending** (§6).

**Compliance note:** this document distinguishes clearly between designed tests and executed evidence. The only executed checks are the design-QA reference-implementation runs recorded in `levels.md` §5.1 (not Unity build tests). No test, playtest or build result is fabricated; Gate 4 and Gate 6 outcomes are honestly recorded as `HOLD` with the blocking items and open question `OQ-012`. Test IDs `TC-*` are registered in `registers/id-registry.md`.
