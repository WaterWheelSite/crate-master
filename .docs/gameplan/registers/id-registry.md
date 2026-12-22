# ID Registry — Crate Master — The Architect of Lost Worlds

Every entity ID in the package resolves here. Status values: `Planned` / `Specified` / `Tested` / `Blocked`.
ID formats are owned by the module that defines the entity; no placeholder IDs such as TBD are used. `Tested` is never marked in this package because no build exists (Gate 4/6 = `HOLD`); design-QA reference runs are noted as evidence in `levels.md` §5.1 but are not Unity build tests.

## 1. ID families (complete)

| Family | Format | Owning file | Status | Count | Range / notes |
|---|---|---|---|---|---|
| Requirements | `REQ-<NNN>` | `registers/requirements.md` | Specified (Confirmed) | 26 | `REQ-001`..`REQ-026` |
| Assumptions | `ASM-<NNN>` | `registers/assumptions.md` | Specified (Confirmed by user 2026-12-22 — DEC-022) | 16 | `ASM-001`..`ASM-016` |
| Decisions | `DEC-<NNN>` | `registers/decision-log.md` | Specified | 22 | `DEC-001`..`DEC-022` |
| Open questions | `OQ-<NNN>` | `registers/open-questions.md` | Specified (`OQ-001`..`OQ-011` resolved by DEC-022; `OQ-012` open — HOLD) | 12 | `OQ-001`..`OQ-012` |
| Risks | `RSK-<NNN>` | `registers/risk-register.md` | Specified (15 open — mitigations active; `RSK-015` closed by DEC-022) | 16 | `RSK-001`..`RSK-016` |
| Policy rows | `POL-<NNN>` | `registers/policy-register.md` | Specified (URLs checked 2026-12-22) | 10 | `POL-001`..`POL-010` |
| Deliverables | `DEL-<NNN>` | `deliverable-manifest.md` | Specified | 27 | `DEL-001`..`DEL-027` |
| Traceability rows | — | `registers/traceability.csv` | Specified | 327 | requirement 26, screen 18, level 30, memory_fragment 30, story_beat 39, character 4, control 13, object 22, mechanic 19, tutorial_prompt 16, reward 20, analytics_event 30, policy 10, sim_rule 21, animation 9, audio 7, asset 8, ethics 3, data 2 |
| Reuse components | `ORG-*`, `GAME-*`, `ASSETS-*` | `reuse-register.csv` | Specified | 26 | `ORG-PIPE-01`, `ORG-SKILLS-01`, `ORG-PLUMBER-01`..`06`, `ORG-SIBLING-01`, `GAME-SIM-01`, `GAME-SOLVER-01`, `GAME-ROOM-01`, `GAME-SESSION-01`, `GAME-INPUT-01`, `GAME-SAVE-01`, `GAME-PROGRESS-01`, `GAME-UI-01`, `GAME-CAM-01`, `GAME-AUDIO-01`, `GAME-VFX-01`, `GAME-ANALYTICS-01`, `GAME-CONSENT-01`, `GAME-TUTORIAL-01`, `GAME-LOCALIZATION-01`, `ASSETS-01`, `GAME-TESTS-01` |
| Licences | `LIC-<NNN>` | `release-legal.md` §5.5 | Specified | 15 | `LIC-001`..`LIC-015` |
| Simulation rules | `SIM-R<NN>` | `simulation.md` | Specified | 21 | `SIM-R01` terrain solid/air · `R02` grounded/hover · `R03` move/push · `R04` jump/climb · `R05` rotate · `R06` gravity · `R07` stacking/weight · `R08` plates · `R09` gates · `R10` seals · `R11` light/light-gates · `R12` water/floats · `R13` gravity/hover · `R14` wind · `R15` slots/completion · `R16` action tick/bump/undo · `R17` tick order · `R18` derived order · `R19` determinism · `R20` validator/solver/hints · `R21` inner memory rooms |
| Cell types | `CT-01`..`CT-08` | `simulation.md` §2.1 | Specified | 8 | `CT-01` solid `#`, `CT-02` air `.`, `CT-03` plate `_`, `CT-04` gate `G`, `CT-05` seal `M`, `CT-06` light-gate `L`, `CT-07` float `~`, `CT-08` blueprint slot `1`–`4` |
| Mechanics | `MECH-<NNN>` | `mechanics.md` §9 | Specified | 19 | `MECH-001`..`MECH-019` |
| Controls | `CTRL-<NN>` | `mechanics.md` §2 | Specified | 13 | `CTRL-01`..`CTRL-13` |
| Objects | `OBJ-<NNN>` | `mechanics.md` §4 | Specified | 22 | `OBJ-001`..`OBJ-022` |
| Tutorial prompts | `TUT-<NNN>` | `mechanics.md` §6 | Specified | 16 | `TUT-001`..`TUT-016` |
| State machine states | `SYS-<NNN>` | `mechanics.md` §3.4 | Specified | 15 | `SYS-001`..`SYS-015` (incl. `SYS-007` RESOLVING, `SYS-009` MEMORY_GATEWAY) |
| Reward rows | `DM-<NNN>` | `reward-map.md` §2 | Specified | 20 | `DM-001`..`DM-020` |
| Ethics audit rows | `ETH-<NNN>` | `ethics-audit.md` | Specified (design PASS; build HOLD) | 34 | `ETH-001`..`ETH-034` (covers `EQ-01`..`EQ-21`) |
| Characters | `CH-<NN>` | `narrative.md` §2 | Specified | 4 | `CH-01` Milo, `CH-02` Lark, `CH-03` Elias, `CH-04` the Unmaking |
| Rooms | `LVL-<CC>-<RR>` (+ `M` suffix for inner) | `levels.md` §4 | Specified (9 samples design-QA verified) | 30 | 24 outer `LVL-01-01`..`LVL-04-06` + 6 inner `LVL-02-02M`, `LVL-02-03M`, `LVL-02-05M`, `LVL-03-04M`, `LVL-04-03M`, `LVL-04-06M` |
| Memory fragments | `MEM-<NNN>` | `narrative.md` §4 | Specified | 30 | `MEM-001`..`MEM-024` (outer) + `MEM-101`..`MEM-106` (inner worlds) |
| Story beats | `STB-<NNN>` | `narrative.md` §5 | Specified | 39 | `STB-001`..`STB-004` chapter openers; `STB-005`..`STB-028` outer memory cards; `STB-029`..`STB-034` inner memory cards; `STB-035`..`STB-037` chapter closings; `STB-038` ending; `STB-039` epilogue |
| Screens | `SCR-<GROUP>-<NN>` | `screens-and-ui.md` §1–§2 | Specified | 18 | `SCR-BOOT-01`; `SCR-MENU-01`..`03`; `SCR-SYS-01`..`06`; `SCR-PLAY-01`..`07`; `SCR-TUT-01` |
| Assets | `AST-<AREA>-<NNN>` | `art-assets.md` §6 / `screens-and-ui.md` §9 | Specified | 146 | `AST-UI-001`..`056` (56); `AST-MAP-001`..`008` (8); `AST-CHAR-001`..`004` (4); `AST-ENV-001`..`030` (30); `AST-OBJ-001`..`024` (24); `AST-VFX-001`..`018` (18); `AST-STORE-001`..`004` prompt-backed + `AST-STORE-011`..`016` captured non-generated; `AST-FONT-001`..`002` source-only OFL |
| Animations | `ANM-<GROUP>-<NNN>` | `animation-audio.md` §2 | Specified | 127 | `ANM-UI-001`..`028` (28); `ANM-MAP-001`..`008` (8); `ANM-OBJ-001`..`024` (24); `ANM-CHAR-001`..`016` (16); `ANM-VFX-001`..`018` (18); `ANM-PLAY-001`..`007` (7); `ANM-TUT-001`..`006` (6); `ANM-AMB-001`..`016` (16); `ANM-CAM-001`..`004` (4) |
| Sound effects | `SFX-<GROUP>-<NNN>` (+ `v<k>`) | `animation-audio.md` §3.1 | Specified | 60 base / 84 outputs | `SFX-UI-001`..`016` (16 base / 23 outputs); `SFX-OBJ-001`..`020` (20 / 31); `SFX-CHAR-001`..`008` (8 / 12); `SFX-VFX-001`..`012` (12 / 13); `SFX-MAP-001`..`004` (4 / 5) |
| Music | `MUS-<NNN>` | `animation-audio.md` §3.2 | Specified | 14 | `MUS-001`..`MUS-014` |
| Haptics | `HAP-<NNN>` | `animation-audio.md` §3.3 | Specified | 7 | `HAP-001`..`HAP-007` |
| Analytics events | `ANL-<NNN>` | `analytics-privacy.md` §2 | Specified | 30 | `ANL-001`..`ANL-030` |
| Test cases | `TC-<AREA>-<NNN>` | `test-notes.md` §1 | Specified (not yet executed — HOLD) | 115 | `TC-UI-001`..`014` (14); `TC-INP-001`..`004` (4); `TC-GP-001`..`020` (20); `TC-DAT-001`..`003` (3); `TC-TUT-001`..`004` (4); `TC-SAV-001`..`006` (6); `TC-PRG-001`..`004` (4); `TC-PLT-001`..`004` (4); `TC-ERR-001`..`004` (4); `TC-ANI-001`..`008` (8); `TC-AUD-001`..`012` (12); `TC-A11Y-001`..`016` (16); `TC-ANL-001`..`006` (6); `TC-ETH-001`..`004` (4); `TC-PRF-001`..`004` (4); `TC-BLD-001`..`002` (2) |
| Error codes | `ERR-<AREA>-<NNN>` | `analytics-privacy.md` §4; `technical-plan.md` | Specified | 8 | `ERR-ROOM-001..003`, `ERR-SIM-001`, `ERR-SAVE-001..002`, `ERR-AUDIO-001`, `ERR-UI-001` |
| Placeholder assets | `TEMP-ASSET-<NNN>` | `test-notes.md` §5 | Specified (prototype only; none ship) | 20 | `TEMP-ASSET-001`..`TEMP-ASSET-020` |

## 2. Registers quick index

- **Decisions:** `DEC-001` Standard preset · `002` output root · `003` repo creation · `004` title/slug · `005` classification axes · `006` reuse audit (plumber-master rejected; 3 patterns reused) · `007` crate rule model · `008` room schema + JSON samples · `009` content scope/counts · `010` accessibility kit + fonts · `011` presentation counts · `012` UI screens · `013` asset set + coverage · `014` Gate 4 HOLD · `015` Gate 6 HOLD · `016` policy register · `017` analytics design · `018` fresh cast/story · `019` technical baseline · `020` production approach · `021` design-QA evidence level · `022` user confirmed all assumed defaults (resolves OQ-001..OQ-011; closes RSK-015).
- **Open questions:** `OQ-001`..`OQ-011` Resolved by DEC-022 (user kept assumed defaults, 2026-12-22); `OQ-012` Gate 4 prototype result — Open (HOLD).
- **Risks:** `RSK-001`..`RSK-016` (summary in `release-legal.md` §2.11).
- **Ethics:** `ETH-001`..`ETH-034` all PASS at design level; 0 open FIX; build verification pending (`ethics-audit.md`).

## 3. Cross-file resolution checks performed (design time)

- Every `AST-*`, `ANM-*`, `SFX-*`, `MUS-*`, `HAP-*` ID referenced in `reward-map.md`, `screens-and-ui.md`, `narrative.md`, `mechanics.md` resolves in `art-assets.md` / `animation-audio.md` / `screens-and-ui.md` §9.
- `asset-engine.md` coverage audit: 56 + 8 + 4 + 16 + 30 + 24 + 18 + 4 = 160 visual prompt rows; 84 SFX variant rows; 14 MUS rows; 111 procedural ANM rows; 2 font source-only rows; 6 captured screenshot rows — Missing = 0, Prompt check failures = 0.
- `traceability.csv` rows: 327; all `TC-*` referenced exist in `test-notes.md`; all `REQ-*` referenced exist in `requirements.md`; all `LVL/MEM/STB/CH/SCR/ANL/POL/SIM-R` exist as defined in their owning files.
- `data/rooms/LVL-01-01.json` and `data/rooms/LVL-04-06.json`: validated by the reference implementation (terrain/marker checks, BFS solver minima equal `expected`, reference solution replays to completion) on 2026-12-22; Unity validator/solver must reproduce (`TC-DAT-001`, `TC-DAT-002`).
