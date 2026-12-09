# Project 02 research handoff

**Research input · stack selected 2026-12-09 · not an implementation assignment**

Duncan selected femtovg + baseview after this handoff was written. Project 02
now has a [detailed plan](../../project02-oth-visualiser-spike/project-plan.md)
consuming the stack choice and protocol below. Measurement settings and acceptance
thresholds remain proposed/pending calibration; implementation has not started.

Read [the source-review report](library-research.md) for the recommendation,
exact revisions and unresolved compatibility questions. The proposed starting
stack is femtovg/baseview; egui/egui-baseview is the fallback for excessive UI
engineering cost. This handoff makes the first experiment plan-able; it does
not close Project 01 or authorize Project 02 implementation.

## Inputs to settle before executing the spike

- Target Mac model, CPU/GPU, RAM, macOS, native/Rosetta architecture, display
  resolution, scale, refresh rate and power setting. Use Duncan's actual target;
  do not silently substitute the agent's execution machine.
- The accepted source/dependency revisions, exact resolved features/lockfile
  and Rust toolchain. Start by reproducing the native example's compatible
  dependency line; investigate newer renderer APIs as an explicit change.
- A sourced OTH fixture and location of the existing reference implementation.
  Until supplied, use the synthetic fixtures below and label the application
  accordingly. Research does not define OTH's topology or transformations.
- A bounded first implementation slice with its plan, ledger and CC prompt;
  numerical targets agreed after calibration, before judging candidate success.

## Smallest useful first experiment

A standalone native window showing a local graph neighbourhood, with stable
IDs, labelled directed/parallel edges, pan/zoom, selection, keyboard traversal,
recentring and a small path/voice-movement inspector. Keep musical state,
layout, camera, interaction and rendering separate. Do not build an audio
engine or force a plugin framework into this first visual test.

The immediate discriminating question is: **can a custom vector canvas give us
the desired readability and interaction while remaining quiet when unchanged,
without accumulating an unreasonable amount of widget/focus code?**

Use baseview's explicit redraw/waker mechanism. Request work for input, model
changes, resize/exposure and the duration of a deliberate animation. A static
view must not perpetually request its next frame. Timers are not musical
clocks. Reuse paths and text results when valid; do not assume a transform
change preserves femtovg's transformed-path cache.

Prefer an empty event-driven baseview window as the baseline, then the same
window with one fixed label and shape, then the graph. This separates shell,
font/renderer startup and graph cost. A small repeatable reference scene makes
fallback comparison meaningful without requiring two complete applications.

## Proposed fixtures

These numbers are **synthetic test settings**, not measured user workloads or
facts about OTH. Freeze node/edge lists, positions, labels, IDs and action traces
in versioned data. Directed edge counts below count each connection once,
including parallel edges.

| Fixture | Proposed size/content | Decision served |
| --- | --- | --- |
| Local | 17 nodes, 40 edges, fixed layout | Typical small-scene navigation and idle baseline |
| Dense | 81 nodes, 240 edges; directed and parallel connections | Label placement, edge ambiguity and hit testing |
| Stress | 257 nodes, 1,024 edges | Scaling diagnosis and viewport culling, not a promised product capacity |
| Text/geometry plate | Thin/thick curves, crossing edges, arrowheads, clipped labels, small circles and difficult glyphs | Repeatable visual comparison at controlled scales |
| Recentring trace | Ten deterministic selections with stable surviving IDs | Spatial continuity and exact path preservation |

Use explicit test labels such as `C♯4`, `E♭3`, `F𝄪4`, `B𝄫2`, a long
transformation name and a mixed-symbol voice description. Include a missing
glyph deliberately to verify detection/fallback. These strings test typography;
they do not assert that a transformation is valid in OTH.

Run both fixed-position rendering and recomputed layout. The fixed run isolates
renderer/text/interaction; the other measures layout and state changes. Do not
attribute a graph solver's latency to the renderer.

## Visual and interaction review

Capture the geometry plate and graph at the same logical size, 1×/2× backing
scale where available, and proposed zooms 0.5×, 1×, 2× and 4×. Retain unscaled
captures and their display metadata. A screenshot pasted at a different scale
is not a reliable text-quality comparison.

| Check | Required observation |
| --- | --- |
| Musical text | Accidentals visible, no unexplained replacement boxes, readable baselines/spacing and adequate text size; font coverage/licence recorded |
| Geometry | Smooth curves and diagonals, legible arrowheads, distinct parallel edges, correct clipping and stable stroke behaviour at zoom |
| Hierarchy | Current node, selection, reachable neighbours and selected path distinguishable by more than colour |
| Camera and layout | Pointer-anchored zoom, predictable pan, stable surviving IDs on recenter; no implied musical distance unless sourced |
| Interaction | Hit targets match visible geometry; keyboard focus visible; graph usable without pointer-only selection; no accidental host shortcut interception later |
| Information density | Labels and path inspector remain useful for Local and Dense fixtures without constant manual rearrangement |
| Motion | Recentring preserves orientation; reduced/no motion works; no perpetual animation while idle |

Record Duncan's judgment for each: acceptable, needs iteration or rejected,
with the particular fixture/capture and reason. An attractive author screenshot
or a good frame-time percentile cannot replace this judgment.

## Repeatable resource protocol

This is a proposed protocol to turn into executable collection in Project 02,
not a record of runs that have happened.

1. Build in release mode with one pinned toolchain/lockfile. Record source SHA,
   dependency/features, renderer/backend, target architecture, fixture hash,
   window size and environment above. Record cold startup separately from warm
   steady state. Keep display/refresh/power and instrumentation constant.
2. Warm the scene and fonts until startup activity settles. Measure the empty
   shell, fixed label/shape and Local scene under the same conditions. Record
   whole-process cost and increments; subtracting baselines alone can hide noise.
3. For each configuration, collect three 60-second visible-static runs, and
   three hidden/minimised runs when the platform can expose those states. Keep
   the pointer outside the content, no text caret/tooltip animation, no artificial
   repaint loop. Report states that could not be observed as untested.
4. Replay fixed pan, zoom, hover/selection and recenter traces for 30 seconds
   each, repeated three times. Also run fixed-layout versus layout-enabled
   variants. Preserve failed runs and record thermal/background-load confounds;
   alternate comparison order to reduce warmup/order bias.
5. Capture CPU time, wakeups/timers, allocations, resident/peak memory, startup
   latency, rendered-frame counts, response latency and frame-time distribution
   (median/p95/p99 plus worst observed sample and sample count). Distinguish
   CPU preparation time from GPU time and end-to-end presentation. Long idle
   intervals are not slow animation frames.
6. Define CPU percentage as `100 × process CPU seconds / elapsed seconds`, so
   one fully used core is 100%; state whether helper processes are included.
   On macOS use Instruments Time Profiler/System Trace and appropriate GPU/energy
   instruments where available; Activity Monitor is useful for orientation.
   Report unavailable GPU counters as unavailable, not zero. Keep trace overhead
   separate from normal operation, and compare like with like.
7. After baseline calibration, agree visible-idle increment, interaction CPU,
   response/frame-time, memory and GPU/energy limits before success runs. Targets
   must name hardware, workload, units and sample windows. Recalibrate openly if
   the experiment configuration changes materially; do not move targets after a
   miss to declare a win.

For hidden/minimised states distinguish app-owned hide, OS occlusion and host
GUI hide. A standalone run cannot test the latter. In a later plugin, measure
the plugin sandbox/helper process as well as the DAW and use a paired host
baseline. Plugin "closed" may mean destroyed or merely hidden: record actual
callbacks and verify timers, resources and redraw work for both cases.

## Decision rules and fallback triggers

- Continue with femtovg if the source choice builds, Duncan likes the visual
  result, agreed resource limits pass, and the custom interaction work stays
  small enough to maintain.
- Try egui when controls/focus/inspectors become the dominant implementation
  burden. Use the same fixture and action traces; separately measure its repaint
  polling. Do not assume changing the interval alone preserves update latency.
- Investigate a second renderer only for a named failure: text/geometry quality,
  camera CPU cost, GPU/energy behaviour or shell incompatibility. Select one
  discriminating comparison rather than implementing the entire reserve list.
- Stop with the observed failure and smallest next question if the bounded
  experiment does not resolve it. Preserve outcomes and ask for further scope
  rather than silently expanding the project.

## Later CLAP integration witness

After visual/resource acceptance, OTH-001 should select Clack versus Nice-Plug
and test the chosen editor in Duncan's Bitwig 6.1.10 setup. Recheck actual host
version then; current documentation is not a host test. Cover:

- Create → parent → resize → show → hide/show → destroy; reject unsupported
  APIs cleanly. Correct the upstream example's hide-calls-show defect.
- Cocoa NSView/logical size, backing scale, display changes, focus, keyboard/IME,
  clipboard and host shortcuts; creation on the proper host/main-thread path.
- Repeated reopen, multiple instances, resizing, project reload, host-initiated
  destruction and teardown of GPU resources without affecting another instance.
- Zero render work after destroy; idle policy while hidden; measured visible
  interaction alongside audio load. Separate OpenGL witness from wgpu/Metal.
- Note ports/output, deterministic note-off and transport/seek/loop/bypass state,
  sample offsets and project state independently of GUI lifecycle.

The GUI thread may edit a graph while the processor consumes prepared commands;
it must remain possible to close the editor without stopping musical behaviour.
MCP and controller integration remain optional separate boundaries. These are
later host acceptance obligations, not gates claimed as satisfied by this pass.
