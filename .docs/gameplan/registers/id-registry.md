# ID Registry — Crate Master — The Architect of Lost Worlds

Every entity ID in the package resolves here. Status values: `Planned` / `Specified` / `Tested` / `Blocked`.
ID formats are owned by the module that defines the entity; never use placeholder IDs such as TBD.

## Gate 1 ID families (allocated)

| Family | Format | Owning file | Status | Count |
|---|---|---|---|---|
| Requirements | `REQ-<NNN>` | `registers/requirements.md` | Specified (Gate 1 skeleton) | 26 (`REQ-001`..`REQ-026`) |
| Assumptions | `ASM-<NNN>` | `registers/assumptions.md` | Specified | 16 (`ASM-001`..`ASM-016`) |
| Decisions | `DEC-<NNN>` | `registers/decision-log.md` | Specified | 5 (`DEC-001`..`DEC-005`) |
| Open questions | `OQ-<NNN>` | `registers/open-questions.md` | Specified | 12 (`OQ-001`..`OQ-012`) |
| Risks | `RSK-<NNN>` | `registers/risk-register.md` | Specified | 16 (`RSK-001`..`RSK-016`) |
| Policy rows | `POL-<NNN>` | `registers/policy-register.md` | Planned (Gate 3 Batch D) | 0 |
| Deliverables | `DEL-<NNN>` | `deliverable-manifest.md` | Specified | 27 (`DEL-001`..`DEL-027`) |

Other families (DM, ETH, LVL, MEM, STB, CH, MECH, CTRL, OBJ, TUT, SYS, SCR, AST, ANM, SFX, MUS, HAP, ANL, TC, SIM-R, LOC) are allocated and fully registered at Gate 3/5.
