# Deliverable Manifest — Crate Master — The Architect of Lost Worlds

Preset: **Standard** (ASM-001) · Date: 2026-12-22 · Output root: `C:\Work\crate-master\.docs\gameplan\`

Status values: `Planned` / `Written` / `N/A` / `Blocked`.

| ID | File | Purpose | Module | Status | Preset required |
|---|---|---|---|---|---|
| DEL-001 | `GAME-DESIGN.md` | Rebuilt master document | SKILL | Written (Gate 1 build) | All |
| DEL-002 | `PROGRESS.md` | Gate/batch checklist | SKILL | Written | All |
| DEL-003 | `profile.md` | Game Profile | SKILL | Written | All |
| DEL-004 | `module-activation.md` | Module Activation Report | SKILL | Written | All |
| DEL-005 | `reuse-register.csv` | Reuse audit | Reuse reference | Planned (Gate 2) | All |
| DEL-006 | `mechanics.md` | Mechanic rules, controls, states, objects, hints, tutorial | Mechanics | Planned (Gate 3 Batch A) | All |
| DEL-007 | `reward-map.md` | Reward map `DM-*` | Game feel and reward | Planned (Gate 3 Batch A) | All |
| DEL-008 | `ethics-audit.md` | Ethics audit `ETH-*` | Ethics | Planned (Gate 3 Batch A) | All |
| DEL-009 | `test-notes.md` | Test cases, prototype protocol | QA | Planned (Gate 3 Batch D) | All |
| DEL-010 | `screens-and-ui.md` | Screens, flow, tokens, HUD | UI | Planned (Gate 3 Batch B) | Standard/Full |
| DEL-011 | `levels.md` | Chapter/room structure, samples | Level design | Planned (Gate 3 Batch A) | If active (ACTIVE) |
| DEL-012 | `narrative.md` | Story, world, cast, beats, memories | Narrative | Planned (Gate 3 Batch A) | If active (ACTIVE) |
| DEL-013 | `economy.md` | Currencies, balance | Progression/economy | N/A — no currency, upgrades or shops in brief; linear unlock in `levels.md`; restored rooms, memories and shards are narrative/world state (ASM-016) | If active (NOT APPLICABLE) |
| DEL-014 | `simulation.md` | Crate-grid system model | Simulation | Planned (Gate 3 Batch A) | If active (ACTIVE) |
| DEL-015 | `ai-procedural.md` | AI/generation spec | AI/procedural | N/A — all 30 room records handcrafted; the Unmaking is authored story content, not an adaptive opponent; no procedural generation | If active (NOT APPLICABLE) |
| DEL-016 | `art-assets.md` | Art direction, 2.5D look, asset register | Art and asset pipeline | Planned (Gate 3 Batch B) | Standard/Full |
| DEL-017 | `animation-audio.md` | Animation, audio, haptics | Animation/Audio | Planned (Gate 3 Batch B) | If active (ACTIVE) |
| DEL-018 | `monetization.md` | Ads, IAP, live ops | Monetization | N/A — assumed premium one-off (ASM-003, OQ-002); no ads, IAP, events or live ops | If active (NOT APPLICABLE) |
| DEL-019 | `retention.md` | Retention layers | Retention | N/A — story-driven premium adventure; no daily loop, streaks or notifications requested | If active (NOT APPLICABLE) |
| DEL-020 | `technical-plan.md` | Unity architecture, save, budgets, builds | Unity engineering | Planned (Gate 3 Batch D) | Standard/Full |
| DEL-021 | `accessibility-localization.md` | Measurable accessibility and localization rules | Accessibility | Planned (Gate 3 Batch D) | Standard/Full |
| DEL-022 | `analytics-privacy.md` | Events, KPIs, consent, privacy | Analytics | Planned (Gate 3 Batch C) | Standard/Full if active (ACTIVE) |
| DEL-023 | `release-legal.md` | Store copy, age rating, privacy, licences, production plan | Release/Legal | Planned (Gate 3 Batch D) | Standard/Full |
| DEL-024 | `asset-engine.md` | Asset prompts, every asset | Asset prompts | Planned (final step) | All (mandatory) |
| DEL-025 | `registers/*` | Requirements, IDs, assumptions, decisions, OQs, risks, policy, traceability | SKILL | Written (Gate 1: all except `traceability.csv`); `traceability.csv` Planned (Gate 5) | Per preset |
| DEL-026 | `deliverable-manifest.md` | This manifest | SKILL | Written | All |
| DEL-027 | `data/rooms/*.json` | Machine-readable sample room data (`room-schema/1`) | Level design (data) | Planned (Gate 3) | Standard (sample data) |

Rules: omitted deliverables are marked `N/A — reason`, never blank; no empty placeholder files are created for future steps; additional files referenced by an active module are added when that module is designed.
