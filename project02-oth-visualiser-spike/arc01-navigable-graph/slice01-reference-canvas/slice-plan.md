# Slice 01 — Native reference canvas

**Status:** prepared, not dispatched. **Current assignment:** none.

## Goal and authority

Give Duncan a small standalone window for judging vector geometry/music text
and comparing a quiet empty shell with a rendered reference plate. This is a
planned implementation increment. The current request authorizes preparing and
publishing the plan; CC execution awaits Duncan's instruction to start.

The prepared [cc-prompt.md](cc-prompt.md) names the implementation recipe and
checks. It is not an issued assignment yet. On dispatch, record the execution
scope, actual CC/reviewer contexts and any agreed investigation/measurement limit.
Use the default Two-Contributor Workflow; no role/model or Autonomous Mode is
implicitly selected. Sofie prepared this slice as CDC.

## Baseline and permitted source scope

Repository: `music-comp/bitwig-oth`; prepared source baseline
`5189fd21b1903b33ae583833201123c4acb04a5e` (the docs-only main published with this packet). It contains only README,
AGENTS, LICENSE and ignore rules, with no Rust implementation or test harness.
Recheck the exact current main SHA before execution. Use the proposed branch
`codex/oth-p02-a01-s01-reference-canvas` and the repository's worktree convention;
inspect existing worktrees before creating anything.

Permitted files: `Cargo.toml`, `Cargo.lock`, `rust-toolchain.toml`, `src/main.rs`,
`src/lib.rs`, `src/app.rs`, `src/platform.rs`, `src/render.rs`, `src/scene.rs`,
meaningful tests under `tests/` or relevant modules, `docs/visualiser-spike.md`,
and the source README. New font assets need documented redistribution authority
before entering the allowlist; default to explicit local font paths. Keep LICENSE,
AGENTS and unrelated work unchanged. No plugin export, audio or network code.

## In and out

In: empty/plate modes, explicit font input, reference curves/arrowheads/music
labels, fixed zoom presets, resize/backing scale, event-driven redraw, clean
startup/teardown and in-memory frame/timing summaries. Provide a clear error
for absent/invalid font input rather than a blank successful window.

Out: graph fixtures/solver, path editing, force layout, sound/audition, CLAP,
wgpu backend, egui controls, cross-platform support claims, an automatic benchmark
framework and performance success thresholds. Plain key commands suffice for
plate zoom/reset; implementation documents the keys it chooses.

## Verification and exit

Follow the [slice ledger](ledger.md) and prompt. Native acceptance needs a real
GUI session: visibly inspect text/curves, change scale/size and reopen the process.
Record GUI-unavailable checks as pending. Unit tests cannot stand in for them.
Capture quiet empty/plate development baselines using the handoff protocol;
hardware acceptance and numerical limits are not inferred from these runs.

The slice returns a reviewable candidate source commit, executable instructions,
font requirements and evidence. CDC reviews it independently before acceptance
and integration. Duncan's visual review is attributed explicitly. No automatic
push, merge, release or next-slice execution follows a candidate return.

## Artifacts and author readiness

Durable run notes, capture/metric files and input provenance belong under this
slice's `artifacts/`, created only when there is evidence to store. Record intake
coverage and contract readback in the run notes, rather than another planning
tree. Temporary downloads/builds stay in ignored `target/`. Write close-set
documents only on actual return/review.

Author inspection: source tree and status checked; pinned baseview native
`render_femtovg` main/manifest and WindowHandler/context API inspected; femtovg
v0.26.0 manifest and font/text APIs inspected. The recipe and safety/resource
decisions are in the prompt and design. No example was compiled by the author.
Required native/lockfile checks remain execution evidence, not readiness claims.

## Assignment history

- 2026-12-09: `cc-prompt.md` prepared by CDC, not issued. No CC assigned.

## Version history

- **v1.0 — 2026-12-09:** First complete open set prepared for future handoff.
