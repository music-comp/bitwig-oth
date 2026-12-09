# OTH/Bitwig backlog

Candidates retained from Duncan and Sofie's 8–9 December 2026 discussion and
the two winter-project handoffs. All entries are **candidate / not started**.
Their order is not approval or a release commitment. Promote an item into an
owned project/arc/slice only when its required input and practical scope are
clear; record the destination here so the backlog does not become a second plan.

## OTH-001 — CLAP note-generator integration

**Entry:** accepted, measured Project 02 visualiser and Duncan's visual verdict.
Investigate the best Rust CLAP support for a track-based OTH note generator
with its own graph editor. Begin with a minimal host witness: editor
open/close/resize, downstream note routing, audition with reliable note-offs,
transport changes and state round trips. Check framework/windowing compatibility
with the selected renderer and editor-closed performance. Expect a normal
plug-in editor window; bespoke graphics inside Bitwig's device strip are not
promised. This is the third stage Duncan explicitly placed after the spike.

## OTH-002 — Formal OTH model and reusable core

**Entry:** located theory notes/reference implementations and a real consumer.
Define the finite neighbourhood, valid operations, equivalences, voice mappings
and costs from OTH itself. Adapt a small pure interface for this application;
coordinate broader library work with its own repository. Compare examples and
mathematical invariants with the existing Rust reference where appropriate.
Shared Lykn/JS/Rust implementations are a possible direction, not an assumed
compiler capability or a prerequisite to renderer research.

## OTH-003 — Persistent and reusable transformation paths

**Entry:** a sourced model and the spike's actual path interactions.
Separate harmonic state, transition, concrete voicing and performance timing.
Retain exact operations/voice mappings so two journeys to the same displayed
state remain distinguishable. Investigate branching, replay, compatible
concatenation and supported reversal/inversion. Version interchange data,
theory/tuning identifiers and migrations; then integrate with plug-in state.
Do not infer invertibility or nontrivial holonomy from an arbitrary graph loop.

## OTH-004 — Musical performance and expressive note output

**Entry:** minimal CLAP host witness and a defined musical example.
Develop path playback, trigger-driven advancement, audition/hold/panic,
transport sync and expression/tuning preservation. Test sample offsets,
overlap, seeks, loops, bypass and reliable cleanup. Separate worker/editor
search, layout and serialization from bounded real-time event delivery.
Retain exact/rational musical time where the model needs it and report losses
when lowering to host representations. Optional musical parameter trajectories
should arise from OTH use cases, not a general modulation-framework expansion.

## OTH-005 — Materialise paths as editable Bitwig clips

**Entry:** stable path data and verified note/clip operations for the target API.
Provide an OTH-specific companion through Lykn controller integration, or use
an existing bridge. Preserve target identity, timing, voicing and expressions;
verify readback and available undo behaviour. General controller bindings,
Lykn packaging and host probes belong in `lykn-patch/bitwig`; this repository
owns their OTH application. A live CLAP note stream is not itself a persistent
clip, and CLAP is not assumed to expose project editing.

## OTH-006 — Existing theory/MCP tools as collaborators

**Entry:** usable, stable OTH query/path operations and the actual server source.
Expose harmonic neighbourhoods, path comparisons and validation through the
existing Rust music-theory MCP infrastructure when useful. Later consider
explicit audition/clip operations through a suitable bridge. Preserve the
existing server; no model or network request belongs on an audio callback.

## OTH-007 — Browser companion and executable book examples

**Entry:** a stable mathematical example and an identified book/application home.
Reuse model/path data for an audible browser explorer and examples in the OTH,
Lykn and programmable-music books. Keep book prose and a broader browser app
in their owning repositories; this repository can supply versioned native/Bitwig
examples. Avoid manually maintaining divergent copies of the same example.
This is an optional consumer of the work, not a requirement to choose a web UI
for the native plug-in.

## OTH-008 — Portability, inclusive interaction and distribution

**Entry:** usable macOS spike/plug-in and an explicitly scoped target matrix.
Investigate Windows/Linux windowing and embedding, HiDPI, keyboard/focus,
non-colour state cues, text/music-symbol rendering and reduced motion.
Carry relevant visual checks into the initial spike rather than deferring all
usability work here. Later address packaging, signing, dependency notices,
installation, recovery and reproducible releases. No cross-platform or
accessibility conformance claim follows merely from a toolkit's support list.

## Scope boundary

This repository owns OTH's Rust visualiser and eventual Bitwig product. It does
not take ownership of the Lykn compiler, all of the music-theory library,
generic Bitwig controller tooling, the existing MCP server or whole books.
Use explicit cross-repository dependencies when an application increment needs
them. Foundational graphics research and the standalone spike already belong
to Projects 01 and 02 and should not be duplicated in this backlog.
