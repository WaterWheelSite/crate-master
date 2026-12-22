# Analytics and Privacy — Crate Master — The Architect of Lost Worlds

Owner module: `modules/analytics-and-privacy.md`. Legal disclosure, data inventory and privacy policy outline live in `release-legal.md` §5. Consent UI lives in `screens-and-ui.md` (`SCR-SYS-03`, `SCR-SYS-02`). Wrapper `GAME-ANALYTICS-01` / `GAME-CONSENT-01` described in `technical-plan.md`.

Activation: **ACTIVE** (Standard preset, minimal consent-gated telemetry to validate difficulty, undo/hint usage, special-crate comprehension and pacing). Business model premium, no ads, no IAP, no notifications, no retention features → no ad, purchase or notification events exist.

All numbers are `ASM`. No personal data is collected.

## 1. Principles and privacy

- **Consent first:** no analytics event of any kind fires before the player explicitly chooses "Share usage data" on `SCR-SYS-03`. Default state is **off**. Declining keeps the game 100 % playable and changes nothing in gameplay, content, hints, story or endings. Consent can be withdrawn at any time from Settings; withdrawal takes effect immediately and queued unsent events are deleted.
- **No personal data:** no names, emails, account IDs, phone numbers, contacts, location, advertising identifiers (no IDFA/GAID), device serials, photos, microphone/camera, free-text input, clipboard or installed-app lists. The only identifier is a **random per-install ID** (UUID generated on device, resettable by clearing app data/reinstall) used solely for dedupe and session stitching.
- **Data minimisation:** only what answers the stated questions (difficulty, undo/hint reliance, special-crate clarity, pacing, technical health). Save data, settings, consent, rebuilt flags, shards and the Ledger stay on-device and are never transmitted.
- **Consent record:** the local consent choice (`on/off`, timestamp) is saved offline and respected offline. The single `consent_changed` event is the only signal sent when the player has accepted; when the player declines, nothing is sent.
- **Offline queue:** consented events are queued when offline (cap **200 events**, oldest dropped first), stored with timestamp and dedupe key, flushed in batches of ≤ 20 on reconnect with exponential backoff (5 s → 10 s → 20 s → 60 s max). Duplicate keys are discarded device-side.
- **Abstract wrapper only:** `GAME-ANALYTICS-01` exposes `Track(eventId, params)`, `SetConsent(bool)`, `Flush()`; no vendor SDK is named in this package and none is hard-wired into gameplay.
- **No PII in logs:** errors are logged as catalog error codes (`ERR-*`) and sanitized context enums; never stack file paths, tokens, save contents or personal data.
- **Child-directed mode:** audience is 13+ (`ASM-004`); no child-directed specific data collection exists because no personal data or advertising ID is collected at all. If OQ-008 changes the audience to under-13, analytics is reduced to on-device-only (no transmission) unless legal review approves otherwise.
- **Warning signs get design fixes:** if telemetry shows frustration or drop-off, the response is to fix the room, puzzle clarity, prompt, timing or copy — never to add pressure, timers, streak guilt, ads or purchases.

## 2. Event schema

All events `snake_case`, version 1, prefixed logically by `ANL` ID in the registry; `install_id` (random UUID) and `session_id` (random UUID per launch) are attached by the wrapper to every event, never as gameplay parameters. Consent category is `Analytics` for all events except `consent_changed` (`Consent`). Every event is `Offline allowed = Yes`.

| Event ID | Event name | Version | When fired | Parameters (name: type, required/optional) | Consent category | Offline allowed? | Dedupe key | Purpose / decision |
|---|---|---|---|---|---|---|---|---|
| `ANL-001` | `app_open` | 1 | Cold start reaches Main Menu, only if consent is already granted | `app_version`:string req; `platform`:enum `ios\|android\|windows\|macos` req | Analytics | Yes | `app_open:{install_id}:{launch_ts}` | Sessions, version/platform mix |
| `ANL-002` | `first_open` | 1 | First Main Menu after install, only if consent granted | `app_version`:string req; `platform`:enum req | Analytics | Yes | `first_open:{install_id}` | Onboarding funnel start |
| `ANL-003` | `session_start` | 1 | Main Menu shown (consented sessions) | `session_id`:uuid req | Analytics | Yes | `session_start:{session_id}` | Session count, length |
| `ANL-004` | `session_end` | 1 | App backgrounded, quit, or consent withdrawn (only if `session_start` was sent) | `session_id`:uuid req; `duration_s`:int req; `reason`:enum `room_complete\|session_goal\|user_quit\|app_backgrounded\|error` req | Analytics | Yes | `session_end:{session_id}` | Session length distribution, quit reasons |
| `ANL-005` | `tutorial_step` | 1 | A tutorial prompt (`TUT-*`) is completed by the taught action | `room_id`:string req; `step_id`:string req (`TUT-001`..`TUT-016`) | Analytics | Yes | `tutorial_step:{install_id}:{room_id}:{step_id}` | Tutorial clarity funnel |
| `ANL-006` | `tutorial_complete` | 1 | First room tutorial steps finished (`TUT-001`, `TUT-002`) | `room_id`:string req | Analytics | Yes | `tutorial_complete:{install_id}` | First-session onboarding success |
| `ANL-007` | `room_start` | 1 | Begin tapped on pre-room card | `room_id`:string req; `chapter`:int req; `type`:enum `tutorial\|standard\|relief\|story\|finale\|expert\|inner` req; `entry`:enum `map\|next\|replay\|memory` req | Analytics | Yes | `room_start:{session_id}:{room_id}:{attempt_seq}` | Room funnel start; replay rate |
| `ANL-008` | `room_complete` | 1 | Room restoration triggered (all slots satisfied, tick end) | `room_id`:string req; `actions_count`:int req; `undos_used`:int req; `hints_used`:int req; `restarts_used`:int req; `clean_run`:bool req; `is_inner`:bool req | Analytics | Yes | `room_complete:{session_id}:{room_id}:{attempt_seq}` | Difficulty curve, undo/hint rates, pacing |
| `ANL-009` | `action_applied` | 1 | A player action input resolves to a tick | `room_id`:string req; `action`:enum `move_left\|move_right\|jump\|rotate\|bump` req; `at_tick`:int req | Analytics | Yes | `action_applied:{session_id}:{room_id}:{action_seq}` | Action mix; bump share (control clarity) |
| `ANL-010` | `undo_used` | 1 | Undo button restores the previous state | `room_id`:string req; `at_tick`:int req; `undo_streak`:int req | Analytics | Yes | `undo_used:{session_id}:{room_id}:{undo_seq}` | Frustration signal; stuck-state tuning |
| `ANL-011` | `restart_used` | 1 | Restart room confirmed | `room_id`:string req; `at_tick`:int req; `undos_before`:int req | Analytics | Yes | `restart_used:{session_id}:{room_id}:{restart_seq}` | Dead-end signal |
| `ANL-012` | `room_quit` | 1 | Back to Map from Pause | `room_id`:string req; `at_tick`:int req; `hints_used`:int req | Analytics | Yes | `room_quit:{session_id}:{room_id}:{quit_seq}` | Abandon signals |
| `ANL-013` | `sight_used` | 1 | Sight overlay held ≥ 300 ms or sticky toggled | `room_id`:string req; `duration_bucket`:enum `short\|medium\|long` req | Analytics | Yes | `sight_used:{session_id}:{room_id}:{sight_seq}` | Assist usage; overlay clarity |
| `ANL-014` | `memory_collected` | 1 | A memory fragment (`MEM-001..024`, `MEM-101..106`) is recorded for the first time on this profile | `memory_id`:string req; `room_id`:string req; `is_inner`:bool req | Analytics | Yes | `memory_collected:{install_id}:{memory_id}` | Story reach; ledger completion |
| `ANL-015` | `hint_used` | 1 | Lark hint popup opened or tier advanced | `room_id`:string req; `tier`:int 1–3 req | Analytics | Yes | `hint_used:{session_id}:{room_id}:{tier_seq}` | Hint reliance per room; tier usefulness |
| `ANL-016` | `rotate_used` | 1 | A rotate action validly turns a rotatable crate | `room_id`:string req; `at_tick`:int req | Analytics | Yes | `rotate_used:{session_id}:{room_id}:{rot_seq}` | Rotate mechanic comprehension |
| `ANL-017` | `special_first_use` | 1 | First valid use in a room of a special crate effect | `room_id`:string req; `special`:enum `wind_push\|float_raise\|light_gate_open\|hover_enter` req; `at_tick`:int req | Analytics | Yes | `special_first_use:{session_id}:{room_id}:{special}` | Special-crate clarity |
| `ANL-018` | `stuck_state_shown` | 1 | Solver reports the current state cannot reach completion and the gentle stuck bubble shows | `room_id`:string req; `at_tick`:int req; `undos_before`:int req | Analytics | Yes | `stuck_state_shown:{session_id}:{room_id}:{stuck_seq}` | Dead-end frequency; room tuning |
| `ANL-019` | `slot_filled` | 1 | A blueprint slot becomes satisfied | `room_id`:string req; `slot_id`:string req; `at_tick`:int req; `slots_remaining`:int req | Analytics | Yes | `slot_filled:{session_id}:{room_id}:{slot_id}:{attempt_seq}` | Progress pacing per room |
| `ANL-020` | `setting_changed` | 1 | Any setting changed in `SCR-SYS-02` | `setting`:enum `sfx_volume\|music_volume\|haptics\|reduced_motion\|high_contrast\|colour_preset\|sticky_sight\|show_weights\|text_size\|tutorial_prompts` req; `value_bucket`:string req | Analytics | Yes | `setting_changed:{install_id}:{setting}:{value_bucket}:{day}` | Accessibility uptake, defaults |
| `ANL-021` | `consent_changed` | 1 | Player chooses Share or Don't share, or toggles in Settings | `consent`:enum `on\|off` req; `surface`:enum `first_launch\|settings` req | Consent | Yes | `consent_changed:{install_id}:{consent_seq}` | Consent audit trail (local; only "on" choices transmitted) |
| `ANL-022` | `error_logged` | 1 | Recoverable/runtime error caught by handler | `error_code`:string req (`ERR-*` catalog); `context`:enum `boot\|room_load\|save\|audio\|ui\|sim` req | Analytics | Yes | `error_logged:{install_id}:{error_code}:{minute_bucket}` | Technical health (sanitized, rate-limited 1/min/code) |
| `ANL-023` | `save_failed` | 1 | Save write fails | `reason`:enum `storage_full\|io_error\|write_failed` req | Analytics | Yes | `save_failed:{install_id}:{reason}:{hour_bucket}` | Save reliability |
| `ANL-024` | `memory_gateway_entered` | 1 | "Enter the memory" tapped on `SCR-PLAY-05` | `room_id`:string req; `inner_room`:string req; `deferred_before`:bool req | Analytics | Yes | `memory_gateway_entered:{session_id}:{room_id}` | Memory Crate flow use; deferral rate |
| `ANL-025` | `memory_hidden_route_revealed` | 1 | Inner memory room solved; hidden route + Memory Shard awarded | `room_id`:string req; `inner_room`:string req; `actions_count`:int req; `undos_used`:int req | Analytics | Yes | `memory_hidden_route_revealed:{install_id}:{room_id}` | Inner-world difficulty; link comprehension |
| `ANL-026` | `story_skipped` | 1 | Skip tapped during a story/memory card | `beat_id`:string req; `at_line`:int 1–3 req | Analytics | Yes | `story_skipped:{session_id}:{beat_id}:{sequence}` | Story pacing (high skip → shorten/move cards) |
| `ANL-027` | `story_completed` | 1 | Story/memory card shown to the end naturally or advanced after last line | `beat_id`:string req; `duration_ms`:int req | Analytics | Yes | `story_completed:{session_id}:{beat_id}:{sequence}` | Story completion vs skip |
| `ANL-028` | `map_opened` | 1 | World Map opened | `from`:enum `menu\|room_complete\|back` req; `restored_count`:int req | Analytics | Yes | `map_opened:{session_id}:{map_seq}` | Navigation flow |
| `ANL-029` | `chapter_complete` | 1 | Chapter closing beat finished/skipped | `chapter`:int req; `actions_total`:int req; `hints_total`:int req; `undos_total`:int req | Analytics | Yes | `chapter_complete:{install_id}:{chapter}` | Chapter completion rate and pacing |
| `ANL-030` | `ending_complete` | 1 | Epilogue card dismissed to menu | `time_to_finish_s`:int req; `memories_collected`:int req (0–30); `shards`:int req (0–6) | Analytics | Yes | `ending_complete:{install_id}` | Full-game completion |

**Events that do NOT exist (explicit N/A):** `ad_offer_*`, `ad_started/completed/failed`, `interstitial_shown`, `purchase_*`, `daily_reward_claimed`, `streak_status`, `notification_opened`, `rate_us_shown`, `booster_used`, `room_fail`, `room_retry` — no ads, IAP, boosters, daily loop, notifications, rate prompts or fail states exist under ASM-003 / ASM-007. They must not be implemented.

**Install/session parameters attached by the wrapper (not listed per row):** `install_id` (random UUID, resettable), `session_id` (random UUID per launch), `app_version` (string), `schema_version` (int). No other automatic parameters; no device model string, no OS user name, no location; optional coarse `locale_language` (e.g., `en`) only if needed for string QA.

## 3. Funnels and healthy-engagement KPIs

All targets are `ASM` starting values; validate after soft launch if one happens; they are informational for a premium game, not growth targets.

| KPI | Formula | Segment / window | Target / healthy range (ASM) | Warning threshold (ASM) | Likely cause | Design action | Owner | Cadence |
|---|---|---|---|---|---|---|---|---|
| Onboarding completion | `tutorial_complete` / `first_open` | First session | ≥ 90 % | < 80 % | Prompt unclear, too long, bug | Rewrite prompt copy `TUT-001/002`, shorten delay | Designer | Weekly during test |
| First-room completion | `room_complete(LVL-01-01)` / `room_start(LVL-01-01)` | First session | ≥ 95 % | < 90 % | Push affordance unclear | Enlarge prompt pointer, strengthen push animation `ANM-OBJ-001` | Designer | Weekly |
| Room funnel win rate | `room_complete` / `room_start` per room | Per room, all sessions | ≥ 85 % (tutorial ≥ 95 %) | < 70 % on any room | Room too hard / confusing | Tune layout, reduce crate count, add teaching step, check dead-end share | Designer | Weekly during playtest |
| Room actions vs solver minimum | median `actions_count` on `room_complete` / `min_ticks` | Per room | ≤ 1.8× `min_ticks` | > 2.5× | Step hard to see; misread rule | Improve prompt art/weights, add Lark tier-1 nudge, revisit teaching | Designer | Weekly |
| Undo rate per room | `undo_used` / `room_start` | Per room | ≤ 3.0 average | > 8.0 | Dead ends or unclear physics | Check `stuck_state_shown`; simplify layout; add prompt; check push/fall clarity | Designer | Weekly |
| Restarts per room | `restart_used` / `room_start` | Per room | ≤ 0.3 average | > 0.8 | Irreversible-feeling dead end | Redesign dead-end geometry; emphasise Undo; check hints | Designer | Weekly |
| Stuck-state rate | rooms with ≥ 1 `stuck_state_shown` / rooms started | Per room | ≤ 20 % | > 35 % | Dead ends easy to reach | Redesign layout so key crates cannot be lost; add stuck-bubble clarity | Designer | Weekly |
| Hint reliance per room | `hint_used` / `room_complete` | Per room | ≤ 1.0 average | > 2.0 | Rule unclear or room unfair | Re-teach rule before room, check solution clarity, add teaching room | Designer | Weekly |
| Sight usage | rooms with ≥ 1 `sight_used` / rooms started | All rooms | 20–80 % (informational) | < 10 % in special-crate rooms | Sight affordance weak | Improve Sight button hint after tutorial rooms | Designer | Weekly |
| Bump share | `action_applied{action:bump}` / `action_applied` | Per room | ≤ 25 % | > 45 % | Controls or blocking unclear | Check input layout; clarify blocking with bump feedback; inspect room | Designer / programmer | Weekly |
| Rotate usage in symbol rooms | rooms with ≥ 1 `rotate_used` / rooms started (rooms with rotatable crates) | Symbol rooms | ≥ 90 % | < 70 % | Rotate control unclear | Emphasise Rotate pad; add tutorial pointer | Designer | Weekly |
| Special-crate first-use rate | rooms with ≥ 1 `special_first_use` / rooms started | Special-crate rooms | ≥ 90 % | < 75 % | Special crate not understood | Re-teach with Sight radius; improve badge/glow; check room geometry | Designer | Weekly |
| Abandon rate per room | `room_quit` / `room_start` | Per room | ≤ 6 % | > 12 % | Frustration or pacing break | Review undo/stuck metrics; simplify room; check story placement | Designer | Weekly |
| Memory Crate entry rate | `memory_gateway_entered` / outer `room_complete` of Memory rooms | Memory rooms | ≥ 85 % | < 65 % | Gateway unclear or deferred too easily | Clarify `SCR-PLAY-05` copy; re-offer after summary; check room card button | Designer | Weekly |
| Inner-world completion | `memory_hidden_route_revealed` / `memory_gateway_entered` | Inner rooms | ≥ 85 % | < 70 % | Inner room too hard | Tune inner room; reduce crates/slots; add hints | Designer | Weekly |
| Story card skip rate | `story_skipped` / (`story_completed` + `story_skipped`) | Per beat/memory | ≤ 35 % | > 60 % | Card too long or poorly placed | Shorten lines, move card after Room Complete | Narrative designer | Weekly |
| Chapter completion | `chapter_complete(ch)` / `room_start(first room of ch)` | Per chapter | Ch1 ≥ 90 %, Ch2 ≥ 80 %, Ch3 ≥ 70 %, Ch4 ≥ 60 % | 15 pts below target | Difficulty wall or fatigue | Inspect room funnel for the failing room; add relief | Designer | Weekly during test |
| Full-game completion | `ending_complete` / `first_open` | All time | ≥ 50 % (cohort, informational) | < 30 % | Late-game difficulty or pacing | Tune Ch4 rooms, shorten expert rooms | Designer | Monthly |
| Session length | median `duration_s` from `session_end` | Sessions | 10–20 min | < 6 min or > 45 min | Pacing | Check room length & stopping cues | Designer | Weekly |
| Rooms per session | `room_complete` / `session_start` | Sessions | 2–4 | < 1.5 | Room too long / frustrating | Shorten rooms, check abandonment | Designer | Weekly |
| Accessibility uptake | share of `setting_changed` with `reduced_motion=on`, `text_size=150`, `colour_preset=high-distinction` | All time | informational | — | — | Ensure modes respected; no design change required | Designer | Monthly |
| Crash-free sessions | sessions without fatal `error_logged` / sessions | Rolling 7 days | ≥ 99.5 % | < 99 % | Defect | Hotfix P0 | Programmer | Per build/release |
| Save failure rate | `save_failed` / sessions | Rolling 7 days | ≤ 0.5 % | > 2 % | Storage / IO bug | Fix write path, inspect device storage cases | Programmer | Per build |
| D1 / D7 return (informational only) | returning installs / installs | Cohort | Not a KPI target (premium story game; no retention features) | — | — | Never add streaks/notifications/ads to raise it | — | Post-launch review only |
| Thank You Test | playtest yes/no + optional store sentiment | Playtest rounds | ≥ 4/5 yes in prototype round | < 3/5 yes | Experience mismatch | Revise prototype before content production | Designer | Per playtest round |

**Decision rules (mandatory):** when any warning threshold is crossed, the owner applies a **design fix** in the next build and logs a `DEC` when the fix changes a rule or number. Never respond with pressure mechanics, timers, streak guilt, ads, purchases or grind. If a `room_quit` spike coincides with a story card, move the card to Room Complete.

## 4. Technical health

- Tracked via `ANL-022 error_logged`, `ANL-023 save_failed`, session start/end and the wrapper's fatal-hook that records a sanitized `ERR-*` code on next launch.
- Error code catalog example: `ERR-ROOM-001` room data failed validation; `ERR-ROOM-002` room scene load timeout; `ERR-ROOM-003` solver/validator mismatch reported at runtime; `ERR-SIM-001` determinism self-check failed; `ERR-SAVE-001` atomic replace failed; `ERR-SAVE-002` backup restore used; `ERR-AUDIO-001` clip missing; `ERR-UI-001` navigation target missing. Catalog lives in `technical-plan.md`.
- Log sanitization: logs contain event name, error code, room/screen ID and timestamps only; no file paths, no save blobs, no device/user identifiers.
- No automatic crash-reporting SDK ships without the same consent gate; if a platform crash reporter is used it is mentioned in the privacy policy and governed by `POL` rows (`release-legal.md`).

## 5. Experimentation and safeguards

- **Feature flags / kill switches (`GAME-FLAGS`, local config + optional remote config not required):** `tutorial_enabled`, `hint_tier3_enabled`, `stuck_bubble_enabled`, `vfx_quality` (low/high for low-end), `analytics_enabled` (default off until consent). Every flag has a safe default when config is unavailable; the game is fully playable with all remote config missing.
- **A/B tests:** limited to presentation and clarity: tutorial prompt wording, hint tier-1 text, pacing of memory cards (auto-advance delay), Sight radius emphasis. **Never tested:** manipulative pressure, pay-to-win (no payments), hidden costs, reward reduction, darkened patterns, consent wording that nudges acceptance, story framing that shames.
- Each experiment states sample size (≥ 200 completed rooms per arm for room-level metrics, ASM), primary metric, guardrail metrics (room quit rate, undo rate, story skip rate, Thank You Test in playtests) and rollback rule (revert flag if guardrail worsens > 10 %). Results go in `registers/decision-log.md`.

## 6. Acceptance checklist

- [x] Event schema covers required tracking (sessions, tutorial, room start/complete/quit, actions, undo/restart, Sight, rotate, special first use, stuck state, slot fill, memory gateway, hints, settings, consent, errors) with version, parameters, consent category, offline rule, dedupe key and purpose; non-existent categories explicitly N/A.
- [x] No event fires before required consent; reject equals accept; withdrawal works and deletes queued events.
- [x] No PII collected or logged; only a random resettable `install_id`; consent choice stored offline and respected offline.
- [x] Offline queue cap, dedupe, batching and backoff defined.
- [x] KPIs have formula, segment, target, warning threshold, likely cause, design action, owner and cadence; push-puzzle fairness guards (undo rate, stuck-state rate, bump share) included.
- [x] Decision rules forbid manipulative responses; experimentation safeguards and kill switches listed.
- [x] Technical health error catalog and log sanitization rules defined.

**Compliance note:** `ANL-001`..`ANL-030` are registered in `registers/id-registry.md` and traced in `registers/traceability.csv` (`analytics-privacy.md` owns only the event schema; screen triggers are in `screens-and-ui.md` §2; consent UI in `SCR-SYS-03`). This file adds no ad, IAP, notification or retention events because those features do not exist (ASM-003).
