# Plasma Draw

A new Plasma drawing application, core written in **Blood**.
Plasma is our name for what we build on Blood — the eventual
Blood→Plasma direction is naming/fork direction, not a compiler
rewrite today. Writing the core in Blood keeps it compact:
no boilerplate, ownership checked, tokens saved.

**Honest label: pure-logic core scaffold.** This is the document
model and its operations, tested headless. It is **not** a shipped
Android app. There is no canvas rendering, no pen input, and no
tablet build yet: packaging the Blood compiler/runtime as
`libblood.so` for android-arm64 is still the open blocker, and
nothing here has run on a tablet.

For **Sunshine** and **the Universe**.

## Run it

Requires the Blood compiler (0.0.24 used here) on `PATH`:

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check   # typecheck + ownership
blood test    # 10 tests
blood run     # demo summary
```

Demo output:

```
Plasma draw core (Blood) - pure-logic scaffold
for Sunshine and the Universe
cells=1 frames=3 layers=4 strokes=3 points=7
playhead=2 quadrant=0 strokes=3
```

## Model

```
Document
├── cells: Vec<Cell>            active_cell, brush, puck
│   └── Cell (one canvas)       name, width, height
│       └── frames: Vec<Frame>  active_frame, active_layer
│           └── Frame           duration_ms
│               └── layers: Vec<Layer>
│                   └── Layer   name, visible, opacity
│                       └── strokes: Vec<Stroke>
│                           └── Stroke  color, width, tool
│                               └── points: Vec<Pt>  x, y, pressure
├── brush: Brush                color, width, opacity, tool
├── puck: Puck                  angle, quadrant (0..3 over 2π), tool
├── redo_stack: Vec<Stroke>     undo pops stroke → redo; new stroke clears redo
└── playhead / elapsed_ms / playing   tick(dt_ms) advances + wraps
```

Operations (`model.blood`, namespace `plasma_draw`):

- Construct: `Document.new`, `add_cell`, `add_frame`, `add_layer`
- Layers: `set_layer_visible`, `move_layer` (swap reorder)
- Drawing: `stroke_from_brush`, `Stroke.add_point`, `add_stroke`,
  `undo` / `redo` (stroke granularity, active layer)
- Geometry: `stroke_length` (segment sum, Newton sqrt — no libm
  dependency assumed), `stroke_bounds`
- Puck: `quadrant_from_angle` over [0, 2π), `Puck.set_angle`,
  `Puck.set_tool` — quadrants map Brush / Eraser / Fill / Picker
- Animation: `set_playing`, `tick(dt_ms)` — per-frame durations,
  wraps past the last frame
- Export summary: `summarize` / `summary_text` — pure counts
  (cells/frames/layers/strokes/points) for the shell to serialize

Files: `package.blood`, `model.blood` (model + ops),
`main.blood` (demo + entry), `model_tests.blood` (10 tests).

## How the Android/tablet shell attaches later

The core is deliberately I/O-free: the shell owns rendering and
input and calls these operations. Precedent: **Blood-RNA**'s
`android/BloodActivity.kt` shell (editor + Run/Check on Steven's
tablet) already invokes `libblood.so` from `nativeLibraryDir`
once Blood-DNA packages the android-arm64 compiler into
`jniLibs/arm64-v8a/`, and reports the missing binary plainly
until then. Plasma Draw's shell follows the same shape: an
Activity hosting a canvas view, S-Pen/touch events converted to
`Pt` (x, y, pressure), puck gestures converted to angle, and
frames drawn from the model. **Blocker, stated plainly:**
`libblood.so` packaging for android-arm64 is unproven, so the
shell stage cannot be device-verified until that lands.

## Roadmap

1. **Core** (this scaffold): model, undo/redo, puck, playhead, tests.
2. **Shell**: Android Activity + canvas rendering of strokes/layers,
   once `libblood.so` packaging is proven on device.
3. **S-Pen input**: pressure/tilt points, puck gesture, quadrant UI
   (bottom quadrant = scale in the Plasma UI language).
4. **Export**: serialize document (JSON via Blood std), PNG/GIF
   frame export from the shell.
5. **Plasma OS launcher cell**: the drawing surface as a Cell in
   the Plasma launcher, pucks and quadrants native.

## License / credit

MIT, Copyright (c) 2026 Steven Owens (artistso). See `LICENSE`.

Built on **Blood**, upstream by **Anomaly** / **Context.dev**,
MIT licensed. See `NOTICE`. Blood is pre-alpha; this scaffold
targets compiler 0.0.24.
