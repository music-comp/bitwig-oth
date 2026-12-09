# Arc 01 — Navigable graph

**Status:** planned; first slice prepared, not dispatched.

## Capability and boundaries

Compose a native femtovg/baseview application that can display a bounded graph,
preserve its identities and explore an exact sequence of transformations. Deliver
three usable increments with their own run instructions and visual/resource checks.
The first result is a typography/vector reference scene; it must be useful before
the graph controls exist.

Inputs: Duncan's selected stack and the Project 01 comparison/handoff, the
[project design](../design.md), and a documentation-only source baseline. The
canvas and synthetic graph do not depend on the full OTH library. A sourced
musical fixture remains a load-bearing input to Arc 02's musical acceptance.

## Slice breakdown

| Slice | Runnable increment | What it enables and verifies |
| --- | --- | --- |
| [slice01-reference-canvas](slice01-reference-canvas/slice-plan.md) | Empty native shell and vector/music-text reference plate; controlled scale, resize and in-memory frame counts. | Freeze a build, inspect appearance and calibrate idle behaviour without graph/layout cost. First complete open set is prepared. |
| slice02-graph-navigation | Versioned Local/Dense/Stress synthetic fixtures, directed/parallel curves, pointer selection, camera pan/zoom and keyboard focus/navigation. | Inspect graph readability and hit testing with fixed layouts; prove graph identity, camera inversion and redraw behaviour. Detail after slice 01 review. |
| slice03-path-and-inspector | Exact edge selection, append/back, recenter and path/voice inspector with deterministic action replay. | Preserve transformation identity and spatial orientation through exploration; distinguish rendering from layout/state cost. Detail after slice 02 review. |

Each slice includes its error/lifecycle checks, representative visual capture,
source-reproducible entrypoint and incremental resource observations. No detached
"test everything later" slice. Split further if font/lifecycle or interaction
work exceeds a context with review/repair headroom; retain obligations and record
the change before dispatch.

## Delivery and ownership

Source: root Cargo application, `src/`, `fixtures/`, `docs/visualiser-spike.md`
and linked README. Each slice begins from the accepted source result of its
predecessor, on its own `codex/` branch/worktree when execution is authorized.
The first proposed branch is `codex/oth-p02-a01-s01-reference-canvas`; no source
worktree is created by this planning pass. Source baseline before this pass is
`51db32d`; the current docs-only descendant is the normal starting point after
publication. Inspect drift and preserve LICENSE and aspirational README content.

CDC owns integration of accepted candidates into main with the Operator; CC's
candidate commit is not an integrated or published result. Routine local
commits are scoped to the slice allowlist and carry the repository's trailers.
The present push authorization covers the research/planning/README documents,
not later implementation commits or releases.

Use Two-Contributor review: CC implements; CDC independently verifies. Duncan
provides the visual verdict and accepts target limits. Every ledger row starts
open. Durable evidence belongs to the producing slice's `artifacts/`; no
closing/verification reports exist until real execution/review supplies them.

## Composition check and next arc

Run the final entrypoint from the accepted source SHA. Load a named fixture,
select one of two parallel edges, append it, recenter twice, then step back.
The path must retain the exact edge identity and voice mapping while surviving
nodes keep IDs. Compare inspected state to fixture data, not to screen proximity.
Repeat with pointer and keyboard; then verify the static view does not schedule
its own next frame and that teardown releases resources on the proper thread.

The arc hands Arc 02 a pinned application, fixture/action traces, per-slice
visual feedback, initial measurements and known defects. The higher-scale
composition review must check the usable whole, not merely count closed slices.
No "low CPU" or OTH correctness claim follows from the synthetic run alone.

## Version history

- **v1.0 — 2026-12-09:** Prepared from Duncan's selected stack; no execution.
