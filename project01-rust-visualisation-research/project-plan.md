---
project: project01-rust-visualisation-research
status: active
planned-release: null
depends-on: []
blocks:
  - project02-oth-visualiser-spike
related:
  - https://github.com/lykn-patch/bitwig
  - ../backlog/README.md
---

# Project 01 — Rust visualisation research

## Purpose and decision

Choose a first graphics/UI stack for an efficient, visually convincing OTH
connected-graph explorer in Rust. The result will supply Project 02 with a
first choice, a fallback, known risks and a concrete way to test the choice.
Vector-based rendering is a hypothesis to evaluate, not a selected technology.

The eventual product is an interactive, track-based note generator with a
graph editor. Research must consider future native plug-in editor embedding
without turning this project into a CLAP implementation or prematurely choosing
the plug-in framework.

## Authority and current status

Duncan requested this project and its research → spike → CLAP sequence on
2026-12-09, then explicitly asked Sofie to start Project 01 by researching Rust
visualisation, low CPU use, vector quality and practical CLAP embedding.

The initial source-review pass is now recorded as CDC research input. It
covers eight stack families, redraw/text/native-window evidence and a proposed
Project 02 evaluation contract. Its endpoint is a justified shortlist and the
smallest discriminating spike, rather than application builds or measurements.
No numeric time/token budget was supplied or invented. Further implementations,
benchmarks, survey expansion and CLAP execution are outside this pass.

Two project-level supporting files meet concrete needs not met by this charter:
[library-research.md](artifacts/library-research.md) records the reproducible
source comparison and decision rationale; [spike-handoff.md](artifacts/spike-handoff.md)
supplies workloads, a visual rubric and the measurement contract. These are
pre-slice CDC research inputs, not fabricated CC delivery or independent
acceptance. No execution arc, slice or CC assignment has been opened.

Default future workflow: Two-Contributor (CDC + CC), with Duncan as Operator.
Sofie currently owns framing; CC and the independent acceptance context are
unassigned. Author checks on this charter are not research acceptance. Use
`cdc-verification.md` for slice review when that workflow is executed; project
closure retains the framework's independent review and Operator gate.

## Scope

Investigate rendering libraries, scene/canvas APIs and appropriately small UI
frameworks. Compare actual application stacks: drawing, text, window/event
integration and interaction support together. A renderer and a full toolkit
are not equivalent candidates unless their missing layers and costs are named.

Examine CPU and GPU vector approaches, tessellation, cached rasterisation,
retained scenes and immediate-mode interfaces where relevant. A vector model
may still benefit from cached rendering. Separate rendering from graph layout:
an attractive renderer does not establish a stable or inexpensive layout.

Use official repositories, documentation, examples, release records and issue
evidence. Pin versions/revisions and retrieval dates. Treat author benchmarks
as scoped external evidence and maintenance claims as time-sensitive. Record
the licence and dependencies without treating the existing Apache-2.0 project
licence as a licence decision for an uninspected dependency.

Out of scope: implementing the OTH explorer, porting the theory library,
proving general mathematical results, selecting a final CLAP framework,
performing live host integration, or publishing a release. Tiny diagnostic
experiments need an explicitly bounded assignment; published claims cannot be
relabeled as local measurements.

## Evaluation contract to establish

| Dimension | Evidence the research should obtain or define |
| --- | --- |
| Visual quality | Curves and directed/parallel edges; readable musical labels, accidentals and long text; clipping and high-DPI/zoom behaviour; a review rubric for the actual rendered examples |
| Interaction | Hit testing, pan/zoom, selection, keyboard focus, neighbourhood recentering and stable node identity; rendering versus layout responsibility |
| Efficiency | Redraw/invalidation model, CPU/GPU tradeoffs, caches and allocation behaviour, process memory, startup and dependency footprint; explicit uncertainties |
| Quiet operation | Static visible view, unchanged hidden/minimised view and future closed editor; determine which behaviours are controlled by the library, windowing layer or host |
| Native integration | Window/event-loop ownership, render targets and platform handles; text/input and resizing requirements; credible route to a plug-in editor and unresolved host risks |
| Portability | macOS as the first target; practical constraints for Windows/Linux without claiming support from a successful macOS run |
| Sustainability | API maturity, maintenance, examples, licensing and the cost of maintaining custom glue |

Define representative workloads before comparing results: a small local
neighbourhood, a denser one with parallel/directed edges, difficult labels,
pan/zoom, recentering and changing highlights/path state. Size them from the
intended use and available OTH examples. Mark synthetic stress fixtures as
synthetic; they do not validate the theory.

"Very little CPU" needs a baseline and a target machine. Specify a repeatable
measurement protocol for Project 02: pinned workload/build, idle baseline,
visible-static and interaction runs, CPU convention (including core counting),
GPU/energy observations, memory and frame-time/response distributions. Separate
layout time from drawing time. Compare release builds under the same display,
scaling, refresh rate and power conditions; record repetitions and thermal or
background-load confounds. Do not hide GPU cost behind a low CPU percentage.

Agree numerical acceptance targets after calibration and before using the
spike's results to claim success. Visual acceptance remains a recorded human
judgment alongside reproducible examples; a frame-rate score cannot replace it.

## Roadmap and delivery

| Arc | Capability and provisional slice shape | Destination and prerequisites |
| --- | --- | --- |
| arc01-rendering-stack-selection | A justified first-choice stack and experiment contract. Expected slices: requirements/workloads and rubric; source-backed candidate comparison; recommendation and handoff. Detail and size these before execution. | Findings, source references and evaluation contract in the producing slices' `artifacts/`; requires the research-pass agreement and calibration inputs above |

The first useful increment is a bounded comparison that rules out unsuitable
approaches and makes the remaining tradeoffs inspectable. Do not create all
future arc/slice documents now. Each execution slice gets its complete open set
when it is ready, with concrete output and verification instructions.

## Current research result

Pass 01 proposes **femtovg + baseview** for the graph-first spike, with
**egui + egui-baseview** as the fallback if conventional UI engineering becomes
too costly. See the linked artifacts above for primary-source pins,
alternatives, counterevidence and the full handoff. This is a provisional source
recommendation. No local CPU/GPU result, rendered visual verdict, coherent
dependency build or Bitwig host compatibility is established.

Notable integration findings: explicit invalidation matters at every layer;
the current egui adapter has a default 64 Hz repaint-flag timer; current Vizia
uses Skia and defaults to continuous frame driving; the baseview CLAP/femtovg
example provides a route but contains a hide-calls-show defect. Its OpenGL route
and a future wgpu/Metal route require separate evaluation.

On 2026-12-09 Duncan selected femtovg + baseview and requested detailed
Project 02 planning. The stack decision is now Operator-selected for the spike;
this is sufficient input to plan Project 02. The historical report remains
source evidence, not a runtime verdict. Project 01 remains active with pending
independent review/closure; Project 02 is detailed but implementation unstarted.

## Definition of done

The sibling [ledger](ledger.md) governs completion. The accepted result must:

1. State the OTH interaction/visual requirements and target assumptions.
2. Compare a defensible candidate pool using traceable primary evidence and
   explicit exclusions; distinguish facts, claims and unknowns.
3. Recommend one stack and a fallback, identifying the relevant versions,
   dependencies, embedding risks and reasons for rejecting alternatives.
4. Supply Project 02 with workloads, visual checks, measurement protocol and
   a way to calibrate/agree its numerical resource targets.
5. Explain what the recommendation does and does not establish. If no stack
   is defensible, return the blocking question and the smallest discriminating
   experiment instead of declaring a winner.

End the pass when those decisions are supported or its agreed limit is reached.
CDC reports unresolved questions and asks Duncan about any extension. A
documentary recommendation is sufficient for a provisional first choice; it
does not claim the low-CPU spike has already succeeded. The handoff must expose
that distinction.

## Dependencies and boundaries

Project 02 consumes the accepted selection/handoff, rather than depending on
every possible library or platform having been exhaustively investigated.
Formal OTH definitions, reference-library locations and realistic graph sizes
need to be located with Duncan before musically authoritative fixtures are
claimed. The bathtub notes provide motivation and candidate interactions,
not the model's mathematical specification.

The later CLAP project consumes a visually accepted, measured spike. It will
test actual host embedding and timed note delivery independently; this
research's compatibility assessment cannot substitute for those host tests.
See [OTH-001](../backlog/README.md#oth-001--clap-note-generator-integration).

## Open decisions

- The target Mac/display configuration and representative OTH workload sizes.
- Whether any extension beyond the initial source-only pass is useful; none is implied.
- Numerical CPU/GPU/memory and response targets after calibration.
- Which model/reference sources define the first real OTH fixture.
- Independent research review and closure; the femtovg/baseview spike choice is selected. The egui contingency needs a new decision before implementation.

## Version history

- **v1.0 — 2026-12-09:** Initial charter from Duncan's repository-setup request
  and the earlier OTH/Bitwig discussions. Preserves vector rendering as an
  investigable preference and separates research evidence from spike and host
  acceptance. No implementation assignment issued.

- **v1.1 — 2026-12-09:** Recorded Duncan's research-start request, bounded the
  source-only pass, linked the comparison/handoff and proposed a first choice
  with explicit counterevidence. No implementation or independent close claimed.

- **v1.2 — 2026-12-09:** Recorded Duncan's femtovg/baseview selection and use of
  that bounded input for Project 02 planning. Independent review, measurements
  and host evidence have not been inferred from the stack selection.
