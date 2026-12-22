# Animation, Audio and Haptics — Crate Master — The Architect of Lost Worlds

Owner of animation (`ANM-*`), sound effects (`SFX-*`), music (`MUS-*`) and haptics (`HAP-*`). Visual assets are in `art-assets.md`; UI layout in `screens-and-ui.md`; reward timing in `reward-map.md`; rule timing (action ticks, gravity, wind, plates, seals, floats, hover) in `simulation.md`. All durations are `ASM` starting values.

## 1. Animation principles applied

1. **Readability first** — every gameplay signal (weight, symbol, plate/gate/seal/light-gate/float state, wind direction, hover circle, slot fill) has a still-frame cue plus a short animation; motion never hides state.
2. **Tactile, weighty crate motion** — pushes slide with friction and dust; landings thunk and squash-settle; heavy crates feel heavier (longer slide, lower sound); Milo's push has squash-stretch effort.
3. **Action ticks are truth** — visuals interpolate between 250 ms action-tick boundaries; crate slides, falls, gate slides, float rises and Milo steps/hops read from `SimState` and `SyncFromState(state, tickAlpha)`; animation never changes simulation.
4. **Rebuilding is the spectacle** — the 4-step reconstruction bloom (`ANM-PLAY-001`) is the biggest motion moment; everything else stays calm so it lands.
5. **Reduced motion is a first-class mode** — every animation has a static or instant alternative (§2.11).

## 2. Animation table

Format: ID | Animation | Type | Duration / frames | Loop / trigger | Reduced-motion alternative.

### 2.1 App, screen transitions and UI components (`ANM-UI-*`, 28)

| ID | Animation | Type | Duration / frames | Loop / trigger | Reduced motion |
|---|---|---|---|---|---|
| `ANM-UI-001` | Boot emblem lamp glint | Tween (alpha/glint) | 1600 ms | loop during load | Static emblem |
| `ANM-UI-002` | Step-back / undo slide | CanvasGroup + crate slides back 24 px / alpha | 240 ms | on Undo or Restart reset (`DM-015`) | Instant cut |
| `ANM-UI-003` | Primary button press travel | Transform y +10 px, release overshoot 6 % | 80 ms down / 160 ms up | on press | Instant state swap |
| `ANM-UI-004` | Secondary button press travel | Transform y +8 px | 80 / 160 ms | on press | Instant |
| `ANM-UI-005` | Icon button press / active glow | Scale 0.94→1.0 + inner glow | 120 ms | on press / toggle ON | Static active fill |
| `ANM-UI-006` | Control pad button press hold | Press travel + held repeat pulse | 80 ms; repeat every 150 ms after 400 ms hold | press and hold | Instant step only (no auto-repeat) |
| `ANM-UI-007` | Tab / medallion select bounce | Scale 1.0→1.06→1.0 | 200 ms | on select | Static selected ring |
| `ANM-UI-008` | Panel E1 open | Alpha 0→1 + y 16→0 | 180 ms ease-out | on open | Instant |
| `ANM-UI-009` | Popup E2 open / close | Alpha + scale 0.96→1.0 | 200 ms / 140 ms | on open/close | Instant |
| `ANM-UI-010` | Toast slide + fade | x 32→0 + alpha | 200 ms in, hold 2000 ms, 200 ms out | on toast | Static for 2.4 s |
| `ANM-UI-011` | Toggle switch knob slide | Transform x 0→56 | 140 ms ease-out | on toggle | Instant swap |
| `ANM-UI-012` | Slider knob drag | Follow pointer + 1 px brass ring | drag | dragging | Same (no motion) |
| `ANM-UI-013` | Slot checklist row fill | Pip pop + row glow pulse | 260 ms | on slot filled / satisfied | Static pip + row highlight |
| `ANM-UI-014` | Memory card open | y 40→0 + alpha + corner glint | 280 ms | on show | Static card |
| `ANM-UI-015` | Ledger page slide | x ±60→0 | 260 ms | on entry select | Instant |
| `ANM-UI-016` | Speech bubble reveal | Scale 0.94→1.0 + alpha + tail draw | 180 ms | on bubble | Static bubble |
| `ANM-UI-017` | Hint panel reveal | Scale 0.96→1.0 + alpha | 180 ms | on hint | Instant |
| `ANM-UI-018` | Focus ring move / scale | Ring lerp to focused element | 120 ms | on focus change | Instant move |
| `ANM-UI-019` | Screen crossfade | Alpha | 240 ms | menu ↔ map ↔ ledger | Instant |
| `ANM-UI-020` | Scroll inertia / scrollbar fade | Scroll deceleration; thumb alpha | 300 ms | scrolling | Instant scroll |
| `ANM-UI-021` | How-to-play illustration 1 (push & slots) | Frame sheet (8 frames) | 1600 ms loop | page visible | Static frame 1 |
| `ANM-UI-022` | How-to-play illustration 2 (gravity, stacking, climb) | Frame sheet (8 frames) | 2000 ms loop | page visible | Static frame 1 |
| `ANM-UI-023` | How-to-play illustration 3 (plates & gates) | Frame sheet (8 frames) | 2000 ms loop | page visible | Static |
| `ANM-UI-024` | How-to-play illustration 4 (rotate & seals) | Frame sheet (8 frames) | 2000 ms loop | page visible | Static |
| `ANM-UI-025` | Memory card stamp reveal | Scale stamp 1.3→1.0 + alpha + spark | 400 ms | on first collection (`DM-017`) | Static stamp |
| `ANM-UI-026` | How-to-play illustration 5 (special crates) | Frame sheet (8 frames) | 2400 ms loop | page visible | Static |
| `ANM-UI-027` | How-to-play illustration 6 (Sight, Lark, Undo) | Frame sheet (8 frames) | 2000 ms loop | page visible | Static |
| `ANM-UI-028` | Lark button attract pulse | Scale 1.0→1.05→1.0 low amplitude | 3000 ms loop (max 3 cycles on idle) | idle 45 s, once per idle period | Static ring |

### 2.2 World Map (`ANM-MAP-*`, 8)

| ID | Animation | Type | Duration / frames | Loop / trigger | Reduced motion |
|---|---|---|---|---|---|
| `ANM-MAP-001` | Node available pulse | Ring scale 1.0→1.08, alpha | 1600 ms loop | available node | Static glowing marker |
| `ANM-MAP-002` | Node rebuilt stamp + sprout | Sprout unfurl 0→1 + glow | 480 ms once | on Room Complete return (`DM-019`) | Static rebuilt tile |
| `ANM-MAP-003` | Node locked soft shake | x ±4 px, 2 cycles | 220 ms | tap locked | None (sound + toast only) |
| `ANM-MAP-004` | Rebuilt thread reveal along route | Additive mask reveal left→right | 800 ms once | chapter rebuilt / nodes rebuilt | Static thread shown |
| `ANM-MAP-005` | District rebuild sweep | Glow overlay radial sweep | 1200 ms once | chapter rebuilt (`DM-019`) | Static overlay |
| `ANM-MAP-006` | Chapter tab crossfade | Alpha | 260 ms | tab change | Instant |
| `ANM-MAP-007` | Map parallax drift | Layer offsets sine ±6 px | 12000 ms loop | map visible | Static |
| `ANM-MAP-008` | Restored World ending sweep | Threads + bloom wave across full map | 3000 ms once | after ending `STB-039` | Static restored plate |

### 2.3 Gameplay objects and cells (`ANM-OBJ-*`, 24)

| ID | Animation | Type | Duration / frames | Loop / trigger | Reduced motion |
|---|---|---|---|---|---|
| `ANM-OBJ-001` | Crate push slide | Transform 96 px slide + squash-stretch + friction dust | 140 ms | push tick (`DM-002`) | Instant teleport |
| `ANM-OBJ-002` | Crate landing thunk | Transform squash 1.08→1.0 + dust `AST-VFX-006` | 220 ms | crate lands (`DM-005`) | Static settled crate |
| `ANM-OBJ-003` | Crate fall | Transform down 96 px per tick + tilt | 200 ms per tick | gravity fall | Instant drop |
| `ANM-OBJ-004` | Crate stack settle | Secondary bounce 6 px + wood knock | 180 ms | crate lands on crate (`DM-005`) | Static |
| `ANM-OBJ-005` | Plate press | Plate tile depresses 6 px + chain-link pulse | 200 ms | plate pressed (`DM-006`) | Static pressed plate |
| `ANM-OBJ-006` | Gate slide | Shutter retracts up 96 px (open) / lowers (close) | 260 ms | gate state change (`DM-006`) | Instant state |
| `ANM-OBJ-007` | Seal ring open | Brass ring splits + rotates 180° + glow | 420 ms | seal opens (`DM-007`) | Static open seal |
| `ANM-OBJ-008` | Light-gate slide | Shutter slides up + sun-burst flash local | 240 ms | light-gate opens (`DM-010`) | Instant state |
| `ANM-OBJ-009` | Float rise / lower | Plank rises 96 px with ripple + bubbles | 300 ms | float state change (`DM-009`) | Instant state |
| `ANM-OBJ-010` | Wind stream loop | Animated streak particles along stream + swaying wisps | 900 ms loop | wind crate present | Static streak arrows |
| `ANM-OBJ-011` | Wind vane spin | Feather vane rotates to facing + small spin | 200 ms | wind crate rotate | Instant facing |
| `ANM-OBJ-012` | Water ripple loop | Ripples at Water crate base | 1200 ms loop | water crate present | Static ripple |
| `ANM-OBJ-013` | Light crate glow pulse | Inner lantern glow breathing + halo | 1400 ms loop | light crate present | Static glow |
| `ANM-OBJ-014` | Gravity crate hover bob | Float bob ±4 px + hover ring | 1800 ms loop | gravity crate present | Static floating pose |
| `ANM-OBJ-015` | Slot outline pulse | Dashed chalk outline alpha pulse | 1600 ms loop | slot unsatisfied | Static outline |
| `ANM-OBJ-016` | Slot fill stamp | Outline snaps solid + chalk puff + star tick | 260 ms | slot satisfied (`DM-012`) | Static filled slot |
| `ANM-OBJ-017` | Key crate hum | Gold inner glow pulse + sparkle | 1600 ms loop | after first found (from `LVL-01-06`) | Static glow |
| `ANM-OBJ-018` | Memory Crate lid open | Lid lifts + portal swirl `AST-VFX-010` begins | 500 ms once | outer room complete (`DM-013`) | Static open portal |
| `ANM-OBJ-019` | Weight plate update pop | Brass plate scale 1.0→1.08→1.0 | 140 ms | weight value changes | Static numeral |
| `ANM-OBJ-020` | Blueprint ghost shimmer | Dashed ghost alpha 0.6↔0.9 | 1400 ms loop | Sight on with slot ghost | Static ghost |
| `ANM-OBJ-021` | Memory Shard glint | Four-point glint sweep + bob | 1800 ms loop | shard present (`DM-018`) | Static shard |
| `ANM-OBJ-022` | Unmaking drift | Slow horizontal mist band drift ±12 px, low alpha | 14000 ms loop | chapter 3/4 backgrounds, ending | Off |
| `ANM-OBJ-023` | Hover cell shimmer | Leaf-tinted checker alpha pulse on hover cells | 1600 ms loop | Sight on with gravity crate | Static hover cells |
| `ANM-OBJ-024` | Compass ring rotate | Brass ring turns 90° clockwise + glyph swap | 140 ms | rotate tick (`DM-003`) | Instant facing |

### 2.4 Characters (`ANM-CHAR-*`, 16 frame-based sheets rendered from the 3D DCC; prompts in `asset-engine.md` Batch 3B)

| ID | Animation | Type | Frames / layout | Loop / trigger | Reduced motion |
|---|---|---|---|---|---|
| `ANM-CHAR-001` | Milo walk | Sheet 1536×256 (6 × 256×256) | 6 @ 10 fps, loop | Milo walking (`DM-001`) | Static walking pose sliding |
| `ANM-CHAR-002` | Milo idle | Sheet 1024×256 (4 × 256×256) | 4 @ 6 fps, loop | idle | Static idle |
| `ANM-CHAR-003` | Milo push | Sheet 1536×256 (6 × 256×256) | 6 @ 10 fps, loop | push tick (`DM-002`) | Static push pose sliding |
| `ANM-CHAR-004` | Milo jump / climb | Sheet 1536×256 (6 × 256×256) | 6 @ 12 fps, once | Jump (`DM-004`) | Static hop pose on top cell |
| `ANM-CHAR-005` | Milo land | Sheet 1024×256 (4 × 256×256) | 4 @ 12 fps, once | landing after fall/jump | Static |
| `ANM-CHAR-006` | Milo cheer | Sheet 1536×256 (6 × 256×256) | 6 @ 10 fps, once | room restored, shard found | Static happy pose |
| `ANM-CHAR-007` | Milo think | Sheet 1024×256 (4 × 256×256) | 4 @ 6 fps, loop | idle 15 s+, hint open, stuck | Static |
| `ANM-CHAR-008` | Milo final placing pose | Sheet 1536×256 (6 × 256×256) | 6 @ 8 fps, once | ending `STB-038`, finale inner | Static pose |
| `ANM-CHAR-009` | Lark idle | Sheet 1536×128 (6 × 256×128) | 6 @ 6 fps, loop | perched idle | Static |
| `ANM-CHAR-010` | Lark hover / fly | Sheet 1536×128 (6 × 256×128) | 6 @ 10 fps, loop | following Milo / moving | Static |
| `ANM-CHAR-011` | Lark tutorial point | Sheet 1536×128 (6 × 256×128) | 6 @ 8 fps, loop | tutorial prompt | Static pointed pose |
| `ANM-CHAR-012` | Lark hint bob | Sheet 1536×128 (6 × 256×128) | 6 @ 10 fps, once | hint tapped (`DM-014`) | Static |
| `ANM-CHAR-013` | Elias echo appear / fade | Sheet 2048×256 (8 × 256×256) | 8 @ 8 fps, once | memory cards & vignettes with Elias | Static portrait |
| `ANM-CHAR-014` | Unmaking slow drift | Sheet 2048×256 (8 × 256×256) | 8 @ 4 fps, loop | chapter intros, ending | Static mist plate |
| `ANM-CHAR-015` | Villagers echo wave | Sheet 2048×256 (8 × 256×256) | 8 @ 6 fps, loop | memory vignettes, ending | Static |
| `ANM-CHAR-016` | Villagers echo cheer | Sheet 2048×256 (8 × 256×256) | 8 @ 8 fps, loop | village & ending vignettes | Static |

### 2.5 Feedback juice, colour combo and VFX (`ANM-VFX-*`, 18 — one per `AST-VFX-*`)

| ID | Animation | Type | Duration / frames | Loop / trigger | Reduced motion |
|---|---|---|---|---|---|
| `ANM-VFX-001` | Ambient dust motes drift | Particle (pooled 24) | 4000 ms life loop | room ambient | off |
| `ANM-VFX-002` | Spark burst (step 1) | Particle burst 4 + sheet play | 120 ms | action tick | Static ring `AST-VFX-003` 150 ms |
| `ANM-VFX-003` | Ring pulse | Sprite scale/alpha | 140 ms | action tick | Static filled ring 150 ms |
| `ANM-VFX-004` | Glow ring + 8 particles (step 2) | Sprite + particles | 260 ms | slot fill, plate, gate, float, light-gate, hover | Static badge + tick 200 ms |
| `ANM-VFX-005` | Push dust puff | Sheet 6 frames | 180 ms | push tick | Hidden |
| `ANM-VFX-006` | Crate landing dust | Sheet 6 frames | 220 ms | landing | Hidden |
| `ANM-VFX-007` | Sparkle stars | Sheet 6 frames | 320 ms | seal match, small glints | Static glyph glint |
| `ANM-VFX-008` | Golden reconstruction threads | Line renderer + additive sprite follow | 900 ms | room restored, hidden route (`DM-016`, `DM-018`) | Hidden (static bloom instead) |
| `ANM-VFX-009` | Reconstruction bloom burst (step 4) | Particle burst 24 + sheet | 900 ms; peak 600 ms | room restored | Static bloom overlay |
| `ANM-VFX-010` | Portal swirl | Sheet 8 frames + 12 particles | 1000 ms loop while gateway open | Memory Crate open (`DM-013`) | Static portal glow |
| `ANM-VFX-011` | Wind streak ribbon | UV scroll + particle wisps | 900 ms loop | wind crate | Static arrows |
| `ANM-VFX-012` | Water ripple & bubbles | Particle loop 10 | 1200 ms loop | water crate / float rise | Static |
| `ANM-VFX-013` | Light glow halo | Sprite alpha sine low amplitude | 1400 ms loop | light crate | Static halo |
| `ANM-VFX-014` | Hover ring loop | Leaf-tinted ring alpha/scale soft | 1600 ms loop | gravity crate present | Static ring |
| `ANM-VFX-015` | Confetti-leaf petals (step 5) | Particle 32 | 2200 ms | milestones (`DM-017`..`020`) | Hidden (static emblem) |
| `ANM-VFX-016` | Memory motes loop | Particle loop 16 | 3000 ms loop | memory card / vignette | Static illustration |
| `ANM-VFX-017` | Slot arrival sparkle / stamp | Sheet 6 frames | 260 ms | slot filled (`DM-012`) | Static badge |
| `ANM-VFX-018` | Cell selection / focus highlight | Alpha/scale on focus | 100 ms | focus / inspect | Static frame |

### 2.6 Win, story and ending sequences (`ANM-PLAY-*`, 7)

| ID | Animation | Type | Duration | Loop / trigger | Reduced motion |
|---|---|---|---|---|---|
| `ANM-PLAY-001` | Reconstruction bloom sequence | Timeline: slow-mo 0.5× 400 ms → bloom burst → palette sweep dusty→rebuilt (shader lerp) → planks lift, lamps light, plants sprout → threads | 1800 ms (peak 600 ms) | room complete (`DM-016`) | Static rebuilt-room cut + summary |
| `ANM-PLAY-002` | Memory vignette transition | Room dims to pastel lantern wash, backdrop cross-fades, memory figures fade in, motes rise | 1200 ms in, hold, 600 ms out | memory card shown | Cross-fade only without motes |
| `ANM-PLAY-003` | Chapter complete ceremony | Map rebuild sweep + threads + chapter medallion reveal | 3500 ms (skippable after 800 ms) | chapter complete (`DM-019`) | Static ceremony card |
| `ANM-PLAY-004` | Hidden-route reveal | Outer room hidden path planks unfold, glow threads lead to Memory Crate, Memory Shard rises | 900 ms | inner memory room solved (`DM-018`) | Static revealed path + shard |
| `ANM-PLAY-005` | Ending sequence | Map crates open one by one, districts relight, memory figures appear and wave, the grey Unmaking stays at the far horizon, Milo + Lark + empty crate on a rooftop at sunrise | 40 s | `STB-038` | Static ending plate + text cards |
| `ANM-PLAY-006` | Room intro | Camera settles from 1.06→1.0, Milo hops in, Lark flutters to perch | 700 ms (skippable on input) | room load → `SYS-006` | Instant framing |
| `ANM-PLAY-007` | Ending reveal transition | `AST-ENV-029` cross-fade + threads + rising sun glow | 3000 ms | after `MEM-106`/`STB-038` (`DM-020`) | Static plate |

### 2.7 Tutorial (`ANM-TUT-*`, 6)

| ID | Animation | Type | Duration / frames | Loop / trigger | Reduced motion |
|---|---|---|---|---|---|
| `ANM-TUT-001` | Tap hand anchoredPosition ×2 | Transform + alpha | 1200 ms, loop | tutorial prompt with tap action | Static hand |
| `ANM-TUT-002` | Arrow along target/pan path | Transform along curve | 800 ms, loop | tutorial prompt with path | Static arrow |
| `ANM-TUT-003` | Highlight ring pulse | Scale 1→1.06 ring | 3000 ms, loop | tier-2 hint, tutorial highlight (`DM-014`) | Static ring 3 s |
| `ANM-TUT-004` | Arrow y bob 8 px | Transform sine | 1000 ms, loop | tutorial pointer | Static arrow |
| `ANM-TUT-005` | Pointer shake | x ±6 px | 300 ms once | invalid rotate bump | None |
| `ANM-TUT-006` | Chip CanvasGroup fade | Alpha | 160 ms | prompt fade-out | Instant |

### 2.8 Ambient background / foreground loops (`ANM-AMB-*`, 16 — procedural: shader/UV/transform, no generated frames)

| ID | Animation | Implementation | Loop / reduced motion |
|---|---|---|---|
| `ANM-AMB-001` | Ch1 lantern sway | Transform rotation ±1.5° | 7000 ms loop; reduced: off |
| `ANM-AMB-002` | Ch1 dust motes drift | Particle drift 12 | 9000 ms loop; reduced: off |
| `ANM-AMB-003` | Ch1 pulley rope sway | Transform rotation ±2° | 6000 ms loop; reduced: off |
| `ANM-AMB-004` | Ch1 lantern glow breathing (rebuilt) | Emissive alpha sine low amplitude | 5000 ms loop; reduced: off |
| `ANM-AMB-005` | Ch2 world-crate sparkles | Particle twinkle 10 | 3000 ms loop; reduced: off |
| `ANM-AMB-006` | Ch2 lantern string sway | Transform rotation ±2° | 5000 ms loop; reduced: off |
| `ANM-AMB-007` | Ch2 portal gleam pulse (rebuilt) | Emissive alpha sine low amplitude | 4000 ms loop; reduced: off |
| `ANM-AMB-008` | Ch2 shelf dust drift | Particle drift 10 | 8000 ms loop; reduced: off |
| `ANM-AMB-009` | Ch3 gear slow turn | Transform rotation 1°/s | continuous; reduced: off |
| `ANM-AMB-010` | Ch3 symbol ring glow pulse | Emissive alpha sine low amplitude | 6000 ms loop; reduced: off |
| `ANM-AMB-011` | Ch3 chain sway | Transform rotation ±1.5° | 8000 ms loop; reduced: off |
| `ANM-AMB-012` | Ch3 lamp flicker low | Emissive alpha sine ≤ 3 % | 3500 ms loop; reduced: off |
| `ANM-AMB-013` | Ch4 blueprint sway | Transform rotation ±1.5° | 7000 ms loop; reduced: off |
| `ANM-AMB-014` | Ch4 window warm glow (rebuilt) | Emissive alpha sine low amplitude | 6000 ms loop; reduced: off |
| `ANM-AMB-015` | Ch4 grey horizon drift | UV drift low alpha (Unmaking band) | 16000 ms loop; reduced: off |
| `ANM-AMB-016` | Ch4 dust motes drift | Particle drift 8 | 10000 ms loop; reduced: off |

### 2.9 Camera (`ANM-CAM-*`, 4)

| ID | Animation | Type | Duration | Loop / trigger | Reduced motion |
|---|---|---|---|---|---|
| `ANM-CAM-001` | Room enter framing | Ortho size 1.06→1.0 + recenter | 600 ms ease-out | room load | Instant cut |
| `ANM-CAM-002` | Clamped horizontal pan follow | Lerp 24 px/tick toward focus | 400 ms retarget | player pan (CTRL-13) | Instant jump |
| `ANM-CAM-003` | Memory vignette push-in | Ortho size −2 % | 1200 ms ease-in-out | memory card | Static |
| `ANM-CAM-004` | Event nudge | 2 px nudge toward event cell | 500 ms | DM-007 / DM-013 flare | None |

### 2.10 2.5D animation rules applied

- Sheet-based characters (Milo, Lark, Elias echo, Unmaking, villagers) are rendered from the 3D DCC along the fixed side view with the same top-left 45° key light; frame size 256 px per frame (Milo 256×256, Lark 256×128, wide figures 256×256).
- Gameplay object animations are transforms/shader/sprite swaps on 96 px cell sprites; wind streaks, portal swirls and glows are additive particle/sprite layers; no full-screen overlays.
- Animation never moves a gameplay cell from its grid position (crate slides/falls animate between cells only as the simulation resolves).
- Frame rate: sheets imported at authored fps; gameplay motion uses unscaled tick time so action ticks stay 250 ms regardless of frame rate.

### 2.11 Reduced-motion mode (exact list; toggle in `SCR-SYS-02`)

When **Reduced motion** is ON: all `ANM-AMB-*` off; camera transitions instant (`ANM-CAM-001/002/003` instant/static, `ANM-CAM-004` none); action animations become instant state swaps with a static ring outline (150 ms); bloom/glow particle steps (`DM-005`, `006`, `009`..`013`, `016`..`020`) use the static alternatives listed in `reward-map.md`; screen transitions instant; memory vignettes simple cross-fade without motes or camera push; Milo/Lark sheets show frame 1 (static pose) with position still updating on the grid; ending becomes static plates with text cards. No gameplay information is lost in reduced motion (weights, links, radii and states all have static cues).

### 2.12 Photosensitivity

- Flash budget: **≤ 3 flashes per second** in any state; no full-screen white flashes. Step-4 white `#FFFFFF` is a local bloom on the rebuilt structure only, ≤ 0.6 s, one flash; step-5 cyan uses slow fades.
- Portal swirls (`ANM-VFX-010`, `ANM-OBJ-018`) rotate slowly with alpha ≤ 0.8, no strobing; light-gate flashes local ≤ 140 ms; hint ring is a local alpha pulse.
- Memory vignettes: luminance changes ≤ 0.5 Hz; no strobing.
- Ambient twinkle amplitude ≤ 3 % luminance; reduced motion disables them.
- Verified frame-by-frame with a flash-rate analysis script in `TC-A11Y-005` before release (`accessibility-localization.md` §1).

### 2.13 Naming convention and animation acceptance

IDs: `ANM-<GROUP>-<NNN>` where GROUP ∈ {UI, MAP, OBJ, CHAR, VFX, PLAY, TUT, AMB, CAM}; sheet files `char_<name>.png` (per `art-assets.md` §5). Every animation row lists trigger, duration/frames and reduced-motion alternative; every `DM` row's visual column resolves to an `ANM`/`AST-VFX` ID. Acceptance: all animations playable in-editor with the state debugger; sheets verified frame count/size; reduced-motion matrix passes `TC-A11Y-005`.

## 3. Audio direction and sound specification

**Audio direction:** *"sawdust, wood and a music box"* — warm marimba, celesta, plucked harp, felt piano, soft accordion-like pad, clarinet-ish woodwinds, gentle low strings, with tactile wood creaks, crate thuds, rope ticks and brass compass tinkles. No harsh buzzers, no alarm klaxons, no vocals with lyrics. Music is a calm, curious storybook score in **C major / D dorian modal colour** (C-major pentatonic for reward hits G4→A4→C5→D5→E5). Ambience per chapter: Ch1 dusty warehouse air + gentle wood creaks + distant chimes; Ch2 shelf cathedral resonance + tiny world sparkles + lantern tinkles; Ch3 vault echoes + slow gears + brass hum; Ch4 deep hush + soft window glow tone + far pale wind (the Unmaking, very quiet, never ominous). No voice-over (ASM-012): Milo and Lark use bubble/chirp voices plus on-screen text.

### 3.1 Sound effects (60 base IDs; 84 variant outputs)

Variant rule: variant rows are separate outputs `SFX-<GROUP>-<NNN> v1..vN` generated with 2–4 % random pitch variation at runtime; the table lists base IDs, variant counts and output count.

| Base ID | Name | Variants (outputs) | Purpose / trigger | Acceptance check |
|---|---|---|---|---|
| `SFX-UI-001` | Button tap | v1–v3 (3) | Primary/secondary/pad buttons | Crisp, ≤ 150 ms, wooden-warm, no click harshness |
| `SFX-UI-002` | Back / cancel | v1–v2 (2) | Back, close overlay | Soft, distinct from tap |
| `SFX-UI-003` | Screen / tab open | v1–v2 (2) | Map, Ledger, tabs open | Soft wooden whoosh + tone |
| `SFX-UI-004` | Screen / tab close | v1–v2 (2) | Close overlays/tabs | Mirror of 003 |
| `SFX-UI-005` | Toggle on | v1–v2 (2) | Settings toggles, Sight toggle ON | Small bright wooden click |
| `SFX-UI-006` | Toggle off / undo tap | v1–v2 (2) | Settings toggles OFF, Undo button (`DM-015`) | Softer click |
| `SFX-UI-007` | Sight on | 1 | Sight overlay on | Soft lens-like chime |
| `SFX-UI-008` | Sight off | 1 | Sight overlay off | Soft drop tone |
| `SFX-UI-009` | Slider tick | 1 | Slider step | Tiny wood tick |
| `SFX-UI-010` | Card stamp | 1 | Memory card stamp (`DM-017`) | Warm thud + music-box shimmer |
| `SFX-UI-011` | Page turn | 1 | Ledger page slide | Paper/wood page brush |
| `SFX-UI-012` | Dialog open | 1 | Pause, dialog open | Soft brass chime |
| `SFX-UI-013` | Dialog confirm | 1 | Primary confirm | Warm two-note |
| `SFX-UI-014` | Soft error / locked | 1 | Locked map node, non-rotatable bump | Gentle low two-note, never buzzer |
| `SFX-UI-015` | Consent accept | 1 | Consent accept/decline choice | Soft neutral chime |
| `SFX-UI-016` | Save indicator | 1 | Save written | Very soft wood tick + droplet |
| `SFX-OBJ-001` | Crate push scrape | v1–v3 (3) | Push tick (`DM-002`); pitch scales lower with weight | Wooden scrape with friction, ≤ 160 ms |
| `SFX-OBJ-002` | Crate landing thunk | v1–v3 (3) | Crate lands (`DM-005`) | Wooden thunk with low body, no boom |
| `SFX-OBJ-003` | Crate stack knock | v1–v2 (2) | Crate lands on crate (`DM-005`) | Hollow wooden knock-knock |
| `SFX-OBJ-004` | Compass ring tick | v1–v2 (2) | Rotate tick (`DM-003`) | Brass ratchet turn + click |
| `SFX-OBJ-005` | Plate press clunk | v1–v2 (2) | Plate pressed (`DM-006`) | Mechanical scale clunk with chain ping |
| `SFX-OBJ-006` | Plate release | 1 | Plate released | Soft counterweight rise |
| `SFX-OBJ-007` | Gate slide open | 1 | Gate opens (`DM-006`) | Wooden shutter rattle up + latch click |
| `SFX-OBJ-008` | Gate slide close | 1 | Gate closes | Shutter lowering thud |
| `SFX-OBJ-009` | Seal unlock chime | 1 | Seal opens (`DM-007`) | Brass ring spin + bright two-note chime |
| `SFX-OBJ-010` | Seal lock | 1 | Seal closes | Soft latch close |
| `SFX-OBJ-011` | Light-gate slide | 1 | Light-gate opens (`DM-010`) | Shutter slide + warm glass shimmer |
| `SFX-OBJ-012` | Float rise bubble | 1 | Float rises (`DM-009`) | Water surface plip + wooden plank rise |
| `SFX-OBJ-013` | Float lower | 1 | Float lowers | Soft sinking plank + ripple |
| `SFX-OBJ-014` | Wind blow | v1–v2 (2) | Wind tick stream (`DM-008`) | Soft airy whoosh with feather flutter |
| `SFX-OBJ-015` | Wind push light crate | 1 | Wind pushes small crate (`DM-008`) | Light wooden scrape, quick |
| `SFX-OBJ-016` | Slot lock click | v1–v3 (3) | Slot filled (`DM-012`) | Satisfying chalk-click with bell tick |
| `SFX-OBJ-017` | Memory Crate hum | v1–v2 (2) | Memory Crate opens (`DM-013`) | Warm resonant hum rising |
| `SFX-OBJ-018` | Portal open | 1 | Gateway opens (`DM-013`) | Airy swirling chime swell, gentle |
| `SFX-OBJ-019` | Hover soft tone | 1 | Hover moment (`DM-011`) | Light glassy floating arpeggio |
| `SFX-OBJ-020` | Bump soft thud | 1 | Bump action | Muted soft thud, informational |
| `SFX-CHAR-001` | Milo step | v1–v2 (2) | Milo walking (`DM-001`) | Tiny boot on wood, soft |
| `SFX-CHAR-002` | Milo jump / hop | v1–v2 (2) | Jump (`DM-004`) | Small upward whoop-bubble |
| `SFX-CHAR-003` | Milo cheer | 1 | Room restored, shard found | Bright childlike bubbly cheer, no words |
| `SFX-CHAR-004` | Milo think | v1–v2 (2) | Idle, hint open, stuck | Soft "hmm" bubble tone |
| `SFX-CHAR-005` | Lark chirp | v1–v2 (2) | Lark appears, bubble opens | Two-note wooden-bird chirp |
| `SFX-CHAR-006` | Lark hint | 1 | Hint tap (`DM-014`) | Two-note question chirp with music-box plink |
| `SFX-CHAR-007` | Lark happy trill | 1 | Memory collected, shard found (`DM-017`) | Quick bright trill |
| `SFX-CHAR-008` | Elias gentle note | 1 | Elias memory appears | Soft warm sustained music-box note |
| `SFX-VFX-001` | Spark step 1 | 1 | Step-1 reward hit | Tiny bright ping G4 |
| `SFX-VFX-002` | Glow step 2 | 1 | Step-2 reward hit | Warm ping A4 |
| `SFX-VFX-003` | Flare step 3 | 1 | Step-3 reward hit | Shimmer C5 |
| `SFX-VFX-004` | Payoff chord step 4 | 1 | Room restored (`DM-016`) | D5 chord swell, warm |
| `SFX-VFX-005` | Milestone swell step 5 | 1 | Milestones (`DM-017`..`DM-020`) | E5 + octave swell |
| `SFX-VFX-006` | Portal whoosh | 1 | Portal flourish (`DM-013`) | Soft rising air swirl |
| `SFX-VFX-007` | Unmaking hush | 1 | Chapter 3/4 intro, ending | Very soft pale wind hush, neutral not ominous |
| `SFX-VFX-008` | Reconstruction sweep | 1 | Bloom part of `ANM-PLAY-001` | Rising warm shimmer sweep |
| `SFX-VFX-009` | Memory shimmer | 1 | Memory vignette opens | Soft celesta shimmer |
| `SFX-VFX-010` | Hover shimmer | 1 | Hover ring pulse | Glassy upward sparkle |
| `SFX-VFX-011` | Wood clatter | v1–v2 (2) | Multi-crate landing | Small wooden clack cascade, gentle |
| `SFX-VFX-012` | Hidden-route unfold | 1 | Inner memory solved (`DM-018`) | Rising three-note music-box unfold reveal |
| `SFX-MAP-001` | Map node select | v1–v2 (2) | Map node tap | Soft wooden pluck |
| `SFX-MAP-002` | Map node rebuilt stamp | 1 | Node rebuilt (`DM-019`) | Warm stamp + chime |
| `SFX-MAP-003` | Chapter unlock fanfare | 1 | Chapter complete (`DM-019`) | Short horn + chimes fanfare |
| `SFX-MAP-004` | Ledger page turn | 1 | Ledger page | Soft page brush + chime |

Output count: UI 3+2+2+2+2+2+1+1+1+1+1+1+1+1+1+1 = 23; OBJ 3+3+2+2+2+1+1+1+1+1+1+1+1+2+1+3+2+1+1+1 = 31; CHAR 2+2+1+2+2+1+1+1 = 12; VFX 1+1+1+1+1+1+1+1+1+1+2+1 = 13; MAP 2+1+1+1 = 5. Total outputs = 23+31+12+13+5 = **84** (60 base IDs).

### 3.2 Music system (`MUS-*`, 14 tracks/layers)

| ID | Track | Use | BPM / key | Length / loop | Instruments | Notes |
|---|---|---|---|---|---|---|
| `MUS-001` | The Dusty Shelf (main theme) | Main Menu, splash | 74 / C major (modal) | 2:10 loop | Marimba, felt piano, warm strings, music-box celesta | Calm, curious, a little dusty |
| `MUS-002` | Boxes and Sawdust | Ch1 exploration (dusty rooms) | 78 / A minor | 2:00 loop | Plucked harp, clarinet-like pad, wood ticks, distant chimes | Light, wondering |
| `MUS-003` | First Lamps Lit | Ch1 rebuilt layer | 78 / A minor→C | 2:00 loop layer | Strings, glockenspiel, warm pad | Crossfades in when a Ch1 room is rebuilt / alive |
| `MUS-004` | Worlds in Boxes | Ch2 exploration | 84 / D dorian | 2:20 loop | Marimba, harp, soft accordion pad, tiny bells | Sense of wonder, miniature scale |
| `MUS-005` | Tiny Worlds Glow | Ch2 rebuilt layer | 84 / D major | 2:20 loop layer | Strings, choir pad, music-box bells | Warmth for rebuilt shelf rooms |
| `MUS-006` | The Great Arrangement | Ch3 exploration | 80 / E minor | 2:15 loop | Low woodwinds, brass hum, slow gear rhythm | Mysterious, mechanical-warm |
| `MUS-007` | Rings Turning | Ch3 rebuilt layer | 80 / G major | 2:15 loop layer | Horn, sine bells, shimmer | Rebuilt vault rooms |
| `MUS-008` | The Last Crate | Ch4 exploration | 68 / F# minor | 2:30 loop | Deep drone, sparse felt piano, low strings | Vast, quiet |
| `MUS-009` | The Things They Left Behind | Ch4 rebuilt layer | 68 / A major | 2:30 loop layer | Full strings, choir pad, music-box celesta | Hope and awe |
| `MUS-010` | What the Crates Remember (memory theme) | Memory vignettes, DM-013/DM-018 swell | 66 / C major | 1:20 loop | Solo celesta, warm strings, glass pad | Rewards and memory cards duck other music and play this |
| `MUS-011` | Story card underscore | Story/memory card bed (low level) | 66 / C | 1:00 loop | Pad, celesta motif | −12 dB under card |
| `MUS-012` | Room rebuilt stinger | `DM-016`, `DM-018` | 74 / C | 6 s one-shot | Piano + strings + chime | Not looped |
| `MUS-013` | Chapter ceremony | `DM-019` | 74 / C | 14 s one-shot | Full ensemble swell | Not looped; skippable |
| `MUS-014` | The Things They Left Behind (ending & credits) | `STB-038`/`039`, credits | 74 / C→G→C | 2:30 through-composed | Piano, strings, choir pad, celesta, music box, gentle horn | Main theme resolved; credits scroll |

Music system rules: gameplay music = chapter exploration track + its rebuilt layer crossfaded by the room alive state (layer 2 at 0.0 in dusty rooms, fades in during the bloom, stays for rebuilt rooms); memory vignettes duck the exploration bed to −12 dB and play `MUS-010`; room complete plays `MUS-012` stinger then returns; chapter card plays `MUS-013`; ending fades to `MUS-014`. Crossfades 600 ms; pause ducks 6 dB; silence between tracks never exceeds 1.2 s.

### 3.3 Mixing, technical and sound-off

- **Mixer groups:** Master / Music / SFX / UI; default Music 70 %, SFX 85 %, UI 85 %; loudness target −16 LUFS integrated for music/ambience, true peak ≤ −1 dBTP; SFX peak ≤ −3 dBFS. Phone speakers: low-end high-pass at 120 Hz for music/ambience so cues remain audible.
- **Voice pool:** 16 SFX voices with priority (reward steps > object > ambient); max 4 simultaneous instances of the same base ID (oldest stolen); variant selection cycles without immediate repeat; pitch variation 2–4 % per play.
- **Ducking:** story/memory card −12 dB on music, −6 dB on ambience; pause/focus loss −6 dB on all; 200 ms quiet dip before DM-007, DM-013, DM-016, DM-018, DM-019, DM-020 (owned by `reward-map.md` §1).
- **Focus/lifecycle:** app pause/background → suspend audio (or stop with 100 ms fade), resume on foreground; audio focus loss (call/notification) ducks then restores.
- **Sound-off play:** every cue has a visual counterpart — weight dots + numerals, link lines, symbol glyphs, radius overlays (Sight), slot checklist ticks, stuck chip text, undo state text, memory card text, tutorial text. `TC-AUD-010` verifies a full-room completion with Master at 0.
- **Haptics (`HAP-*`, 7, toggle in Settings; default ON on mobile, OFF on desktop):**

| ID | Name | Pattern | Used by |
|---|---|---|---|
| `HAP-001` | Light tap | 10 ms light | `DM-001`..`004`, `008`, `015` |
| `HAP-002` | Soft double | 12 ms + 18 ms gap + 12 ms | `DM-005`, `006`, `009`..`012` |
| `HAP-003` | Soft warn | 20 ms low-amplitude | stuck chip shown |
| `HAP-004` | Bloom | 30 ms gentle + rising sine envelope 120 ms | `DM-013`, `016` |
| `HAP-005` | Warm milestone | Two-beat soft pattern 200 ms | `DM-017`..`020` |
| `HAP-006` | Soft (info) | 15 ms very light | locked node tap (with SFX-UI-014) |
| `HAP-007` | Long glow | 40 ms gentle sine | Memory Shard found (`DM-018`) |

### 3.4 Audio acceptance criteria

- Every `SFX-*` base ID and every variant output, every `MUS-*` track, and every `HAP-*` pattern has a definition row here and a prompt row in `asset-engine.md`; zero missing (`TC-AUD-001`).
- Loudness measured on device: music −16 ± 1 LUFS, SFX peak ≤ −3 dBFS (`TC-AUD-003`).
- Sound-off playthrough of `LVL-01-01`..`01-04` possible with all information readable (`TC-AUD-010`).
- Focus loss, call interruption, backgrounding: duck/suspend/restore verified (`TC-AUD-007`).
- No harsh alarms or buzzers; the "unmaking hush" is neutral and gentle (`TC-ETH-002`).

**Compliance note:** all `ANM`, `SFX`, `MUS`, `HAP` IDs are registered in `registers/id-registry.md` and traced in `registers/traceability.csv`; prompts for every frame-based sheet, every SFX variant and every MUS track are in `asset-engine.md` (covered by the coverage audit there). All audio is newly generated original work; fonts/audio licences recorded in `release-legal.md` §5.5.
