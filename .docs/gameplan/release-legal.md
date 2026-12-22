# Release, Legal and Production — Crate Master — The Architect of Lost Worlds

Owner module: `modules/release-and-legal.md`. All numbers and durations are `ASM` starting values confirmed with the team/vendors. Release status is `HOLD — verification pending` until build tests, playtests and legal sign-off exist (`test-notes.md` §6). Premium one-off model (ASM-003): no ads, no IAP, no live ops.

## 1. Policy register (summary; full rows in `registers/policy-register.md`)

| POL ID | Platform | Rule | Checked | Used as |
|---|---|---|---|---|
| `POL-001` | Google Play | Developer Program Policies | 2026-12-22 | No ads/IAP/personal data; 13+; truthful listing |
| `POL-002` | Google Play | Target API level | 2026-12-22 | Target current required API at build; minSdk 26 |
| `POL-003` | Apple App Store | App Review Guidelines | 2026-12-22 | Age rating + app privacy details; no tracking; no ads/IAP |
| `POL-004` | Google Play + App Store | IARC age rating questionnaire | 2026-12-22 | Truthful answers; expect Teen/12+ equivalent |
| `POL-005` | Google Play | Data safety | 2026-12-22 | Optional analytics only; not linked to user; deletable |
| `POL-006` | Apple App Store | App privacy details | 2026-12-22 | "Data Not Linked to You": optional Usage Data; no ATT |
| `POL-007` | Google Play | Store listing assets | 2026-12-22 | Icon 512², feature graphic 1024×500, 6 screenshots |
| `POL-008` | Apple App Store | Product page assets | 2026-12-22 | Required-size screenshots from release build; 1024² icon |
| `POL-009` | ESRB | Rating categories | 2026-12-22 | IARC questionnaire; family-safe descriptors |
| `POL-010` | PEGI | Age rating categories | 2026-12-22 | IARC PEGI questionnaire; expect PEGI 7/12 (ASM) |

All URLs were reachability-checked HTTP 200 on 2026-12-22 (curl). Next review 2027-03-22 and on submission day. Platform limits are deliberately conservative with "verify current platform policy" in consuming sections.

## 2. Production plan and scope

### 2.1 MVP scope (what ships first)

- 4 chapters × 6 outer rooms = **24 outer rooms** + **6 inner memory-world rooms** = 30 room records (`LVL-01-01`..`LVL-04-06`, `LVL-02-02M`, `02-03M`, `02-05M`, `03-04M`, `04-03M`, `04-06M`), 30 memories (`MEM-001..024`, `MEM-101..106`), 39 story beats (`STB-001..039`), 4 characters (`CH-01..04`), ending + epilogue.
- 18 screens (`SCR-*`) with full HUD (slot checklist, weight readouts, Sight overlay, Undo, Restart, Lark hints, Pause), Memory Crate Ledger, World Map, settings with accessibility options, consent flow, local save.
- Complete audio set (14 MUS, 60 base SFX / 84 outputs, 7 haptics) and art set (146 asset IDs: 144 prompt-backed + 2 OFL fonts; captured screenshots from release build).
- Platforms: Android (AAB), iOS (IPA), Windows/macOS desktop (standalone), landscape; English only (ASM-002, ASM-013).
- No accounts, no cloud, no analytics vendor hard-wired (consent-gated abstract wrapper), no ads/IAP/notifications, **no timers or fail states** (ASM-007).

### 2.2 Cut list (if schedule or scope pressure appears; apply in this order)

1. Reduce `LVL-04-05` "The Unfinished World" from 4 slots / 6 crates to 3 slots / 5 crates (keeps ending intact).
2. Trim `ANM-AMB-*` ambient loops to 8 (two per chapter) and lower particle counts.
3. Drop desktop launch to Windows only (macOS deferred to a patch).
4. Simplify inner memory worlds `02-05M` and `04-03M` to 3 slots with static 3-slot layouts.
5. Reduce store screenshot set from 6 to 4.
- **Never cut:** free Undo/Restart, accessibility toggles, consent default-off, the 4-chapter story/ending, solver validation of every room, no-timer/no-fail design.

### 2.3 Out of MVP (explicitly not built)

Online/multiplayer, level editor/UGC, daily challenges, leaderboards, achievement platform integration (optional post-launch), cloud save, controller remapping UI, additional languages, voice-over, chapter 5, skins/cosmetics, fail states, timers, ads, IAP.

### 2.4 Post-launch backlog (candidate updates; not scheduled or promised)

- Additional language packs (string table + font QA).
- "Memory theatre": play collected vignettes and inner-world memories back-to-back from the Ledger.
- Side Memory Crate worlds (Ledger entries, not a continuation of the ending).
- Photo mode (pause + hide HUD + capture).
- Optional controller glyphs and remapping.
- macOS notarised build if not at launch.
Nothing in the backlog may add ads, IAP, streaks, timers or notifications without re-running the ethics audit.

### 2.5 Definition of done

- All 30 room records authored as `room-schema/1` JSON, validated, solver `status = solved` with `expected.min_ticks` matching.
- All 115 test cases pass at P0/P1 on the device matrix (or have a logged accepted fix); zero open P0/P1 defects.
- Ethics audit re-run on build: all PASS, zero open FIX.
- Accessibility tests `TC-A11Y-001..016` pass; sound-off, reduced-motion and 150 % text playthroughs recorded.
- Asset coverage: no `TEMP-ASSET` in release; every row of `asset-engine.md` accepted; licence register complete.
- Store assets, copy, privacy policy URL, age rating questionnaire, data-safety/app-privacy forms submitted.
- Round 2 playtest thresholds met; Thank You Test ≥ 4/5 yes.

### 2.6 Roles and responsibilities (RACI-style; small team)

| Workstream | Responsible | Accountable | Consulted | Informed |
|---|---|---|---|---|
| Design & rooms | Designer | Designer | Programmer, artist | Producer |
| Simulation & solver | Programmer | Programmer | Designer | Producer |
| Art & animation | Artist(s) | Artist lead | Designer | Producer |
| Audio & music | Contract composer/SFX (or artist) | Producer | Designer | — |
| UI & accessibility | Designer + programmer | Producer | Accessibility tester | — |
| QA & playtests | Producer + tester | Producer | Designer, programmer | — |
| Store, legal, ratings | Producer | Producer / legal reviewer | Designer | Team |
| Builds & release | Producer + programmer | Producer | — | Team |

### 2.7 Milestones (durations `ASM`; total 12–16 weeks to content-complete, ASM-014)

| Milestone | Duration (ASM) | Exit criteria |
|---|---|---|
| M0 Pre-production ✅ design package | done (this package) | Gates 1, 2, 3, 5 complete; Gate 4/6 HOLD documented |
| M1 Greybox prototype + Round 1 playtest | weeks 1–2 | P1 "The Dusty Shelf" greybox, minimal flow, 5-player test, Gate 4 outcome recorded in `test-notes.md` §5 |
| M2 Vertical slice | weeks 3–6 | Chapter 1 complete (6 rooms, memories, 1 layer set), full HUD/Sight/Undo/Lark/save/settings; testers pass P0 smoke |
| M3 Content production | weeks 7–12 | All 30 room records validated + solved; all art/audio generated and accepted; 21 remaining room JSONs authored; English strings frozen |
| M4 Beta + Round 2 playtest | weeks 13–14 | Full QA suite run; accessibility passes; Round 2 playtest; defect burn-down |
| M5 Release candidate & submission | weeks 15–16 | Store assets/copy; privacy policy live; ratings submitted; ethics re-audit; release checklist green → Gate 6 re-assessed |

### 2.8 Work breakdown, cadence and change control

- Two-week sprints; daily async stand-up notes; weekly build from CI (dev → staging on milestone).
- WBS top level: (1) simulation + solver port & tests; (2) session/UI/HUD/screens; (3) art production (UI, map, chars, env, obj, VFX); (4) audio production; (5) room authoring & validation (30); (6) narrative/memory cards; (7) accessibility & localisation plumbing; (8) QA automation + device testing; (9) store/legal/ratings; (10) build pipeline.
- Change control: any change to a rule, requirement, number, ID or story fact is logged in `registers/decision-log.md` (`DEC-*`), with affected traceability rows re-checked; scope cuts follow §2.2 order; new features go to §2.4 backlog by default.

### 2.9 Budget / cost assumptions (`ASM`; verify with vendors)

| Item | Assumption |
|---|---|
| Team | 1 designer, 1 Unity programmer, 1–2 artists (contract or in-house), contract composer/SFX; producer part-time |
| Duration | 12–16 weeks to content-complete; 2–4 weeks soft launch / submission buffer |
| Art | Generated originals + human finishing; ~146 asset IDs, 30 memory cards assembled from 4 chapter vignette backdrops + 16 character sheets |
| Audio | 14 music tracks (2:30 max each) + 84 SFX outputs; one composer contract assigning full rights |
| Tools | Unity 6000.3 LTS (free Personal or existing org tier — verify revenue threshold), Git LFS, CI minutes, store fees (Google Play one-off, Apple annual) |
| Legal | Privacy policy review, trademark search, contract review (external counsel as needed) |

### 2.10 Build-start gate

Build starts when: Gate 4 outcome is PASS (or REVISE closed); OQ-001..OQ-011 confirmed or defaults accepted (DEC); all P0 requirements have acceptance criteria; room schema frozen (`room-schema/1`); rule constants frozen (`simulation.md`); asset prompts for vertical-slice assets ready; this package committed.

### 2.11 Risk register summary (full 16 rows in `registers/risk-register.md`)

| RSK | Risk | Top mitigation |
|---|---|---|
| RSK-001 | Stacked rules overwhelm / trial-and-error | One idea per room; tutorial rooms; ASM caps (≤ 5 crates, ≤ 4 slots, ≤ 4 special); free Undo; Lark hints; playtest Rounds 1–2 |
| RSK-002 | Dead-end backtracking frustration in push puzzles | No fail state; free unlimited Undo; Restart; solver-backed stuck bubble + hints; small rooms; solver-checked layouts |
| RSK-003 | Restoration/memory worlds feel cosmetic or interrupt flow | Restoration comprehension in prototype criteria; slot fills rebuild visibly; inner worlds are puzzles; memories skippable/replayable |
| RSK-004 | Dry↔alive variants + 6 inner worlds + 30 memories double art cost | Per-chapter prop atlases; 4 chapter vignette backdrops + 16 character sheets; cut list; prototype-first |
| RSK-005 | 2.5D readability (weights, stacks, slots, radii) | 96 px grid; silhouettes; dot+numeral weight plates; Sight overlay (weights, links, radii, streams, hover); greyscale pass |
| RSK-006 | Crate-sim edge cases (stack weight, wind chains, hover, floats, seals) | Pure integer rules, fixed orders, reference implementation + tests, 100-run determinism |
| RSK-007 | VFX performance on low-end mobile | Pooled particles, `vfx_quality=low`, particle budget, device profiling |
| RSK-008 | Accessibility: colour-only, flashes, motion, sound cues | Weight & symbol kit with glyphs/numerals/patterns; ≤ 3 flashes/s; reduced motion table; sound-off pass; 150 % text |
| RSK-009 | Unmaking too bleak/horror; father reads as abandoning | Warm tone; Unmaking soft grey mist never monster; loving clear message; copy rules; ethics re-audit |
| RSK-010 | Touch precision / wrong pushes | Control pad buttons ≥ 120 px; no grid tapping required; 150 ms debounce; Undo free; usability test |
| RSK-011 | Puzzle tuning wrong | Solver minima; generous initial rooms; KPIs (undo rate, stuck-state rate, hint reliance, abandon); tuning in Gate 4/vertical slice |
| RSK-012 | World-state/save bugs (restored, inner flags, shards, ledger) | Versioned atomic save + backup + migration; flags saved before memory cards; `TC-SAV-001..006` |
| RSK-013 | Licence/IP problems | Licence register + prompts forbid existing IP; OFL fonts; trademark/similarity search before submission |
| RSK-014 | Inner↔outer linking state complexity | One explicit two-step state per Memory room; shard/hidden route awarded once; inner replay via Ledger; validated in vertical slice |
| RSK-015 | Assumed platform/business model wrong | OQ-001/OQ-002 tracked; changes trigger DEC + affected sections/audit re-run |
| RSK-016 | Title collision/searchability (org has the-last-architect, monster-mayhem) | Distinct subtitle; pre-submission store/trademark search; rename via DEC; no shared art/characters |

Risk detail: see `registers/risk-register.md`.

### 2.12 Sign-off table

| Role | Name | Decision | Date |
|---|---|---|---|
| Producer / owner | user (pending) | Gate 2 design package review at Checkpoint 2/3 | pending |
| Design lead | user / designer (pending) | Accepts design package v1.0.0 | pending |
| Legal / privacy reviewer | external (pending) | Privacy policy, ratings, IP clearance | pending |
| Accessibility reviewer | external (pending) | `TC-A11Y-*` results on build | pending |

## 3. Store and launch assets (Standard checklist)

### 3.1 Store asset list (generated vs captured)

| Item | Asset ID | Format / size | Source | Status |
|---|---|---|---|---|
| App icon | `AST-UI-001` | 512×512 PNG (store), 1024×1024 (iOS) | Generated (prompt in `asset-engine.md`) | Prompt ready |
| Feature graphic (Google Play) | `AST-STORE-001` | 1024×500 PNG/JPG | Generated | Prompt ready |
| Key art / cover | `AST-STORE-002` | 1920×1080 PNG | Generated | Prompt ready |
| Preview video poster | `AST-STORE-003` | 1280×720 PNG | Generated | Prompt ready |
| Press kit logo | `AST-STORE-004` | 1024×512 PNG alpha | Generated | Prompt ready |
| Screenshots ×6 | `AST-STORE-011`..`016` | Device-native landscape (≥ 1920×1080 capture) | **Captured from release build (real gameplay)** | Pending build |
| Preview video (optional) | — | 15–30 s capture, no fake gameplay | Captured gameplay + post motion | Pending build |
| Store text / metadata | — | §3.2 | Written | Draft below |

Screenshot plan (6): (1) `LVL-01-01` dusty room with blueprint slot and weight plates; (2) `LVL-01-03` plate pressed / gate open with Sight lines; (3) `LVL-01-04` key crate turned to face the Memory Seal; (4) `LVL-02-03M` Ocean Crate floats raised into a bridge; (5) Memory Crate Gateway portal `SCR-PLAY-05`; (6) World Map with chapters 1–2 rebuilt. Captions truthful ("Push, stack and turn Memory Crates to rebuild a forgotten world.", "Weights and symbols always shown — Sight shows every rule.", "Step inside Memory Crates: every one holds a miniature world.", "No timers. No fail states. Undo is always free.").

### 3.2 Copy and metadata

- **Title:** Crate Master — The Architect of Lost Worlds
- **Short description (≤ 80 chars):** "Push, stack and turn Memory Crates to rebuild a forgotten world."
- **Long description (store):**
  "In a world where people lost their memories, an ancient Architect packed the world away into magical Memory Crates. You are Milo, a young travelling builder whose father's necklace carries a spiral symbol — the same symbol carved on a strange empty crate. Push, stack, jump and rotate the crates to rebuild broken shelves, press plates, open seals, bridge little oceans and wake lost places. Step inside Memory Crates to arrange the miniature living worlds they hold — a village, an ocean, a giant's home, a father's childhood — and watch hidden routes open back in the real world. Discover why the crates were scattered apart, and who the Architect was.
  · 4 chapters, 24 hand-built rooms + 6 miniature memory worlds, 30 memories
  · No timers, no fail states — free Undo and Restart, always
  · Wind, water, light and gravity crates to combine
  · One-time purchase. No ads. No in-app purchases. No tracking. Optional usage analytics, off by default."
- **Truthfulness check (`ETH-033`):** no guaranteed retention/revenue/addiction claims; describes real mechanics; "no timers, no fail states" true (ASM-007); "no tracking" true (no ATT/ads IDs; optional analytics only after consent).
- **Keywords (ASM):** crate puzzle, sokoban, block puzzle, story adventure, cozy, offline, no ads, logic.
- **Metadata to prepare:** category (Puzzle / Adventure), age rating (IARC), privacy policy URL, support URL, contact email, version 1.0.0 build number, copyright "© 2026 WaterWheelSite" (pending owner confirmation).

### 3.3 Store publish package checklist

- [ ] Icon + feature graphic + 6 captured screenshots within current limits (`POL-007`/`POL-008`, verify).
- [ ] Short/long description proofread; no unverifiable claims.
- [ ] Privacy policy URL live; data safety (Google) and app privacy (Apple) answered consistently with `analytics-privacy.md`.
- [ ] Age rating questionnaire submitted (IARC).
- [ ] Content rating + target audience 13+ set; not child-directed.
- [ ] Build uploaded with version + build number matching Credits.
- [ ] Store listing translation deferred (English only, ASM-013).

## 4. Soft launch, launch and 90-day post-launch plan (Standard checklist)

### 4.1 Soft launch (2–4 weeks, `ASM`)

- Limited-region release on Android (one small English-speaking market) + TestFlight for iOS; desktop build to 20–50 testers.
- Watch: funnel by room (win rate, undo rate, stuck-state rate, restarts, hints, bump share), memory gateway/inner completion, story skip rate, crash-free sessions, ANR, review sentiment, accessibility feedback.
- Go/no-go gates: no room below 70 % win rate; undo rate ≤ 8/room; crash-free ≥ 99.5 %; Thank You Test sentiment positive; zero P0/P1 bugs; any threshold miss → design fix + DEC + re-check before wide launch.

### 4.2 Launch / update checklist

- Store pages live (all targets); privacy policy URL; support email monitored; version 1.0.0 build verified on device matrix; rollback plan ready (§4.3); release notes written; press kit (`AST-STORE-004`) available.
- Launch-day checks: crash-free rate, analytics consent rate (informational), ratings/comments, store review issues.

### 4.3 90-day post-launch plan (rollback / kill switches on every change)

- Hotfix process: patch build replaces previous version; client content is bundled so fixes ship as new builds; feature flags (`tutorial_enabled`, `hint_tier3_enabled`, `stuck_bubble_enabled`, `vfx_quality`) can disable problematic features; staged rollout pause = rollback.
- Weeks 1–2: monitor crashes/ANRs, review feedback; hotfix P0 only.
- Weeks 3–6: fair-rooms pass (undo rate, stuck rate, abandon) as patch 1.0.x; fix copy/clarity issues; no new mechanics.
- Weeks 7–12: decide on one backlog item only (e.g., language pack or mac build); re-run ethics audit + affected tests before any update; never add ads/IAP/streaks/timers without new DEC and full re-audit.
- Kill switch / content-off: `analytics_enabled` off stops transmission; `tutorial_enabled` off hides prompts; `stuck_bubble_enabled` off hides stuck bubble; no remote code loading.

## 5. Legal, privacy and compliance

### 5.1 Ethics / policy summary

- Ethics Audit: `ethics-audit.md` — 34 rows, all **PASS at design level**, 0 open FIX; build verification `TC-ETH-001..004` pending (Gate 6 `HOLD`). Compliance sign-off owner: producer/legal reviewer (pending).
- Every hard rule of `references/ethics.md` is satisfied by design: no paid randomness/gambling (no payments at all), no fake urgency, free completion, no guilt/shame, clean stopping points, truthful readouts, no purchase prompts (none exist), ads N/A, children protected, accessibility mandatory, real consent, no guaranteed claims.

### 5.2 Age rating and content descriptors

- **Target audience:** 13+ teen/adult, family-safe content (ASM-004; OQ-008). **Child-directed status:** not child-directed; no ads, no purchases, no UGC, no social features, no external links beyond licence/privacy pages.
- **Content descriptors prep:** no violence, no blood, no gore, no sexual content, no profanity, no drugs/alcohol/tobacco, no gambling, no horror imagery — "forgotten memories" are warm pastel echoes and the Unmaking is a soft grey mist with no face; mild mystery and mild peril only. No user-generated content, no sharing, no data collection beyond optional analytics.
- **Rating route:** IARC questionnaire (`POL-004`) for Google Play/Apple; expect ESRB E10+/Teen equivalent and PEGI 7/12 (ASM; verify outcome). Answer truthfully: no ads, no IAP, no tracking, optional analytics.
- **Parent/age gate:** `N/A — no purchases, no external purchase flows, no UGC/chat, no external links to social platforms; licence/privacy URLs are informational`.

### 5.3 Privacy policy and data inventory

| Data item | Purpose | Required? | Legal basis (to confirm with legal) | Collected from | Shared with | Retention | Deletion method | Consent category | Child rule |
|---|---|---|---|---|---|---|---|---|---|
| Random `install_id` (UUID, resettable) | Dedupe and stitch sessions | Optional (analytics only) | Consent | Device-generated | Analytics service provider only (processor) | Until app data cleared or 24 months (ASM) | Clear app data / reinstall / contact support | Analytics | Same; no personal data |
| `session_id` (random UUID) | Session length/pacing | Optional | Consent | Device-generated | Same | Session; aggregated afterwards | Superseded by install reset | Analytics | Same |
| Usage events `ANL-001..030` (room progress, actions, undos, hints, settings, story skip) | Balance difficulty, undo/hint reliance, special-crate clarity, pacing, technical health | Optional | Consent | Player activity | Same | 24 months (ASM) | Delete by install ID on request / clearing app data stops future collection | Analytics | Same; 13+ audience; no personal data |
| Consent state (on/off, timestamp, surface) | Respect player's choice | Local only | Legitimate interest / legal obligation | Player choice | Never shared | Device lifetime | Clear app data / toggle in Settings | Consent | Same |
| Save data (`save.json`: progress, restored rooms, inner flags, shards, memories, beats, settings) | Game progress and settings | Required for play | Contract/legitimate interest | Player play | Never shared; stays on device | Until uninstall / new game | Clear app data / in-game new game | Not collected (local only) | Same |
| Error codes `ERR-*` via `ANL-022/023` | Technical health | Optional | Consent | App | Analytics provider only | 12 months (ASM) | Same as events | Analytics | Same; sanitized, no paths/PII |
| Local logs (dev builds only) | Debugging | Not in release | — | Device | Never in release | — | — | — | — |

- **Not collected or requested (explicit):** name, email, account, phone, contacts, location (precise or coarse), advertising ID (no IDFA/GAID), photos, camera, microphone, installed apps, clipboard, free-text input, payment data (stores handle payments; no IAP anyway), device serials.
- **Privacy policy outline (for the live URL):** what we collect (optional anonymous usage data + local save on device); why (balance difficulty and puzzle clarity, fix errors); legal basis/consent; what we never collect; sharing (analytics processor only); retention (24 months); your rights (access/deletion/withdraw consent — in-app Settings + contact email); children (13+, no personal data); third parties (analytics processor; app stores as distributors); changes to policy; contact. **Consent flow summary:** `SCR-SYS-03` on first launch after Boot, default off, equal Share / Don't share, dismiss/skip = off; changeable in Settings; withdrawal stops events and deletes queue.
- **Regional requirements to verify with legal review before launch:** GDPR (EU/UK), CCPA/CPRA (California), COPPA (US children — not child-directed, 13+), platform data-safety/privacy rules (`POL-001`, `POL-005`, `POL-006`). No POL row is recorded until legal review confirms the source page.
- **Data minimisation:** no location, contacts, microphone, camera or photos requested; no permission prompts beyond none required (device vibration permission only if haptics enabled on Android — verify; internet permission only for consented analytics; no other permissions).
- **Retention/deletion:** aggregates/deletes per schedule above; in-app withdrawal deletes queued events immediately; deletion request via support ("Clear app data / uninstall stops all collection; contact support for prior-data deletion").
- **Children's data:** not child-directed; no behavioural advertising (no ads); minimum analytics only with consent; parent gate not needed (no purchases/UGC/external commercial links); verify COPPA/GDPR-K/family policy with legal.

### 5.4 Ad and IAP disclosures

`N/A — the game contains no ads and no in-app purchases (ASM-003). Store listings state "One-time purchase. No ads. No in-app purchases."` Refunds/support follow the store's standard policy; support contact in store listing and Credits. If OQ-002 changes the business model, this section, `ethics-audit.md`, `module-activation.md`, `analytics-privacy.md` and store disclosures must be redone.

### 5.5 Licence register

| Asset / Package ID | Name | Author / source | Type | Licence | Commercial use? | Attribution? | Modification? | Proof / link | Verification date |
|---|---|---|---|---|---|---|---|---|---|
| `LIC-001` / `AST-FONT-001` | Bitter (SemiBold 600) | Google Fonts (Sol Matas) | Font | SIL Open Font License 1.1 | Yes | No (OFL notice included in Credits) | Yes | https://fonts.google.com/specimen/Bitter + bundled OFL.txt | At download (pending) |
| `LIC-002` / `AST-FONT-002` | Lexend (Regular, SemiBold) | Google Fonts (Bonnie Shaver-Troup, Thomas Jockin et al.) | Font | SIL Open Font License 1.1 | Yes | No (OFL notice included) | Yes | https://fonts.google.com/specimen/Lexend + bundled OFL.txt | At download (pending) |
| `LIC-003` | Unity Editor 6000.3 LTS | Unity Technologies | Tool/engine | Unity Terms of Service / licence tier | Yes (per licence tier) | Per Unity terms | Per Unity terms | Unity licence agreement | At project start (pending) |
| `LIC-004` | Input System package | Unity Technologies | Code package | Unity Companion License | Yes | No | Per licence | Package licence file | At project start (pending) |
| `LIC-005` | Universal RP (URP) | Unity Technologies | Code package | Unity Companion License | Yes | No | Per licence | Package licence file | At project start (pending) |
| `LIC-006` | TextMeshPro / UGUI | Unity Technologies | Code package | Unity Companion License | Yes | No | Per licence | Package licence file | At project start (pending) |
| `LIC-007` | Addressables | Unity Technologies | Code package | Unity Companion License | Yes | No | Per licence | Package licence file | At project start (pending) |
| `LIC-008` | Unity Test Framework | Unity Technologies | Code package | Unity Companion License | Yes | No | Per licence | Package licence file | At project start (pending) |
| `LIC-009` | Unity Localization (evaluate) | Unity Technologies | Code package | Unity Companion License | Yes | No | Per licence | Package licence file | At evaluation (pending) |
| `LIC-010` | Cinemachine (evaluate) | Unity Technologies | Code package | Unity Companion License | Yes | No | Per licence | Package licence file | At evaluation (pending) |
| `LIC-011` / `ORG-PIPE-01` | unity-publishing-pipeline | WaterWheelSite (org-owned private) | Tool | Org-owned internal | Yes (org) | No | Yes (org) | Org repo README | 2026-12-22 |
| `LIC-012` / `ASSETS-01` | All `AST-*` visual assets & `ANM-CHAR-*` sheets | Generated originals for this project (prompts `asset-engine.md`) + human finishing | Art | Project-owned original | Yes | No | Yes | `asset-engine.md` rows + source files | Per asset acceptance |
| `LIC-013` | All `SFX-*`, `MUS-*` | Original commissioned/generated for this project | Audio | Project-owned original (assign rights from composer on contract) | Yes | Per contract (Credits) | Yes | Composer agreement + `asset-engine.md` prompts | Per track acceptance |
| `LIC-014` | This design package (gameplay skill documents) | Internal (WaterWheelSite) | Docs | Internal | Yes (org) | No | Yes | Repo | 2026-12-22 |
| `LIC-015` / `ORG-PLUMBER-02..04` | `plumber-master` reference patterns: `PMInput` dual-backend pointer polling pattern, `PMSfx` prototype placeholder generator (prototype builds only; excluded from release), ASCII grid-rows level-layout convention | WaterWheelSite (org-owned private repo; no licence file present) | Reference pattern | Org-owned internal (no third-party code; written in-house for the org) | Yes (org) | No | Yes | `WaterWheelSite/plumber-master` `PM_Core.cs`, `PM_Board.cs`; reuse rows `ORG-PLUMBER-02..04` | 2026-12-22 |

Every asset/track/package added later must get a licence-register row before merge (`TC-BLD-001` reference validation checks that every `AST-*`/`SFX-*`/`MUS-*` has a licence entry or "generated original" default).

### 5.6 IP clearance

- **Trademark / name search:** "Crate Master — The Architect of Lost Worlds" — run app-store searches, USPTO TESS, EUIPO, UKIPO, and general web search before submission; RSK-016 tracks collision risk (the org has `the-last-architect`, sharing the word "Architect", and `monster-mayhem`, a block-sliding puzzle — both different titles, not referenced or reused). Fallback: choose a new distinctive title via Decision Log and update store/logo/title keys (logo arts `AST-UI-002`, `AST-STORE-002/004` regenerated).
- **"Too similar to existing game" check:** crate-pushing is a genre; this game's distinctive elements are the Memory Crate inner worlds, visible reconstruction blooms, the weight/symbol/special-crate kit, the Milo/Lark/Elias/Unmaking story and the warm handcrafted 2.5D art direction. No existing game's art, characters, names, UI, levels, audio or story is copied; similarity checked by art/design review before launch.
- **Ownership:** all commissioned art/audio/music contracts assign full commercial rights to the project owner; generated assets are project-owned originals; no third-party asset packs are used at launch (if added, licence row required).
- **No copied assets/music:** prompts in `asset-engine.md` explicitly forbid existing IP characters/logos/melodies.

### 5.7 Terms, support and incident handling

- **ToS/EULA:** optional for a premium single-player offline game; store standard EULA applies; a short support FAQ covers: save location (device only), no account, reset progress, accessibility settings, undo/stuck help, refunds via store, contact.
- **Support contact / review response:** support email + FAQ URL on store listing and in Credits; respond to reviews within 3 business days (`ASM`); never argue with negative reviews; collect accessibility feedback for updates.
- **Security note:** no secrets in client; no PII in logs; only internet permission for consented analytics; no other runtime permissions beyond vibration (haptics) if enabled; analytics endpoint HTTPS; no remote code loading.
- **Incident process (privacy / technical incidents — no ads or purchases exist):** detect (alert from `ANL-022/023` spikes or player report) → disable via kill switch / halt rollout → notify producer/legal owner within 24 h (`ASM`) → fix + verify (`TC-ANL-*` / regression) → document in Decision Log and, if personal data affected, follow legal notification duties.

## 6. Acceptance checklist

- [x] Every platform policy item has a `POL` entry with source, date, owner and next review (`registers/policy-register.md` `POL-001`..`POL-010`; URLs checked 2026-12-22 HTTP 200).
- [x] Store assets, copy, preview video plan and screenshot plan are specified per platform (§3).
- [x] Soft launch plan has 2–4 week window, metrics and go/no-go decision gates (`ASM`) (§4.1).
- [x] MVP scope, cut list, roles, milestones, budget assumptions and ≥ 10-row risk register exist (§2; `registers/risk-register.md` 16 rows).
- [x] Age rating, privacy policy outline, data inventory, consent, children's rules and disclosures specified (§5; ads/IAP N/A with reason).
- [x] Every third-party asset/package is in the licence register (§5.5) — verification dates marked pending where the item has not shipped yet; org pattern reuse recorded (`LIC-015`).
- [ ] Trademark and similarity check complete — **planned before store submission (RSK-016); not yet executed**.
- [x] 90-day post-launch plan has rollback/kill switches and review cadence (§4.3).
- [x] Legal/privacy sign-off owner and date recorded — **owner: producer/legal reviewer; date pending (Gate 6 `HOLD`)**.
- [x] No store copy violates `references/ethics.md` rule 15 (no guaranteed retention, revenue or addiction) (`ETH-033`).

**Compliance note:** Standard preset outputs are checklist-level as required. Platform limits are referenced through `POL` rows with "verify current platform policy" where unverified; policy URLs were reachability-checked on 2026-12-22 before recording. Release remains `HOLD — verification pending` in `test-notes.md` §6 until tests, playtests and legal sign-off exist.
