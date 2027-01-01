# Entelechy Studio (`entelechy_studio`)

**Self-hosted visual Studio & 10,000+ Node GPU Live Node Editor** built purely in **[Entelechy](https://github.com/Fynn-3D/entelechy)** — typed `.ent` Kernels, declarative `.esn` graphs, symmetric world reflection & pluggable Creation Protocol console from [`proto.entpkg`](https://github.com/entpkg/proto.entpkg), and reusable data-driven UI-ECS primitives from [`ui_ecs.entpkg`](https://github.com/entpkg/ui_ecs.entpkg), with **zero Rust UI code** and **zero custom language syntax**.

> **Host is the world. Kernel is the law. Graph is the structure. AI is the creator.**

---

## At a Glance

| Dimension | Capability |
| --- | --- |
| **Pure Self-Hosted Architecture** | 100% `.ent` / `.esn` Shell mounted via `--shell` over any live world or `.entc` capsule (`F12` toggle); Host acts strictly as a policy-free Typed-Field / Raw-RGBA bridge |
| **Data-Driven GPU/JIT UI-ECS** | Powered by [`ui_ecs.entpkg`](https://github.com/entpkg/ui_ecs.entpkg) (`Rows<UiWidget>` + `Rows<UiCard>` packed into `domain = 64` + declarative `UiDockSpec -> UiWorkspace`); all UI-ECS, command, and routing nodes stay 100% JIT-resident with **zero GPU sync stalls** — **`0.31 ms` steady-state** (`0.20 ms` GPU) at `1280×720` |
| **10,000+ Node GPU Scale** | O(N + E) GPU spatial-hash physics, isolated `NebRasterKey` scatter caching, parallel Bezier scatter-rasterizer, `awake`-gated 32-bit atomic Z-buffer picking, and continuous Galaxy Starfield LOD — **`0.78 ms` (`1,282 FPS`, `0.95 ms` median)** at `1280×720` GPU on 10,000 nodes / 16,000 edges |
| **Live Graph Workbench** | Real typed port wiring, on-canvas unwiring + crimson laser wire-cutter, searchable `+ Add Node` kernel picker, non-destructive live preview (`👁`), node-local editing, 32-step atomic Undo/Redo, explicit Save/Revert |
| **Visual Craft** | 4 curated frosted-glass themes (`SOUL`, `NOIR`, `BLENDER`, `MONO`), live opacity scrubber, 4-edge docking, feathered breathing sashes, collapsible horizontal-scroll icon racks, GPU HSV/RGBA Color Wheel, 8-wedge Radial Pie Menu, universal 7-type node previews |

---

## Architecture

```text
Target World (live .esn / .entc)
  │  zero-JSON native Typed-Field projection (__world__/*) + optional raw RGBA thumbs
  ▼
Pure .ent Graph Enrichment (kernels/graph_meta.ent)
  │  auto-groups + 7-category output data-type classification (0.00 ms cached)
  ▼
64-Slot JIT-Resident UI-ECS (ui_ecs.entpkg + kernels/ui_cards_ecs.ent + kernels/ui_ecs.ent)
  │  UiDockSpec -> UiWorkspace  ·  Rows<UiCard>[64]  ·  Rows<UiWidget>[64]
  ▼
O(1) Picking & State Machine (kernels/state_pick.ent + kernels/state_helpers.ent + kernels/state.ent)
  │  emits Stage viewport/input/cursor route (`to stage`) & Creation Protocol commands (`to protocol`)
  ▼
O(N+E) GPU Physics & Scatter-Raster (kernels/nebula_layout.ent + kernels/nebula_raster.ent)
  │  64x64 Barnes-Hut spatial hash  ·  parallel Bezier edges  ·  half-res 32-bit atomic pick buffer
  ▼
Pure-JIT `Rows<UiPrim>` Command Stream (kernels/emit_{chrome,debug,pane_a,pane_b,cards,overlay}.ent + kernels/proto_panel.ent + kernels/studio_prims.ent)
  │  all UI authoring runs on JIT (`domain = 64`, `0 ms` WebGPU compile) -> 512 prims -> 32x32 `Grid<UiTileBin>`
  ▼
Single-Pass GPU Tile UI Compositor (kernels/view_tile.ent + optional awake-gated kernels/view_nebula.ent)
```

### Module Map

| Layer | Files | Responsibility |
| --- | --- | --- |
| **Pure Reflection & Protocol Contract** | [`proto.entpkg`](https://github.com/entpkg/proto.entpkg) | Zero-UI capability package: all 9 canonical `__world__/*` reflection schemas (incl. `StatusRow.time`, `ParamRow.handle`/`handle_anchor`, GPU/CPU/WAIT/PRES telemetry, per-node `on_gpu`), typed `ProtoCmd` `to protocol` builders (`pause`/`seek`/`step`, `write` port overrides, `snapshot`/`restore` slots, `param`, `compose` — zero JSON templates), 24-op `Tab` autocomplete (`complete.ent`), and 7-slot `StageRoute` arbitration |
| **Pluggable Studio Chassis & 5 Presets** | `kernels/dock_chassis.ent`, `kernels/proto_panel.ent`, `kernels/json_scan.ent`, `kernels/pixel_pen.ent`, `kernels/pixel_pen_sem.ent`, `kernels/viewport_cam.ent`, `kernels/node_handle3d.ent`, `kernels/viewport_view.ent`, `kernels/timeline.ent`, `proto.esn`, `debug.esn`, `params.esn`, `nebula.esn`, `timeline.esn` | Shared 4-edge docking optical-quartz Studio Chassis (`SOUL`/`NOIR`/`BLENDER`/`MONO`, drag-to-dock, DOCK/OVER split viewport, feathered sash & hover collapse, awake-gated frosted glass) powering 5 standalone pluggable presets: `proto.esn` (2 tables + Studio `PROTO` panel + pure-GPU **Pixel Atom Pen**), `debug.esn` (3 tables), `params.esn` (3 tables), `nebula.esn` (7 tables, 10K+ GPU Nebula), and `timeline.esn` (2 tables, bottom-docked 4-track Dope Sheet & GPU Optical Bezier F-Curve sequencer) — while Full Studio (`scene.esn`) unifies **DAG-Reflected Viewport Handles** (`@handle(point3d|radius|height|scale|dir3d|point2d|radius2d)`), **Studio Edit Free-Cam** (transient `write` Lens override), **`EDIT ⇄ PLAY` snapshot rollback**, and **Semantic Pixel Atom Pen**! |
| **Reusable UI-ECS Package** | [`ui_ecs.entpkg`](https://github.com/entpkg/ui_ecs.entpkg) | `UiWidget`, `UiCard`, `UiDockSpec -> UiWorkspace`, 19-variant `UiPrim` + `UiTileBin` 32x32 tile-binner (`draw.ent`), unified V/H scrollbar solvers, sharp box / feathered sash / chevron / gradient scrollbar SDFs |
| **Data & Workspace** | `kernels/types.ent`, `kernels/layout.ent`, `kernels/graph_meta.ent` | Studio-specific schemas, `UiState`, Studio workspace adapter, pure-`.ent` auto-grouping, IR `Lens` detection & 7-type classification |
| **UI-ECS Emitters** | `kernels/ui_ecs.ent`, `kernels/ui_cards_ecs.ent` | 55 Chrome & scrollbar entities (`Rows<UiWidget>`) & 64 tab-multiplexed dynamic card/row/port/chip/timeline entities (`Rows<UiCard>`) |
| **Pure-JIT Prim Emitters** | `kernels/studio_prims.ent`, `kernels/proto_panel.ent`, `kernels/emit_chrome.ent`, `kernels/emit_debug.ent`, `kernels/emit_pane_a.ent`, `kernels/emit_pane_b.ent`, `kernels/emit_cards.ent`, `kernels/emit_overlay.ent`, `kernels/search.ent` | Time-independent `domain = 64` JIT-resident `Rows<UiPrim>` emitters (`0 ms` WebGPU compile) for Chrome + bottom hint bar, unified `DEBUG` optical profiler (`HOT`/`ALL` + dual-trace scope + GPU/CPU/WAIT/PRES cards), unified `INSPECT [SCENE|NODE]`, Human + AI `PROTO` console panel, `Ctrl+K` Command Palette, Pie Menu, `+ Add Node`, and Pixel Probe |
| **Interaction & Protocol** | `kernels/state.ent`, `kernels/state_pick.ent`, `kernels/state_helpers.ent`, `kernels/command.ent` | O(1) GPU Z-buffer picking, laser wire-cutter, scroll/search/numeric sub-solvers, stage routing, typed multi-row Creation Protocol command emission |
| **10K+ Node Nebula** | `kernels/nebula_layout.ent`, `kernels/nebula_raster.ent`, `kernels/nebula_view.ent`, `kernels/view_nebula.ent`, `kernels/galaxy.ent` | 5 layouts (`DAG`, `UPFLOW`, `NEBULA`, `RADIAL`, `GRID`), spatial-hash physics, scatter-rasterizer, awake-gated `neb_layer`, Galaxy LOD |
| **Tile Compositor & Atlases** | `kernels/view_tile.ent`, `kernels/icon_atlas.ent`, `kernels/type_preview.ent`, `kernels/color_wheel.ent`, `kernels/workbench.ent`, `kernels/pie_menu.ent`, `kernels/glass.ent`, `kernels/theme.ent`, `kernels/font.ent` | Single-pass 32x32 GPU tile compositor (`studio.view@1`), awake-gated frosted backdrop blur, Frame-0 baked icon/type/16× TrueType atlases, HSV/RGBA Color Wheel & live-gradient sliders, `@palette`/`@toolbox`/`Enum` decks, radial Pie Menu |

---

## Core Capabilities

- **4-Edge Docked Frosted Glass & Adaptive Split**: Dock to Right, Left, Bottom, or Top (via header icons or drag-to-dock title bar); switch seamlessly between atmospheric feathered `OVER` overlay and whole-pixel `DOCK` viewport carving; drag the primary or inner breathing sash with bidirectional collapse.
- **DAG-Reflected Viewport Handles, Edit Free-Cam & `EDIT ⇄ PLAY` Rollback**: Automatically discovers the upstream IR `Lens` producer driving the current `output`/`preview`, reflects declared `@handle(point3d|radius|height|scale|dir3d|point2d|radius2d)` parameters directly from `__world__/params.json` (`G` + `X/Y/Z` modal grab, direct gizmo drag, `Esc`/RMB cancel), provides a Studio-owned Edit Free-Cam via transient `write { override: true, values }`, and cleanly snapshots/restores runtime state across `EDIT ⇄ PLAY` via `snapshot`/`restore` slots + `pause { paused, time }`.
- **5 Animated Layouts + Hierarchical Group Focus Spotlight**: Switch live between `DAG` (L→R), `UPFLOW` (B→T), `NEBULA` (physics), `RADIAL`, and `GRID`. Dense graphs auto-collapse into stacked group cards; expanding a group smoothly spotlights its members while dissolving unrelated nodes away (`◉ <group> ×` to return).
- **Live Creation Protocol Node Editor**: Drag between compatible typed port sockets with a glowing cubic Bezier wire (`compose`), detach wired inputs by pulling them into empty space, `Alt+Click` / `Right-Click` on a wired port, or slice wires with **`Ctrl+Left-Drag`** crimson laser cutter. Search 150+ kernels with live keyboard filtering and dynamic category chips, inspect/preview (`👁`) any node non-destructively, edit node-local parameters, and `Undo`/`Redo` (`Ctrl+Z` / `Ctrl+Y`) across 32 atomic steps before explicit `Ctrl+S` Save or Revert.
- **GPU HSV/RGBA Color Wheel & Rich Parameter Widgets**: Collapsible pure-`.ent` analytic HSV Hue Ring + S/V Square + checkerboard Alpha bar + live-gradient `R/G/B/A` Sliders mode (with Hue/Sat lock across pure black/white), alongside live `@palette` swatch decks, `@toolbox` SDF strips, `Enum` segmented pills, `Shift+Drag` 8× micro-precision, and double-click inline numeric entry.
- **Minimalist Human + AI Co-Creation Protocol Bus + Semantic GPU Pixel Atom Pen (`PROTO` & Full Studio)**: Built on [`proto.entpkg`](https://github.com/entpkg/proto.entpkg) + `kernels/proto_panel.ent` + `kernels/pixel_pen.ent` + `kernels/pixel_pen_sem.ent` — top single-line `ALL / AI / UI / FS` bus bar with `[⌖]` **Pixel Atom Pen** toggle (`Cmd/Ctrl+P`, right-click or `Esc` to disarm), live GPU swatch & clickable `#N x,y` jump badge + `[×]` clear, draggable horizontal optical split sash, unified syntax-highlighted `TX / RX` inspector, and bottom terminal REPL with `Tab` autocomplete. Armed Pixel Atom Pen renders a 120 FPS pure-GPU 9×9 optical magnifier loupe with exact `(x, y)` and sRGB `#RRGGBB`; in Full Studio, `.ent` automatically discovers primary `native.rasterize` / `native.cover` `Surface` nodes, appends `"nodes":["<node>.surface"]` to `attention` (zero 3D logic in Host!), parses returned primitive `id` / `depth` / `normal` straight from `reply`, renders a `T#<id>` semantic badge on the pin, and `Shift+Click` (or clicking the readout badge) jumps `NEBULA` & `INSPECT` straight to the source node!
- **Unified `DEBUG` Optical Profiler, 2×2 `INSPECT [SCENE|NODE]` & `Ctrl+K` Command Palette**: Awake-gated `DEBUG` tab (`0.000 ms` when closed) showing global `GPU / CPU / WAIT / PRES` hardware telemetry, dual-trace GPU+CPU auto-ranging oscilloscope, `HOT` / `ALL` hotspots & outliner with per-node GPU/CPU badges, and 3-icon header (`PAUSE/PLAY`, `STEP` +1 tick, `RESET`); unified `INSPECT [SCENE|NODE]` with param type badges and 1-click reset; and `Ctrl+K` floating global search across params, nodes, and actions.
- **Universal Zero-Flicker Node Previews**: Toggle live node thumbnails (`T` or `🖼`); `Image` nodes render crisp area-magnified live thumbnails with `.ent`-owned alpha checkerboard, while non-image nodes display instant `0.00 ms` semantic SDF previews (`IMG`, `VAL`, `COL`, `FLD`, `AUD`, `GEO`, `DAT`) across `NEBULA`, `NODES` Outliner, and `INSPECT`.

---

## Controls & Shortcuts

| Action | Input |
| --- | --- |
| Toggle Studio overlay / Global Search Palette | `F12` / `Ctrl + K` |
| Radial Pie Menu (`ADD`, `PREVIEW`, `THUMBS`, `PROBE`, `DELETE`, `RESET`, `FIT`, `LAYOUT`) | `Right-Click` tap or hold/flick `Tab` |
| Pan / Zoom Nebula canvas | `Middle-Drag`, `Right-Drag`, or `Space + Left-Drag` / `Scroll Wheel` |
| Edit Free-Cam Orbit / Pan / Zoom (`EDIT` mode) | `Left-Drag` or `Right-Drag` empty viewport / `Shift + Drag` or `Middle-Drag` / `Scroll Wheel` |
| 3D Handle Modal Grab / Axis Lock / Cancel | `G` / `X`, `Y`, `Z` (`Shift + X/Y/Z` plane) / `Esc` or `Right-Click` |
| Marquee Multi-Select / Toggle / Select All | `Left-Drag` empty canvas / `Shift + Click` / `Ctrl + A` |
| Wire / Unwire ports | Drag between sockets / Pull wired input off / `Alt + Click` port / `Ctrl + Left-Drag` laser wire-cutter |
| Frame graph / Fold groups / Live thumbnails / Pixel Probe | `F` / `G` (`Shift + G` all) / `T` / `P` |
| Exact numeric edit / Micro-precision drag | `Double-Click` scalar slider (`Enter` commits) / `Shift + Drag` |
| Jump from `NODES` outliner to `NEBULA` | `Double-Click` any outliner row |
| Save / Undo / Redo / Delete selected | `Ctrl + S` / `Ctrl + Z` / `Ctrl + Y` (`Ctrl + Shift + Z`) / `Delete` |

---

## Quick Start

### 1. Prerequisites

Build `entelechy` and `entelechy-player` from [`Fynn-3D/entelechy`](https://github.com/Fynn-3D/entelechy), and place [`ui_ecs.entpkg`](https://github.com/entpkg/ui_ecs.entpkg) and `proto.entpkg` in your local `entpkg` shelf:

```sh
git clone https://github.com/entpkg/ui_ecs.entpkg
git clone https://github.com/entpkg/proto.entpkg
```

Point `ENTELECHY_PACKAGES` at both Entelechy's built-in atom packages and your `entpkg` shelf:

**PowerShell (Windows):**
```powershell
$env:ENTELECHY_PACKAGES = "<path-to-entelechy>/packages;<path-to-entpkg-shelf>"
```

**Bash / Zsh (macOS / Linux):**
```sh
export ENTELECHY_PACKAGES="<path-to-entelechy>/packages:<path-to-entpkg-shelf>"
```

### 2. Mount Over Any Live World (Full Studio + 5 Pluggable Presets)

Full Studio (`scene.esn` — 4-edge docking chassis + `NEBULA` / `DEBUG` + `INSPECT [SCENE|NODE]` + `PROTO` + Semantic Pixel Atom Pen + DAG-Reflected Viewport Handles / Free-Cam / `EDIT ⇄ PLAY` + `Ctrl+K` Search):

```sh
entelechy-player <world.esn|world.entc> --shell ./entelechy_studio --window 1280x720
```

5 Pluggable Single-Purpose Presets (same 4-edge docking optical-quartz Studio Chassis; `ShellBridge` automatically skips every unsubscribed `__world__/*` table at `0.00 ms`):

| Preset | Mount Command (`--shell ...`) | Subscribed World Tables | Mounted Capability |
| --- | --- | --- | --- |
| **`proto.esn`** | `--shell ./entelechy_studio/proto.esn` | 2 (`status`, `proto_log`) | Minimalist Human + AI Creation Protocol Bus (`proto_panel.ent` + `proto.entpkg`) + pure-GPU Pixel Atom Pen (`Cmd/Ctrl+P`) |
| **`debug.esn`** | `--shell ./entelechy_studio/debug.esn` | 3 (`status`, `raw_nodes`, `timings`) | Optical `GPU/CPU/WAIT/PRES` Profiler, 60-frame Dual-Trace Oscilloscope, `[HOT]`/`[ALL]` hotspots, `STEP` & Pixel Probe (`P`) |
| **`params.esn`** | `--shell ./entelechy_studio/params.esn` | 3 (`status`, `params`, `swatches`) | Live Lookdev Parameter Deck (`Float`/`Int`/`Bool`, `Shift+Drag`, 1-click Reset, inline entry, GPU HSV/RGBA Color Wheel & Sliders, `@palette`/`@toolbox`/`Enum` decks) |
| **`nebula.esn`** | `--shell ./entelechy_studio/nebula.esn` | 7 (`status`, `raw_nodes`, `timings`, `edges`, `ports`, `kernels`, `thumbs`) | Full-drawer single-pane 10,000+ Node GPU Nebula & Live Node Editor (5 layouts, spatial-hash physics, port wiring, laser cutter, `+ Add Node`, `Ctrl+K` search, Radial Pie) |
| **`timeline.esn`** | `--shell ./entelechy_studio/timeline.esn` | 2 (`status`, `params`) | Bottom-docked 4-track Parameter Sequencer (`I` insert keyframe, 1-click `DEMO` curve, `DOPE ⇄ CURVE` GPU Optical Bezier F-Curve editor, live ruler scrubbing via typed `pause { time }` + 4-track live `param` streaming!) |

Example (mount lightweight Lookdev `params.esn` or standalone `nebula.esn` over any live world):

```sh
entelechy-player <world.esn|world.entc> --shell ./entelechy_studio/params.esn --window 1280x720
entelechy-player <world.esn|world.entc> --shell ./entelechy_studio/nebula.esn --window 1280x720
```

Or pack any preset into a single-file, zero-dependency, post-quantum signed `.entc` cartridge (`68 KB`–`266 KB`, zero `ENTELECHY_PACKAGES` or font files required at runtime) and hot-plug it over any world or `.entc` capsule:

```sh
entelechy keygen --suite ml-dsa-65 --out studio.pqkey
entelechy capsule ./entelechy_studio/nebula.esn --key studio.pqkey --strip-symbols --out nebula.entc
entelechy-player <world.esn|world.entc> --shell ./nebula.entc --window 1280x720
```

### 3. Run the 10,000-Node / 16,000-Edge GPU Galaxy Showcase

```sh
entelechy-player ./stress_10k.esn --window 1280x720
```

### 4. Verify & Benchmark

```sh
entelechy check ./scene.esn ./proto.esn ./debug.esn ./params.esn ./nebula.esn ./timeline.esn ./stress_10k.esn ./tests/viewport_handles.esn
entelechy replay --backend jit ./tests/proto_studio.replay ./tests/debug_studio.replay ./tests/params_studio.replay ./tests/nebula_studio.replay ./tests/timeline_studio.replay ./tests/studio.replay ./tests/viewport_handles.replay
entelechy replay --backend gpu ./tests/proto_studio.replay ./tests/debug_studio.replay ./tests/params_studio.replay ./tests/nebula_studio.replay ./tests/timeline_studio.replay ./tests/studio.replay ./tests/viewport_handles.replay ./tests/stress_10k.replay
entelechy bench ./scene.esn --window 1280x720 --backend gpu --frames 30 --repeat 2 --nodes
entelechy bench ./proto.esn --window 1280x720 --backend gpu --frames 30 --repeat 2 --nodes
entelechy bench ./debug.esn --window 1280x720 --backend gpu --frames 30 --repeat 2 --nodes
entelechy bench ./params.esn --window 1280x720 --backend gpu --frames 30 --repeat 2 --nodes
entelechy bench ./nebula.esn --window 1280x720 --backend gpu --frames 30 --repeat 2 --nodes
entelechy bench ./timeline.esn --window 1280x720 --backend gpu --frames 30 --repeat 2 --nodes
entelechy bench ./stress_10k.esn --window 1280x720 --backend gpu --frames 30 --repeat 2 --nodes
```

---

## Links

- **Entelechy Engine**: https://github.com/Fynn-3D/entelechy
- **Protocol & Panel Plugin Package**: https://github.com/entpkg/proto.entpkg
- **UI-ECS Foundation Package**: https://github.com/entpkg/ui_ecs.entpkg
- **Official Capability Package Shelf (`.entpkg`)**: https://github.com/entpkg
- **Interactive Demos**: https://github.com/Fynn-3D/entelechy_demo
- **Website & Docs**: https://entelechy.run · https://docs.entelechy.run

## License

MIT — see [LICENSE](LICENSE).
