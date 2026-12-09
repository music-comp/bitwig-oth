# Rust visualisation stack research

**Project 01 · source-review pass 01 · 2026-12-09 · Sofie (Codex)**

## Subsequent Operator decision

2026-12-09: Duncan selected **femtovg + baseview** for the spike and requested
[detailed Project 02 planning](../../project02-oth-visualiser-spike/project-plan.md).
The original source-review recommendation below is retained. The selection does
not establish runtime performance, rendered visual quality or host compatibility.

## Decision proposed

Start the graph-first standalone spike with **femtovg + baseview**, using
explicit invalidation and a small custom interaction layer. Keep
**egui + egui-baseview** as the fallback if the cost of conventional controls,
keyboard interaction and inspectors becomes disproportionate.

This is a provisional engineering judgment from primary sources, not a
performance ranking. No candidate was built, rendered, benchmarked or loaded
in Bitwig in this pass. No framework, renderer version or dependency lockfile
is approved for production. Project 01 remains open for review.

The decision favours the intended first experiment: a bounded neighbourhood
of a graph, excellent labels and curves, pan/zoom, selection and a small path
inspector. A large widget application would change the balance. The fallback
is a way to reduce UI engineering work; it is not an established cure for
CPU or GPU problems in the first choice.

## Scope and evidence

Duncan's request to start Project 01 authorizes this documentary pass. The
bounded pool covers eight stack families below, the native windowing layer,
text requirements and a CLAP integration route. Stop at a justified shortlist
and a discriminating spike contract. There is no numeric resource budget,
benchmark execution, application implementation or automatic survey extension.

Sources were retrieved on 2026-12-09. Repository manifests and selected source
files were fetched directly from upstream at the revisions in the source
register. Indexed search results were used for discovery, not as substitutes
for newer source. Codeberg was inaccessible through the web reader; its API
and revision-pinned raw files were readable directly. Slint's small adapter
was assessed from its versioned author documentation, with the more limited
evidence marked below. Manifest version numbers describe the inspected tree;
they do not establish that a release is published.

The pinned current CLAP GUI header was also compared byte-for-byte with the
1.2.10 tag, matching the CLAP version in Duncan's Bitwig screenshot: identical.
That checks the specification reference, not host implementation behaviour. [C0]

Evidence labels used here:

- **Source fact:** visible API, dependency or control flow in the cited source.
- **Upstream claim:** the project's own capability or performance description.
- **Assessment:** our inference about the OTH editor's needs.
- **Unknown:** requires a build, visual review, measurement or host witness.

## Candidate comparison

These are application-stack comparisons. A renderer alone supplies neither a
window nor a usable graph editor. Every option still needs our model, stable
layout, graph semantics and path state.

| Stack family | Relevant strengths | Costs, gaps and disposition |
| --- | --- | --- |
| **femtovg + baseview** | Antialiased vector paths, fills/strokes and text; a direct custom-canvas approach. Native windowing has explicit redraw requests. Upstream includes a CLAP/femtovg example. | We own scene organisation, graph interaction, focus/navigation and controls. CPU path preparation and GPU cost need measurement. **First choice.** [F1], [F2], [B1], [B2] |
| **egui + egui-baseview** | Custom painting plus ready-made controls, inspectors and interaction APIs. Current adapter supports OpenGL or wgpu, with a Nice-Plug bridge. | Immediate-mode UI work recurs on UI passes; it must not contain graph layout/search. Adapter adds a default 64 Hz repaint-flag timer. **Fallback for UI development cost.** [E1], [E2], [E3], [N1] |
| **Vizia + Skia + vizia_baseview** | Reactive toolkit, custom views, rich text and vector drawing; in-tree plugin window backend. | More framework/build surface than the first canvas needs. Current baseview backend defaults to continuous frame driving; an on-demand option and waker exist, but must be explicitly selected and tested. **Reserve if richer retained UI wins.** [V1], [V2], [V3] |
| **Iced + iced_baseview** | Canvas/widgets, text shaping options and an existing native plugin adapter. | The adapter targets Iced 0.14 and baseview 0.3.4; current Iced HEAD is 0.15.0-dev. Do not combine latest versions blindly. **Viable, less compelling for this narrow spike.** [I1], [I2] |
| **Slint + slint-baseview** | Declarative UI; adapter author documents native parenting with OpenGL/femtovg. | Adapter 0.1.0 documentation pins Slint 1.16.1; Slint HEAD is 1.20.0. Adapter scheduling not source-audited here. Framework licensing needs an explicit choice beyond this repo's Apache licence. **Reserve; extra decisions without a demonstrated need.** [S1], [S2], [S3] |
| **Vello GPU + text stack + native shell** | Current Sparse Strips renderer splits CPU preparation and GPU compositing; wgpu path. Parley supplies rich layout; glyph rendering and shaping are distinct layers. | We assemble window/surface, text integration, events, invalidation and controls. APIs and renderer naming are changing. **Interesting renderer reserve, too much glue for first choice.** [L1], [L2], [P1] |
| **Vello CPU + text stack + presentation shell** | CPU vector rendering; useful comparator when GPU/energy cost or unavailable hardware is the concern. | CPU-only does not imply lower total cost. Needs presentation, shaping and UI; multithreading can consume resources needed by the DAW. **Conditional diagnostic alternative.** [L1], [L3], [P1] |
| **tiny-skia + text + presentation shell** | Small CPU rasteriser with vector path inputs; candidate for cached static layers. | No built-in text rendering or resource cache. We supply more of the stack, and pan/zoom may invalidate cached pixels. **Static/export or software-rendering reserve.** [T1] |

General plotting/export libraries were not promoted: a graph editor needs
hit testing, focus, dynamic labels and native parenting, rather than primarily
axes or file output. This is a fit decision, not a claim that they cannot be
adapted. Raw Skia is represented by the Vizia route; assembling another custom
Skia toolkit is not necessary to resolve the present decision.

## The strongest findings

### Idle behaviour is an application-stack property

The baseview macOS implementation pauses its display link when another frame
has not been requested. Its API exposes explicit redraw requests, delayed
redraws and regular timers. This supports an event-driven design; it does not
prove zero wakeups or zero CPU for an assembled application. Use no regular
timer for an unchanged graph. Animate only while an actual transition is in
progress. [B3], [B4]

The inspected egui-baseview constructor creates a regular timer regardless of
whether a repaint notifier is supplied. Its default interval is 1/64 second;
the callback checks a flag and requests a redraw when needed. On macOS,
baseview implements regular timers with a repeating NSTimer. **64 checks per
second is not 64 full redraws per second**, and neither the CPU cost nor hidden
window timer behaviour has been measured. Poll interval is configurable;
removing polling needs a proper replacement for off-thread updates. [E2], [B5]

Vizia illustrates the same distinction: its default Continuous frame policy
drives frame processing each vsync, while reactive state determines whether
painting occurs. OnDemand and sync-effect wake registration are present in
the inspected code, despite a stale comment saying only Continuous is
offered. Confirm behaviour rather than assuming the policy name settles it.
[V2], [V3], [V4]

### Vector geometry still has CPU and text costs

femtovg's current Path caches flattened/transformed geometry using transform
and tolerance in the cache key. Reusing paths can help unchanged scenes;
changing the camera transform can invalidate that preparation. GPU rendering
therefore does not remove CPU cost while panning and zooming. Measure cache
behaviour under the actual camera interaction. [F3]

Its textlayout feature brings Rustybuzz shaping, bidi/segmentation and a cache;
image-loading can be disabled when unnecessary. Musical glyph coverage,
fallback, baseline placement and zoom quality still depend on fonts and must
be inspected. egui 0.37 also has HarfRust shaping code: the old blanket claim
that egui lacks shaping would be inaccurate for this proposed fallback. [F2],
[E3]

No toolkit's text engine proves that double accidentals will be readable in
our labels. A covered glyph at an illegible size is still a failure. Font
licences and any bundled icon/assets need separate recording.

### Native embedding has a concrete route, with example defects

baseview's example combines clack-plugin/clack-extensions 0.2.0, femtovg 0.26
and the in-tree baseview API. Its GUI code creates resources, accepts a parent,
handles resizing and destroys the view. Its renderer requests a redraw on
mouse interaction. This is stronger evidence of a plausible route than a
standalone screenshot; it remains an untested example here. [B1], [B2], [B7]

At the inspected revision, the example's hide() calls show(). It also shows
the view from set_parent(). The CLAP lifecycle describes parenting followed
by an explicit show(), then hide()/show() and destroy(). Treat the example as
a reference to adapt and validate, not a finished lifecycle implementation.
Do not carry the hide defect into our editor. No upstream issue was filed by
this research. [B2], [C1]

CLAP uses an NSView parent and logical dimensions for Cocoa, and specifies
main-thread GUI operations. Windows and X11 have different size conventions;
the current spec describes Wayland as floating-only. An embedded editor is
the plugin's own native view inside a host-managed window. It is not a custom
canvas inserted into Bitwig's compact device panel. [C0], [C1]

## Recommended construction path

1. **Standalone first:** baseview window, femtovg canvas, explicit redraws,
   synthetic fixture and only the controls needed to evaluate the graph.
2. **Keep boundaries:** model → layout snapshot → camera/interaction → canvas;
   platform shell owns window and GPU resources. Stable node/edge IDs and
   paths belong to model/application state, not transient draw commands.
3. **Measure and iterate:** use [the spike handoff](spike-handoff.md), including
   difficult labels, idle wakeups, pan/zoom and layout timings separately.
4. **Later CLAP shell:** implement GUI lifecycle around the same editor,
   initially following Clack's direct route or a custom Nice-Plug Editor.
   Select the plugin framework in the later integration project. Nice-Plug's
   current bridge makes the egui fallback particularly straightforward. [N1],
   [C2]
5. **Note generation:** graph editing publishes bounded musical commands or
   prepared state to a realtime processor. No graph search/layout, font work,
   window access or network/MCP activity belongs on that callback. The CLAP
   note-port surface is separate from GUI embedding. [C3]

The demonstrated femtovg CLAP route uses **OpenGL**. Apple deprecated OpenGL
in macOS 10.14. Current femtovg also exposes a wgpu backend, and baseview has
a wgpu surface example, but those facts do not establish that their combination
has been validated as a Bitwig editor. Use the OpenGL example for the smallest
compatibility witness; assess wgpu/Metal before committing to a long-term Mac
backend. If avoiding OpenGL immediately becomes a requirement, that is an
explicit additional selection constraint, not a proven property of the first
example. [A1], [F2], [F4], [B6]

### Version and licence discipline

For the first build probe, reproduce the example's femtovg 0.26 line with the
pinned baseview source before changing renderer versions. The v0.26.0 manifest
has textlayout and optional wgpu support; current upstream manifest is 0.29.1.
Freeze the exact resolved patch versions, features, Rust toolchain and lockfile
in the spike. No compatible resolution or upgrade to 0.29.1 has been tested.
The egui alternative should start with adapter 0.9.0's egui 0.37 dependency,
rather than substituting current egui HEAD 0.38. [F0], [F2], [E1]

femtovg, baseview and egui-baseview declare MIT OR Apache-2.0; Nice-Plug
declares ISC, Vizia and Iced MIT, Vello/Parley MIT OR Apache-2.0, and tiny-skia
BSD-3-Clause. These are manifest-level observations, not an audit of resolved
dependencies, fonts or assets. Slint offers GPLv3, royalty-free and commercial
options with different conditions; choosing it requires recording which terms
we use. No licence in this survey was silently substituted for the repository's
Apache-2.0 licence. [S2]

## What could change the recommendation?

- If graph interaction requires a substantial widget suite, move to egui before
  maintaining a home-grown toolkit. Preserve model/layout/fixture boundaries.
- If femtovg's labels or paths fail visual review, compare the same scene with
  Vizia/Skia or Vello. egui is not automatically a visual-quality improvement.
- If active pan/zoom CPU is too high, identify path preparation, text, layout
  and presentation separately before replacing the renderer.
- If GPU/energy cost dominates a small scene, compare one CPU-rendered variant
  with cached layers. Do not implement all reserves in parallel.
- If parenting, focus, scale or lifecycle fails in the later Bitwig test,
  reopen the shell/adapter choice; standalone success cannot accept that gate.

The next useful evidence is one small running experiment, not a larger list of
libraries. Hardware, actual OTH fixtures, numerical acceptance thresholds and
independent review remain outstanding. See the sibling project ledger.

Author checks: relative document targets exist, source-reference labels resolve,
all 14 retrieved repository revisions appear in the report, and Git whitespace
checks pass. These are document checks, not independent research acceptance or
runtime verification.

## Revision-pinned source register

All source facts above refer to these inspected revisions. A repository's
recent commit is evidence of activity, not a promise of support or stability.

| Repository | Inspected revision | Manifest/version context |
| --- | --- | --- |
| femtovg/femtovg | `03c66d05a06485dd35a51b6893de872e5230a000` | 0.29.1; also v0.26.0 manifest for the example baseline |
| RustAudio/baseview | `a6fd6fffdad08ccdfa7a196adfafcaebc6f0c994` | 0.4.2 |
| RustAudio/egui-baseview (Codeberg) | `1f645a35d25fd63784dcf2f91c6d72d467c6036b` | 0.9.0; egui 0.37.0, baseview 0.4.1 semver requirement |
| RustAudio/nice-plug (Codeberg) | `93940e8d43c13c909510db089235f3045b02b6a4` | nice-plug 0.4.2; nice-plug-egui 0.6.0 |
| emilk/egui | `92ccb0e518fb6a21260defb04359369fbf8fc2b7` | HEAD 0.38.0; 0.37.0 tag text source also checked |
| vizia/vizia | `dd5182a886a6e0f9d36561bccd319fe4f5e986a5` | 0.5.0; Skia 0.157, baseview 0.4.2 |
| iced-rs/iced | `2603a80a0cf376d22d1475fb9da548607d0580ac` | 0.15.0-dev |
| RustAudio/iced_baseview (Codeberg) | `041135c5c5df0141f478e82c5d3582c427c52c08` | 0.5.2; Iced 0.14, baseview 0.3.4 |
| slint-ui/slint | `ef3e1b7f38e7410fac4bd0cff01efd7dd6b5e619` | 1.20.0; adapter assessed separately at 0.1.0 |
| linebender/vello | `897d83eb1f22876714c31e2e05a167f9cae676fc` | vello_cpu/vello_gpu 0.5.0; original compute renderer under research/ |
| linebender/parley | `57e51ffebf4ceb457f40539b9941f769deab7673` | 0.14.0 |
| linebender/tiny-skia | `5d4754777746eef0828be166896eaf482c49f8f2` | 0.12.0 |
| prokopyl/clack | `27ca28391b57a61bad4bb5099288a7bf9247350d` | Route/reference, not a selected product framework |
| free-audio/clap | `e0657772aac32bb40ab383d9bc2e342ee77aab6a` | GUI/note-port specification; actual host witness still required |

### Sources

[F0]: https://github.com/femtovg/femtovg/blob/v0.26.0/Cargo.toml
[F1]: https://github.com/femtovg/femtovg/blob/03c66d05a06485dd35a51b6893de872e5230a000/README.md
[F2]: https://github.com/femtovg/femtovg/blob/03c66d05a06485dd35a51b6893de872e5230a000/Cargo.toml
[F3]: https://github.com/femtovg/femtovg/blob/03c66d05a06485dd35a51b6893de872e5230a000/src/path.rs
[F4]: https://github.com/femtovg/femtovg/blob/03c66d05a06485dd35a51b6893de872e5230a000/src/renderer.rs
[B1]: https://github.com/RustAudio/baseview/blob/a6fd6fffdad08ccdfa7a196adfafcaebc6f0c994/examples/plugin_clack_femtovg/Cargo.toml
[B2]: https://github.com/RustAudio/baseview/blob/a6fd6fffdad08ccdfa7a196adfafcaebc6f0c994/examples/plugin_clack_femtovg/src/gui.rs
[B3]: https://github.com/RustAudio/baseview/blob/a6fd6fffdad08ccdfa7a196adfafcaebc6f0c994/src/platform/macos/view.rs
[B4]: https://github.com/RustAudio/baseview/blob/a6fd6fffdad08ccdfa7a196adfafcaebc6f0c994/src/context.rs
[B5]: https://github.com/RustAudio/baseview/blob/a6fd6fffdad08ccdfa7a196adfafcaebc6f0c994/src/platform/macos/timer.rs
[B6]: https://github.com/RustAudio/baseview/blob/a6fd6fffdad08ccdfa7a196adfafcaebc6f0c994/examples/render_wgpu/src/main.rs
[B7]: https://github.com/RustAudio/baseview/blob/a6fd6fffdad08ccdfa7a196adfafcaebc6f0c994/examples/plugin_clack_femtovg/src/window_handler.rs
[E1]: https://codeberg.org/RustAudio/egui-baseview/src/commit/1f645a35d25fd63784dcf2f91c6d72d467c6036b/Cargo.toml
[E2]: https://codeberg.org/RustAudio/egui-baseview/src/commit/1f645a35d25fd63784dcf2f91c6d72d467c6036b/src/window.rs
[E3]: https://github.com/emilk/egui/blob/0.37.0/crates/epaint/src/text/fonts.rs
[N1]: https://codeberg.org/RustAudio/nice-plug/src/commit/93940e8d43c13c909510db089235f3045b02b6a4/crates/nice-plug-egui/Cargo.toml
[V1]: https://github.com/vizia/vizia/blob/dd5182a886a6e0f9d36561bccd319fe4f5e986a5/Cargo.toml
[V2]: https://github.com/vizia/vizia/blob/dd5182a886a6e0f9d36561bccd319fe4f5e986a5/crates/vizia_baseview/src/window_settings.rs
[V3]: https://github.com/vizia/vizia/blob/dd5182a886a6e0f9d36561bccd319fe4f5e986a5/crates/vizia_baseview/src/window.rs
[V4]: https://github.com/vizia/vizia/blob/dd5182a886a6e0f9d36561bccd319fe4f5e986a5/crates/vizia_baseview/src/application.rs
[I1]: https://codeberg.org/RustAudio/iced_baseview/src/commit/041135c5c5df0141f478e82c5d3582c427c52c08/Cargo.toml
[I2]: https://github.com/iced-rs/iced/blob/2603a80a0cf376d22d1475fb9da548607d0580ac/Cargo.toml
[S1]: https://docs.rs/crate/slint-baseview/0.1.0
[S2]: https://github.com/slint-ui/slint/blob/ef3e1b7f38e7410fac4bd0cff01efd7dd6b5e619/LICENSE.md
[S3]: https://github.com/slint-ui/slint/blob/ef3e1b7f38e7410fac4bd0cff01efd7dd6b5e619/Cargo.toml
[L1]: https://github.com/linebender/vello/blob/897d83eb1f22876714c31e2e05a167f9cae676fc/README.md
[L2]: https://github.com/linebender/vello/blob/897d83eb1f22876714c31e2e05a167f9cae676fc/vello_gpu/README.md
[L3]: https://github.com/linebender/vello/blob/897d83eb1f22876714c31e2e05a167f9cae676fc/vello_cpu/README.md
[P1]: https://github.com/linebender/parley/blob/57e51ffebf4ceb457f40539b9941f769deab7673/README.md
[T1]: https://github.com/linebender/tiny-skia/blob/5d4754777746eef0828be166896eaf482c49f8f2/README.md
[C0]: https://github.com/free-audio/clap/blob/1.2.10/include/clap/ext/gui.h
[C1]: https://github.com/free-audio/clap/blob/e0657772aac32bb40ab383d9bc2e342ee77aab6a/include/clap/ext/gui.h
[C2]: https://github.com/prokopyl/clack/blob/27ca28391b57a61bad4bb5099288a7bf9247350d/README.md
[C3]: https://github.com/free-audio/clap/blob/e0657772aac32bb40ab383d9bc2e342ee77aab6a/include/clap/ext/note-ports.h
[A1]: https://developer.apple.com/library/archive/documentation/GraphicsImaging/Conceptual/OpenGL-MacProgGuide/opengl_intro/opengl_intro.html
