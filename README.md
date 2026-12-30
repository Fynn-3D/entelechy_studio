# Self-Hosted Entelechy Studio & 10,000+ Node GPU Live Node Editor

A pure `.ent` / `.esn` minimalist Studio Shell & 10,000+ Node GPU Live Node Editor for Entelechy — zero Rust UI code, zero custom language syntax, running natively on GPU via standard Host IO devices (`stage`, `protocol`), `font`, `scatter`, and zero-JSON native Typed-Field projections (`FieldData` / `Image`) over `__world__/*` contracts.

## Highlights

- **Data-Driven GPU/JIT UI-ECS Foundation ([`ui_ecs.entpkg`](https://github.com/entpkg/ui_ecs.entpkg), `kernels/ui_ecs.ent`, `kernels/ui_cards_ecs.ent`, `kernels/layout.ent`)**:
  - Core UI-ECS primitives come from the official [`ui_ecs.entpkg`](https://github.com/entpkg/ui_ecs.entpkg) package (`UiWidget` Z-ordered chrome table, `UiCard` sliding-window card/list table, declarative `UiDockSpec -> UiWorkspace` 4-edge dock + adaptive split solver, unified V/H scrollbar drag solvers, and theme-agnostic SDF chrome primitives).
  - Studio packs both `Rows<UiWidget>` and `Rows<UiCard>` into `domain = 64` (exploiting Pane A / Pane B tab mutual exclusivity) so all 5 UI-ECS control nodes (`ui_cards_pre`, `ui_widgets_pre`, `ui_state`, `ui_cards`, `ui_widgets`) stay 100% JIT-resident with zero mid-frame GPU synchronization stalls.
  - Pure-`.ent` graph enrichment (`kernels/graph_meta.ent`) derives auto-groups and 7-category output data-type badges from the Host dumb bridge's raw IR facts (`RawNodeRow`), while `kernels/color_wheel.ent` provides a collapsible GPU HSV Color Wheel + RGBA checkerboard alpha bar + live-gradient sliders.
- **Zero-JSON Unified Typed-Field `W → S` Data Plane + Toggleable Live Node Thumbnails**:
  - When mounted over a live target world, `ShellBridge` packs live world metadata (`status`, `params`, `nodes`, `edges`, `timings`, `ports`, `kernels`, `node_params`, `swatches`) directly into native `FieldData` `u32` words matching each Shell input's compiled `TableElement` schema by column name (`Session::feed_input_field`) — zero JSON serialization, zero text re-parsing, and zero disk IO during live frames, while keeping standalone mock `.json` fixtures working identically for offline `check`/`replay`.
  - **Optional Live Node Thumbnail Previews (`🖼` toolbar icon or hotkey `T`)**: OFF by default (`0.00 ms` steady-state overhead, zero GPU readback). Toggling ON activates `{"op":"thumbs","enabled":true}` so `ShellBridge` samples up to 32 live `Image`-output nodes into a compact `512×192` (`8×4` tiles of `64×48`) native `Image` atlas (`Session::feed_input_image`, zero PNG encoding). Close-up Image capsules smoothly expand with aspect-preserving live thumbnails (`neb_node_half_for`), and `INSPECT` reveals a dedicated live 4:3 preview viewport above node-local parameters.
- **10,000+ Node / 16,000+ Edge GPU Architecture (`kernels/nebula_layout.ent`, `kernels/nebula_raster.ent`, `kernels/nebula_view.ent`, `kernels/galaxy.ent`)**:
  - **O(N + E) GPU Spatial-Hash Physics & Layout**: Scales seamlessly up to `16,384` nodes (`domain = count(nodes)`). Uses exact pairwise solvers for small graphs (`<= 64` nodes) and switches automatically to a 64×64 center-of-mass Barnes-Hut spatial-hash `scatter` (`sgrid_splat`) + parallel Hooke spring `scatter` (`edge_force`) + GPU topological depth relaxation (`topo_step` + `layer_counts`) with simulated annealing cooling & exact velocity sleep (`0.037 ms` per physics step on GPU!).
  - **O(N + E) GPU Scatter-Rasterizer & 32-Bit Native Atomic Pick Buffer**:
    - `studio.edge_splat@1`: Parallel GPU cubic Bezier rasterizer (`Grid<IVec4>`) producing luminous bundled cosmic filaments in Galaxy LOD (`cam_zoom < 0.34`) and viewport-clipped 2-tap perpendicular anti-aliased Bezier wires in Close-Up LOD.
    - `studio.star_splat@1`: Parallel 3×3 starlight bloom splat in Galaxy LOD.
    - `studio.node_splat@1` + `studio.pick_probe@1`: Half-resolution 32-bit `Grid<Int>` Z-buffer (`prio * 65536 + idx`, native hardware `atomicMax`) plus a 4-byte GPU pick probe enabling **O(1) per-pixel compositing** and **O(1) mouse picking** across 10,000+ nodes.
  - **Continuous Semantic LOD**: Smooth scroll-wheel zoom (`0.03x .. 2.4x`) transitions seamlessly from a glowing 10,000-star cosmic constellation (`0.455 ms` GPU device time / `1.08 ms` wall-clock at 1280×720) straight into full-resolution Obsidian TrueType node capsules with live node dragging & magnetic snap guides.
- **Full Live Node Editor & Workbench over Creation Protocol (`kernels/state.ent`, `kernels/workbench.ent`, `kernels/command.ent`)**:
  - **5 Animated Layouts**: **`DAG`** (Left→Right; 5-stage silicon microchip columns at mega-scale), **`UPFLOW`** (Bottom→Top vertical flow `↑`), **`NEBULA`** (live physics galaxy), **`RADIAL`** (8-arm galactic spiral / elliptical constellation), **`GRID`** (aligned architectural matrix, 100×100 for 10K nodes), plus strided O(1) **`FIT`** (`F`), 16px magnetic **`SNAP`**, and middle/right/`Space+Left` canvas panning anywhere over nodes.
  - **Real Typed Port Sockets & Live Drag Wiring**: Drag between compatible ports with a glowing rubber-band cubic Bezier wire to emit atomic Creation Protocol `compose` edits (`member <- src.out;`).
  - **Searchable `+ Add Node` Kernel Picker, Atomic Undo/Redo & Semantic Widgets**: Live `typed()` search + dynamic category chips across 150+ kernels with 6-input auto-wiring & `@domain` emission; live `@palette` swatches, `@toolbox` SDF icons, and `Enum` pills in `PARAMS`; live RGB `@color` 3-channel picker, node-local params, non-destructive `preview` (`👁`), Reset (`↺`), Delete (`×` / `Delete`), Unwire (`×`), and 32-step atomic `Undo`/`Redo` (`Ctrl+Z` / `Ctrl+Y`).
- **4 Curated Themes + Minimalist Zero-Radius Gradient Nodes + Radial Pie Menu (`kernels/theme.ent`, `kernels/glass.ent`, `kernels/icons.ent`, `kernels/pie_menu.ent`)**:
  - **Minimalist Sharp Gradient-Edge Nodes**: Architectural zero-radius (`0px`) obsidian node cards with sweeping 3-stop chromatic edge gradients (`accent -> specular -> accent2` on selection/preview, role-colored energy rails, sharp square port pins & zero-radius thumbnail insets).
  - **AAA 8-Wedge Radial Pie Menu (`Right-Click tap` or `Tab` flick)**: Context-aware radial wheel with sweeping gradient rim, active-sector targeting ray, and instant 1-flick access to `ADD`, `PREVIEW`, `THUMBS`, `PROBE`, `DELETE`, `RESET`, `FIT`, and `LAYOUT` (auto-selecting any right-clicked node).
  - **Complete Interaction Closure**: GPU multi-node selection (`Left-Drag` sharp gradient marquee box-select, `Shift+Click` toggle, `Ctrl+A` select all, batch drag together), direct on-canvas unwiring (pull any wired input port off into empty space, `Alt+Click` / `Right-Click` on a wired input port, or **`Ctrl+Left-Drag` crimson laser wire-cutter**), live `11×11` pixel-exact `PROBE` magnifier loupe (`P` hotkey or Pie Menu SE), double-click inline numeric entry on scalar sliders (`Enter` to commit, `Shift+Drag` micro-precision), keyboard capture arbitration, and native OS cursor routing (`to stage` slot 6).
  - **`SOUL`**, **`NOIR`**, **`BLENDER`**, and **`MONO`** themes + `22%..96%` glass opacity presets & scrubber; 4-edge docking; primary/secondary feathered breathing sashes with bidirectional collapse; frame-0 16× supersampled TrueType font atlas (`CascadiaMono.ttf`, `0.00 ms` steady-state).

## Requirements

Make sure `ENTELECHY_PACKAGES` includes both Entelechy's built-in atom packages (`text.entpkg`, `ui.entpkg`) and the `entpkg` package shelf containing [`ui_ecs.entpkg`](https://github.com/entpkg/ui_ecs.entpkg).

## Usage

Mount over any live Entelechy scene or `.entc` capsule (toggle anytime with `F12`):

```sh
entelechy-player <world.esn|world.entc> --shell ./entelechy_studio
```

Launch the interactive 10,000-node / 16,000-edge GPU Galaxy showcase (`stress_10k.esn`):

```sh
entelechy-player ./stress_10k.esn --window 1280x720
```

Run checks, replays (JIT + GPU), and GPU per-node benchmarks:

```sh
entelechy check ./scene.esn
entelechy check ./stress_10k.esn
entelechy replay ./tests/studio.replay --backend jit
entelechy replay ./tests/stress_10k.replay --backend gpu
entelechy bench ./stress_10k.esn --window 1280x720 --backend gpu --frames 30 --repeat 2 --nodes
```

## License

MIT — see [LICENSE](LICENSE).
