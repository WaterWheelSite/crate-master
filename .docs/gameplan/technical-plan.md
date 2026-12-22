# Unity Technical Plan — Crate Master — The Architect of Lost Worlds

Owner module: `modules/unity-engineering.md`. General principles live in `references/unity-production-standards.md`; dimension rules in `references/dimension-and-camera-guide.md`; domain rules in `mechanics.md` + `simulation.md`; data format in `levels.md` / `simulation.md` §7.3; test design in `test-notes.md`; reuse decisions in `reuse-register.csv`.

Conventions: `ASM` on all unvalidated numbers. No vendor/SDK names for analytics, crash reporting, IAP, consent or notifications — those sit behind abstract interfaces (and ads/IAP/notifications do not exist in this game).

## 1. Technical baseline

| Item | Decision | Exact version or rule | Reason | Owner |
|---|---|---|---|---|
| Unity version | LTS version policy | **Unity 6000.3 LTS** — record exact patch at project start; org tooling evidence references editor `6000.3.30f1` (FACT-PROJECT: `WaterWheelSite/unity-publishing-pipeline` README). Verify current LTS at project start | Stability, long-term support | Programmer |
| Render pipeline | URP (Universal Render Pipeline) with **2D Renderer + 2D Lights** and post-processing (bloom, vignette) | URP 17.x bundled with Unity 6000.3 LTS | 2.5D lighting, magical glow, mobile performance | Programmer |
| Scripting backend | IL2CPP for Android/iOS; Mono only in Editor | IL2CPP | Performance, stripping, store requirements | Programmer |
| Minimum OS / store requirements | Android 8.0 (API 26)+, target the API level currently required by Google Play (`POL-002`, verify at build); iOS 15+ (verify current App Store minimum, `POL-003`); Windows 10 64-bit, macOS 12+ | Verify current platform policy (`POL`) | Compatibility | Programmer |
| Input | Unity **Input System** package 1.x behind `GAME-INPUT-01` intent layer; dual-backend pointer polling pattern from `PMInput` (`ORG-PLUMBER-02`) | Touch (control pad), mouse, keyboard, optional gamepad | Touch/mouse/keyboard parity | Programmer |
| UI text | TextMeshPro (UGUI) with `LocalizedText` component | TMP 3.x bundled | Crisp scalable text, string keys | Programmer |
| 2D tools | Sprites, Sorting Groups, 2D Lights, Sprite Atlas, Animation/TweenDriver, particle systems; no 3D physics/nav | — | Match 2.5D sprite representation (ASM-015) | Programmer |
| Data format | Room definitions: JSON (`room-schema/1`, `data/rooms/*.json`, validated) loaded into POCO models; config via ScriptableObjects; save via JSON | — | Designer workflow, validation, determinism | Programmer + designer |
| Testing | Unity Test Framework (EditMode + PlayMode) + BFS solver replay bot + determinism harness | UTF 1.4.x bundled | Automated regression | Programmer |
| Localization | Keyed string table (`Strings_en.json` / ScriptableObject) via `GAME-LOCALIZATION-01`; Unity Localization package evaluated at implementation | English launch (`ASM-013`) | String keys, no baked text | Programmer |
| Version control | Git with Git LFS for binary art/audio sources; `.gitignore` at repo root (Unity-generated folders, `.claude/`, secrets) | LFS for `*.png`, `*.psd`, `*.wav`, `*.ogg`, `*.fbx` in `ArtSource/` | Team workflow | Programmer |
| Build automation | Adopt `WaterWheelSite/unity-publishing-pipeline` via `CONFIGURE` (reuse row `ORG-PIPE-01`) for profile-driven builds; fallback manual Unity CLI batch build | Python 3.11+, Unity build modules | Consistent per-target builds | Producer |

## 2. Architecture and key systems

Layers (aligned to `references/unity-production-standards.md` §2, scaled to project size):

- `Game.Domain` — pure C# rules: `CrateSim` (`InitState`, `ApplyAction`, `Derive`, `Step == ApplyAction(+tick)`), cell/crate/mechanism rule tables, `SimState`, `Derived`, `HintStep` types. No UnityEngine types.
- `Game.Application` — `RoomSession` state machine (action intake, tick-resolution animation window, Undo history stack, Restart, Pause, Memory Crate gateway, restoration sequence, complete transition, replay log), `ProgressService` (restored rooms, outer/inner solve flags, memories, shards, ledger), `HintService`, `StuckService`, `TutorialService`, `ConsentService`.
- `Game.Infrastructure` — `SaveService`, `AnalyticsRecorder` (abstract adapter), `LocalizationTable`, `PlatformLifecycle`.
- `Game.Presentation` — MonoBehaviours: `RoomViewBuilder`, `CellViewPool`, `CrateView`, `MechanismView`, `MiloView`, `LarkView`, `VfxDirector`, `CameraRig`, `AudioManager`, UI screens/popups, `TweenDriver`.
- `Game.Content` — ScriptableObjects: `RoomCatalog`, `ChapterConfig`, `GameConfig`, `StringsTable`; room JSON under `StreamingAssets/data/rooms/` (or Addressable TextAssets) validated at build.
- `Game.Tests` — EditMode (sim rules, solver, validator, save, analytics recorder) and PlayMode (flows, UI smoke, input).

**Action-tick driver:** the simulation is turn-based — time advances only on a player action. On each action input, `RoomSession` (state `SYS-006`) calls `CrateSim.ApplyAction(state, action)` immediately, stores the previous state on the Undo stack, enters `SYS-007 RESOLVING` for ≤ 250 ms while `VfxDirector.SyncFromState(prev, cur, tickAlpha)` animates crate slides/falls, Milo steps/hops, gate slides and float rises, and returns to `SYS-006`. Up to 2 further inputs are buffered in order. Undo/Restart/Pause/Sight/Hint never advance the tick.

**Scene loading:** `Boot` (bootstrap services, load save/config/strings) → `Main` (Menu, World Map, Memory Crate Ledger, overlays) → `Gameplay` (single scene; outer and inner memory rooms assembled from data into pooled cell/crate/mechanism views; per-chapter art/audio groups loaded on demand and unloaded on return to map; ≤ 0.8 s room load target). Overlays are prefabs instantiated additively. Object pooling for cell views (room size), crate views (≤ 5), particles, toasts, list items.

**Key system table**

| System | Responsibilities | Interface / events | Failure and offline behaviour | Test hooks |
|---|---|---|---|---|
| Input (`GAME-INPUT-01`) | Map touch pad / mouse / keyboard / controller to intents; inspect focus; camera drag | `IInputIntents`: MoveLeft, MoveRight, JumpClimb, Rotate, Undo, Restart, SightHold, Hint, Pause, Skip, PanCamera; events | Input ignored while paused/overlay; buffered ≤ 2 during `SYS-007`; device disconnect → keyboard/mouse still works; 150 ms action debounce, 300 ms nav debounce | `FakeInputSource` in PlayMode tests; TC-INP-001..004 |
| Room content loader (`GAME-ROOM-01`) | Load JSON → validate schema → build `RoomDefinition` → hand to view; link `inner_room` | `LoadRoom(roomId)`, `ValidateRoom(def) → ValidationReport`, `LoadInner(outerId)` | Invalid room → `SYS-015` error dialog + log `ERR-ROOM-001`; previous room remains completable | Validator unit tests with corrupt fixtures; TC-DAT-001..003 |
| Crate simulation (`GAME-SIM-01`) | Pure deterministic action step: walk/push/jump/rotate, gravity, wind, plates/gates, seals, light-gates, floats, hover, slots, completion | `InitState(room)`; `ApplyAction(state, action) → state`; `Derive(room, state) → Derived`; `StateKey(state)` | Pure function never throws on valid rooms; invalid actions = bump; solver/validator reject illegal data before runtime | EditMode rule tests; 100-run determinism; TC-GP-001..012 |
| Room session (`GAME-SESSION-01`) | State machine (`SYS-001..SYS-015`), action intake, undo stack, restart, pause, memory gateway, restoration sequence, complete transition, replay log | `StartRoom(def)`, `DoAction(action)`, `Undo()`, `Restart()`, `Pause()`, `Resume()`, events `SlotFilled`, `RoomRestored`, `InnerEntered`, `ShardAwarded`, `RoomCompleted`, `MemoryShown`, `Stuck` | No physics; invalid actions = bump; app background auto-pauses + saves | PlayMode flow tests; TC-GP-013..016 |
| Solver/hints (`GAME-SOLVER-01`) | BFS over `(Milo cell+facing, crates cells+facings)`; shortest action sequence; solvability check from current state → stuck detection | `Solve(def) → Solution`, `NextStep(def, state) → HintStep`, `CanReachGoal(def, state) → bool` | If search limit hit → validator fails room; runtime stuck check runs on a small budget (< 50 ms, ASM) from current state; hints computed at room load / on request | Solver replay of all 30 rooms; TC-GP-017..020 |
| Progress (`GAME-PROGRESS-01`) | Room completion, sequential unlocks, chapters, restored flags, outer/inner solve flags, memory fragments, Memory Shards, hidden-route flags, ledger | `CompleteOuter(id)`, `CompleteInner(id)`, `IsUnlocked(id)`, `IsRestored(id)`, `RecordMemory(memId)`, `AwardShard(outerId)`, `GetLedger()` | Write-through to save; works offline only | TC-PRG-001..004 |
| Save (`GAME-SAVE-01`) | Versioned atomic JSON save + backup + migration + corruption fallback | `Save(SaveData)`, `Load() → SaveData`, `TryRestoreBackup()` | Storage full/IO error → keep previous save + backup, warn via `SCR-SYS-05`, `ANL-023`; continue in memory | TC-SAV-001..006; fault-injection adapter |
| Tutorial service (`GAME-TUTORIAL-01`) | Prompt state per room, skip all, replay, persistent flags; stuck bubble rule; hint tier cycling | `ShowFor(roomId, state)`, `SkipAll()`, `ReplayTips()`, `NextHint()`, `OfferStuckNudge()` | Missing string key → key name shown, logged | TC-TUT-001..004 |
| Audio manager (`GAME-AUDIO-01`) | Music base + rebuilt layer crossfade, ducking, SFX voice pool, quiet dip, haptics | `PlayMusic(id)`, `SetRebuiltLayer(float)`, `PlaySfx(id)`, `Duck(db, ms)`, `Haptic(id)`, mixer get/set | Missing clip → silent + `ERR-AUDIO-001`; focus loss ducks/mutes and restores | Recorder adapter counts calls; TC-AUD-001..010 |
| Analytics wrapper (`GAME-ANALYTICS-01`) | Event schema, consent gate, queue cap 200, dedupe, PII-free | `Track(eventId, params)`, `SetConsent(bool)`, `Flush()` | No consent → no-op; offline → queue capped; provider failure → retry backoff, never blocks game | `RecordingAnalyticsAdapter`; TC-ANL-001..006 |
| Consent (`GAME-CONSENT-01`) | Store/read consent, first-launch flow, withdrawal deletes queue | `GetConsent()`, `SetConsent(bool)`, `OnConsentChanged` | Default off; choice saved offline; rejecting changes nothing in play | TC-ANL-001..004 |
| Localization (`GAME-LOCALIZATION-01`) | Key lookup, text-size scaling, font fallback | `Get(key)`, `SetLanguage(code)`, `SetTextScale(1.0/1.5)` | Missing key → fallback English + visible key in dev builds | Pseudo-localization test; TC-A11Y-007..009 |
| UI manager (`GAME-UI-01`) | Screen stack, popups, back, focus, debounce, safe-area root, toasts, HUD binding | `Push(screen)`, `Pop()`, `ShowPopup(id)`, `Back()` | Missing target → ignore + log `ERR-UI-001`; rapid taps debounced | PlayMode UI smoke; TC-UI-001..014 |
| Camera rig (`GAME-CAM-01`) | Clamped horizontal framing across 16–40 col rooms with HUD margins, pan follow, parallax factors, cinematic transitions, memory push-in | `PlayIntro(room)`, `Follow(targetCell)`, `PanBy(dx)`, `ClampToRoom()`, `PlayMemoryShot(id)` | Reduced motion → instant cuts/jumps | TC-ANI-004 |
| VFX director (`GAME-VFX-01`) | Cell/crate views sync from sim state; tick interpolation; colour-combo steps; mechanism wakes; reconstruction bloom; portal/memory sequences; flash limiter | `SyncFromState(prev, cur, alpha)`, `PlayCombo(step)`, `PlayRestore(roomId)`, `PlayPortal(open)`, `PlayHiddenRoute()`, `SetReducedMotion(bool)` | Reduced motion → static substitutes; flash limiter caps local pulses | Flash analysis TC-A11Y-005; TC-ANI-001..008 |
| Error handling | Catalog `ERR-*`, sanitized logs, user-friendly dialog | `ErrorBus.Report(code, context)` | Never exposes raw errors/PII; retry loop max 2 | TC-ERR-001 |
| Platform lifecycle (`PlatformLifecycle`) | App pause/resume/focus, Android back, low-memory warning, quit | `OnPause`, `OnResume`, `OnBack`, `OnLowMemory` | Pause + save on background; low memory → trim pools, unload unused chapter assets | TC-PLT-001..004 |
| Feature flags / kill switches | Local config flags: `tutorial_enabled`, `hint_tier3_enabled`, `stuck_bubble_enabled`, `vfx_quality`, `analytics_enabled` | `Flags.Get<T>(id)` | Safe defaults when config missing | Unit tests |

**Explicit N/A systems:** Ad system, IAP system, Notification system, Economy, Timer/Hazard system — `N/A — no ads, IAP, notifications, currency or hazards exist (ASM-003 / ASM-007)`. No interfaces for them are built.

## 3. Save system

- **What is saved (`SaveData` v1):** `schema_version` (int), `profile_created_at`, `tutorial_complete` (bool), `tutorial_seen[]` (prompt IDs), `rooms_completed[]` with `{room_id, actions_count, undos_used, hints_used, restarts_used, clean_run}` (Room Complete facts only), `restored_rooms[]` (permanent flags), `outer_solved[]`, `inner_solved[]` (Memory Crate two-step state), `shards[]` (Memory Shard room IDs), `memories_collected[]` (`MEM-001..024`, `MEM-101..106`), `beats_seen[]` (`STB-*`), `chapters_restored[]`, `ending_seen`, `epilogue_seen`, `current_room_id`, `settings {sfx_volume, music_volume, haptics, reduced_motion, high_contrast, colour_preset, sticky_sight, show_weights, text_size, tutorial_prompts}`, `consent {analytics: bool, decided: bool}`, `stats` (optional light counters). In-room simulation state is **not** persisted: unfinished rooms restart from tick 0; solved rooms are saved on `SYS-010` (before the memory card is shown).
- **When saved:** immediately after `room_outer_complete`, `room_inner_complete` (shard + hidden route), `room_complete`, `chapter_complete`, `ending_complete`, any setting or consent change (debounced 300 ms), and on app pause/background. Rapid saves are debounced.
- **Atomic write:** write `save.tmp` → flush → `File.Replace(save.tmp, save.json, save.bak)`; keep one `save.bak`; max save size **64 KB** (ASM).
- **Corruption recovery:** on load, if `save.json` fails parse/checksum → try `save.bak`; if that fails → show `SCR-SYS-05` ("We couldn't read your saved memories. Start fresh?" Start fresh / Try backup again) and log `ERR-SAVE-002`. Never delete a readable backup until a new save succeeds.
- **Versioning & migration:** `schema_version` integer; migration chain runs sequentially on load; unknown newer version → refuse to overwrite (warn). Example: adding `sticky_sight` in v2 — `v1` lacks the field; migration sets default `false` and bumps version; regression test loads a v1 fixture.
- **Clock manipulation:** `N/A — no timers tied to wall clock, streaks, daily rewards or offline earnings exist`.
- **Offline / no-cloud:** everything is local (`Application.persistentDataPath/save.json`); no cloud save; reinstall clears progress (store listing states "Progress is saved on this device"). No account exists.
- **Save tests (`TC-SAV-001..006`):** kill mid-write (temp file ignored); storage full; corrupted main file → backup; corrupt both → safe reset dialog; rapid saves; v1→v2 migration fixture; app background during save; reinstall = fresh profile.

## 4. Determinism and repeatability

- **Physics determinism plan: `N/A — deterministic rules only; no Unity physics (Rigidbody/Collider physics) is used for gameplay outcomes`.** Push, gravity, wind, hover, plates, gates, seals, light-gates, floats and completion are grid logic defined in `simulation.md` §3–§4.
- **Tick purity:** `ApplyAction`/`Derive` use integers, enums and IDs only; no `Time.*`, no `UnityEngine.Random`, no float comparisons; fixed orders (crate ID order, bottom-up rows for gravity, facing→above→below→behind for rotate, fixed derived evaluation order). State key = canonical string of Milo + crates.
- **Repeatability proof:** 100 replays of 20 representative room scenarios (9 sample rooms + 11 synthetic: stack weight with Milo, wind chain, hover crate, float radius boundary, seal facing, push into air, chain-push rejection, bump, multi-fall column, gate open support, light radius boundary) produce identical state keys at every action tick on at least two device classes — `TC-GP-001`, `TC-PRF-003`; solver replay must reproduce authored `expected.min_ticks` for all 30 room records (`TC-DAT-002`).
- **Seeded randomness:** gameplay uses none. Cosmetic pitch variation (±2–4 %) uses a per-session seeded `IRandomService` logged for QA replay; cosmetic seed never affects logical state.
- **Stuck / soft-lock:** Undo and Restart always available; no fail state; solver verifies every room solvable from initial state and detects dead states for the gentle stuck bubble.
- **Low FPS / resume:** action resolution animation is presentation-only; input buffered ≤ 2; on resume the room is rebuilt from initial state (unfinished).

## 5. Performance budgets

All values `ASM` starting budgets; profile on real devices and tune. **Target 60 FPS, never below 30 FPS** everywhere.

| Metric | Low-end Android (2 GB RAM class, 720p–1080p) | Mid Android | High Android | Desktop (Windows/macOS) | Notes |
|---|---|---|---|---|---|
| Target FPS | 60 target, floor 30 | 60 | 60 | 60 | Validate on real devices |
| Draw calls (room) | ≤ 90 | ≤ 120 | ≤ 150 | ≤ 150 | Sprite atlases + SRP batcher; cell pooling |
| Working memory | ≤ 500 MB | ≤ 750 MB | ≤ 950 MB | ≤ 1.3 GB | Measure with Memory Profiler |
| Install / build size | ≤ 140 MB AAB | ≤ 140 MB | ≤ 140 MB | ≤ 280 MB | 4 chapter atlas sets + audio; verify store limits via `POL` |
| Cold start → Main Menu | ≤ 3.5 s | ≤ 2.5 s | ≤ 2.0 s | ≤ 2.0 s | From tap to interactive menu |
| Room load (map → ACTIVE) | ≤ 0.8 s | ≤ 0.6 s | ≤ 0.5 s | ≤ 0.5 s | Chapter assets preloaded; cell pool warm |
| Action resolve animation | ≤ 250 ms (tick budget) | ≤ 250 ms | ≤ 250 ms | ≤ 250 ms | Interpolation window; input buffered |
| Restart to playable | ≤ 0.5 s | ≤ 0.4 s | ≤ 0.3 s | ≤ 0.3 s | `REQ-009` |
| GC allocation per frame in gameplay | 0 B steady-state (≤ 1 KB transient budget) | 0 B | 0 B | 0 B | No per-frame allocations in HUD hot paths; pooled views/particles |
| Texture memory (in room) | ≤ 180 MB | ≤ 240 MB | ≤ 280 MB | ≤ 340 MB | Per-chapter atlas + UI |
| Audio memory (decoded + compressed) | ≤ 26 MB | ≤ 30 MB | ≤ 34 MB | ≤ 34 MB | Streaming music, mono SFX |
| VFX particle budget (room) | ≤ 120 live particles | ≤ 180 | ≤ 240 | ≤ 240 | `vfx_quality=low` halves counts and disables bloom on particles |
| 30-minute soak | No leaks, stable FPS ≥ 55 (low tier ≥ 45), no memory growth > 10 % | same | same | same | Required before release |

- **Battery / heat check:** 20-minute continuous play on low-end Android with charge delta and thermal throttling observation recorded (ASM; warn if device throttles below 30 FPS).
- **Memory-warning handling:** `OnLowMemory` → clear pools, unload non-current chapter groups, drop asset handles; never crash or lose state.
- **WebGL context loss:** `N/A — no web target at launch (ASM-002)`.
- **Measured in worst-case rooms:** `LVL-04-06` (30 columns, 4 crates, 3 mechanisms + 4 floats + portal + ending lead-in), `LVL-04-05` (30 columns, 6 crates, all special crates), `LVL-03-06` (28 columns, 5 crates, 2 seals + 2 gates + 2 light-gates + floats).
- **Solver/stuck-check budget:** `Solve` for any room < 150 ms at room load on mid device (cache result); stuck check from the current state < 50 ms (ASM; bounded BFS ≤ 50 000 nodes; if the limit is hit the stuck bubble is simply not shown — no false positives because the solver only reports "cannot finish" when the full reachable state space is exhausted). EditMode full-suite replay of 30 rooms < 20 s (ASM; the reference BFS explored ≤ 9 998 states on the hardest sample).

## 6. Platform adaptation

| Platform | Build format and size rule | Session expectation | Features trimmed | Input | Ad flow differences | Save/lifecycle notes |
|---|---|---|---|---|---|---|
| Android | AAB (App Bundle) via Google Play; verify current size limits (`POL-002`) | 10–20 min landscape sessions | Low-end tier: `vfx_quality=low`, fewer ambient dust particles, lower bloom resolution, static hover/portal overlays | Touch control pad primary; gamepad optional | `N/A — no ads` | `persistentDataPath`; back button → Pause/back; onPause saves; Android auto-backup (verify data safety, `POL-005`); target API level per `POL-002` |
| iOS | IPA via App Store / TestFlight; verify current limits (`POL-003`) | same | same tiering | Touch control pad primary; gamepad optional | `N/A — no ads` | back gesture maps to Pause/back; background save; safe-area notch in landscape; App privacy details per `POL-006` |
| Windows / macOS desktop | Standalone (x64, universal macOS); verify notarisation requirements at build (`POL-003`) | Keyboard + mouse sessions | None | Keyboard: ←→/A D move & push, ↑/W Jump, R Rotate, Z Undo, Shift Sight, H Hint, Esc Pause, Q/E pan; mouse clicks the HUD/pad; keyboard-only path supported | `N/A — no ads` | Window resize re-runs CanvasScaler; Alt-Tab focus loss → Pause + duck; quit confirm on Main Menu |

**Policy register:** `registers/policy-register.md` `POL-001`..`POL-010` (checked 2026-12-22, owners and next review dates recorded). Every platform rule in this plan points there with "verify current platform policy" where a limit may change.

**Lifecycle notes:** all platforms — `OnApplicationPause(true)`/focus loss → `SYS-008` pause + atomic save + audio duck/mute; `OnApplicationFocus(true)` → resume fade, re-enable input after 150 ms; low-memory kill → safe because state is saved on pause and completed rooms are atomic. Landscape orientation locked (mobile). Touch/mouse hybrid handled by Input System automatically.

## 7. Build and release

- **Versioning:** semantic version `MAJOR.MINOR.PATCH` + build number (`0.1.0+build.N`); displayed on Splash/Menu/Credits. Version of this design package: `1.0.0`.
- **Build profiles:** `dev` (debug, cheats, verbose logs), `staging` (release rules, test analytics adapter), `release` (stripped, production).
- **Signing:** Android upload keystore stored in secure vault (not in repo); iOS certificates/provisioning via App Store Connect; CI secrets never committed.
- **Artifact naming:** `crate-master_<version>_<platform>_<build>.aab|ipa|zip`; artifacts stored in release storage with checksum.
- **Reproducible build steps (CI):**
  1. Checkout + LFS pull; pin Unity `6000.3.x` patch and package lock file.
  2. Compile all assemblies (no errors; warnings-as-errors on domain).
  3. EditMode tests: crate rules, determinism 100×, solver replay of all 30 room records, room data validation, save migration, analytics recorder.
  4. PlayMode smoke: Boot→Menu→Map→Room→Complete→Pause→Resume; Undo/Restart; Memory Crate gateway; stuck bubble; consent gating; input intents.
  5. Content validation: every room JSON passes schema + solver (all 30; 2 sample JSONs checked in-repo now, remaining 21 authored before beta); every `STB`/`MEM`/`MUS`/`ANM`/`SFX`/`SCR`/`AST`/`ANL` ID referenced exists in the registry; asset reference validation.
  6. Asset validation: import settings, atlas sizes, missing sprites/clips; no `TEMP-ASSET` in staging/release.
  7. Unity batch build per target (or `unity-publishing-pipeline` `build` with project profile).
  8. Size check against budgets; archive artifact + test report.
- **Release checklist (Standard):** all P0/P1 TC pass; zero open P0/P1 defects; ethics audit verified on build; accessibility passes; policy rows re-verified (`POL-001`..`010`); store assets/copy ready (`release-legal.md`); privacy policy URL live; playtest Round 2 pass; cheats stripped proof; licence register complete.
- **Rollback:** app-store release rollback plan (halt staged rollout via Play Console / phased release pause on App Store); desktop: previous installer kept; content is client-bundled so a bad build is replaced by hotfix version, not remote config; feature flags default safe.
- **Debug / cheat menu (QA only):** access: tap the version text 7 times in Settings (dev/staging builds only). Cheats: `unlock all rooms`, `jump to room LVL-XX-XX`, `complete current room`, `show solver next-step overlay`, `show sim state debug overlay` (cells, crates, derived states), `force action resolve`, `spawn crate`, `reset save`, `dump SimState JSON`, `set analytics consent (debug)`. **Strip proof:** all cheat code wrapped in `#if UNITY_EDITOR || DEVELOPMENT_BUILD`; release IL2CPP build automated test scans metadata/strings for cheat symbols and asserts absence (`TC-BLD-001`); cheat entry gesture disabled in release.

## 8. Coding standards and hygiene

- **Naming & folders:** `Game.Domain` uses namespace `CrateMaster.Domain.*` and pure C# (no `UnityEngine` references enforced by asmdef); MonoBehaviours in `Game.Presentation` named `<Feature>View` / `<Feature>Controller`; ScriptableObjects in `Content/`.
- **Rules in one place:** simulation constants live in `Game.Domain/Sim/SimRules.cs` (tick ms, hover/light/water radii, rotate cycle, weight values); presentation reads them, never duplicates numbers.
- **No allocations in hot paths:** `ApplyAction`/`Derive` use small fixed arrays or pooled collections; no LINQ; steady-state zero GC during play (`TC-PRF-002`).
- **Asserts & guards:** `Debug.Assert` for invariants in Editor/dev builds only; player builds validate room JSON at load and fail into `ERR-ROOM-001` dialogs.
- **Data validation gate:** `ValidateRoom` runs as an EditMode test over every JSON in `data/rooms/` and as a build step; a failing room fails CI.
- **Logging:** `ERR-*` codes for errors; no `Debug.Log` in release; conditional compilation for verbose logs.
- **Tests colocated:** `Game.Tests/EditMode` and `Game.Tests/PlayMode` assemblies reference only public domain APIs; test data fixtures in `Tests/Fixtures/`.
- **Code review:** every domain rule change requires a matching EditMode test and re-running the 30-room solver; PR template checklist mirrors `test-notes.md`.
- **No secrets:** keystores, tokens, signing profiles never in repo; `.gitignore` includes `.claude/`, `Library/`, `Temp/`, `Obj/`, `Build/`, `*.keystore`, `*.mobileprovision`.
- **Accessibility hooks:** every text is a key; every interactive control has an accessible label; every animation reads the reduced-motion flag.

## 9. Technical acceptance criteria

- [x] Technical baseline (engine, render pipeline, scripting backend, input, UI, data, testing, localization, VCS, build automation) with exact versions/rules (§1).
- [x] Architecture layers, action-tick driver, scene loading and key system table with interfaces, failure behaviour and test hooks (§2); explicit N/A systems listed.
- [x] Save system: contents (incl. outer/inner solve flags, shards, restored rooms), timing, atomic write, backup, corruption recovery, migration, offline behaviour, test cases (§3).
- [x] Determinism and repeatability plan with fixed orders, state key, 100-run test and solver-replay requirement (§4).
- [x] Performance budgets per device class including VFX particle budget, GC 0 B steady state, soak test and worst-case rooms (§5).
- [x] Platform adaptation for Android, iOS and desktop with policy register references (§6).
- [x] Build/release pipeline, versioning, CI steps, release checklist, rollback, debug menu with strip proof (§7).
- [x] Coding standards and hygiene including rule constants in one place, no hot-path allocations, validation gate (§8).

**Compliance note:** this plan contains no ads, IAP, notification, cloud-save, account, hazard or timer systems (ASM-002/003/007/013). Determinism and solver claims refer to the reference implementation of `simulation.md` run on 2026-12-22 (9 sample rooms verified); the Unity port must reproduce them via `TC-GP-001` and `TC-DAT-002` before any gate can be marked PASS. Policy limits defer to `registers/policy-register.md`.
