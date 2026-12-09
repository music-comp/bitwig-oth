# bitwig-oth

**Bitwig support for Open Tone Harmony — a quartal/quintal music system.**

We want to make harmonic exploration something you can see, hear and play.
Start with a chord, discover its neighbours, listen to the possible movements,
and follow a path through Open Tone Harmony. Keep the path, including how each
voice moved, so that an exploration can become part of a composition.

The long-term aim is an **interactive, track-based note generator with a graph
editor**, available as a Rust CLAP plug-in in Bitwig Studio. It would generate
notes for an instrument further down the device chain, with its own editor for
exploring harmonic relationships.

This is an aspiration. The repository is at the research and planning stage:
we have selected femtovg + baseview for the spike, with no implemented visualiser,
measured performance result or loadable plug-in yet.

## A musical map you can explore

The visualiser we have in mind is inspired by the navigability of the Tonnetz,
with Open Tone Harmony's own quartal/quintal structures and transformations.
Its mathematical definitions will come from the existing OTH work.

We imagine a local view centred on the current harmonic state. Neighbours show
possible next steps; labelled connections explain the transformations and voice
movements involved. You could audition a destination, commit the movement,
step back, branch, and save an entire route for later use.

The drawing would be a view of the underlying graph. Adjacency, direction,
transformation identity and concrete voicing need to remain explicit. Distances
on screen would only claim musical meaning when the model and projection
justify it. A two-dimensional view need not pretend to be the whole space.

## Begin with a small, efficient visualiser

The immediate work has three stages:

1. **Research Rust visualisation.** Compare minimal rendering approaches and
   suitable UI libraries for clear geometry, excellent text, interaction and
   low resource use. We have selected femtovg + baseview for the spike, with
   alternatives and limits recorded in the research.
2. **Build and iterate on a standalone spike.** Use the research result to
   explore an OTH connected-graph visualiser: stable neighbourhoods, readable
   labels, selection, navigation and an inspectable path. Refine it with visual
   feedback and measured performance.
3. **Investigate CLAP integration.** Once the visualiser is useful and its
   resource cost is acceptable, find the best way to host it as a Bitwig
   note-generating plug-in. Test editor embedding, note output, transport and
   saved state in the host before expanding the product.

We want an editor that leaves room for the music. Efficiency includes quiet
idle behaviour, bounded redraws and allocations, responsive interaction, and
reasonable GPU and memory use. A low CPU number obtained by moving excessive
work onto the GPU would not settle the question. Measurements will identify
their hardware, workload and build configuration; numerical targets remain to
be agreed during research.

Visual quality matters just as much: musical symbols and labels should remain
legible at different scales, edges should communicate real relationships, and
navigation should preserve a sense of place. Motion should earn its cost.

## Where we hope to take it

- Audition and perform harmonic paths through a chosen Bitwig instrument.
- Preserve transformations, voice mappings, voicings and musical timing in
  reusable paths, including branches and alternative journeys.
- Save the musical state with a project or preset and exchange it through a
  versioned format independent of the plug-in shell.
- Reuse existing music-theory work through a pure model separated from
  rendering, interaction and host integration.
- Materialise a chosen path as editable clips through a controller companion,
  where Bitwig's API permits it.
- Connect selected capabilities to the existing music-theory MCP tooling and
  develop executable musical examples alongside the OTH and Lykn books.

These are directions for later work, not a promise that they all belong in the
first implementation. A CLAP note generator and a controller integration serve
different purposes: live events in the device chain and persistent DAW edits.
They may share musical data without sharing a host interface.

## Planning and development

Planning lives on the separate, orphan **`planning`** branch. Its local worktree
is `.worktrees/planning`; its `README.md` indexes the projects and backlog.
From an existing checkout, `git show planning:README.md` opens that index without
switching the source worktree.

The links below target files on the `planning` branch; the same records are
available in the local planning worktree.

| Research and planning | Records |
| --- | --- |
| Planning overview and conventions | [Planning index](https://github.com/music-comp/bitwig-oth/blob/planning/README.md) · [Repository guidance](AGENTS.md) |
| Project 01: Rust visualisation research | [Research plan](https://github.com/music-comp/bitwig-oth/blob/planning/project01-rust-visualisation-research/project-plan.md) · [Acceptance ledger](https://github.com/music-comp/bitwig-oth/blob/planning/project01-rust-visualisation-research/ledger.md) |
| Project 01: source-review results | [Library comparison and recommendation](https://github.com/music-comp/bitwig-oth/blob/planning/project01-rust-visualisation-research/artifacts/library-research.md) · [Spike workloads and evaluation contract](https://github.com/music-comp/bitwig-oth/blob/planning/project01-rust-visualisation-research/artifacts/spike-handoff.md) |
| Project 02: OTH visualiser spike | [Project plan](https://github.com/music-comp/bitwig-oth/blob/planning/project02-oth-visualiser-spike/project-plan.md) · [Design](https://github.com/music-comp/bitwig-oth/blob/planning/project02-oth-visualiser-spike/design.md) · [Acceptance ledger](https://github.com/music-comp/bitwig-oth/blob/planning/project02-oth-visualiser-spike/ledger.md) |
| Project 02: first implementation arc | [Navigable graph plan](https://github.com/music-comp/bitwig-oth/blob/planning/project02-oth-visualiser-spike/arc01-navigable-graph/arc-plan.md) · [Reference canvas slice](https://github.com/music-comp/bitwig-oth/blob/planning/project02-oth-visualiser-spike/arc01-navigable-graph/slice01-reference-canvas/slice-plan.md) · [Prepared CC packet](https://github.com/music-comp/bitwig-oth/blob/planning/project02-oth-visualiser-spike/arc01-navigable-graph/slice01-reference-canvas/cc-prompt.md) |
| Later OTH/Bitwig work | [Backlog and entry conditions](https://github.com/music-comp/bitwig-oth/blob/planning/backlog/README.md) |

We have chosen **femtovg + baseview** for Project 02. Its first arc progresses
from a native vector/music-text reference canvas to graph navigation and a
path/voice inspector. The detailed plan includes visual review, event-driven
redraw and repeatable resource measurements. The first implementation packet is
prepared; execution has not started. Low CPU use and Bitwig embedding remain
claims to test. egui is retained as a contingency if controls become too costly.

There are no build or installation instructions yet. They will arrive with the
first runnable experiment. The initial target is Duncan's macOS/Bitwig setup;
portability and host constraints are part of the research, not verified support.

## Licence

[Apache License 2.0](LICENSE).
