# UI, Screens and Design System — Crate Master — The Architect of Lost Worlds

Owner of screens (`SCR-*`), navigation flow, HUD, design tokens, typography, layout, components and the UI/MAP asset inventory (`AST-UI-001..056`, `AST-MAP-001..008`). Rule numbers are owned by `simulation.md`; controls by `mechanics.md`; animation/sound IDs by `animation-audio.md`; art direction overview by `art-assets.md`.

All values are `ASM` starting values. Reference resolution **1920 × 1080 landscape**.

## 1. Screen map and flow

| Screen ID | Name | Type | Reached from | Primary action(s) |
|---|---|---|---|---|
| `SCR-BOOT-01` | Splash & Loading | Full | App launch | Auto → `SCR-MENU-01` (or `SCR-SYS-05` on load failure) |
| `SCR-MENU-01` | Main Menu | Full | Boot, Map, Ledger, Chapter/Ending card | Continue (largest, lower third), World Map, Memory Crate Ledger, Settings, How to Play, Credits |
| `SCR-MENU-02` | World Map | Full | Menu, Room Complete, Chapter card, Pause → Back to map | Select unlocked room; chapter tabs 1–4; open Ledger; back to Menu |
| `SCR-MENU-03` | Memory Crate Ledger | Full | Map, Menu, Room Complete | Browse collected/locked `MEM-001..024` & `MEM-101..106`; replay memory cards/vignettes; view beats `STB-*` and Memory Shards; back |
| `SCR-SYS-01` | Pause | Overlay | Gameplay (CTRL-12) | Resume, Restart room, How to Play, Settings, Back to Map |
| `SCR-SYS-02` | Settings | Overlay (stacked) | Pause, Menu | Audio sliders/toggles, Sticky Sight toggle, Show weights on every crate, Reduced motion, High contrast, Colour-blind preset, Text size 100 % / 150 %, Haptics, Language (English), Privacy & Consent, Reset progress (confirm) |
| `SCR-SYS-03` | Privacy & Consent | Overlay (stacked) | First launch (once), Settings | "Share usage data" / "Don't share" (equal buttons); plain-language list; changeable any time |
| `SCR-SYS-04` | Credits & Licences | Overlay | Menu, Settings | Scrollable credits, font licences (OFL), third-party notices |
| `SCR-SYS-05` | Dialog | Overlay (top) | Any (confirm leave room, restart confirm, error, storage full, corrupted save, exit) | Context actions (e.g., Stay / Leave; Retry / Start fresh) |
| `SCR-SYS-06` | How to Play | Overlay | Menu, Pause, tutorial link | 6 illustrated pages: push & slots, gravity/stack/climb, plates & gates, rotate & seals, special crates (wind/water/light/gravity), Sight/Lark/Undo |
| `SCR-PLAY-01` | Pre-Room Card | Overlay (gameplay) | Room selected on Map | Shows `LVL` id+name, slot count icons, new-mechanic icon, Begin / Back |
| `SCR-PLAY-02` | Gameplay Room + HUD | Full (gameplay) | Pre-room card → `SYS-006` | Play the room (move, push, jump/climb, rotate, Undo, Restart, Sight, Lark hint, Pause) |
| `SCR-PLAY-03` | Story / Memory Card Overlay | Overlay (gameplay) | Restoration sequence (`MEM-*`), chapter/entry beats (`STB-*`) | Read; Next/Skip (CTRL-11); opens Ledger entry on first collection |
| `SCR-PLAY-04` | Restoration Complete | Overlay (gameplay) | After memory card on completion | Next Room (primary if unlocked), Back to Map, Replay room; facts + memory badge |
| `SCR-PLAY-05` | Memory Crate Gateway | Overlay (gameplay) | Outer room of a Memory Crate room restored (or closing memory world) | **Enter the memory** (primary, plays portal) / Not yet (back to summary); returning shows "Hidden route opened — Memory Shard collected" |
| `SCR-PLAY-06` | Hint Popup (Lark) | Panel overlay | Lark button / CTRL-10 | Shows tier 1–3 hint text; advance tier; dismiss by acting or closing |
| `SCR-PLAY-07` | Chapter / Ending Card | Overlay | Chapter intro, chapter closing, ending `STB-038`, epilogue `STB-039` | Continue / Skip; ending → Continue to epilogue → Map (Restored World) |
| `SCR-TUT-01` | Tutorial Coach Overlay | In-game overlay | Room start / first situation (`TUT-*`) | Contextual Lark bubble anchored to a cell or control; no confirm needed; auto-fades after taught action |

Total screens: **18** (1 + 3 + 6 + 6 + 1 + 1 = 18). There is **no fail screen** (no fail state exists, ASM-007). Conditional screens that are `N/A` in this game: Shop/IAP, Ad/Offer, Daily/Reward/Streak/Event, Leaderboard/Social/Friends, Cloud-save conflict, Login/Account, Parent Gate, Rate-Us prompt (post-launch only, not MVP), Video/Cutscene player, Photo mode, Fail/Retry overlay (no fail state). Each is recorded in `GAME-DESIGN.md` §8 and the manifest's `N/A` reasons.

### Flow (every navigation path)

```text
Launch → BOOT-01 → (first launch? yes → SYS-03 consent, once) → MENU-01
MENU-01 → MENU-02 (World Map) [chapter tabs 1–4; locked chapters show lock + "Rebuild Chapter N to open"]
MENU-01 → MENU-03 (Ledger) → back
MENU-01 → SYS-02 → {SYS-03 | SYS-04 | reset-progress SYS-05} → back
MENU-01 → SYS-06 → back          MENU-01 → SYS-04 (Credits) → back
MENU-02 → room node (locked = soft shake + lock tone; available/rebuilt = select) → PLAY-01 → (chapter intro if unseen: PLAY-07) → ROOM_LOAD → PLAY-02 (SYS-006)
PLAY-02 (SYS-006): any action input → SYS-007 RESOLVING (≤ 250 ms) → SYS-006
PLAY-02 → CTRL-12/Esc → SYS-01 (Pause) → Resume | Restart (confirm if ticks > 0) | How to Play (SYS-06) | Settings (SYS-02) | Back to map (confirm → SYS-05) → MENU-02
PLAY-02 → Lark (CTRL-10) → PLAY-06 (hint) → close/act → PLAY-02
PLAY-02 → stuck (solver: state cannot reach completion) → gentle one-time Lark bubble + highlighted Undo chip
PLAY-02 → all slots satisfied → sequence: reconstruction bloom → PLAY-03 Memory Card (outer MEM-id) →
    plain room: PLAY-04 Restoration Complete
    Memory Crate outer room: PLAY-05 Memory Crate Gateway → "Enter the memory" → ROOM_LOAD inner room (LVL-CC-RRM, PLAY-02)
        inner complete → PLAY-03 Inner Memory Card → PLAY-05 (return: hidden route opened + shard) → PLAY-04 Restoration Complete (room fully restored)
        "Not yet" on gateway → PLAY-04 shows "Room restored — the Memory Crate is waiting" (inner room remains available from the map room card / Ledger)
PLAY-04 → Next room → PLAY-01 (next LVL) | Back to Map → MENU-02 | Replay → PLAY-01
PLAY-04 → last room of chapter → PLAY-07 Chapter closing (STB-035/036/037) → MENU-02
PLAY-04 → LVL-04-06M complete → PLAY-03 (MEM-106) → PLAY-07 Ending (STB-038) → PLAY-07 Epilogue (STB-039) → MENU-02 (Restored World map)
Any overlay: Back/Esc closes the top-most overlay first; hardware Back on Android behaves as Esc.
First launch order: BOOT-01 → SYS-03 (consent) → MENU-01. Consent is never shown again unless reopened from Settings.
```

Navigation rules: back closes the top overlay, then the parent; in gameplay Back always opens Pause; navigation inputs are debounced 300 ms and action inputs 150 ms; transitions never auto-advance into a room or memory card.

## 2. Screen specifications

### `SCR-BOOT-01` Splash & Loading
- **Layout:** full-screen deep walnut `--bg-deep`; centred emblem + wordmark (`AST-UI-002`); load bar frame `AST-UI-003` + fill `AST-UI-004` bottom-centre.
- **Elements:** emblem (wooden crate with brass key-spiral); wordmark "CRATE MASTER — THE ARCHITECT OF LOST WORLDS"; version string bottom-right (`ui.version`); short animated wood-shaving glint (`ANM-UI-001`, reduced-motion: static).
- **States:** loading 0–100 % (splash minimum 1.2 s); error → `SCR-SYS-05`.
- **Events:** `session_start`, `app_load_complete`.
- **Acceptance:** cold start to interactive menu ≤ 6 s on minimum device (`TC-PRF-001`); no baked text except wordmark logo (`AST-UI-002`).

### `SCR-MENU-01` Main Menu
- **Layout:** layered 2.5D backdrop (`AST-ENV-001..004` rebuilt variant + `AST-STORE-002` key art dimmed 25 %); left column title lockup; lower-third primary buttons; top-right Settings/Privacy/Credits icons.
- **Elements:** **Continue** (primary, largest, `AST-UI-008/009`; label `menu.continue` + next room name); **World Map** (`AST-UI-010/011`); **Memory Crate Ledger** (shows `n/30` memories and shards); **How to Play**; Settings gear (`AST-UI-012/013`); Credits; tiny honest line "no ads · no purchases · no timers" (`menu.premium_line`).
- **Events:** `menu_shown`, `menu_continue_tapped`.
- **Acceptance:** 3–4 primary actions + secondary; Continue largest in lower third; keyboard reachable in ≤ 6 tabs (`TC-UI-001`, `TC-A11Y-011`).

### `SCR-MENU-02` World Map
- **Layout:** 1920 × 1080 chapter plate (`AST-MAP-001..005`) with safe-area insets; chapter tabs 1–4 top centre (`AST-UI-049` medallions); room nodes as squash-perspective crate tiles (`AST-UI-046/047/048`) laid along each chapter's shelf route; bottom info strip: selected room name, slot count, memory badge / shard glint if restored; inner-memory rooms appear as a small crate badge beside their outer node; bottom-left Ledger shortcut; top-left Back.
- **Elements:** 4 chapter plates + rebuilt overlays (`AST-MAP-006/007`); node states: **locked** (brass padlock + dull walnut), **available** (glowing key-spiral marker + soft pulse `ANM-MAP-001`), **rebuilt** (lit crate tile with sprout & lamps motif + checkmark, `ANM-MAP-002`), plus shard glint for fully restored Memory rooms; rebuilt chapters show lit shelves and threads; caption ribbon `AST-MAP-008` with chapter name + "rebuilt" tag.
- **States:** selecting a node updates the info strip; tap selected/available → `SCR-PLAY-01` (Memory Crate rooms with inner solved skip inner); tap locked → soft shake + `SFX-UI-014` + toast "Rebuild the previous room to open this one."
- **Events:** `map_shown`, `map_chapter_tab`, `map_room_selected`, `map_room_locked_tapped`.
- **Acceptance:** all 30 nodes reachable by keyboard; colour never the only state cue (lock / spark / sprout + label); rebuilt state visible for every restored room after reload (`TC-PRG-002`, `TC-UI-004`).

### `SCR-MENU-03` Memory Crate Ledger
- **Layout:** book-like two-page spread on `--bg-panel`: left page = grid/scroll of `MEM-*` cards (`AST-UI-044`) grouped by chapter, with inner-world cards tagged "Inside the crate"; right page = selected memory detail: vignette illustration, title, narration, room link ("Replay room"), shard badge if collected, and a tab for Chapter Beats (`STB-*`).
- **Elements:** collected cards full colour with emblem; locked cards show a closed crate (`AST-UI-045`) + "Restore room LVL-CC-RR to wake this memory"; locked beats show chapter label only; replay plays the card quietly (`DM-017` first collection only).
- **States:** fresh save shows 30 closed crates + one line "Every crate you rebuild wakes a memory."; focus ring; back returns.
- **Events:** `ledger_shown`, `ledger_memory_opened`, `ledger_memory_replayed`.
- **Acceptance:** all 30 entries + beats present; locked entries never spoil text; replayable without altering save; 150 % text keeps card grid readable (`TC-UI-005`, `TC-A11Y-008`).

### `SCR-SYS-01` Pause
- **Layout:** dim scrim 60 % over the frozen room; centred panel E2 (`AST-UI-006`); vertical buttons: Resume (primary), Restart Room (confirm if ticks > 0), How to Play, Settings, Back to Map (confirm), small consent/privacy link.
- **States:** Undo history preserved across Pause; Restart resets to tick 0.
- **Events:** `pause_opened`, `pause_resume`, `pause_restart`, `pause_to_map`.
- **Acceptance:** opening Pause freezes input immediately (`TC-GP-010`); focus lands on Resume; Esc resumes.

### `SCR-SYS-02` Settings
- **Layout:** stacked overlay panel E2 with scrollable sections: **Audio** (Music slider 0–100, SFX slider 0–100, Haptics toggle); **Accessibility** (Reduced motion, High contrast, Colour-blind state preset [default/High-distinction], Sticky Sight, Show weights on every crate [default ON], Text size [100 %/150 %]); **Gameplay** (Tutorial prompts ON/OFF; Language English); **Privacy** (Analytics consent → `SCR-SYS-03`); **Data** (Reset progress — double confirm via `SCR-SYS-05`); **About** (version, Credits & Licences).
- **States:** toggles real controls; sliders 20 steps; changes apply immediately and persist on close.
- **Events:** `settings_changed` (setting, value bucket — no PII), `settings_shown`.
- **Acceptance:** every accessibility toggle changes behaviour measurably (`TC-A11Y-001..016`); 150 % text does not clip; sliders have ≥ 96 px tall hit areas.

### `SCR-SYS-03` Privacy & Consent
- **Layout:** centred panel E2; title "Help improve Crate Master?"; body explains exactly what is collected if shared (room start/complete, undos, hints used, settings, device class — **no personal data, no ads, no tracking across apps**); two equal-size buttons: **"Share usage data"** and **"Don't share"** (neither pre-selected); link to in-app privacy policy text.
- **States:** first run shows once after Boot; reopen from Settings shows current choice; declining keeps every feature identical.
- **Events:** `consent_shown`, `consent_choice`, `consent_changed`.
- **Acceptance:** default off until explicit choice; no pre-ticked box; equal buttons; decline = accept (`TC-ANL-001..004`, `TC-ETH-001`).

### `SCR-SYS-04` Credits & Licences
- **Layout:** scrollable panel E2: "Crate Master — The Architect of Lost Worlds", design/team credits placeholders (filled at production), fonts Bitter & Lexend (SIL OFL 1.1) with licence viewer, engine Unity notice, privacy policy text, contact placeholder.
- **Acceptance:** all licences in `release-legal.md` §5.5 listed; no external links except optional privacy URL.

### `SCR-SYS-05` Dialog (Confirm / Error / Storage / Exit)
- **Layout:** top-most modal E2, title + 1–3 lines plain text + 1–2 buttons (primary right/bottom, secondary left/top); scrim 50 %.
- **Variants:** Confirm Leave ("Leave this room? Your progress in it is not saved. Rooms you rebuilt stay rebuilt." — Stay / Leave); Restart confirm ("Restart this room from the beginning?" — Keep playing / Restart); Reset progress ("Reset all rebuilt rooms, memory worlds and memories? This cannot be undone." — Cancel / Reset, second confirm); Storage full ("Your device is storing data for too many apps. Free some space and try again." — Retry / Continue); Corrupted save ("We couldn't read your saved memories. Trying the backup…" → "Backup restored — your rebuilt rooms and memories are safe." — Continue, or "We couldn't recover the save. Start fresh?" — Start fresh); Exit app ("Quit Crate Master?" — Stay / Quit).
- **Acceptance:** never raw error codes; back/Esc = secondary choice; focus trapped; alerts announced to screen readers (`TC-ERR-001..004`).

### `SCR-SYS-06` How to Play
- **Layout:** paged panel E2, 6 pages with small animated illustrations (`ANM-UI-021..024`, `ANM-UI-026`, `ANM-UI-027`): 1 Push & slots (walk into crates, blueprint slots, restoration); 2 Gravity, stacking & Jump/climb; 3 Weight, plates & linked gates; 4 Rotate & Memory Seals; 5 Special crates: Wind, Water & floats, Light & light-gates, Gravity & hover; 6 Sight, Lark hints, Undo & Restart. Each page reuses the same glyphs as the HUD.
- **States:** page dots + Prev/Next; last page "Got it"; reachable from Menu and Pause.
- **Acceptance:** every mechanic symbol used in game appears here with its glyph + name; text 150 % scrolls; keyboard navigable.

### `SCR-PLAY-01` Pre-Room Card (overlay)
- **Layout:** E1 panel over a soft-focus room preview; top: "Chapter N · Room K of 6"; room name (display font); centre: slot row (slot icons + count) + new-mechanic chip if the room introduces one; bottom: **Begin** (primary) + **Back**.
- **Events:** `room_card_shown`, `room_start` (on Begin).
- **Acceptance:** preview never spoils solution; no timers; Begin primary in lower third; an "Enter memory world" secondary button shows when the outer room is done and the inner world is still unsolved.

### `SCR-PLAY-02` Gameplay Room + HUD
- **Layout (regions within safe area):**
  - **Top-left:** room name + chapter tag; depth/area tag for inner worlds ("Inside the Village Crate").
  - **Top-centre:** slot checklist (1–4 rows, `AST-UI-041` crates-shaped pips `AST-UI-042/043`, required-crate icon/weight + tick state; for inner worlds the same).
  - **Top-right:** Pause (`AST-UI-037`), Sight (hold/toggle, `AST-UI-035`), Lark hint (`AST-UI-036`), Undo (`AST-UI-033`), Restart (`AST-UI-034`).
  - **Bottom (thumb zone):** on-screen control pad: ◀ (`AST-UI-040`), Jump (`AST-UI-038`), Rotate (`AST-UI-039`), ▶ (`AST-UI-040`); contextual "Undo last action" status text ("Undo: push C2 left") small beside Undo; pan arrows bottom-left when room wider than viewport.
  - **World:** gameplay plane with terrain, crates (weight plates `AST-UI-017` + dots + numerals, symbol faces `AST-UI-018..022`), plates, gates, seals, light-gates, floats, slots; Lark perched near Milo; weight readout on every crate (default ON) and on every plate ("3/3").
  - **Overlays in world:** Sight overlay (`CTRL-09`): plate weight/threshold + link lines to gates (dashed glow), seal symbol + port + required facing arrow, light/water/gravity radius outline on the grid, wind stream arrows, hover cells (leaf-tinted checker), float raise state, slot required-crate ghosts; stuck chip ("This one can't be finished from here — Undo a step or Restart." with Undo highlighted); tutorial bubble (`SCR-TUT-01`); hint panel (`SCR-PLAY-06`); tick-resolution shimmer on action.
- **HUD states:** slot row: empty / filled / satisfied (all filled = restoration); plate chip: weight/threshold (e.g., `2/3`); Undo enabled/disabled; Sight on/off; inner-world badge.
- **Input:** all controls `CTRL-01..13`; action debounce 150 ms; buffered input ≤ 2 during `SYS-007`; focus ring `AST-UI-055`/`AST-VFX-018`.
- **Events:** `room_start`, `action_applied`, `undo_used`, `restart_used`, `sight_used`, `hint_requested`, `rotate_used`, `special_first_use`, `memory_gateway_entered`, `room_outer_complete`, `room_inner_complete`, `room_complete`.
- **Acceptance:** every interactive cell ≥ 96 px (control pad buttons ≥ 120 px); slot checklist and weight readouts readable at 100 %/150 % and in colour-blind preset; HUD never covers the bottom row (camera reserves margins, `ANM-CAM-001`); Undo always works in ≤ 1 frame.

### `SCR-PLAY-03` Story / Memory Card Overlay
- **Layout:** E2 card sliding over the restored room: illustration panel top (vignette `ANM-PLAY-002`, per-chapter memory backdrop + memory figure sprites), title (display), 1–3 narration lines (body), footer: "Memory k of 30 · added to the Memory Crate Ledger" + Next/Skip button (`CTRL-11`).
- **States:** first 0.4 s skip hidden; after 0.4 s skip reveals full text then closes on second press; auto-advance never; pauseable.
- **Events:** `story_beat_shown`, `story_beat_skipped`, `memory_collected` (first time only).
- **Acceptance:** all `MEM-*`/`STB-*` render from string keys; no truncation at 150 %; accessible as labelled dialog.

### `SCR-PLAY-04` Restoration Complete
- **Layout:** E2 panel over the rebuilt room: emblem (`AST-UI-048` motif), "Room Rebuilt" title, room name, memory badge (MEM id + title) and shard badge if collected, facts row: ticks (actions), undos used, hints used, slots filled N/N; buttons: **Next Room** (primary when unlocked; on last room → chapter card), **Back to Map**, **Replay**.
- **Events:** `room_complete` (duration, hints, undos, retries, clean run), `room_complete_next`, `room_complete_replay`.
- **Acceptance:** summary facts only; no score/stars/comparison; save already written before this card is shown (`TC-SAV-001`).

### `SCR-PLAY-05` Memory Crate Gateway (enter / return overlay)
- **Layout:** E2 panel over the Memory Crate room: left: Memory Crate illustration (lid glowing, portal swirl `AST-VFX-010`); title "The {World} Crate is open"; 1–2 lines ("Step inside and rebuild the world it holds — a hidden route will open here."); buttons: **Enter the memory** (primary), **Not yet** (secondary).
- **Return state (after inner completion):** title "Hidden route opened!"; Memory Shard glint `AST-OBJ-021`; line "The world inside remembered you back."; button **Continue** → `SCR-PLAY-04` (room fully restored).
- **Events:** `memory_gateway_shown`, `memory_gateway_entered`, `memory_gateway_deferred`, `memory_hidden_route_revealed`.
- **Acceptance:** skippable after 0.4 s; deferring never loses the gateway (re-open from room card/Ledger); no fail copy; keyboard focus on Enter.

### `SCR-PLAY-06` Hint Popup (Lark)
- **Layout:** E3 tooltip/panel anchored near the Lark button: Lark portrait (`AST-CHAR-002`) + tier label ("Hint 1 of 3 — Nudge" / "Hint 2 of 3 — Highlight" / "Hint 3 of 3 — Show the next step") + 1–2 sentence text; footer small "Hints are always free" note; Close (×) and "Next hint" button.
- **States:** tier increments on Next hint / each Lark tap; tier resets next room; highlight ring in-world for tier 2; ghost preview via Sight for tier 3.
- **Events:** `hint_requested` (room, tier, elapsed_ticks).
- **Acceptance:** hint text matches solver `NextStep` (`TC-GP-020`); no hint ever blocks input; Lark button stays reachable.

### `SCR-PLAY-07` Chapter / Ending Card
- **Layout:** full-screen 2.5D illustration card (`AST-MAP-002..005` / ending `AST-ENV-029/030` + `ANM-PLAY-003/005/007`): chapter numeral medallion, chapter title, 2–4 lines of text, Continue/Skip; ending `STB-038` plays with interactive confirm at start then auto-advances to epilogue `STB-039` card ending with "Continue" → Restored World Map.
- **Events:** `chapter_card_shown`, `chapter_card_skipped`, `ending_seen`.
- **Acceptance:** skippable after 0.8 s (first skip reveals text); ending rewatchable from Ledger; no auto-skip of epilogue.

### `SCR-TUT-01` Tutorial Coach Overlay
- **Layout:** Lark sprite + speech bubble (`AST-UI-014` frame) anchored to the relevant cell or control with a leader line; 1 sentence from `TUT-*`; small "How to play" link; no modal, no dimming.
- **States:** appears once per prompt per profile; fades after the taught action or after 12 s; replayable in How to Play.
- **Events:** `tutorial_shown`, `tutorial_completed`.
- **Acceptance:** prompt never covers the cell it points at; readable at 150 %; announced via accessible label; never blocks input.

## 3. System UI rules applied

- **Main menu:** 3–4 primary actions (Continue, World Map, Memory Crate Ledger, Settings) + secondary How to Play/Credits; Continue is the largest button in the lower third; shows next room name; Settings/sound/consent reachable in one place; first-launch overlay is only the consent dialog. Primary actions lower third for one-hand reach.
- **Back/navigation:** Back closes the top popup first, then the parent; in gameplay Back always opens Pause. Debounce: 300 ms navigation; 150 ms action inputs.
- **Lifecycle:** Pause on focus loss/backgrounding, save immediately, duck audio 6 dB, restore cleanly; desktop focus loss treated identically; audio focus (calls/notifications) ducks and restores.
- **Popup/system rules:** Rate prompt — N/A in MVP (if added post-launch: only after chapter 2 completion, never after a stuck state, max once per 180 days, dismissible equal prominence). Consent — single analytics choice per `analytics-privacy.md`; reopen from Settings. Parent gate — N/A (no account, no personal data, premium). Ad offers — N/A. Offline/error — `SCR-SYS-05` plain language, Retry + continue where possible, never raw codes. Rapid taps — debounced and idempotent (buffer ≤ 2 actions). Toast — never blocks input, auto-dismiss 2.4 s, announced to screen reader, reduced-motion respected.
- **No dark patterns:** no pre-ticked consent; no fake scarcity; no "are you sure you want to quit?" guilt copy; confirm dialogs always name the consequence plainly and default to the safe choice (Stay / Keep playing / Cancel).

## 4. Visual identity and 2.5D look

- **Art-direction summary (owned in full by `art-assets.md` §1):** five adjectives **handcrafted, dusty-warm, storybook, curious, luminous**; mood-board of six reference images in words (`art-assets.md` §1); walnut-brown shelves and brass fittings lit by warm lantern light and the soft glow of magical crates against deep slate shadows; palette warms from dusty grey-brown to lit wood, parchment, brass and fresh green as rooms are rebuilt.
- **2.5D look system (mandatory for all UI panels, buttons, cards, popups, icons and HUD, and for rendered sprites in-world):** 2D game art that reads as soft 3D — never a 3D render.

| Rule | Concrete value (reference 1920 × 1080, `ASM`) |
|---|---|
| Faux lighting | One fixed light direction: **top-left at 45°**. Every element: lit top-left edge highlight, shaded bottom-right edge. |
| Bevels / extrusion | Primary button 10 px; secondary button 8 px; icon button 8 px; segmented control 6 px; panel E1 6 px; popup E2 8 px; toast/tooltip E3 8 px. Top highlight overlay `#FFFFFF` 22 %; bottom lip `#0E0A06`; side shadow `#0E0A06` 55 %. |
| Layered depth | 3 layers per sprite/UI element: back shadow, body, highlight/rim (+ optional inner detail layer); icons 2 layers (body + highlight). |
| Soft drop shadows | E1 offset (0, 6) blur 12 opacity 35 % colour `#0B0704`; E2 (0, 12) blur 24 opacity 45 %; E3 (0, 16) blur 32 opacity 50 %. Shadows fall bottom-right. |
| Gradients / gloss | 2–3 stop vertical gradients: surface `#2A241E` → `#1E1914`; panel `#1A1511` → `#120E0B`; top specular band 30 % height at 12 % white; inner glow on interactive elements `#FFE29A` 18 %. Flat fills only for tiny icons/particles. |
| Ink / outline | 4 px outer outline `#0D0906` rounded joins; 1 px inner contour `#0B0704` at 40 % on UI bodies. In-world sprites: 3–4 px outline `#0D0906`. |
| Perspective cues | Pressable elements carry a subtle top-face lift (top edge 8 % lighter band) and 3° tilt accent on the press; map nodes use squash-perspective rounded crate tiles (24 % height ratio). |
| Texture / material | Subtle 3 % grain noise on panels/backgrounds; walnut wood = warm brown grain; brass = amber specular highlight; parchment = matte cream with deckled edge; magical crates = painted enamel bands with soft inner glow; stone = cool matte. |
| Parallax / atmosphere | Every chapter background has far/mid/near layers + a separate foreground layer; parallax factors (ASM): far 0.15, mid 0.4, near 0.8, foreground 1.2. Rooms scroll horizontally across 1–3 screens. |
| Pressed / raised | Buttons look raised by their bevel height; on press they translate down by that height (primary 10 px, others 8 px) in ≤ 80 ms with shadow shrink + highlight dim; release springs back 160 ms with 6 % overshoot. |
| UI depth stack | E0 world (no shadow) · E1 panels (6 px bevel, shadow 0/6/12 35 %, border `#3A322A`) · E2 popups (8 px bevel, 0/12/24 45 %, border `#584B3E`) · E3 toasts/tooltips (8 px bevel, 0/16/32 50 %, border `#7A6852`). |
| Consistency guard | Every visual prompt in `asset-engine.md` repeats these rules (light 45° top-left, bevel px, outline 4 px `#0D0906`, gradients, soft shadow, walnut/brass/parchment palette). |
| Accessibility guard | High-contrast mode and reduced-motion mode flatten shadows/tilt/bevel motion while keeping shape and contrast; depth never encodes meaning alone. |

## 5. Colour tokens

| Token | Hex | Use | Contrast check |
|---|---|---|---|
| `--bg-deep` | `#0B0704` | App background, scrims | base |
| `--bg-panel` | `#140F0B` | Panel/backing surface | base for text pairs |
| `--surface` | `#1E1914` | Cards, list rows | — |
| `--surface-raised` | `#2A241E` | Raised card / pressed-in areas | — |
| `--border` | `#3A322A` | E1/E2 borders, dividers | non-text ≥ 3:1 on `#140F0B` (verify `TC-A11Y-001`) |
| `--text-primary` | `#F6EEDC` | Body, titles | ≈ 16.1:1 on `#140F0B` ✓ ≥ 4.5:1 |
| `--text-secondary` | `#CDBFA6` | Captions, tags | ≈ 10.4:1 on `#140F0B` ✓ |
| `--accent-amber` | `#FFC857` | Primary accent, primary buttons fill | `#1A1206` text on it: ≈ 13.3:1 ✓ |
| `--accent-brass` | `#C99B3E` | Pressed/primary deep, brass fittings | with `#1A1206` text ≥ 8:1 ✓ |
| `--accent-teal` | `#2E8C7F` | Secondary accent, water/special accents | ≥ 3:1 as UI accent; text uses `--accent-mint` ✓ |
| `--accent-mint` | `#8FE3C0` | Hover/wind accents, links | ≥ 9:1 on `#140F0B` ✓ |
| `--accent-cyan` | `#5CE1E6` | Milestone accent (step 5), info | ≥ 9:1 on `#140F0B` ✓ |
| `--accent-green` | `#8FD16A` | Rebuilt/alive greens, satisfied ticks, leaf | ≥ 7:1 on `#140F0B` ✓ |
| `--accent-earth` | `#C98B5A` | Dusty-earth accents, dry-state props | decorative |
| `--success` | `#6EDB8F` | Checklist tick, slot satisfied | ≥ 8:1 on `#140F0B` ✓ |
| `--warning` | `#FFB454` | Soft warnings (e.g., stuck chip), undo highlight | ≥ 8:1 ✓ |
| `--error` | `#FF7A7A` | Errors / dialog accents only | ≥ 5.5:1 ✓ |
| `--disabled` | `#6A5C52` | Disabled fills/text (exempt from text contrast; paired with lock icon) | 3.1:1 on `#140F0B` (non-text) |
| `--focus-ring` | `#7FD8FF` | 3 px keyboard/controller focus ring + 1 px `#0D0906` outer | ≈ 10.5:1 on `#140F0B` ✓ |
| `--selected` | `#FFE29A` | Selected item fill / underline | ≥ 12:1 ✓ |
| `--pressed` | `#C99B3E` | Pressed primary fill | with `#1A1206` text ≥ 8:1 ✓ |
| `--on-accent` | `#1A1206` | Text on amber fills | 13.3:1 ✓ |

**Weight & symbol kit (colour carries meaning → always paired with shape + numeral/name + pattern):**

| Code | Default hex | Colour-blind-safe ("High-distinction") hex | Shape glyph | Pattern cue | Pitch cue |
|---|---|---|---|---|---|
| Weight 1 (small, light) | `#FFD98A` | `#F0E442` | one dot + numeral 1 on brass plate | single ring | A4 |
| Weight 2 (medium) | `#E0A458` | `#E69F00` | two dots + numeral 2 | double ring | C5 |
| Weight 3 (large, heavy) | `#B5713C` | `#D55E00` | three dots + numeral 3 | triple ring | E5 |
| `key` symbol | `#FFC857` | `#F0E442` | spiral glyph | coiled spiral band | G5 |
| `feather` symbol (wind) | `#BFE3F2` | `#56B4E9` | three-bar feather glyph | diagonal hatching | D5 |
| `wave` symbol (water) | `#4FB3FF` | `#56B4E9` | double wave glyph | wavy double line | A4 |
| `sun` symbol (light) | `#FFB347` | `#E69F00` | disc with rays glyph | radial ticks | E5 |
| `leaf` symbol (gravity) | `#8FD16A` | `#009E73` | two-lobe leaf glyph | leaf-vein chevrons | C5 |

All glyphs are verified ≥ 3:1 against the gameplay backdrop mid-tone (`#2A241E`) and against `--bg-deep`; colour-blind simulation is part of `TC-A11Y-002`. Reward-hit colours are owned by `reward-map.md` §1 and are not reused as idle UI.

**Mechanism icons (shape + colour + label, never colour only):** plate (scale with weight dots), linked gate (rising shutter with chain link arrow to its plate), Memory Seal (ring lock with symbol socket), light-gate (shutter with sun burst), float cell (floating plank with ripple line), blueprint slot (dashed crate outline).

## 6. Typography

| Role | Family | Licence | Fallback | Size / line height at 1080p | Weight |
|---|---|---|---|---|---|
| Display (titles, chapter names, emblems) | **Bitter** | SIL Open Font License 1.1 (licence register `LIC-001`) | Georgia, serif | Title 64/76 · Heading 40/50 | SemiBold 600 |
| Body (UI, dialogue, hints, settings) | **Lexend** | SIL Open Font License 1.1 (licence register `LIC-002`) | Segoe UI, Roboto, sans-serif | Body 28/38 · Caption 22/30 · Button 30/38 | Regular 400 / SemiBold 600 |
| Number | Lexend (tabular figures) | as above | — | 36/44 | SemiBold 600 |

- Minimum body text 28 px at 1080p; Settings text size **100 % / 150 %** (body 42/57 px) without clipping or losing actions.
- Text over world uses 2 px `#0D0906` shadow, offset (0, 1); no outline glow on body text.
- Numbers/plurals via string keys (`ledger.collected` = "{n} of 30 memories"); weights formatted as plain numerals (`1`, `2`, `3`); no currency; no dates except version/licence year.
- Text expansion allowance 30–40 % for future languages; English at launch (ASM-013); RTL readiness: anchored/flow layouts, no baked text → RTL N/A at launch.
- No text baked into images; every string is a key (`stb.*`, `mem.*`, `tut.*`, `hint.*`, `room.*`, `ui.*`, `settings.*`, `menu.*`, `pause.*`, `ledger.*`, `map.*`, `gateway.*`).

## 7. Layout and resolution

- Reference resolution **1920 × 1080 landscape**; CanvasScaler Scale With Screen Size, match 0.5; Canvas render mode Screen Space – Camera for HUD/overlays, Screen Space – Overlay for menus.
- Safe-area root applies `Screen.safeArea` insets to all HUD anchors.
- Aspect-ratio range: mobile landscape **16:9 (1.78) to 21:9 (2.33)**; desktop windows 4:3 (1.33) to 21:9; outside 16:9–21:9 letterbox/pillarbox with `--bg-deep`, UI stays in safe frame.
- Grid 8 px; spacing tokens 8 / 16 / 24 / 32 / 48 / 64; corner radius: buttons 20 px, panels 24 px, popups 28 px, memory cards 20 px, icon buttons full round (96 px).
- Touch targets: every interactive bound ≥ 96 × 96 px (≈ 48 dp) with ≥ 8 px gap; **control pad buttons ≥ 120 × 120 px**; sliders have 96 px tall hit area; cells are read-only on touch (inspect) while all actions use the pad (no mis-taps on the grid).
- **Room camera framing:** camera reserves HUD margins (top 168 px, bottom 176 px at 1080p) so that no gameplay cell is hidden behind the checklist, control pad or weight plates; rooms wider than the viewport scroll horizontally (`CTRL-13`).
- **Layout test matrix (7 cases):** 1920×1080 (16:9) · 2340×1080 (19.5:9 notch) · 2400×1080 (20:9 punch-hole) · 2520×1080 (21:9) · 2560×1600 desktop 16:10 · 2048×1536 desktop 4:3 (pillarboxed) · 1280×720 minimum render scale; run at 100 % and 150 % text (`TC-UI-009`).

## 8. Components

All components follow the 2.5D look tokens (§4): light 45° top-left, bevel, outline 4 px `#0D0906`, gradient body, soft shadow by elevation, press travel = bevel height. States: default / pressed / disabled / focused and any of selected / loading / error / locked where relevant.

| Component | Size (px) | Depth / bevel | States | Animation IDs | Sound IDs |
|---|---|---|---|---|---|
| Primary button | 560 × 104 (min 320 × 96) | E1, 10 px | default, pressed, focused, disabled | `ANM-UI-003` | `SFX-UI-001` v1–v3, `SFX-UI-013` confirm |
| Secondary button | 420 × 88 (min 240 × 88) | E1, 8 px | default, pressed, focused, disabled | `ANM-UI-004` | `SFX-UI-001` v1–v3, `SFX-UI-002` back |
| Icon button (round, 96) | 96 × 96 (control pad 120) | E1, 8 px | default, pressed, focused, disabled, active (toggle ON) | `ANM-UI-005` | `SFX-UI-005`/`006` toggle, `SFX-UI-001` |
| Control pad button | 120 × 120 | E1, 8 px | default, pressed (held repeat 150 ms after 400 ms hold), focused, disabled | `ANM-UI-006` | `SFX-UI-001` soft |
| Tab / medallion | 120 × 120 | E1, 6 px | locked, available, selected, rebuilt | `ANM-UI-007`, `ANM-MAP-001` | `SFX-UI-003`/`004`, `SFX-MAP-001` |
| Panel E1 | 9-slice margin 48 | E1, 6 px | default, scroll, focusable | `ANM-UI-008` | `SFX-UI-012` open |
| Popup E2 | 9-slice margin 56 | E2, 8 px | default, confirm, error | `ANM-UI-009` | `SFX-UI-012`, `SFX-013` confirm |
| Toast / tooltip E3 | 9-slice margin 40 | E3, 8 px | show, auto-hide 2.4 s | `ANM-UI-010` | `SFX-UI-001` soft |
| Toggle switch | 120 × 64 | E1, 6 px | off, on, focused, disabled | `ANM-UI-011` | `SFX-UI-005`/`006` |
| Slider | track 480 × 24, hit 96 tall | E1, 6 px | default, dragging, focused | `ANM-UI-012` | `SFX-UI-009` tick |
| Weight plate (crate) | 64 × 32 | E0 in-world | weight 1/2/3, heavy-over | `ANM-OBJ-019` | — |
| Symbol face | 48 × 48 | E0 in-world | 5 symbols, rotatable ring | `ANM-OBJ-024` | `SFX-OBJ-004` v1–v2 |
| Slot checklist row | 420 × 72 | E1, 6 px | empty, filled, satisfied | `ANM-UI-013` | `SFX-OBJ-016` v1–v3 |
| Progress pips | 24 × 24 | E0 | empty, filled | `ANM-UI-013` | — |
| Memory card | 560 × 760 | E2, 8 px | collected, locked, new | `ANM-UI-014`, `ANM-UI-025` | `SFX-UI-010`, `SFX-UI-011` |
| Map node tile | 128 × 96 | E1, 8 px | locked, available, rebuilt, selected, focused | `ANM-MAP-001`, `ANM-MAP-002` | `SFX-MAP-001`, `SFX-MAP-002` |
| Speech bubble | 9-slice margin 40 | E3, 8 px | appear, text, fade | `ANM-UI-016`, `ANM-TUT-001` | `SFX-CHAR-005` |
| Focus ring | 3 px + 1 px outer | E3 overlay | focus-visible only | `ANM-UI-018` | — |
| Dialog | 760 × auto | E2, 8 px | confirm, alert, storage, exit | `ANM-UI-009` | `SFX-UI-012`, `SFX-UI-013`, `SFX-UI-014` |

## 9. UI and map asset inventory

Full contract fields are recorded per row in `art-assets.md` §6.1–§6.2; prompts in `asset-engine.md` Batch 1–2.

### 9.1 UI assets (`AST-UI-001`..`AST-UI-056`, 56 assets)

| Asset ID | Name | Purpose |
|---|---|---|
| `AST-UI-001` | App icon (wooden crate with brass key-spiral emblem, rounded square) | Launcher/store icon |
| `AST-UI-002` | Wordmark + emblem lockup | Splash, title lockup (only asset with baked title text) |
| `AST-UI-003` | Loading bar frame | Boot loading bar |
| `AST-UI-004` | Loading bar fill (warm light and wood-shaving sweep) | Boot loading progress |
| `AST-UI-005` | Panel frame — parchment-brass 9-slice | Dialogue/hint/pre-room panels |
| `AST-UI-006` | Panel frame — dark walnut 9-slice | Settings, lists, dialogs backing |
| `AST-UI-007` | Panel frame — ledger glass 9-slice | Memory cards, Ledger pages |
| `AST-UI-008` | Button primary normal | Primary actions |
| `AST-UI-009` | Button primary pressed | Primary pressed state |
| `AST-UI-010` | Button secondary normal | Secondary actions |
| `AST-UI-011` | Button secondary pressed | Secondary pressed state |
| `AST-UI-012` | Button icon round normal | Round icon buttons (Pause, Sight, Lark, Undo, Restart) |
| `AST-UI-013` | Button icon round pressed | Round icon pressed state |
| `AST-UI-014` | Speech bubble frame 9-slice | Lark tutorial bubble, tooltips |
| `AST-UI-015` | Divider ornament (crate slat with key flourish) | Section dividers |
| `AST-UI-016` | Chip/badge sand | Small labels ("new", "Memory world") |
| `AST-UI-017` | Weight plate (brass plate with dot sockets + numeral) | Crate weight readout, plate readouts |
| `AST-UI-018` | Symbol face icon — key | Symbol kit / checklist / Sight |
| `AST-UI-019` | Symbol face icon — feather | Symbol kit / checklist / Sight |
| `AST-UI-020` | Symbol face icon — wave | Symbol kit / checklist / Sight |
| `AST-UI-021` | Symbol face icon — sun | Symbol kit / checklist / Sight |
| `AST-UI-022` | Symbol face icon — leaf | Symbol kit / checklist / Sight |
| `AST-UI-023` | Mechanism icon — pressure plate | Checklist/HUD/Sight |
| `AST-UI-024` | Mechanism icon — linked gate | Checklist/HUD/Sight |
| `AST-UI-025` | Mechanism icon — Memory Seal | Checklist/HUD/Sight |
| `AST-UI-026` | Mechanism icon — light-gate | Checklist/HUD/Sight |
| `AST-UI-027` | Mechanism icon — float bridge | Checklist/HUD/Sight |
| `AST-UI-028` | Mechanism icon — blueprint slot | Checklist/HUD/Sight |
| `AST-UI-029` | Special crate badge — wind (feather) | HUD/Sight/Ledger |
| `AST-UI-030` | Special crate badge — water (wave) | HUD/Sight/Ledger |
| `AST-UI-031` | Special crate badge — light (sun) | HUD/Sight/Ledger |
| `AST-UI-032` | Special crate badge — gravity (leaf) | HUD/Sight/Ledger |
| `AST-UI-033` | Undo button glyph (curved back arrow with small crate) | Undo button |
| `AST-UI-034` | Restart button glyph (circular arrow) | Restart button |
| `AST-UI-035` | Sight button glyph (eye with gear) | Sight button |
| `AST-UI-036` | Lark hint button glyph (Lark silhouette) | Lark button |
| `AST-UI-037` | Pause button glyph (two crate-slat bars) | Pause button |
| `AST-UI-038` | Jump button glyph (upward hop arrow over a crate) | Jump button |
| `AST-UI-039` | Rotate button glyph (compass ring arrow) | Rotate button |
| `AST-UI-040` | Move pad glyphs (left and right arrows atlas pair) | ◀ ▶ control pad |
| `AST-UI-041` | Slot checklist row frame (9-slice) | SCR-PLAY-02 checklist |
| `AST-UI-042` | Progress pip filled (crate-shaped pip) | Checklist pips |
| `AST-UI-043` | Progress pip empty | Checklist pips |
| `AST-UI-044` | Memory Crate Ledger card frame | SCR-MENU-03 cards |
| `AST-UI-045` | Memory Crate Ledger locked crate overlay | Locked memory cards |
| `AST-UI-046` | Map node — locked (walnut crate tile with brass lock) | World Map |
| `AST-UI-047` | Map node — available (lit crate tile with key-spiral spark) | World Map |
| `AST-UI-048` | Map node — rebuilt (crate tile with sprout + warm lamp) | World Map, summary emblem |
| `AST-UI-049` | Chapter medallion plate (numeral slot) | Map tabs, chapter cards |
| `AST-UI-050` | Checkbox tick icon | Checklists |
| `AST-UI-051` | Segmented control track | Settings segmented controls |
| `AST-UI-052` | Slider track | Settings sliders |
| `AST-UI-053` | Slider knob | Settings sliders |
| `AST-UI-054` | Scrollbar thumb | Scroll views |
| `AST-UI-055` | Keyboard focus frame | Focus ring overlay |
| `AST-UI-056` | Touch ripple feedback circle | Press feedback on touch |

### 9.2 World Map assets (`AST-MAP-001`..`AST-MAP-008`, 8 assets)

| Asset ID | Name | Purpose |
|---|---|---|
| `AST-MAP-001` | Chapter 1 World Map plate (dry) — The Forgotten Warehouse | Chapter 1 district map |
| `AST-MAP-002` | Chapter 2 World Map plate (dry) — Worlds in Boxes | Chapter 2 district map |
| `AST-MAP-003` | Chapter 3 World Map plate (dry) — The Great Arrangement | Chapter 3 district map |
| `AST-MAP-004` | Chapter 4 World Map plate (dry) — The Last Crate | Chapter 4 district map |
| `AST-MAP-005` | Restored World map plate (ending/finale state) | After ending & chapter 4 restored |
| `AST-MAP-006` | Rebuilt-district overlay (lamp & leaf glow layer, tintable per chapter) | Rebuilt districts |
| `AST-MAP-007` | Hidden-route thread overlay (additive glowing spiral threads) | Memory Crate rooms fully restored |
| `AST-MAP-008` | Chapter caption ribbon frame | Chapter name + rebuilt tag |

## 10. Unity scene and prefab plan

- **Scenes:** `Boot` (Canvas + BootLoader + save load/migration), `Main` (menus + World Map + Ledger + overlays, screen stack `GAME-UI-01`), `Gameplay` (room host: simulation session, world renderer, camera rig, HUD canvas; rooms assembled from `room-schema/1` data into pooled prefabs; inner memory rooms load in the same scene). Boot decides scene by `SaveData.resumeTarget`.
- **Core prefabs:** `CanvasRoot` (Canvas, CanvasScaler 1920×1080 match 0.5, SafeAreaRoot), `ScreenStack`, `PanelE1/E2/E3`, `PrimaryButton`, `SecondaryButton`, `IconButton`, `ControlPadButton`, `Toggle`, `Slider`, `TutorialBubble`, `SpeechBubble`, `ToastHost`, `WeightPlate`, `ChecklistRow`, `HintPanel`, `MemoryCard`, `MapNode`, `ChapterTab`, `RoomHost`, `TerrainCellView`, `CrateView` (states: push, fall, idle, symbol ring, weight), `MechanismView` (plate, gate, seal, light-gate, float, slot), `MiloView`, `LarkView`, `CameraRig`, `VfxDirector`, `AudioManager`.
- **Gameplay plane rendering:** one orthographic camera, ortho size fit to 9 rows + HUD margins; sprites on sorting layers `BG_Far(-30)/BG_Mid(-20)/BG_Near(-10)/World(0)/Foreground(20)/VFX(30)/HUD(Canvas)`; pool 40 cell views; `SyncFromState(state, tickAlpha)` interpolates crate slides, falls, Milo steps/hops, gate slides, floats.
- **Data binding:** `ScreenStack` is the only navigation authority; screens raise intents to `GameSession` (`GAME-SESSION-01`). HUD subscribes to session events (`OnTickResolved`, `OnDerived`, `OnSlotFilled`, `OnStuck`, `OnRestored`, `OnInnerEntered`, `OnComplete`).
- **Localization:** every TMP text from `GAME-LOCALIZATION-01` key table; no text in prefabs except keys.
- **Performance notes:** UI atlases loaded per screen; world cell sprites from chapter-shared atlas; background layers per chapter loaded on room load, unloaded on exit (`technical-plan.md` §5).

## 11. Acceptance checklist

- [x] Screen map with all screens (`SCR-*`), types, entry points, primary actions and the full navigation flow; `N/A` conditional screens listed with reasons (§1); no fail screen because no fail state exists.
- [x] Each screen has layout, elements, states, telemetry events and acceptance criteria (§2).
- [x] System UI rules applied: menu structure, back/close order, debounce, lifecycle pause/save/duck, popup/consent/toast/error rules, no dark patterns (§3).
- [x] Visual identity, 2.5D look system (lighting, bevels, depth, shadows, gradients, outline, perspective, material, parallax, pressed travel, E0–E3 stack, consistency and accessibility guards) (§4).
- [x] Colour tokens with contrast notes, weight & symbol kit with colour-blind hexes + glyphs + patterns, mechanism icons (§5).
- [x] Typography with OFL fonts (Bitter, Lexend), sizes, text-size 100 %/150 %, key naming, no baked text (§6).
- [x] Layout, safe area, aspect-ratio range, touch targets, room camera framing, 7-case layout test matrix (§7).
- [x] Components table with sizes, depth/bevel, states, animation and sound IDs (§8).
- [x] UI asset inventory (`AST-UI-001..056`, 56) and map asset inventory (`AST-MAP-001..008`, 8) with purposes (§9).
- [x] Unity scene/prefab plan and data-binding notes (§10).

**Compliance note:** every `SCR-*`, `AST-UI-*`, `AST-MAP-*`, `ANM-UI-*`, `ANM-MAP-*`, `SFX-UI-*`, `SFX-MAP-*` ID in this file resolves in `animation-audio.md` / `art-assets.md` / `asset-engine.md` and is registered in `registers/id-registry.md` and traced in `registers/traceability.csv`. No screen contains ads, purchases, timers or dark-pattern consent.
