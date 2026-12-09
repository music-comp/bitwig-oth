# Slice 01 ledger

Status: open; implementation not started. Author-returned evidence is attested;
independent review and Duncan's visual verdict must be attributed separately.

| ID | Criterion | Verify | Significance | Origin | Status | Evidence | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| S01-01 | The locked source builds and the documented entrypoint opens empty and plate modes. | Run locked release build and both documented modes from candidate SHA with identified fonts/toolchain. | correctness-grade | Runnable delivery | open | — | No Cargo files yet. |
| S01-02 | The plate shows readable music text and vector reference geometry at controlled zoom/backing scales. | Capture the named plate; exercise zoom and resize; Duncan records an actual visual disposition. | correctness-grade | Visual purpose | open | — | Missing glyphs must be visible/reported. |
| S01-03 | Unchanged content does not schedule an application-owned redraw loop or polling timer. | Inspect scheduling and collect quiet empty/plate frame counts with event causes and CPU/wakeup observations. | serious | Idle goal | open | — | OS exposure callbacks distinguished; no numeric low-CPU verdict. |
| S01-04 | Font/setup/render errors and repeated start/close preserve safe GUI/GL ownership. | Test absent/unreadable/invalid fonts; inspect initialization/Drop paths; run resize and three process reopen cycles. | correctness-grade | Lifecycle and failure | open | — | Correct context current during GPU destruction; no unsafe Send/Sync. |
| S01-05 | Deterministic scene controls and scale/input conversion reject plausible mistakes. | Test positive scales, invalid/non-finite inputs and documented mode parsing; observe reference points after resize. | correctness-grade | Interaction groundwork | open | — | Verify expected values, not duplicate calls to implementation. |
| S01-06 | Documentation, licences and evidence make the candidate reconstructible. | Follow guide from clean checkout; inspect lock/toolchain/features, font provenance, capture metadata and raw baseline observations. | correctness-grade | Reproducibility | open | — | Unavailable counters are unknown. |
| S01-07 | The candidate satisfies static checks and returns all rows/limits for independent review. | Run fmt, locked check/test/clippy and native checks; reconcile source files, row evidence and arc handoff. | correctness-grade | Review contract | open | — | No close/verification record pre-created. |
