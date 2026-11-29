# 2026-11-29 ~12:47-13:21 UTC — 3-hourly check: evolve batch + AGENTS.md archival

## Context

Daily tick already handled at the dedicated 00:20 UTC slot and by five prior
3-hourly checks' own evolve batches today (`live_state.json`'s `updated`
timestamp at session start was `2026-11-29T10:14:39+00:00`, matching
`runs/2026-11-29-1017-evolve-batch-v3.md`). `review-hard-calls` showed 0
pending (6 reviewed so far, unchanged). Reviewed open "Next steps" items:
items 2/5/6/13 are all owner-gated or parked with no new evidence since the
last check; nothing new to open on any structural item.

## Evolve batch

Ran 15 more real `evolve` generations against the live v3 (1d) champion,
backgrounded via the harness's own `run_in_background` option directly on
the `evolve` command (no `nohup`/`&`), per item 9's standing rule. No
promotion: fold-aggregate fitness held flat at 0.817 across all 15
generations (946 trades, 36% win, 1% stops, 4 halts, unchanged). Best-of-
generation fold-fitness ranged roughly 0.901-2.859, never clearing the
promotion-margin bar. Cumulative candidates tried against v3 rose
142811 → 143016 (per `researcher_memory.tested`), stagnation/boldness
counter 10366 → 10380.

Verified before committing:
- `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`.
- Top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical).
- `lineage` length unchanged at 202 (bounded ring buffer, no new promotion
  attempt recorded).
- `tools/edit_bundle_module.py sync --check` clean.
- `holdout-pressure` re-checked post-batch — margin rose slightly
  (7.931 → 7.934), draw count 2599 → 2615 (new sealed-holdout draws from
  this batch's fold-aggregate-gate-clearing candidates, all correctly
  rejected), same slow-rise pattern already tracked under item 13, nothing
  new.
- Dashboard rebuilt with `EVO_STATE` set (`index.html` 19.3 KB, shows
  143016 challenger idea(s) tried).

Genome still v3 (1d) live, untouched.

## AGENTS.md archival

`AGENTS.md` size at 253,920 bytes after the evolve batch — within the
margin range every prior rotation in this index has used to trigger one.
Archived the next oldest remaining slice (all nine 2026-11-28 entries,
lines 713-1040 of the pre-cut file) verbatim to new
`AGENTS_ARCHIVE_2026-11-28.md`, cutting this file to 231,460 bytes.
Verified via exact line-range removal: the removed 328-line block diffed
byte-for-byte identical against the new archive file's body, and
`python3 -m pytest -q` unaffected (text-only change, no code touched).
Nothing reworded, nothing lost — see that file (and, for anything older,
the rest of the archival index in `AGENTS.md`) for the full history. This
file now keeps everything from 2026-11-29 ~00:46 UTC onward, plus the full
"Owner decisions pending", promotion-history, "Measured", and "Rules"
sections, never part of any rotation.

Container synced cleanly from `main` via `git checkout main` +
`python3 tools/git_sync.py` fast-forward through several already-pushed
commits at session start, no divergence, no shallow-clone staleness this
cycle. No protected file touched, no constitution change, `live_state.json`
untouched by the archival step itself.
