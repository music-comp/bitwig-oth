# bitwig-oth planning

Plans for [Bitwig support for Open Tone Harmony](https://github.com/music-comp/bitwig-oth).
This is the orphan `planning` branch; implementation and public product
documentation live on the source branch. Never merge this branch into source.

## Current sequence

| Project | Status | Result | Dependency |
| --- | --- | --- | --- |
| [Project 01](project01-rust-visualisation-research/project-plan.md) | Active; stack selected | femtovg/baseview selected by Duncan; independent review and measurements pending | OTH visual use cases and target environment to calibrate |
| [Project 02](project02-oth-visualiser-spike/project-plan.md) | Detailed; execution not started | Standalone canvas, graph navigation, path inspector and measured visual/resource acceptance | Selected stack; target/OTH inputs at their applicable gates |

[The backlog](backlog/README.md) retains the later CLAP integration and other
OTH/Bitwig work. It is a set of candidates, not authorization to implement them.
The order follows Duncan's 2026-12-09 request: research, visualiser spike, then
CLAP integration once the visual result and resource use are satisfactory.

## How to enter

Read [AGENTS.md](AGENTS.md), the relevant project plan and its sibling ledger.
Both project ledgers are open. Duncan selected femtovg/baseview for the spike;
no measured or accepted graphics implementation is claimed.

- [Library comparison, recommendation and pinned sources](project01-rust-visualisation-research/artifacts/library-research.md)
- [Project 02 workloads, visual rubric and measurement contract](project01-rust-visualisation-research/artifacts/spike-handoff.md)
- [Project 02 design](project02-oth-visualiser-spike/design.md) and [Arc 01 plan](project02-oth-visualiser-spike/arc01-navigable-graph/arc-plan.md)
- [Prepared first slice](project02-oth-visualiser-spike/arc01-navigable-graph/slice01-reference-canvas/slice-plan.md) and [CC packet](project02-oth-visualiser-spike/arc01-navigable-graph/slice01-reference-canvas/cc-prompt.md) (not dispatched)

Project 02's first arc and complete first-slice open set are prepared. No CC
execution is dispatched, and no benchmark, running spike, plug-in or independent
acceptance is claimed. Use the default Two-Contributor Workflow for future
execution unless Duncan selects another arrangement. Self-checks remain attested.

## Record conventions

The canonical home is `.worktrees/planning` on orphan branch `planning`.
Projects use `projectNN-<slug>/project-plan.md` and `ledger.md`. When opened,
arcs and slices use the framework's corresponding plans and ledgers; issued
slice prompts and subsequent iterations are preserved. Supporting evidence
defaults to the producing slice's `artifacts/` directory.

Project identifiers are stable; their numbers do not imply release numbers.
Dependencies are recorded explicitly in each plan. Close a unit only after
its actual criteria, independent verification and applicable Operator decisions
have been satisfied. Record amendments and findings in the owning plan and
ledger rather than silently changing the acceptance standard.

## Context and provenance

The initial plans synthesize Duncan's 8–9 December 2026 discussion with Sofie
and his 9 December repository-setup request. The user-supplied voice-chat notes
were `lykn-bitwig-winter-project.md` and
`lykn-bitwig-winter-project-addendum.md`. They are brainstorming inputs, not
executed assignments or formal definitions of OTH. Relevant ideas are retained
in the project plans and backlog; the original documents have not been edited
or copied into this repository.

The [Bitwig working reference](https://github.com/lykn-patch/bitwig/blob/72d043be61817db0099faa7ea92d7d7fff5635bb/docs/skills/bitwig/SKILL.md)
is a separate repository. This project consumes its host guidance and avoids
duplicating general Bitwig/Lykn integration work. The earlier engine experiment
reported GraalJS/ECMAScript 2024 in the 6.1.10 installer under reconstructed
settings; it was not an in-Bitwig controller or CLAP host witness.

## Bootstrap record

2026-12-09: Duncan authorized the canonical planning branch/worktree, Project
01 research plan, Project 02 follow-on stub, relevant backlog and aspirational
source README. Sofie (Codex) authored the bootstrap as CDC. Duncan is Operator;
no CC or independent reviewer has been assigned. The source baseline before
bootstrap was `54b7fd10e956ddfa7fb32ac652b3193b03f83b35` (licence only).
The root `LICENSE` records the existing Apache-2.0 licence for this branch too.
