# Visualiser spike design

**Project 02 · design v1 · 2026-12-09 · implementation not started**

## Decisions and delivery shape

Binding stack choice: femtovg + baseview, selected by Duncan. Start with the
OpenGL path demonstrated by the pinned native example; a wgpu/Metal backend
is future work. egui remains a contingency if controls/focus become the dominant
cost, requiring a recorded decision rather than an automatic parallel build.

Use one application package, `bitwig-oth`, `publish = false`, Rust 2024, with
binary `oth-visualiser` and a small library for testable scene/interaction logic.
Set `rust-version` from the actual tested toolchain/dependency resolution in the
first implementation; do not claim an untested MSRV. Commit Cargo.lock and pin
the tested toolchain. Avoid a workspace, async runtime or generic renderer trait
until a real second consumer needs one.

Expected source homes (created only by implementation):

| Path | Responsibility |
| --- | --- |
| `src/main.rs` | Parse arguments, report startup errors, invoke standalone application. Process-level standalone setup stays here. |
| `src/lib.rs`, `src/app.rs` | Application state, event reduction and invalidation; no audio or network work. |
| `src/scene.rs` | Renderer-independent reference scene/graph snapshot and stable IDs; initial plate first, graph types as later slices need them. |
| `src/render.rs` | femtovg paths, font resources, label layout and frame submission. |
| `src/platform.rs` | baseview WindowHandler, context-current scopes, resize/backing scale and teardown. |
| `src/camera.rs`, `src/interaction.rs` | Introduced with slice 02, pure coordinate conversion and selection rules. |
| `fixtures/` | Versioned synthetic inputs, later the sourced OTH specimen and provenance. |
| `docs/visualiser-spike.md` | Complete run, font, interaction and measurement instructions; README points here. |

Private helper names are local discretion. These boundaries are binding; they
prevent GL types, window handles and screen coordinates from entering the musical
model. Do not invent the future OTH library API in order to draw a test graph.

## Data and graph behaviour

Use distinct stable NodeId and EdgeId values. An edge retains its source,
destination, transformation identity, display label and optional concrete voice
mapping. Parallel edges are separate edges even when endpoints match. An edge
and its inverse are not interchangeable unless a sourced model says so.

The layout snapshot maps node IDs to positions in graph/world coordinates.
Graph adjacency comes from fixture/model data, never from proximity of drawn
objects. Local neighbourhood expansion uses explicit adjacency; don't infer a
lattice, dimension, metric or holonomy from the 2D drawing. The first synthetic
fixture can carry fixed positions to isolate rendering cost.

Selection is a node or edge identity. A path is an ordered sequence of edge IDs
with its starting node, checked for endpoint continuity. Appending a selected
edge only succeeds when its source is the path's current endpoint; a rejected
append leaves state unchanged and explains why. Back removes one step. Selecting
an edge between the same two nodes must retain that exact transformation.
Recentring changes the visible neighbourhood/camera; it does not mutate path data
or renumber surviving identities. Branching persistence is later backlog scope.

An inspector presents the selected fixture's labels and voice mappings. Synthetic
mapping data is visibly marked; it cannot be relabelled as validated OTH theory.

## Camera and interaction

Keep a logical-pixel camera separate from physical backing pixels. Convert input
to the same logical space as hit testing; apply backing scale once at rendering.
Use `screen = translation + zoom * world`; inverse is `(screen - translation) /
zoom`. Clamp zoom to a documented finite positive range. On zoom at pointer `p`,
preserve the world coordinate under `p` by adjusting translation after the zoom
change. Reject non-finite inputs without corrupting the current camera.

Hit-test against the displayed transform. Nodes take precedence over edges;
overlapping candidates use stable ID order, and parallel edges have individually
selectable screen-space curves. Keep a usable minimum hit width independent of
zoom; it is not a claim that musical distance changed.

Support pointer selection, drag pan, wheel/trackpad zoom, reset/fit, keyboard
selection and explicit recenter. Define the exact keys before the owning slice
is issued; preserve a visible focus indicator and a no-animation route. Camera
and graph updates must not trigger a continuously running force layout.

## Rendering, scheduling and resources

Use explicit invalidation: input/state changes, resize/backing scale, exposure,
or an active deliberate transition request drawing. No unconditional next-frame
request and no periodic timer just to check an unchanged graph. Cache labels,
paths and fixed layouts where valid. Camera-transform changes can invalidate
femtovg's transformed-path cache; measure rather than promise otherwise.

Record frame counts and CPU preparation durations in memory; emit summaries on
explicit request or exit. Do not print or allocate a log record for every idle
callback. Separate layout timings from drawing. A UI event and a rendered frame
are different counters. Do not interpret compositor/exposure callbacks as an
application-owned animation loop without checking their cause.

The platform handler owns its window context, GL context and canvas on the GUI
thread. No unsafe Send/Sync implementations. Load fonts once during setup from
explicit local paths; propagate missing/unreadable/invalid fonts as actionable
startup errors. Don't bundle fonts without recording their redistribution terms.
Missing glyphs in the reference plate are visible evidence to resolve, not an
excuse to substitute a different musical label silently.

Zero-sized/minimised framebuffers skip drawing without scheduling retries;
restoration requests one redraw at a valid size. A non-finite or non-positive
backing scale leaves the last valid scene/camera state intact and reports the
invalid input instead of passing it into Canvas.

GL initialization, drawing and destruction must run with the correct context
current. Use a scoped context guard so early returns release current state;
ensure canvas/GPU resources are destroyed before the context/window disappears.
Destroy resources in the same context during partial initialization failures too.
Each unsafe block states its actual preconditions. Surface unrecoverable render
errors once and close cleanly; do not spin or repeatedly log the failure. A guard's
Drop cannot return an error: report release failures without panicking.

Keep `assume_standalone_in_process()` in the executable startup. Never put that
process-wide setup in reusable editor code that may later run inside a DAW.
No file/font work, search/layout, graphics or MCP calls belong in future realtime
callbacks. This project creates no realtime processor or plugin entrypoint.

## Version baseline and evidence

Start from baseview revision `a6fd6fffdad08ccdfa7a196adfafcaebc6f0c994`, with
`opengl`, and femtovg `=0.26.0`, matching the example's minor version. Enable
textlayout and disable unnecessary image loading. The upstream example is a
reference, not a tested build of our application. Record a failed resolution
rather than substituting HEAD or 0.29.1 without a design update.

The first increment supports `--scene empty|plate` and repeatable `--font PATH`
arguments. Empty provides the same native/GL shell without scene drawing; plate
shows reference geometry/music text. Report font-path requirements in help. Later
slices extend scenes with versioned graph fixtures and deterministic replay.
The intended first entrypoint is:

```sh
cargo run --release --bin oth-visualiser -- --scene plate --font /absolute/path/to/font.ttf
```

That command is a planned interface, not executable in the documentation-only
baseline. Use the Project 01 handoff's measurement and visual rubric; raw logs,
captures and observations live in the producing slice's `artifacts/`. Tests
verify camera, graph/path and error invariants; actual native runs verify GL,
text, resize and lifecycle. One cannot substitute for the other.
