# CC implementation packet — Project 02 / Arc 01 / Slice 01

**Prepared, not issued.** This file is for the next execution handoff, not an
instruction to start from the planning-only request. At dispatch CDC records the
active assignment and actual contexts in `slice-plan.md`. Preserve this prompt
once issued; corrections use new numbered iteration prompts.

## Outcome, source and scope

Deliver the first runnable `oth-visualiser`: an empty native window and a
vector/music-text reference plate, using Duncan's selected femtovg + baseview.
The user can inspect geometry, labels and scaling while we collect a quiet-shell
baseline. Return a reviewable candidate to CDC; do not claim target performance
or Bitwig compatibility.

Source is the current docs-only `main` of `music-comp/bitwig-oth`; the inspected
pre-planning baseline was `51db32d`. Read the exact baseline recorded in the
slice plan, inspect worktrees and dirty state, and confirm no unexpected Rust
source has appeared. Use branch `codex/oth-p02-a01-s01-reference-canvas` and a
suitable existing or newly authorized worktree. Never implement on `planning`.
Preserve LICENSE, AGENTS, existing README aspirations and unrelated user changes.
The slice plan lists permitted source files and evidence home.

## Required-reading manifest and intake

Resolve planning paths relative to this prompt; source paths relative to the
implementation checkout. The planning identity is the commit containing this
packet, qualified with any current dirty changes. Skill paths below are the
installed skill name plus relative path: use the session's skill catalogue to
resolve them on the executing machine. Missing required guidance is a concrete
input gap, not permission to invent replacements.

| Order | Category | Exact input and extent | Purpose |
| --- | --- | --- | --- |
| 1 | Required-full | This prompt, `slice-plan.md`, `ledger.md`; source `AGENTS.md` | Assignment, authority and acceptance. |
| 2 | Required-full | `../../design.md` | Binding module, event, failure and resource contracts. |
| 3 | Required-section | `../../project-plan.md`: Outcome and authority; Experiment and acceptance contract; Dependencies and held decisions. `../arc-plan.md`: Slice breakdown; Delivery and ownership. | Scope, dependency and acceptance boundaries. |
| 4 | Required-section | `../../../project01-rust-visualisation-research/artifacts/spike-handoff.md`: Visual and interaction review; Repeatable resource protocol. | Rubric and baseline method, without commissioning later host work. |
| 5 | Required-section | rust-guidelines `guides/12-project-structure.md`: PS-01, PS-02, PS-25; `guides/09-unsafe-ffi.md`: US-01 through US-03 | Testable application shape, lockfile and context safety. |
| 6 | Required-full | Pinned baseview `examples/render_femtovg/src/main.rs` and its Cargo.toml; pinned femtovg v0.26.0 Cargo.toml | Verified starting lifecycle and dependency APIs. URLs below. |
| 7 | Required-section | baseview at the same pin: WindowHandler/WindowContext definitions used; femtovg v0.26.0 `Canvas::set_size`, `add_font`, `fill_text` and Canvas Drop | Check call/ownership contracts before writing corresponding code. |
| 8 | Conditional | Any renderer/platform API implementation whose lifetime/error contract the recipe relies on | Load the complete relevant definitions before the dependent change; name them in the intake record. |
| 9 | Reference-only | Remaining Project 01 survey and backlog | Context, not extra implementation scope. |

Load required content fully, recover truncated reads in contiguous chunks, and
record revision/extent/conditional applicability plus a concise source-cited
contract readback in `artifacts/run-notes.md`. Existence, hashes and grep hits
alone do not establish a read. Reconcile conflicts before affected edits. Once
the packet is actually dispatched and intake is complete, execute the agreed
slice rather than returning only a reading receipt.

## Decisions and guideline application

| Authority | Applied decision | Implementation and proof |
| --- | --- | --- |
| Duncan's stack selection; project design | Binding: femtovg/baseview, initial OpenGL, standalone only. | Native release entrypoint and screenshots. No plugin exports or backend switch. |
| Rust PS-01 MUST, PS-02 SHOULD | One root package; thin binary and testable library/modules. | Cargo discovers targets; tests reach pure scene/argument logic. Avoid speculative multi-crate structure. |
| Rust PS-25 SHOULD | Commit lockfile; pin actual tested toolchain and features. | Clean-checkout locked build. Do not invent a verified MSRV. |
| Rust US-01/02/03 MUST | GUI/GL ownership and safety preconditions are explicit. | Scoped current-context handling, canvas destruction before context loss, unsafe-site comments and native reopen/error runs. No unsafe Send/Sync. |
| Project 01 measurement contract | No timer/redraw loop or per-frame logging introduced by measurement. | Inspect call sites; record quiet frame/event counts and external CPU/wakeup observations. |

Recommended mechanics follow below; private names and small parser helpers are
local discretion. Bindings are the documented modes, lifecycle/error rules and
observable results. An unbuildable dependency line or incompatible platform API
returns a specific blocker to CDC; do not silently change renderer/framework.
Numerical acceptance targets and target Mac confirmation remain with Duncan/CDC.

## Implementation spine

1. Add one `publish = false` Rust 2024 package with binary `oth-visualiser` and
   library modules named in the design. Start baseview at
   `a6fd6fffdad08ccdfa7a196adfafcaebc6f0c994`, feature `opengl`, and femtovg
   `=0.26.0` with `default-features = false`, `textlayout` enabled. Lock the
   actual resolution. Do not add wgpu, an async runtime or image codecs.
2. In `main.rs`, accept `--scene empty|plate` and repeatable `--font PATH` plus
   help. Plate requires at least one readable, valid font; empty does not.
   Report invalid modes/files with nonzero exit and an actionable error. No
   silently selected system font. Put process-wide standalone initialization
   only here; it must not leak into later reusable plugin editor code.
3. Adapt the pinned native example's `WindowSettings::new`, logical window
   sizing, GL config, `Window::create` and `run_until_closed` wiring. In the
   platform handler, create the OpenGl renderer/Canvas while the GL context is
   current. Use a scoped guard and explicit canvas ownership (for example,
   `Option<Canvas<OpenGl>>`) so fallible setup, draw and teardown release resources
   in the correct context. Do not blindly copy the example's field drop order.
4. Build the plate as deterministic renderer-independent scene data: labelled
   lines/curves at several stroke widths, crossing/parallel arrows, circles,
   clipping boundary, and the handoff's accidentals/long-label specimens. Keep
   known reference coordinates for resize/scale checks. Load font resources
   once, using `Canvas::add_font`; draw via textlayout `fill_text`. Record the
   ordered local font inputs and unresolved glyphs. No font file enters Git
   without reviewed redistribution terms.
5. On draw, make current, clear, apply the documented logical-to-physical
   mapping, submit the chosen scene, flush and swap, then release current state.
   On resize/backing change, update framebuffer and Canvas size/DPI exactly once
   per relevant change; avoid double scaling input or text. Offer zoom presets
   0.5×/1×/2×/4× and reset using documented keys. Invalid/non-finite scale input
   must preserve the last valid state. Skip zero-sized framebuffer drawing
   without a retry loop; restoration requests one valid-size redraw.
6. Request redraw for state changes and required window exposure/resize only.
   Do not request another frame at the end of every draw. Keep counters and CPU
   preparation samples in memory; print summaries at an explicit action or exit.
   Unrecoverable draw errors are reported once and close the view without a
   busy retry loop. Keep all graphics on its owning GUI thread.
7. Add the run guide, source README link and tests below. Follow the baseline
   protocol for real runs, recording the actual development/target distinction.
   No application, font, GL or benchmark success has been witnessed by this
   prompt's author; produce the evidence rather than inheriting a claim.

This is an uncompiled recipe. Upstream reference:

- [Native example and manifest](https://github.com/RustAudio/baseview/tree/a6fd6fffdad08ccdfa7a196adfafcaebc6f0c994/examples/render_femtovg)
- [WindowContext](https://github.com/RustAudio/baseview/blob/a6fd6fffdad08ccdfa7a196adfafcaebc6f0c994/src/context.rs)
- [femtovg 0.26.0 source](https://github.com/femtovg/femtovg/blob/v0.26.0/src/lib.rs)

## Acceptance checks and their limits

- Run `cargo fmt --check`, `cargo check --locked --all-targets`,
  `cargo test --locked --all-targets` and
  `cargo clippy --locked --all-targets -- -D warnings`, then a locked release
  build. Tests cover valid/invalid mode and font inputs, positive scale values,
  zero/negative/NaN/infinity rejection and unchanged state after rejection.
  At zero translation, logical point (10,20) at 2× zoom is (20,40); at backing
  scale 2 it is physical (40,80). Resize alone must not scale it again;
  repeatability alone cannot detect a consistently wrong scale mapping.
- In a native GUI session, open both modes, inspect the plate, change zoom and
  resize/backing scale where available. Record glyph coverage and Duncan's actual
  disposition. Check missing/unreadable/invalid fonts before successful startup,
  and three close/reopen process cycles without crashes or continuing redraw.
- Collect quiet empty/plate baselines using the handoff's release-build protocol,
  frame/event counts and metadata. Distinguish application requests from OS
  exposure. No target CPU threshold has been agreed: report observations without
  claiming resource acceptance. If the GUI or counters are unavailable, name
  those checks as pending; a build/unit-test pass cannot replace them.

## Return and stop conditions

On actual execution return, update ledger evidence as attested and write the
slice closing report with the source SHA, exact changed files, commands/exits,
native captures/metrics, row-by-row disposition and arc handoff. Preserve failed
runs, uncertainty and the intake record. The independently performed review will
later create `cdc-verification.md`; don't write your own acceptance verdict.

Commit only the slice plan's explicit source allowlist and actual evidence paths;
inspect staged files and preserve unrelated changes. Include both AGENTS commit
trailers. No push, merge, release, backend migration, formal OTH model or later
slice execution is authorized by this packet. At an unresolved dependency,
failure of the bounded scope or need for a new investigation, stop affected work,
report the observed blocker and proposed next decision to CDC/Operator. Do not
turn a missing input into an unapproved survey or promise it will be fixed later.
