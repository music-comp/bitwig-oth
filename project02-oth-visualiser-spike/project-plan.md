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

## Status and purpose

This is the follow-on stub requested by Duncan on 2026-12-09. No spike has
started. Develop its detailed design and first arc/slice from the accepted
[Project 01 selection and handoff](../project01-rust-visualisation-research/project-plan.md).
Do not select a library or pre-design its implementation in this stub.

The intended result is a standalone Rust connected-graph visualiser that we
can iterate on together: convincing enough visually and inexpensive enough
computationally to justify investigating a native Bitwig plug-in editor next.

Project 01's first source pass now provides a [proposed stack decision](../project01-rust-visualisation-research/artifacts/library-research.md)
and [concrete spike inputs](../project01-rust-visualisation-research/artifacts/spike-handoff.md).
They remain reviewable proposals. Their existence does not satisfy this stub's
acceptance/entry gates or open implementation.

## Entry and authority

Required inputs are a first-choice stack/fallback, stated limitations,
representative workloads, a visual rubric and a measurement/calibration method.
It is the accepted handoff that matters, not every conceivable research topic
being closed. Before execution, identify the target hardware and OTH reference
fixture, agree numerical performance targets and a bounded experimental scope,
and write the first arc/slice's complete open set.

The current authorization is to create this stub. It does not authorize
prototype code, CLAP integration or migration of the theory library. Default
future workflow is Two-Contributor: Duncan as Operator, CDC to detail the plan
with him, CC/reviewer contexts unassigned. Self-checks do not establish
independent acceptance. Use the framework's per-scale review records when work
is actually executed; none has been created for a hypothetical result.

## Proposed capability boundaries

- Keep model, layout, rendering, interaction and platform shell separable.
- Support a local neighbourhood with stable IDs, labelled/directed and, where
  the model requires them, parallel edges; inspect concrete voice movements.
- Explore selection, pan/zoom, recentering and a path/breadcrumb display, with
  keyboard access and important states distinguishable without colour alone.
- Use a sourced OTH fixture for musical claims. Synthetic fixtures may stress
  the renderer, clearly labelled; no theory definition follows from a drawing.
- Preserve adjacency and transformation identity as data. Treat a 2D layout as
  a projection; do not imply an unverified musical metric or dimension.
- Iterate from reproducible examples and actual visual feedback. Measure
  layout separately from redraw and idle/interaction resource cost.

Audio audition is a useful possible increment, to be scoped when this project
is detailed. It is not a prerequisite to testing the renderer and must not
silently turn this spike into the later CLAP note generator.

## Provisional roadmap

| Arc | Result | Dependencies |
| --- | --- | --- |
| arc01-navigable-graph | A reproducible standalone visual experiment for inspecting and navigating one bounded neighbourhood and its path. | Accepted research handoff, sourced fixture and detailed slice design |
| arc02-visual-and-resource-acceptance | Iterated visual behaviour and measured idle/interaction costs, with an explicit accept/reject/continue decision and plug-in handoff. | The runnable experiment and predeclared measurement/visual criteria |

This is a shape to revisit after Project 01, not an issued implementation
breakdown. No arc/slice directories or prompts are open. Durable evidence will
use each producing slice's `artifacts/`; runnable code/examples will live on
the source branch under paths chosen during design, not on `planning`.

## Intended definition of done

The [ledger](ledger.md) captures the provisional acceptance obligations. The
spike should be runnable from its source revision, preserve the fixture's graph
semantics, meet the agreed visual and resource criteria, and leave a bounded
handoff identifying what still needs to be tested inside a plug-in host.
Record Duncan's visual verdict separately from author checks and numerical
measurements. If it misses a target, preserve the result and amend the next
experiment openly; do not redefine "low CPU" after seeing the measurements.

CLAP integration follows only after we have a visual result we like and
acceptable measured resource use. Its host windowing, timing, note routing and
state tests remain [OTH-001](../backlog/README.md#oth-001--clap-note-generator-integration).

## Version history

- **v1.0 — 2026-12-09:** Dependent stub created from Duncan's requested
  sequence. Library, implementation, concrete slice design and performance
  thresholds deliberately await Project 01.

- **v1.1 — 2026-12-09:** Linked Project 01's proposed research inputs without
  advancing this project or issuing implementation work.
