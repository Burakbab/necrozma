# Archived AGENTS.md "Current state" entries — 2026-12-02

Moved verbatim out of `AGENTS.md`'s "Current state" log on 2026-12-04
(3-hourly check, ~00:46-01:xx UTC) to keep that file under its 256KB
single-read limit. Nothing reworded, nothing lost. See `AGENTS.md` for
everything from 2026-12-03 ~00:48 UTC onward, plus the full "Owner decisions
pending", promotion-history, "Measured", and "Rules" sections (never part of
any rotation).

---

- **Run 2026-12-02 (3-hourly check, ~21:47-22:19 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 148374 → 148582 (per
  `researcher_memory.tested`), stagnation/boldness counter 10771 → 10785.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and the six prior 3-hourly checks' own evolve
  batches today, plus the 09:00 UTC daily discussion and 20:30 UTC daily
  evaluation — confirmed via `live_state.json`'s `updated` timestamp at
  session start, `2026-12-02T19:08:40+00:00`, matching
  `runs/2026-12-02-1911-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 253,620 bytes at session start — below the range recent
  cycles have used to trigger archival, not archived this cycle. Champion's
  fold-aggregate fitness held flat at 1.141 across all 15 generations (932
  trades, 37% win, 1% stops, 4 halts, unchanged). Best-of-generation
  fold-fitness ranged roughly 1.489-2.501, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-02-2219-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.963 → 7.965), draw count
  2771 → 2780 (9 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 19.4 KB, shows 148582
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-12-02 (3-hourly check, ~18:47-19:11 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 148169 → 148374 (per
  `researcher_memory.tested`), stagnation/boldness counter 10756 → 10771.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and the five prior 3-hourly checks' own evolve
  batches today, plus the 09:00 UTC daily discussion — confirmed via
  `live_state.json`'s `updated` timestamp at session start,
  `2026-12-02T16:11:52+00:00`, matching
  `runs/2026-12-02-1614-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 251,162 bytes at session start — below the range recent
  cycles have used to trigger archival, not archived this cycle. Champion's
  fold-aggregate fitness held flat at 1.141 across all 15 generations (932
  trades, 37% win, 1% stops, 4 halts, unchanged). Best-of-generation
  fold-fitness ranged roughly 1.141-2.611, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-02-1911-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.961 → 7.963), draw count
  rose by ~10 (new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 19.4 KB, shows 148374
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward, familiar shallow-clone staleness
  pattern ("leaving 20 commits behind"), not a real rewrite.

- **Run 2026-12-02 (3-hourly check, ~15:46-16:14 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 147960 → 148169 (per
  `researcher_memory.tested`), stagnation/boldness counter 10741 → 10756.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and the four prior 3-hourly checks' own evolve
  batches today, plus the 09:00 UTC daily discussion — confirmed via
  `live_state.json`'s `updated` timestamp at session start,
  `2026-12-02T13:17:45+00:00`, matching
  `runs/2026-12-02-1320-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 248,738 bytes at session start — below the range recent
  cycles have used to trigger archival, not archived this cycle. Champion's
  fold-aggregate fitness held flat at 1.141 across all 15 generations (932
  trades, 37% win, 1% stops, 4 halts, unchanged). Best-of-generation
  fold-fitness ranged roughly 1.128-1.750, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-02-1614-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.960 → 7.961), draw count
  2752 → 2759 (7 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 19.4 KB, shows 148169
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-12-02 (3-hourly check, ~12:47-13:20 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 147755 → 147960 (per
  `researcher_memory.tested`), stagnation/boldness counter 10726 → 10740.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and the four prior 3-hourly checks' own evolve
  batches today, plus the 09:00 UTC daily discussion — confirmed via
  `live_state.json`'s `updated` timestamp at session start,
  `2026-12-02T10:12:38+00:00`, matching
  `runs/2026-12-02-1015-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 246,275 bytes at session start — below the range recent
  cycles have used to trigger archival, not archived this cycle. Champion's
  fold-aggregate fitness held flat at 1.141 across all 15 generations (932
  trades, 37% win, 1% stops, 4 halts, unchanged). Best-of-generation
  fold-fitness ranged roughly 1.135-2.188, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-02-1320-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.958 → 7.960), draw count
  2742 → 2752 (10 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 21.9 KB, shows 147960
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward, familiar shallow-clone staleness
  pattern ("leaving 18 commits behind"), not a real rewrite.

- **Run 2026-12-02 (3-hourly check, ~09:46-10:15 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 147548 → 147755 (per
  `researcher_memory.tested`), stagnation/boldness counter 10711 → 10725.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and the three prior 3-hourly checks' own evolve
  batches today, plus the 09:00 UTC daily discussion — confirmed via
  `live_state.json`'s `updated` timestamp at session start,
  `2026-12-02T07:09:06+00:00`, matching
  `runs/2026-12-02-0710-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size at session start within the normal range, not archived
  this cycle. Champion's fold-aggregate fitness held flat at 1.141 across
  all 15 generations (932 trades, 37% win, 1% stops, 4 halts, unchanged).
  Best-of-generation fold-fitness ranged roughly 1.484-2.285, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-02-1015-evolve-batch-v3.md`. Verified before commit: `python3
  -m pytest -q` 505/505 both before (baseline) and after `evolve`; top-level
  key diff of `live_state.json` (snapshotted before the batch, in gitignored
  scratchpad, outside the repo) showed only `updated`/`researcher_memory`/
  `lineage` changed (genome, broker, journal, hard_call_reviews
  byte-identical); `lineage` length unchanged at 202 (bounded ring buffer, no
  new promotion attempt recorded); `tools/edit_bundle_module.py sync --check`
  clean; `holdout-pressure` re-checked post-batch — margin rose slightly
  (7.956 → 7.958), draw count 2731 → 2742 (11 new sealed-holdout draws from
  this batch's fold-aggregate-gate-clearing candidates, all correctly
  rejected), same slow-rise pattern already tracked under item 13, nothing
  new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.9 KB, shows
  147755 challenger idea(s) tried). Genome still v3 (1d) live, untouched.
  Container synced cleanly from `main` at session start via `git checkout
  main` + `python3 tools/git_sync.py` fast-forward, no divergence, no
  shallow-clone staleness this cycle.

- **Run 2026-12-02 (3-hourly check, ~06:46-07:11 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 147338 → 147548 (per
  `researcher_memory.tested`), stagnation/boldness counter 10696 → 10711.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and the two prior 3-hourly checks' own evolve
  batches today — confirmed via `live_state.json`'s `updated` timestamp at
  session start, `2026-12-02T04:08:00+00:00`, matching
  `runs/2026-12-02-0410-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 241,519 bytes at session start — below the range recent
  cycles have used to trigger archival, not archived this cycle. Champion's
  fold-aggregate fitness held flat at 1.141 across all 15 generations (932
  trades, 37% win, 1% stops, 4 halts, unchanged). Best-of-generation
  fold-fitness ranged roughly 1.141-2.483, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-02-0710-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.954 → 7.956), draw count
  2719 → 2731 (12 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 20.9 KB, shows 147548
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-12-02 (3-hourly check, ~03:46-04:10 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 147130 → 147338 (per
  `researcher_memory.tested`), stagnation/boldness counter 10681 → 10696.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and the prior 3-hourly check's own evolve batch —
  confirmed via `live_state.json`'s `updated` timestamp at session start,
  `2026-12-02T01:07:26+00:00`, matching
  `runs/2026-12-02-0109-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 239,108 bytes at session start — below the range recent
  cycles have used to trigger archival, not archived this cycle. Champion's
  fold-aggregate fitness held flat at 1.141 across all 15 generations (932
  trades, 37% win, 1% stops, 4 halts, unchanged). Best-of-generation
  fold-fitness ranged roughly 1.110-2.016, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-02-0410-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.953 → 7.954), draw count
  2706 → 2719 (13 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 21.9 KB, shows 147338
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward, familiar shallow-clone staleness
  pattern ("leaving 14 commits behind"), not a real rewrite.

- **Run 2026-12-02 (3-hourly check, ~00:47-01:09 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 146923 → 147130 (per
  `researcher_memory.tested`), stagnation/boldness counter 10666 → 10681.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot — tick 110, NAV $12,602.25, held, no trade; confirmed
  via `live_state.json`'s `updated` timestamp at session start,
  `2026-12-02T00:21:44+00:00`, matching `runs/2026-12-02-0020-daily-trading.md`).
  No pending hard-call reviews (`review-hard-calls` showed 0 pending, 6
  reviewed so far, unchanged). `AGENTS.md` size 236,494 bytes at session
  start — below the range recent cycles have used to trigger archival, not
  archived this cycle. Champion's fold-aggregate fitness held flat at 1.141
  across all 15 generations (932 trades, 37% win, 1% stops, 4 halts,
  unchanged) — the lower figure vs. recent cycles' 1.513 is the
  already-documented `fold-date-sensitivity` effect (the real `Evaluator`'s
  trailing-4y-ending-today window drifts day to day), not a code or state
  change. Best-of-generation fold-fitness ranged roughly 1.207-1.830, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-02-0109-evolve-batch-v3.md`. Verified before commit: `python3
  -m pytest -q` 505/505 both before (baseline) and after `evolve`; top-level
  key diff of `live_state.json` (snapshotted before the batch, in gitignored
  scratchpad, outside the repo) showed only `updated`/`researcher_memory`/
  `lineage` changed (genome, broker, journal, hard_call_reviews
  byte-identical); `lineage` length unchanged at 202 (bounded ring buffer, no
  new promotion attempt recorded); `tools/edit_bundle_module.py sync --check`
  clean; `holdout-pressure` re-checked post-batch — margin rose slightly
  (7.950 → 7.951), draw count 2696 → 2706 (10 new sealed-holdout draws from
  this batch's fold-aggregate-gate-clearing candidates, all correctly
  rejected), same slow-rise pattern already tracked under item 13, nothing
  new; dashboard rebuilt with `EVO_STATE` set (`index.html` 20.8 KB, shows
  147130 challenger idea(s) tried). Genome still v3 (1d) live, untouched.
  Container synced cleanly from `main` at session start via `git checkout
  main` + `python3 tools/git_sync.py` fast-forward, familiar shallow-clone
  staleness pattern ("leaving 13 commits behind"), not a real rewrite.
