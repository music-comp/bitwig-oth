# bitwig-oth

This repository develops Bitwig support for Open Tone Harmony (OTH), a
quartal/quintal music system. The current assignment establishes research plans
and project documentation; there is no implemented graphics stack or plug-in.

## Planning and source ownership

Duncan explicitly requested the collaboration framework's canonical layout on
2026-12-09. Planning lives on orphan branch `planning`, worktree
`.worktrees/planning`, under `projectNN-<slug>/`. Each opened project, arc and
slice has its own plan and `ledger.md`. Durable slice evidence defaults to the
owning slice's `artifacts/` directory. Do not merge planning into source.

The source checkout holds deliverable code, user documentation and examples;
`README.md` here describes the product aspiration. The planning worktree's
`README.md` is its index. Consult that index before creating more projects.
Preserve source/planning separation when using paths from this file in either
worktree. Do not create close reports or verification verdicts before that work
has actually occurred.

Initial projects:

- `project01-rust-visualisation-research`: research a first-choice Rust
  visualisation stack and define the experiment needed to test it.
- `project02-oth-visualiser-spike`: dependent stub; detail it from the accepted
  research result, then iterate on the standalone visualiser.

Later CLAP integration and other scoped ideas live in planning's
`backlog/README.md`. No research execution, prototype implementation, library
selection or release is established by the existence of these plans.

## Working guidance

Use the installed collaboration-framework and its project-management wayfinder
for planning, work-verification for ledgers, and scientific-methods when
designing or interpreting comparisons. Load rust-guidelines for Rust work and
visual-design-system for visual and interaction decisions.

For Bitwig host work, use the repository-local Bitwig skill in the separate
`lykn-patch/bitwig` repository (`docs/skills/bitwig/SKILL.md`). Its checkout is
`../../lykn/bitwig` relative to this repository's source root in Duncan's local
layout. This is an external reference, not an installed dependency; locate it
explicitly on other machines. Verify the running Bitwig/API version and consult
version-matched official sources for consequential host claims.

Keep OTH's mathematical model independent of layout and rendering. Get its
definitions and valid transformations from the existing theory and reference
implementations. A synthetic graph is acceptable for renderer tests when
labelled as such; it is not evidence of an OTH implementation. Do not presume
that an arbitrary cost is a metric or that a 2D projection preserves it.

Keep graph search, layout, file I/O and allocation away from future real-time
processing callbacks. A native CLAP shell is an intended direction, not proof
that a chosen GUI library can be embedded in Bitwig.

Inspect worktrees, status and existing changes before writing. Keep generated
outputs and downloaded references under ignored `target/`. Preserve the
existing licence; check dependency licence compatibility when selecting a
stack. Do not push, publish or release without authorization.

Assistant-authored commits include both trailers:

```text
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Billo AI <ai-engineering@billo.systems>
```
