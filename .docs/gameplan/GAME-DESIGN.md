# GAME-DESIGN — Crate Master — The Architect of Lost Worlds

## 0. Document control

| Field | Value |
|---|---|
| Game | Crate Master — The Architect of Lost Worlds |
| Slug / repository | `crate-master` · `https://github.com/WaterWheelSite/crate-master` (private) · local `C:\Work\crate-master` |
| Package version | 0.1.0 (Gate 1 — Profile) · 2026-12-22 |
| Output root | `C:\Work\crate-master\.docs\gameplan\` |
| Preset | Standard (ASM-001; OQ-003) |
| Mode | One-go mode per user instruction ("proceed until the design and implementing plan is generated") |

## 1. Status

- Gate 1 — Understand (Checkpoint 1: Profile): **Complete** (`profile.md`, `module-activation.md`, `registers/*`, `deliverable-manifest.md`).
- Gate 2 — Reuse audit: Planned. Gate 3 — Design Batches A–D: Planned. Gate 5 — Traceability: Planned. Gate 4 — Prototype result: pending (will be `HOLD — awaiting prototype test results` unless real evidence exists). Gate 6 — Release readiness: pending (`HOLD — verification pending`).

## 2. Game Profile (owner: `profile.md`)

- **Promise:** "Some people build worlds with bricks. Milo rebuilds forgotten worlds with the things they left behind."
- **Player fantasy:** Milo, a young travelling builder with his missing father's necklace (a spiral-key symbol that matches an empty crate), who can move, push, stack, rotate and combine the ancient **Memory Crates** — including entering the miniature living worlds inside the special crates.
- **Core loop:** Read → Plan → Act (walk, push, jump/climb, rotate; free Undo) → Resolve (one action tick: push, gravity, wind, plates/gates/seals/floats/light/hover) → Consequence (slots fill, the room visibly rebuilds; memory revealed) → Next decision.
- **Core rule (summary; authoritative in `simulation.md` at Gate 3):** deterministic action-tick grid (H=9, W 16–40, 96 px cells, 250 ms per action): walk, single-crate push, gravity & stacking, jump/climb 1–2 cells, rotate rotatable symbol crates, pressure plates + linked gates, Memory Seals, light-gates, float bridges, wind streams, hover zones, blueprint slots. **No fail state**; free unlimited Undo and Restart.
- **Content:** 4 chapters × 6 outer rooms (24) + 6 inner memory-world rooms = 30 room records; 30 memory fragments; 39 story beats; cast CH-01 Milo, CH-02 Lark, CH-03 Elias (the Architect), CH-04 the Unmaking; ending + epilogue.
- **Preset:** Standard · mobile landscape + desktop · premium one-off · 13+ family-safe · English text-only · 12–16 weeks small team.
- **Experience Hypothesis:** "For curious puzzle-adventure players aged 13+ who enjoy satisfying systems and atmospheric worlds, Crate Master — The Architect of Lost Worlds delivers the feeling of being a young builder who rebuilds a forgotten world crate by crate … and succeeds if, in a prototype playtest with 5 target players, ≥ 4/5 understand the goal of each of the first two rooms unaided, ≥ 4/5 explain unprompted that their crate arrangement visibly rebuilt the room, ≥ 4/5 want the next room, median enjoyment ≥ 4/5 and median fairness ≥ 4/5, with zero crashes or P0 blockers."

## 3. Module Activation (owner: `module-activation.md`)

19 ACTIVE / 4 NOT APPLICABLE (progression & economy; AI & procedural; monetization & live ops; retention) / 0 BLOCKED.

## 4. Registers snapshot (Gate 1)

`REQ-001`..`REQ-026` (Draft) · `ASM-001`..`ASM-016` (Open) · `DEC-001`..`DEC-005` · `OQ-001`..`OQ-012` (Open) · `RSK-001`..`RSK-016` (Open) · `POL` 0 rows (Gate 3 Batch D).
