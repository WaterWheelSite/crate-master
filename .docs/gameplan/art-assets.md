# Art and Asset Pipeline — Crate Master — The Architect of Lost Worlds

Owner of art direction, the 2.5D look rules for in-world art, the weight & symbol identity kit, the asset contract and the art asset register (`AST-*`). UI/MAP asset IDs are listed in `screens-and-ui.md` §9 and repeated with contract fields in §6.1–§6.2 here; prompts for every asset are in `asset-engine.md`. Animation sheets and audio are owned by `animation-audio.md`.

Dimension and representation (ASM-015): **2.5D / hybrid** — stylised 3D-styled Milo, Lark, Elias echoes, the Unmaking presence, crates, mechanisms and props authored in a 3D DCC and rendered to sprites; layered 2D side-view underground warehouse/vault stage planes with dynamic light, magical crate glow and portal VFX; rooms scroll horizontally across 1–3 screens. Runtime is 2D sprites on one fixed gameplay plane (no runtime 3D meshes). **3D asset fields** (mesh, rig, LOD, collision) are `N/A at runtime — sprites are pre-rendered; source 3D files are kept for re-render, but no mesh/rig/LOD/collision ships`.

## 1. Art direction

- **Visual pillars:** (1) *Dusty boxes, warm worlds* — grey-brown forgotten shelves that still smell of sawdust, lit by lanterns and the soft glow of magical crates. (2) *Handcrafted everything* — wood grain, brass compass rings, rope, chalk marks; crates look like furniture, not crates. (3) *Small builder, tall shelves* — Milo's small silhouette against towering racks and giant doors; a storybook scale. (4) *Worlds inside boxes* — miniature living worlds glowing inside Memory Crates. (5) *Rebuilt, not restored* — when a room completes, dusty decay becomes lived-in warmth: lamps light, planks lift back, plants in paint cans sprout, crates settle into neat structures.
- **Five reference adjectives (repeated in every prompt):** **handcrafted, dusty-warm, storybook, curious, luminous**.
- **Six reference images (described in words — mood board):**
  1. A vast dusty warehouse at dusk lit by one shaft of warm light through a high window: towering wooden shelves, stacked crates, hanging pulleys, a small boy in indigo overalls with a brass pendant looking up.
  2. A close-up of a hand-built wooden crate with painted enamel bands, brass corner brackets and a carved spiral-key emblem glowing faintly gold.
  3. A tiny carved wooden bird with a brass beak and lantern-glow eyes perched on a shelf edge, head tilted, next to a chalk blueprint outline on the floor.
  4. A shelf cathedral of ornate Memory Crates, each with a tiny glowing world visible through a round brass viewport: a village, a sea, a giant's kitchen.
  5. A dusty scale with a heavy iron-banded crate on it; a wooden counterweight shutter gate lifting beside it; warm lamp glow.
  6. A warm ending illustration: a rebuilt world of lit windows and shelf districts, a boy, a bird and a small empty crate on a rooftop at sunrise, a soft grey mist held at the far horizon.
- **Mood board palette mood:** deep walnut-slate `#0B0704`/`#140F0B`/`#1E1914` base; warm parchment `#F6EEDC`; amber `#FFC857`, brass `#C99B3E`, sawdust cream `#E8D9B5`, warm pine `#C98B5A`, dusty earth `#C98B5A`; living leaf `#8FD16A`, teal `#2E8C7F`, mint `#8FE3C0`, cyan `#5CE1E6` as secondary accents; symbol colours (feather pale sky `#BFE3F2`, wave teal-blue `#4FB3FF`, sun amber `#FFB347`, leaf green `#8FD16A`, key gold `#FFC857`).
- **Shape language:** soft hand-built boxy shapes — crates with visible joinery, brass corner brackets and enamel bands; round compass rings on symbol crates; arched shelf frames; chunky pulleys and lantern brackets. Characters are rounded, readable silhouettes: Milo = small round boy with a big satchel and pendant; Lark = teardrop bird with a hammer-shaped tail; Elias = tall coat-and-apron silhouette; the Unmaking = an amorphous low grey band with faint missing-outline silhouettes (no face). Every gameplay object reads as a silhouette at 96 px: small crate = short cube, medium crate = cube with one brass band, large crate = tall iron-banded cube, symbol crate = cube with a circular brass compass ring on one face, wind crate = slatted cube with a feather-vane on its face, water crate = blue-banded cube with a wave medallion, light crate = lantern-topped cube with a sun face, gravity crate = floating cube with leaf medallion and a faint hover halo, gate = rising slatted shutter, seal = round brass ring-lock with a symbol socket, light-gate = shutter with a sun-burst lens, float = floating plank with rope handles, slot = dashed chalk outline on the floor.
- **Material language:** aged wood (grain, knots, chips), painted enamel bands (crate identity colours), brass (compass rings, brackets, locks, gauges), iron straps (heavy crates), parchment & chalk (blueprints, outlines), warm glass lamps, rope & canvas, fresh sawdust and young green plants (rebuilt states).
- **Lighting:** in-world glow comes from lanterns, magical crate inner light, portal glow and the Unmaking's pale hush; ambient scene light is cool shadow from upper-left with warm pools from lamps; every asset follows the **fixed top-left 45° light** rule (§3). Rebuilt rooms add a warmer key and brighter lamp emission. Flashes stay within `accessibility-localization.md`.
- **Scale and silhouette:** gameplay grid 96 px cells at 1080p; Milo ≈ 1.15 cells tall; Lark ≈ 0.45 cell; crates fill one cell; Memory Crate pedestal ≈ 1.4 cells tall; mechanisms fit one cell.
- **Camera relationship:** orthographic side view of one gameplay plane; rooms 16–40 cells wide with horizontal camera follow; background layers painted from the same side eye-line with deeper atmospheric perspective; foreground darker, low-contrast to frame without hiding gameplay.
- **How each chapter looks new (world progression):**

| Chapter | Region | Palette | Motifs | Present-state look (dusty → rebuilt) |
|---|---|---|---|---|
| 1 — The Forgotten Warehouse | Warehouse Floor & First Shelves | walnut `#2A1E16`/`#1E1914` + brass `#C99B3E`, dusty cream; rebuilt adds amber lamps `#FFC857` + leaf `#8FD16A` | tall racks, pulleys, stacked crates, chalk outlines, high windows | Grey dust, cobwebs, dead lamps → lit lamps, neat crate stacks, plants in paint cans, sawdust |
| 2 — Worlds in Boxes | Shelf Cathedral | warm rosewood `#3A241A` + copper `#B8784A`, glowing crate lights; rebuilt adds teal `#2E8C7F` + mint + tiny world lights | shelf arches, ladders, Memory Crate pedestals with round viewports, lantern strings | Dusty plinths and dim crates → glowing worlds-in-boxes, lit arches, floating sparkles |
| 3 — The Great Arrangement | Vault of Weights & Seals | dark bronze `#2B221A` + steel grey `#3A3A40` + brass rings; rebuilt adds golden glow `#FFD166` | vault doors, gear trains, symbol-lock rings, scales and counterweight shutters, pedestals | Cold scales, dull rings → turning gear trains, glowing symbol rings, warm lamps |
| 4 — The Last Crate | The Deepest Vault | deep umber `#1E1610` + indigo shadow `#1B1F3A` + warm gold `#FFB347`; pale grey horizon `#C9CED2` | grand vault door with spiral lock, pedestal steps, scattered crates, blueprint papers, lit window motif | Quiet dark vault → warm lit chamber; the grey Unmaking mist stays only at the far horizon edge |

- **Restoration visible:** every solved room plays the reconstruction bloom (`ANM-PLAY-001`) and from then on loads in its rebuilt palette: dry-state props swap to rebuilt-state props, lamps lit, planks lifted into place, plants sprouting, crates stacked neatly, portals glowing; map node rebuilt (`AST-UI-048`). Chapter completion relights its district on the World Map (`AST-MAP-006/007`). Ending `AST-ENV-029/030`.
- **Content to avoid / age appropriateness (13+, family-safe):** no gore, no weapons, no scary monsters or horror faces, no erotic content, no real-world religious symbols, no existing IP characters or logos, no gambling/slot/casino imagery, no text baked into art (except the logo lockup `AST-UI-002`), no photorealism, no harsh strobing. The Unmaking is a soft grey mist with missing-outline shapes — never a creature with eyes or teeth.
- **Accessibility of the art:** weights never colour-only (dot plates + numerals); symbols never colour-only (5 glyphs + names); mechanisms have distinct icons; Sight overlays use patterns and lines; rebuilt/dry states differ by silhouette props too, not only colour.

## 2. 2.5D production rules for in-world art (in addition to the UI 2.5D look in `screens-and-ui.md` §4)

- **Gameplay plane:** all cells, crates, mechanisms, Milo and Lark are sprites on sorting layers around order 0; background layers at -30/-20/-10, foreground at +20. Cells tile at 96 px; cell sprites use centre pivot; characters and tall props use bottom-centre pivot.
- **Depth ordering / occlusion:** far < mid < near < gameplay < foreground < world VFX < memory vignette overlay < UI. Foreground never covers the bottom HUD pad or the central 70 % of the gameplay plane at > 35 % opacity.
- **Lighting consistency:** 3D pre-render key light from the same top-left 45°; real-time glow overlays (crate inner glow, portal swirl, lamp pools, slot glow) are additive 2D sprites on top of baked art.
- **Shadows:** baked contact shadows 12–24 px soft ellipses (`#0B0704` 35 %) ground every object; dynamic blob shadow under Milo/Lark (1 sprite, pooled); no real-time shadow maps.
- **Silhouette readability:** 3–4 px `#0D0906` outline on all gameplay sprites; gameplay sprites 15–20 % lighter than mid-layer backgrounds; backgrounds kept low-contrast (≤ 35 % saturation).
- **Rotation / viewpoints:** only the side view. Symbol faces are overlay sprites on the crate face (one face visible in side view); rotation animates the compass ring and swaps the face overlay (glyph of the new facing — key spiral, feather vane, wave, sun or leaf — always shown upright with a small direction notch). No other viewpoint is shown for gameplay objects.
- **Mixed 2D/3D:** none at runtime — everything is a sprite; parallax factors far 0.15 / mid 0.4 / near 0.8 / foreground 1.2 (ASM).

## 3. 2.5D look system (applied)

The game uses 2D art that must read as soft 3D, so every rule in `modules/art-and-asset-pipeline.md` §3 is specified in `screens-and-ui.md` §4 (faux lighting top-left 45°, bevels 6–10 px, 3-layer depth, soft drop shadows E1–E3, gradients/gloss, 4 px `#0D0906` ink outline, perspective cues, material textures, ≥ 3 background layers + 1 foreground per chapter, pressed/raised button travel, E0–E3 UI depth stack, consistency guard, accessibility guard). All generated visual prompts repeat those values (`asset-engine.md` tokens). In-world art uses the same light direction, outline and shadow rules, with the deeper palette of §1.

## 4. Weight & symbol identity kit (repeated in every badge, crate, plate and prompt)

| Code | Default hex | Colour-blind-safe hex | Shape glyph | Pattern cue | Pitch cue |
|---|---|---|---|---|---|
| Weight 1 (small) | `#FFD98A` | `#F0E442` | one dot + numeral 1 | single ring | A4 |
| Weight 2 (medium) | `#E0A458` | `#E69F00` | two dots + numeral 2 | double ring | C5 |
| Weight 3 (large) | `#B5713C` | `#D55E00` | three dots + numeral 3 | triple ring | E5 |
| `key` | `#FFC857` | `#F0E442` | spiral glyph | coiled spiral band | G5 |
| `feather` | `#BFE3F2` | `#56B4E9` | three-bar feather glyph | diagonal hatching | D5 |
| `wave` | `#4FB3FF` | `#56B4E9` | double wave glyph | wavy double line | A4 |
| `sun` | `#FFB347` | `#E69F00` | disc with rays glyph | radial ticks | E5 |
| `leaf` | `#8FD16A` | `#009E73` | two-lobe leaf glyph | leaf-vein chevrons | C5 |

Every crate shows its weight plate (dots + numeral) on its lower-left corner in world and on cards; every symbol crate shows its symbol glyph on a compass ring and in tooltips/Sight; colour is never the only cue.

## 5. Asset contract (fields recorded for every asset)

Every production asset records: **Asset ID** (`AST-<AREA>-<NNN>`), **Name**, **Purpose**, **Dimension** (2.5D for all visual assets; N/A for audio/fonts), **Representation/format**, **Size/resolution**, **Pivot/origin**, **Import settings** (PPU, filter, compression, atlas, mip maps, 9-slice), **Variants/states**, **Licence/source**, **Acceptance check**, **Generation prompt** (in `asset-engine.md`). 3D runtime fields: N/A (see header).

**Global import defaults (ASM):** sRGB; PPU 100 (1 cell = 96 px); filter Bilinear; mobile ASTC 6×6, desktop BC7; UI sprites no mipmaps; backgrounds mipmaps on; atlases: `UI` ≤ 2048² pad 4 px, `Icons` 1024², `Map` 4096², per-chapter `ENV` atlas ≤ 4096². **Naming:** `ui_<group>_<name>_<state>.png`, `map_<name>.png`, `env_c<C>_<layer>.png`, `env_vig_<slug>.png`, `obj_<name>_<state>.png`, `vfx_<name>.png`, `char_<name>_<anim>.png`, `store_<name>.png`. **Source/licence:** every asset is a generated original owned by the project unless stated; fonts are SIL OFL 1.1 (source-only, `AST-FONT-001/002`); licences in `release-legal.md` §5.5. **Placeholder policy:** prototype grey-box sprites are `TEMP-ASSET-*` IDs in-engine and never ship; every `TEMP-ASSET` is mapped to its final `AST-*` ID in `test-notes.md` §5.

## 6. Asset register

### 6.1 UI assets (`AST-UI-001`..`AST-UI-056`, 56 assets — purposes in `screens-and-ui.md` §9.1)

| Asset ID | Name | Purpose | Rep/format | Size px | Pivot / 9-slice | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-UI-001` | App icon | Launcher/store icon | UI PNG | 512×512 | centre | 1 | Wooden crate with brass key-spiral emblem in rounded square, readable at 48 px, no text |
| `AST-UI-002` | Wordmark + emblem lockup | Splash/title | UI PNG alpha | 1600×600 | centre | 1 | Title text "CRATE MASTER — THE ARCHITECT OF LOST WORLDS" legible; only baked-text asset |
| `AST-UI-003` | Loading bar frame | Boot bar | UI PNG 9-slice | 640×48 (border 20) | centre | 1 | Walnut frame with brass ends, recessed trough |
| `AST-UI-004` | Loading bar fill | Boot bar | UI PNG | 640×32 | left-centre | 1 | Warm amber light bar with wood-shaving sweep edge, tintable |
| `AST-UI-005` | Panel frame — parchment-brass | Hint/dialog panels | UI PNG 9-slice | 512×512 (border 48) | centre | 1 | E1 bevel 6 px, parchment surface, brass corners |
| `AST-UI-006` | Panel frame — dark walnut | Settings/lists | UI PNG 9-slice | 512×512 (border 48) | centre | 1 | E1 bevel 6 px, `#140F0B`–`#1E1914` gradient |
| `AST-UI-007` | Panel frame — ledger glass | Memory cards | UI PNG 9-slice | 512×512 (border 48) | centre | 1 | Glassy amber-tinted panel with soft inner glow |
| `AST-UI-008` | Button primary normal | Primary actions | UI PNG 9-slice | 420×104 (border 28) | centre | normal | Amber `#FFC857` fill, 10 px bevel, top-left highlight |
| `AST-UI-009` | Button primary pressed | Primary pressed | UI PNG 9-slice | 420×104 (border 28) | centre | pressed | Deep brass `#C99B3E`, pressed-in bevel |
| `AST-UI-010` | Button secondary normal | Secondary actions | UI PNG 9-slice | 320×88 (border 24) | centre | normal | Walnut-slate surface, 8 px bevel, brass border |
| `AST-UI-011` | Button secondary pressed | Secondary pressed | UI PNG 9-slice | 320×88 (border 24) | centre | pressed | Darker walnut, pressed-in |
| `AST-UI-012` | Button icon round normal | Round icon buttons | UI PNG | 96×96 | centre | normal | Circular brass-rimmed button, empty centre for glyph overlay |
| `AST-UI-013` | Button icon round pressed | Round icon pressed | UI PNG | 96×96 | centre | pressed | Pressed-in ring |
| `AST-UI-014` | Speech bubble frame | Lark bubbles/tooltips | UI PNG 9-slice | 256×160 (border 40) | top-left | 1 | E3 bevel 8 px, cream paper, brass pin |
| `AST-UI-015` | Divider ornament | Section dividers | UI PNG | 480×24 | centre | 1 | Horizontal crate slat with a small key flourish |
| `AST-UI-016` | Chip/badge sand | Small labels | UI PNG 9-slice | 160×48 (border 16) | centre | 1 | Rounded sand chip, dark text slot |
| `AST-UI-017` | Weight plate | Crate weight readout | UI PNG | 128×48 | centre | 1 | Brass plate with three dot sockets and a numeral slot |
| `AST-UI-018` | Symbol face icon — key | Symbol kit | UI PNG alpha | 96×96 | centre | 1 | Spiral key glyph `#FFC857` on a brass compass ring |
| `AST-UI-019` | Symbol face icon — feather | Symbol kit | UI PNG alpha | 96×96 | centre | 1 | Three-bar feather glyph `#BFE3F2` on ring |
| `AST-UI-020` | Symbol face icon — wave | Symbol kit | UI PNG alpha | 96×96 | centre | 1 | Double wave glyph `#4FB3FF` on ring |
| `AST-UI-021` | Symbol face icon — sun | Symbol kit | UI PNG alpha | 96×96 | centre | 1 | Disc-with-rays glyph `#FFB347` on ring |
| `AST-UI-022` | Symbol face icon — leaf | Symbol kit | UI PNG alpha | 96×96 | centre | 1 | Two-lobe leaf glyph `#8FD16A` on ring |
| `AST-UI-023` | Mechanism icon — pressure plate | HUD/Sight | UI PNG alpha | 96×96 | centre | 1 | Low scale plate with weight dots |
| `AST-UI-024` | Mechanism icon — linked gate | HUD/Sight | UI PNG alpha | 96×96 | centre | 1 | Rising slatted shutter with chain-link arrow |
| `AST-UI-025` | Mechanism icon — Memory Seal | HUD/Sight | UI PNG alpha | 96×96 | centre | 1 | Round brass ring-lock with symbol socket |
| `AST-UI-026` | Mechanism icon — light-gate | HUD/Sight | UI PNG alpha | 96×96 | centre | 1 | Shutter with sun-burst lens |
| `AST-UI-027` | Mechanism icon — float bridge | HUD/Sight | UI PNG alpha | 96×96 | centre | 1 | Floating plank with rope handles and ripple line |
| `AST-UI-028` | Mechanism icon — blueprint slot | HUD/Sight | UI PNG alpha | 96×96 | centre | 1 | Dashed chalk crate outline |
| `AST-UI-029` | Special crate badge — wind | HUD/Sight/Ledger | UI PNG alpha | 96×96 | centre | 1 | Feather vane on a slatted-crate badge |
| `AST-UI-030` | Special crate badge — water | HUD/Sight/Ledger | UI PNG alpha | 96×96 | centre | 1 | Wave medallion on a blue-banded crate badge |
| `AST-UI-031` | Special crate badge — light | HUD/Sight/Ledger | UI PNG alpha | 96×96 | centre | 1 | Sun face under a lantern top |
| `AST-UI-032` | Special crate badge — gravity | HUD/Sight/Ledger | UI PNG alpha | 96×96 | centre | 1 | Leaf medallion with hover halo |
| `AST-UI-033` | Undo button glyph | Undo button | UI PNG alpha | 64×64 | centre | 1 | Curved back arrow with a tiny crate, cream |
| `AST-UI-034` | Restart button glyph | Restart button | UI PNG alpha | 64×64 | centre | 1 | Circular arrow around a small crate |
| `AST-UI-035` | Sight button glyph | Sight button | UI PNG alpha | 64×64 | centre | 1 | Eye with a gear pupil |
| `AST-UI-036` | Lark hint button glyph | Lark button | UI PNG alpha | 64×64 | centre | 1 | Lark silhouette with sparkle |
| `AST-UI-037` | Pause button glyph | Pause button | UI PNG alpha | 64×64 | centre | 1 | Two rounded crate-slat bars |
| `AST-UI-038` | Jump button glyph | Jump button | UI PNG alpha | 64×64 | centre | 1 | Upward hop arrow clearing a small crate |
| `AST-UI-039` | Rotate button glyph | Rotate button | UI PNG alpha | 64×64 | centre | 1 | Compass ring with clockwise arrow |
| `AST-UI-040` | Move pad glyphs | ◀ ▶ pad | UI PNG alpha | 128×64 | centre | L/R pair | Two brass arrow glyphs, high contrast |
| `AST-UI-041` | Slot checklist row frame | HUD checklist | UI PNG 9-slice | 420×72 (border 24) | left-centre | 1 | E1 walnut row with icon socket + pip strip slot |
| `AST-UI-042` | Progress pip filled | Checklist pips | UI PNG alpha | 24×24 | centre | 1 | Crate-shaped pip filled `#6EDB8F` |
| `AST-UI-043` | Progress pip empty | Checklist pips | UI PNG alpha | 24×24 | centre | 1 | Hollow crate pip outline |
| `AST-UI-044` | Memory Crate Ledger card frame | Ledger | UI PNG 9-slice | 320×420 (border 32) | centre | 1 | Ledger-glass card with brass corner brackets |
| `AST-UI-045` | Ledger locked crate overlay | Ledger | UI PNG alpha | 320×420 | centre | 1 | Closed dusty crate silhouette with brass lock (no spoiler) |
| `AST-UI-046` | Map node — locked | World Map | UI PNG | 128×96 | centre | 1 | Dull walnut crate tile with brass padlock |
| `AST-UI-047` | Map node — available | World Map | UI PNG | 128×96 | centre | 1 | Lit crate tile with key-spiral spark |
| `AST-UI-048` | Map node — rebuilt | World Map | UI PNG | 128×96 | centre | 1 | Rebuilt crate tile with sprout, lamp glow and check emblem |
| `AST-UI-049` | Chapter medallion plate | Map tabs/cards | UI PNG | 128×128 | centre | 1 | Round brass medallion with numeral slot (1–4) |
| `AST-UI-050` | Checkbox tick icon | Checklists | UI PNG alpha | 48×48 | centre | 1 | Leaf-green tick |
| `AST-UI-051` | Segmented control track | Settings | UI PNG 9-slice | 240×56 (border 20) | centre | 1 | Recessed track with two slots |
| `AST-UI-052` | Slider track | Settings | UI PNG 9-slice | 480×24 (border 10) | left-centre | 1 | Recessed brass trough |
| `AST-UI-053` | Slider knob | Settings | UI PNG | 48×48 | centre | 1 | Round brass knob with small crate inlay |
| `AST-UI-054` | Scrollbar thumb | Lists | UI PNG 9-slice | 24×96 (border 10) | centre | 1 | Rounded brass thumb |
| `AST-UI-055` | Keyboard focus frame | Focus ring | UI PNG 9-slice | 96×96 (border 24) | centre | 1 | 3 px `#7FD8FF` + 1 px dark outer frame |
| `AST-UI-056` | Touch ripple circle | Touch feedback | UI PNG alpha | 96×96 | centre | 1 | Soft white ring, tintable |

### 6.2 World Map assets (`AST-MAP-001`..`AST-MAP-008`, 8 assets)

| Asset ID | Name | Purpose | Rep/format | Size px | Pivot | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-MAP-001` | Chapter 1 World Map plate (dry) | Ch1 district map | MAP PNG | 1920×1080 | centre | 1 | Warehouse floor plan with 6 recessed node sockets along a shelf route, tall racks and high windows, warm walnut and dust; readable under node tiles |
| `AST-MAP-002` | Chapter 2 World Map plate (dry) | Ch2 district map | MAP PNG | 1920×1080 | centre | 1 | Shelf cathedral with 6 node sockets, arched shelves, dormant crate portals |
| `AST-MAP-003` | Chapter 3 World Map plate (dry) | Ch3 district map | MAP PNG | 1920×1080 | centre | 1 | Vault of the Great Arrangement: gear rings, symbol-locked doors, 6 node sockets |
| `AST-MAP-004` | Chapter 4 World Map plate (dry) | Ch4 district map | MAP PNG | 1920×1080 | centre | 1 | Deepest vault and Last Crate chamber, 6 node sockets, pedestal arch, grey mist at the far edge |
| `AST-MAP-005` | Restored World map plate | Ending/finale state | MAP PNG | 1920×1080 | centre | 1 | Whole world rebuilt: all districts lit and alive, one lit window "Home", the Unmaking a quiet grey band at the far horizon, calm centre for the ending card |
| `AST-MAP-006` | Rebuilt-district overlay | Rebuilt districts | MAP PNG alpha | 1920×1080 | centre | 1 | Additive warm lamp-and-leaf glow blooms over the district sockets; tintable per chapter |
| `AST-MAP-007` | Hidden-route thread overlay | Memory rooms restored | MAP PNG alpha | 1920×1080 | centre | 1 | Additive cyan-gold spiral threads along the chapter routes; tintable |
| `AST-MAP-008` | Chapter caption ribbon | Chapter name + rebuilt tag | MAP PNG 9-slice | 640×72 (border 24) | centre | 1 | Brass ribbon with text slot and small sprout icon socket |

### 6.3 Character static art (`AST-CHAR-*`, 4 portraits; animation sheets `ANM-CHAR-*` in `animation-audio.md`)

| Asset ID | Name | Purpose | Rep/format | Size px | Pivot | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-CHAR-001` | Milo portrait | Dialogue/menus/ending cards | CHAR PNG alpha | 512×512 | centre | 1 | Matches `CH-01`: round friendly boy, chestnut hair, indigo patched overalls, tool belt, pencil behind ear, spiral-key pendant, canvas satchel; readable at 96 px |
| `AST-CHAR-002` | Lark portrait | Hint popup, tutorial | CHAR PNG alpha | 512×512 | centre | 1 | Carved wooden bird with brass beak, lantern-glow eyes, hammer-shaped tail; matches `CH-02` |
| `AST-CHAR-003` | Elias portrait | Ledger, memory cards | CHAR PNG alpha | 512×512 | centre | 1 | Pastel lantern-light echo of tall bearded architect (CH-03): long coat, leather apron with crate stamps, matching pendant, kind tired eyes; translucent edge |
| `AST-CHAR-004` | The Unmaking presence plate | Chapter intros, ending | CHAR PNG alpha | 512×512 | centre | 1 | Soft low grey-white mist band with faint missing-outline silhouettes (door-less wall, leafless tree outline); no face, no eyes, no teeth; calm, not frightening |

### 6.4 Environment assets (`AST-ENV-*`, 30 assets — 7 per chapter + ending/epilogue plates)

| Asset ID | Name | Purpose | Rep/format | Size px | Pivot | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-ENV-001` | Ch1 far layer | Warehouse depth | ENV PNG | 3840×1080 | left-centre | 1 | Deepest shelf silhouettes, high shafts of pale daylight; low contrast ≤ 35 % saturation; parallax 0.15 |
| `AST-ENV-002` | Ch1 mid layer | Shelf racks & pulleys | ENV PNG alpha | 3840×1080 | left-centre | 1 | Tall wooden racks, rope pulleys, high windows, hanging lanterns; parallax 0.4 |
| `AST-ENV-003` | Ch1 near layer | Workbenches & stacks | ENV PNG alpha | 3840×1080 | left-centre | 1 | Crate stacks, workbenches, coiled rope, chalk marks behind the gameplay band; clean central band; parallax 0.8 |
| `AST-ENV-004` | Ch1 foreground layer | Hanging chains & pulleys | ENV PNG alpha | 3840×1080 | left-centre | 1 | Dark low-contrast frame at edges only; ≤ 35 % opacity over gameplay; parallax 1.2 |
| `AST-ENV-005` | Ch1 dry-state prop atlas | Dusty warehouse props | ENV PNG atlas | 1024×1024 | cell grid | props | Dust drifts, cobwebs, broken crate, dead lamp, dry paint cans, chalk stubs |
| `AST-ENV-006` | Ch1 rebuilt-state prop atlas | Rebuilt warehouse props | ENV PNG atlas | 1024×1024 | cell grid | props | Lit lanterns, neat crate stacks, plants sprouting from paint cans, repaired shelf planks, fresh sawdust |
| `AST-ENV-007` | Ch1 memory vignette backdrop | Memory cards Ch1 | ENV JPG/PNG | 1280×720 | centre | 1 | Soft warm pastel of the busy warehouse in lantern light for `MEM-001..006` |
| `AST-ENV-008` | Ch2 far layer | Shelf cathedral depth | ENV PNG | 3840×1080 | left-centre | 1 | Vast arched shelf cathedral with distant glowing crate lights |
| `AST-ENV-009` | Ch2 mid layer | Arched shelving & ladders | ENV PNG alpha | 3840×1080 | left-centre | 1 | Rosewood shelves, rolling ladders, lantern strings, glowing crate viewports |
| `AST-ENV-010` | Ch2 near layer | World-crate plinths | ENV PNG alpha | 3840×1080 | left-centre | 1 | Plinths, small-world crates with round brass viewports, shelf edges |
| `AST-ENV-011` | Ch2 foreground layer | Lantern strings | ENV PNG alpha | 3840×1080 | left-centre | 1 | Hanging lanterns and shelf edges at frame edges only |
| `AST-ENV-012` | Ch2 dry-state prop atlas | Dusty shelf props | ENV PNG atlas | 1024×1024 | cell grid | props | Dusty plinths, dim crates, dead lanterns, ladders, curled paper |
| `AST-ENV-013` | Ch2 rebuilt-state prop atlas | Lit shelf props | ENV PNG atlas | 1024×1024 | cell grid | props | Glowing world crates, lit lanterns, fresh flowers in window boxes, ladders with chalk arrows |
| `AST-ENV-014` | Ch2 memory vignette backdrop | Memory cards Ch2 | ENV JPG/PNG | 1280×720 | centre | 1 | Pastel lantern-lit shelf cathedral with village/sea sparkles for `MEM-007..012` and inner worlds |
| `AST-ENV-015` | Ch3 far layer | Vault gears depth | ENV PNG | 3840×1080 | left-centre | 1 | Dark bronze vault walls, huge slow gear silhouettes, soft gold glow |
| `AST-ENV-016` | Ch3 mid layer | Symbol-locked doors | ENV PNG alpha | 3840×1080 | left-centre | 1 | Vault doors with round symbol rings, gear trains, counterweight shutters |
| `AST-ENV-017` | Ch3 near layer | Scales & pedestals | ENV PNG alpha | 3840×1080 | left-centre | 1 | Brass scales, pedestals, rolled blueprints, chalks |
| `AST-ENV-018` | Ch3 foreground layer | Chains & gear edges | ENV PNG alpha | 3840×1080 | left-centre | 1 | Dark hanging chains and gear silhouettes at frame edges |
| `AST-ENV-019` | Ch3 dry-state prop atlas | Cold vault props | ENV PNG atlas | 1024×1024 | cell grid | props | Dull scales, dust on gears, dead lamps, cracked gear wheels |
| `AST-ENV-020` | Ch3 rebuilt-state prop atlas | Turning vault props | ENV PNG atlas | 1024×1024 | cell grid | props | Gleaming gear trains, glowing symbol rings, lit lamps, clean scales |
| `AST-ENV-021` | Ch3 memory vignette backdrop | Memory cards Ch3 | ENV JPG/PNG | 1280×720 | centre | 1 | Pastel lantern night of the Great Arrangement for `MEM-013..018` and the Map Room world |
| `AST-ENV-022` | Ch4 far layer | Deepest vault depth | ENV PNG | 3840×1080 | left-centre | 1 | Deep umber and indigo vault depth, pale grey mist band only at the far horizon edge |
| `AST-ENV-023` | Ch4 mid layer | Last Crate chamber | ENV PNG alpha | 3840×1080 | left-centre | 1 | Grand vault door with spiral lock, pedestal arch, scattered crates, blueprints |
| `AST-ENV-024` | Ch4 near layer | Vault steps & pedestals | ENV PNG alpha | 3840×1080 | left-centre | 1 | Stone steps, pedestals, blueprint papers, lamps |
| `AST-ENV-025` | Ch4 foreground layer | Hanging blueprints & cables | ENV PNG alpha | 3840×1080 | left-centre | 1 | Dark blueprint sheets and cables at frame edges only |
| `AST-ENV-026` | Ch4 dry-state prop atlas | Dusty vault props | ENV PNG atlas | 1024×1024 | cell grid | props | Dust, dead lamps, cold pedestals, cobwebbed crates |
| `AST-ENV-027` | Ch4 rebuilt-state prop atlas | Warm vault props | ENV PNG atlas | 1024×1024 | cell grid | props | Lit lamps, warm glowing window, blooming planters, neat crates |
| `AST-ENV-028` | Ch4 memory vignette backdrop | Memory cards Ch4 | ENV JPG/PNG | 1280×720 | centre | 1 | Pastel warm childhood/home plate for `MEM-019..024`, `MEM-105`, `MEM-106` and the ending lead-in; gentle, no monster |
| `AST-ENV-029` | Ending vignette plate | Ending `STB-038` | ENV PNG | 1920×1080 | centre | 1 | The rebuilt world: districts lit and alive, one lit window "Home", Milo, Lark and the small empty crate on a rooftop at sunrise, the Unmaking a quiet grey band at the far horizon; clear centre for text card |
| `AST-ENV-030` | Epilogue vignette plate | Epilogue `STB-039` | ENV PNG | 1920×1080 | centre | 1 | Milo and Lark on a rebuilt rooftop, necklace and empty crate side by side, one more crate waiting; warm sunrise; clear centre for epilogue text |

### 6.5 Gameplay object sprites (`AST-OBJ-*`, 24 assets; 96×96 cell sprites unless noted)

| Asset ID | Name | Purpose | Rep/format | Size px | Pivot | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-OBJ-001` | Solid block / terrain tile kit | CT-01 | OBJ PNG atlas | 96×96 ×4 | centre | floor, wall, rack base, pillar top | Walnut-and-stone tiles that tile seamlessly; 4 px outline |
| `AST-OBJ-002` | Pressure plate | CT-03 | OBJ PNG | 96×96 ×2 | centre | up, pressed | Low brass scale tile with dot sockets; pressed sits 6 px lower |
| `AST-OBJ-003` | Linked gate | CT-04 | OBJ PNG | 96×96 ×2 | centre | closed, open | Slatted wooden shutter; closed fills cell, open retracts into lintel |
| `AST-OBJ-004` | Memory Seal | CT-05 | OBJ PNG atlas | 96×96 ×6 | centre | closed + open ring + 5 symbol lenses | Round brass ring-lock; open splits and glows; 5 lenses match kit §4 |
| `AST-OBJ-005` | Light-gate | CT-06 | OBJ PNG | 96×96 ×2 | centre | closed, open | Shutter with sun-burst lens; open slides up and glows warm |
| `AST-OBJ-006` | Float cell | CT-07 | OBJ PNG | 96×96 ×2 | centre | lowered, raised | Floating wooden plank with rope handles; lowered half-submerged dim ripple, raised level with water line |
| `AST-OBJ-007` | Blueprint slot | CT-08 | OBJ PNG atlas | 96×96 ×4 | centre | dashed outline markers 1–4 | Chalk dashed crate outline on floor with numeral tag |
| `AST-OBJ-008` | Small crate (light, weight 1) | OBJ-008 | OBJ PNG | 96×96 | bottom-centre | idle | Short pine crate with rope handle, one-dot weight stamp |
| `AST-OBJ-009` | Medium crate (weight 2) | OBJ-009 | OBJ PNG | 96×96 | bottom-centre | idle, pushed-face | Cube crate with one painted enamel band, two-dot stamp |
| `AST-OBJ-010` | Large crate (heavy, weight 3) | OBJ-010 | OBJ PNG | 96×96 | bottom-centre | idle | Tall iron-banded crate, three-dot stamp, dark wood |
| `AST-OBJ-011` | Symbol face overlay kit | OBJ-020 | OBJ PNG alpha | 48×48 ×5 | centre | key, feather, wave, sun, leaf | Five symbol glyphs matching kit §4; readable at 48 px |
| `AST-OBJ-012` | Empty Crate (Key crate) | OBJ-012 | OBJ PNG | 96×96 + 96×120 | bottom-centre | idle, hum | Pale empty wooden crate, brass compass ring with key spiral, faint inner gold glow; hum adds sparkle |
| `AST-OBJ-013` | Wind crate | OBJ-013 | OBJ PNG | 96×96 + 96×120 | bottom-centre | idle, blowing | Slatted crate with feather-vane on the top-front; blowing shows small brass vane spinning |
| `AST-OBJ-014` | Water crate | OBJ-014 | OBJ PNG | 96×96 + 96×120 | bottom-centre | idle, resting-glow | Blue-banded crate with wave medallion; resting-glow adds ripple ring at base |
| `AST-OBJ-015` | Light crate | OBJ-015 | OBJ PNG | 96×96 + 96×120 | bottom-centre | idle, lit | Crate with small lantern top and sun face; lit shows warm inner glow |
| `AST-OBJ-016` | Gravity crate | OBJ-016 | OBJ PNG | 96×96 + 96×120 | bottom-centre | idle, floating | Floating cube with leaf medallion and a faint hover halo ring beneath |
| `AST-OBJ-017` | Memory Crate pedestal | OBJ-017 | OBJ PNG | 128×160 | bottom-centre | closed, open | Ornate wooden crate on a low pedestal with round brass viewport; open shows lid up and glowing portal |
| `AST-OBJ-018` | Milo in-world base sprite | CH-01 | OBJ PNG | 128×128 | bottom-centre | idle base (animations `ANM-CHAR-001..008`) | Matches `AST-CHAR-001`; ≈ 1.15 cells tall; readable silhouette |
| `AST-OBJ-019` | Lark in-world base sprite | CH-02 | OBJ PNG | 96×96 | centre | idle base (animations `ANM-CHAR-009..012`) | Matches `AST-CHAR-002`; ≈ 0.45 cell |
| `AST-OBJ-020` | Blueprint ghost overlay | OBJ-021 | OBJ PNG alpha | 96×96 | centre | required-crate ghost | Dashed chalk crate ghost with tiny weight/symbol tag for Sight |
| `AST-OBJ-021` | Memory Shard | OBJ-022 | OBJ PNG | 64×64 | centre | idle, glow | Faceted amber-gold shard with a key-spiral etch and inner light |
| `AST-OBJ-022` | Weight stamp kit | (overlay) | OBJ PNG alpha | 48×24 ×3 | centre | 1, 2, 3 | Brass dot plates with plain numerals, high contrast |
| `AST-OBJ-023` | Shelf / rack decor kit | (decor) | OBJ PNG atlas | 96×96 ×4 | centre | rack pillar, shelf beam, rope coil, ladder rung | Background-friendly decor tiles, low-contrast edges |
| `AST-OBJ-024` | Lantern prop set | (decor) | OBJ PNG | 64×96 ×2 | bottom-centre | dry, lit | Wall/hanging lantern; dry dull glass, lit warm amber glow |

### 6.6 VFX assets (`AST-VFX-001`..`AST-VFX-018`, 18 assets)

| Asset ID | Name | Purpose | Rep/format | Size px | Pivot | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-VFX-001` | Ambient dust motes | Idle atmosphere | VFX sheet | 128×128 (4 frames) | centre | 4 frames | Soft dusty motes drifting, low opacity, additive-friendly |
| `AST-VFX-002` | Spark burst (step 1) | Action tick feedback | VFX sheet | 256×256 (6 frames) | centre | tintable | 4-particle spark, `#FFC857`→`#FFE29A`, reads at 96 px |
| `AST-VFX-003` | Ring pulse | Action ring | VFX sheet | 192×192 (4 frames) | centre | tintable | Thin rounded-square ring |
| `AST-VFX-004` | Glow ring (step 2) | Small success | VFX sheet | 256×256 (6 frames) | centre | tintable | Warmer ring, 8 particles, `#FFB347`→`#FFE9B0` |
| `AST-VFX-005` | Push dust puff | Push / step dust | VFX sheet | 192×192 (6 frames) | centre | 1 | Small dusty puff with wood shavings, warm grey-brown |
| `AST-VFX-006` | Crate landing dust | Crate lands/stacks | VFX sheet | 192×192 (6 frames) | centre | 1 | Sideways dust ring + tiny wood chips |
| `AST-VFX-007` | Sparkle stars | Small glints (face match, locks) | VFX sheet | 192×192 (6 frames) | centre | 1 | 3 four-point warm stars, gentle |
| `AST-VFX-008` | Golden reconstruction threads | Payoff / hidden route / milestones | VFX sheet | 512×256 (8 frames) | centre | 1 | Flowing light threads `#FFD166`→`#FFF3C4`, additive |
| `AST-VFX-009` | Reconstruction bloom burst | Room restored (step 4) | VFX sheet | 512×512 (8 frames) | centre | 1 | 24 soft particles + leaf & sawdust flecks, `#FFE066` glowing warm white at peak — local only, never full-screen |
| `AST-VFX-010` | Portal swirl | Memory Crate opens | VFX sheet | 384×384 (8 frames) | centre | tintable per world | Soft spiralling swirl with motes, warm centre, gentle rotation, no harsh strobe |
| `AST-VFX-011` | Wind streak ribbon | Wind stream | VFX loop sheet | 256×128 (4 frames) | centre | loop | Pale sky-blue curling streak with feather wisps |
| `AST-VFX-012` | Water ripple & bubbles | Floats rise, water crate | VFX sheet | 256×256 (6 frames) | centre | 1 | Clean-blue ripples and 6 small bubbles, gentle |
| `AST-VFX-013` | Light glow halo | Light crate / light-gate | VFX loop sheet | 128×128 (4 frames) | centre | loop | Warm sun-gold halo with tiny rays, soft |
| `AST-VFX-014` | Hover ring | Gravity hover cells | VFX loop sheet | 128×128 (4 frames) | centre | loop | Leaf-green ring with tiny floating dots, soft |
| `AST-VFX-015` | Confetti-leaf petals (step 5) | Milestones | VFX sheet | 512×512 (8 frames) | centre | 1 | 32 leaf petals & wood curls in cyan `#5CE1E6`, amber `#FFC857`, leaf green |
| `AST-VFX-016` | Memory motes / fireflies | Memory vignettes | VFX loop sheet | 256×256 (6 frames) | centre | loop | Soft warm motes drifting up |
| `AST-VFX-017` | Slot arrival sparkle / stamp | Slot filled | VFX sheet | 192×192 (6 frames) | centre | 1 | Chalk outline snaps solid with a small star tick |
| `AST-VFX-018` | Cell selection / focus highlight | Focus + selected cell | VFX frame | 128×128 | centre | 1 | Rounded-square outline with corner ticks, tintable |

### 6.7 Store and launch art (`AST-STORE-*`, 4 prompt-backed assets + captured screenshots)

| Asset ID | Name | Purpose | Rep/format | Size px | Pivot | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-STORE-001` | Feature graphic | Store banner | STORE PNG/JPG | 1024×500 | centre | 1 | Milo + Lark beside a glowing Memory Crate with worlds-in-boxes shelves behind, symbol glyphs as small motifs, title lockup, recognisable at 320 px wide, no fake UI |
| `AST-STORE-002` | Key art / cover | Store cover + menu backdrop | STORE PNG | 1920×1080 | centre | 1 | Milo with pendant looking up at a glowing Memory Crate among towering shelves; warm light vs slate shadow; calm left area for title/UI |
| `AST-STORE-003` | Preview video poster | Store video thumbnail | STORE PNG | 1280×720 | centre | 1 | Same family as key art; real game-scene feel, no fake gameplay |
| `AST-STORE-004` | Press kit logo | Transparent logo for press | STORE PNG alpha | 1024×512 | centre | 1 | Clean emblem + wordmark lockup, no background |
| `AST-STORE-011`..`016` | Store screenshots ×6 | Store listing screenshots | Captured from release build (real gameplay) | Platform-required (capture 1920×1080 landscape or device-native; verify current policy `POL-007/008`) | N/A | 6 compositions | **Non-generated** — captured in-game; no prompt; captions truthful per `release-legal.md` §3.2 |

### 6.8 Fonts (source-only; no prompt)

| Asset ID | Name | Licence | Source | Where used |
|---|---|---|---|---|
| `AST-FONT-001` | Bitter (SemiBold 600) | SIL Open Font License 1.1 (`LIC-001`) | Google Fonts | Display/headings/titles/chapter names/memory card titles |
| `AST-FONT-002` | Lexend (Regular, SemiBold) | SIL Open Font License 1.1 (`LIC-002`) | Google Fonts | Body, UI, narration, numbers (tabular) |

**Asset count summary:** UI 56 + MAP 8 + CHAR 4 + ENV 30 + OBJ 24 + VFX 18 + STORE 4 (prompt-backed) + FONT 2 = **146 asset IDs** (144 prompt-backed outputs + 2 source-only fonts; captured screenshots `AST-STORE-011..016` are non-generated).

## 7. Asset production workflow

1. **Search existing project/library assets first** — Gate 2 audit found no reusable art/audio library (reuse register rows `ASSETS-01`, `ORG-PLUMBER-05`, `ORG-SIBLING-01`); all assets are new.
2. **Licence/source check** — generated originals; fonts OFL; record every sourced item in the licence register (`release-legal.md` §5.5).
3. **Generate a coherent family** from shared style constraints — every prompt embeds the five adjectives, palette hexes and 2.5D look values (§0 tokens in `asset-engine.md`).
4. **Validate silhouette, scale, perspective, palette, lighting, naming** against the acceptance check of each row.
5. **Import and inspect in the real target camera/scene** (orthographic room framing at 1080p and 21:9, including a 3-screen-wide room) — never approve from generator output alone.
6. **Animations** follow `animation-audio.md` sheet layouts and loop flags; character sheets are rendered from the 3D DCC along the fixed side view.
7. **Review against acceptance check**; log rejected work and fixes in the QA notes.
8. **Replace every `TEMP-ASSET` placeholder** before beta; none ship in release.

## 8. Budgets, compression and import standard

- **Texture budgets (ASM):** UI atlas ≤ 8 MB, Map atlas ≤ 16 MB, per-chapter ENV layers ≤ 24 MB compressed, OBJ+VFX shared atlas ≤ 12 MB, CHAR sheets ≤ 10 MB; total texture memory budget owned by `technical-plan.md` (≤ 180 MB on low-end Android).
- **Compression:** mobile ASTC 6×6 (UI/VFX), ASTC 8×8 acceptable for large backgrounds; desktop BC7; no alpha-less PNG over 2048 px shipped raw.
- **Resolution targets:** backgrounds authored at 4K and downscaled for 1080p; sprites authored at 2× (192 px cells for 96 px grid) for crisp high-DPI devices.
- **Source files:** layered sources (DCC scenes + sprite sheets) kept in `ArtSource/` outside `Assets/`; export presets recorded with the asset.
- **Web build budget:** `N/A — no web/portal target at launch (ASM-002); verify portal build-size policy via POL if a web target is later added`.
- **Placeholder policy:** prototype uses `TEMP-ASSET-001..020` grey-box sprites (mapping in `test-notes.md` §5).

## 9. Acceptance checklist

- [x] Art direction (pillars, 5 adjectives, 6 reference images in words, shape/lighting rules, per-chapter look, restoration visibility, content to avoid, accessibility of art) is defined (§1).
- [x] Every asset has the full contract fields and an acceptance check (§5–§6; prompts in `asset-engine.md`).
- [x] 3D fields (mesh/rig/LOD/collision) explicitly `N/A at runtime` with reason (2.5D pre-rendered sprites); 2D fields present (§5 header, §6).
- [x] 2.5D look chosen → every rule in §3 is specified and applied to all visual assets; ≥ 3 background layers + 1 foreground layer exist per chapter (16 ambient layer assets).
- [x] Weight & symbol identity kit defined with glyphs + patterns + colour-blind hexes + pitch cues (§4).
- [x] Naming, atlas, compression and import standards are specified (§5, §8).
- [x] Every asset is reused/configured before generating new — Gate 2 reuse register records no reusable asset library; all new.
- [x] Asset counts match `asset-engine.md` coverage (146 asset IDs: 144 prompt-backed + 2 source-only fonts).
- [x] Every `TEMP-ASSET` has a replacement plan and none ship in release (§8; mapping in `test-notes.md` §5).

**Compliance note:** generated outputs are original project assets; fonts are SIL OFL 1.1 (source-only, licence rows in `release-legal.md` §5.5); captured screenshots are non-generated and must be captured from the release build. Every ID in this file resolves in `screens-and-ui.md`, `animation-audio.md`, `release-legal.md` and `registers/id-registry.md`.
