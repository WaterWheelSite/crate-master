# Policy Register — Crate Master — The Architect of Lost Worlds

Schema: `schemas/policy-register.schema.json`.
Owned by `modules/release-and-legal.md`; every platform-specific rule in the package points here.

| POL ID | Platform | Rule | Source URL | Date checked | Conservative value used | Owner | Next review date |
|---|---|---|---|---|---|---|---|
| — | — | No platform policy rows checked yet. Rows (store rules, age rating, privacy/consent, asset requirements, portal constraints) are added by `release-legal.md` during Gate 3 Batch D with a real source URL and date checked. | — | — | — | Claude | Gate 3 Batch D |

Rules:
- One row per platform rule, limit, age rating, privacy rule, store asset requirement or portal constraint.
- Source URL must be a real link to the policy page checked; include the date checked.
- Use the conservative value where a limit or rule is uncertain; say "verify current platform policy" in the consuming section.
- Owner and next review date are required; expired rows are re-checked before release.
- If a policy changes before build, update the row, any affected requirement and test, and record a `DEC` entry.
