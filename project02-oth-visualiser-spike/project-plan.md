---
project: project02-oth-visualiser-spike
status: planned
planned-release: null
depends-on:
  - project01-rust-visualisation-research
blocks:
  - backlog:OTH-001
related:
  - ../backlog/README.md
---

# Project 02 — OTH visualiser spike

## Outcome and authority

Deliver a runnable standalone Rust graph explorer that Duncan can use to judge
visual quality, navigation and resource cost before we investigate a CLAP shell.
The chosen stack is **femtovg + baseview**, selected by Duncan on 2026-12-09:
"Let's go with femtovg + baseview". His same request authorizes detailing this
project and publishing the research/planning and README updates.

This is planning, not execution. No prototype, benchmark or host test has run.
The first implementation packet is prepared below; it has not been dispatched.
No new research, alternate renderer implementation, audio engine, theory-library
port or CLAP plugin is included in this planning authorization.

Consume Project 01's [comparison](../project01-rust-visualisation-research/artifacts/library-research.md)
and [spike contract](../project01-rust-visualisation-research/artifacts/spike-handoff.md).
The selected stack is sufficient to detail this project without waiting for
every Project 01 review row to close. It does not establish performance, visual
acceptance, dependency compatibility or host support. Those open claims remain
visible in the two ledgers.

## Design and first useful delivery

[design.md](design.md) defines the module boundaries, graph identity and path
contracts, camera, invalidation, lifecycle and failure behaviour. Start with a
native vector reference scene: curves, arrowheads, music text, controlled zoom
and an empty-window baseline. It is immediately useful for discussing appearance
and identifying shell/renderer costs before adding graph complexity.

The following increments add a bounded synthetic neighbourhood, then route
selection and a voice-movement inspector. The eventual layout is a view of
graph data, not a definition of OTH or a claim about musical distance.

Source delivery will use a single Cargo package at repository root, library
modules under `src/` and binary `oth-visualiser`. Public instructions stay in
the source README and `docs/visualiser-spike.md`; synthetic fixtures live under
`fixtures/`. Keep implementation off the orphan planning branch. Each slice
uses its own `codex/` source branch from the accepted source baseline and returns
a candidate for review; integration into `main` is owned by CDC/Operator after
acceptance, with new remote publication separately authorized.

## Roadmap

| Arc | Capability and destination | Inputs and exit |
| --- | --- | --- |
| [arc01-navigable-graph](arc01-navigable-graph/arc-plan.md) | A runnable reference canvas → graph navigation → preserved path/inspector. Root Cargo application, fixtures and user guide. | Selected stack; first slice needs no musical model. Exit: reviewed composition of three usable increments with initial visual/resource evidence. |
| arc02-visual-and-resource-acceptance | A refined explorer with sourced OTH specimen, agreed resource limits, reproducible evaluation and a bounded CLAP handoff. Same application plus producing slices' evidence. | Arc 01's accepted runnable result, target Mac/display, OTH reference input and calibrated thresholds. Detail the arc when those inputs exist. |

The second arc is not a separate late quality pass: each earlier slice already
owns its visual, keyboard, lifecycle and resource checks. Arc 02 answers the
remaining application-level questions using the usable explorer. Do not create
its slice prompts or closing records in advance.

## Experiment and acceptance contract

The [research handoff](../project01-rust-visualisation-research/artifacts/spike-handoff.md)
is the measurement/rubric source of record. Keep its Local (17/40), Dense
(81/240), Stress (257/1,024), typography and recentering fixtures explicitly
synthetic. Version their exact nodes, edges, labels and positions. Sizes are
proposed test settings, not OTH facts or a promised supported capacity.

Measure the empty shell, reference plate and graph in release builds. Separate
fixed-position rendering from layout, and visible-static from active interaction,
hidden/minimised and later host-hidden states. Record CPU convention, wakeups,
GPU/energy availability, memory, allocations and latency distributions with
hardware/build/display metadata and repetitions. No GPU counter means unknown,
not zero. No frame logger may introduce its own periodic wakeup loop.

First-slice measurements calibrate; they do not claim "low CPU" success. Before
resource acceptance, Duncan and CDC record numerical targets in the active slice
plan, naming hardware, workload, units and sample window. Target agreement must
precede success runs. Retain a miss and its disposition rather than changing
the target after seeing results.

Duncan records visual verdicts against named captures and interactions. Check
music glyph coverage, curves and parallel edges, focus, non-colour state cues,
pointer-anchored zoom and stable recentering. A source claim or author preference
does not establish that verdict.

## Dependencies and held decisions

| Input/decision | Needed for | Owner and handling |
| --- | --- | --- |
| Execution request and CC context | Starting the prepared first slice | Duncan; planning does not dispatch execution or select Autonomous Mode. |
| Toolchain and resolved dependency lock | Reproducible first runnable scene | CC records and CDC reviews during slice 01; start at the verified example's femtovg 0.26.0 and pinned baseview revision. Do not silently upgrade. |
| Font files and coverage/licence | First meaningful typography review | Operator supplies local fonts or CC proposes documented redistributable assets. No silent copying of system fonts into Git. The first binary can accept local font paths. |
| Target Mac/display and performance limits | Target acceptance, not ordinary development smoke checks | Duncan/CDC; an unconfirmed development machine must be labelled as such. |
| OTH source/reference fixture | Musically authoritative graph/voice claims and Arc 02 acceptance | Duncan locates existing theory/reference work; CDC records provenance and maps one small example. Synthetic rendering can proceed independently. |
| OpenGL versus wgpu/Metal | Long-term Mac backend decision before CLAP integration | Initial spike uses the demonstrated OpenGL route. CDC proposes a focused follow-up only if source/measurement evidence warrants it; no second backend is commissioned here. |

Default workflow is Two-Contributor: Duncan is Operator, Sofie owns CDC design
and first-slice preparation, CC and later independent review contexts are
unassigned. Slice review uses `cdc-verification.md`; project acceptance requires
independent composition review and Duncan's visual/resource decision. Self-checks
are attested evidence. All [ledger](ledger.md) rows remain open.

## Completion and limits

The delivered application must preserve fixture identities and directed/parallel
connections, support predictable camera/selection/path exploration, remain quiet
when unchanged under the agreed measurements, and reproduce its visual examples
from pinned inputs. Arc 02 must include a sourced OTH example before claiming
musical correctness. If those sources remain unavailable, return the useful
synthetic explorer and an explicit blocker; do not close it as a validated OTH
implementation without an Operator-approved amendment.

The CLAP handoff records parent/view lifecycle, focus/scale/resizing, teardown,
multiple instances and note-output tests still required by
[OTH-001](../backlog/README.md#oth-001--clap-note-generator-integration).
Audio audition, editable clips, MCP integration and general theory infrastructure
remain separate backlog scope. The editor must be designed so later closing its
window need not terminate musical processing.

## Version history

- **v1.0 — 2026-12-09:** Dependent stub created from Duncan's requested sequence.
- **v1.1 — 2026-12-09:** Linked the proposed Project 01 research inputs.
- **v1.2 — 2026-12-09:** Duncan selected femtovg/baseview and requested detailed
  planning. Added design, first arc and prepared first slice. Refined the initial
  input gate: a sourced OTH fixture is required for musical claims and Arc 02,
  while synthetic canvas/navigation work can proceed first. Numerical targets
  follow baseline calibration; this changes sequencing, not final acceptance.
