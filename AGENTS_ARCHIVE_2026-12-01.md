# AGENTS.md archive: 2026-12-01 `Current state` entries

Moved verbatim out of `AGENTS.md`'s `Current state` log on 2026-12-03 (3-hourly
check, ~00:48 UTC) to keep that file under its ~256KB single-read limit.
Nothing reworded, nothing lost. These are all nine 2026-12-01 3-hourly-check
entries (and the embedded 2026-12-01 ~21:47 UTC archival-action entry that
itself moved the 2026-11-30 entries out). For anything older, see
`AGENTS_ARCHIVE_2026-11-30.md` and the chain of archive files it points to.

- **Run 2026-12-01 (3-hourly check, ~21:47-22:14 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 146715 → 146923 (per
  `researcher_memory.tested`), stagnation/boldness counter 10651 → 10665.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and the six prior 3-hourly checks' own evolve
  batches today, plus the 09:00 UTC daily discussion and 20:30 UTC daily
  evaluation — confirmed via `live_state.json`'s `updated` timestamp at
  session start, `2026-12-01T19:11:47+00:00`, matching
  `runs/2026-12-01-1915-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 254,540 bytes at session start — within the margin range
  recent cycles have used to trigger archival, so archived the next oldest
  remaining slice (all nine 2026-11-30 entries) to new
  `AGENTS_ARCHIVE_2026-11-30.md` first (verified byte-for-byte identical
  removal and full reconstruction match, `pytest` baseline 505/505
  unaffected), cutting this file to 233,668 bytes, then used the rest of the
  slot for the evolve batch. Champion's fold-aggregate fitness held flat at
  1.513 across all 15 generations (932 trades, 37% win, 1% stops, 4 halts,
  unchanged). Best-of-generation fold-fitness ranged roughly 1.270-2.121,
  never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-01-2214-evolve-batch-v3.md`. Verified before commit: `python3
  -m pytest -q` 505/505 both before (baseline) and after `evolve`; top-level
  key diff of `live_state.json` (snapshotted before the batch, in gitignored
  scratchpad, outside the repo) showed only `updated`/`researcher_memory`/
  `lineage` changed (genome, broker, journal, hard_call_reviews
  byte-identical); `lineage` length unchanged at 202 (bounded ring buffer, no
  new promotion attempt recorded); `tools/edit_bundle_module.py sync --check`
  clean; `holdout-pressure` re-checked post-batch — margin unchanged at
  7.950, draw count 2696 → 2699 (3 new sealed-holdout draws from this
  batch's fold-aggregate-gate-clearing candidates, all correctly rejected),
  same slow-rise pattern already tracked under item 13, nothing new;
  dashboard rebuilt with `EVO_STATE` set (`index.html` 19.4 KB, shows 146923
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle. Archival commit (`3b06067`) was pushed separately,
  ahead of this entry.

- **Archived 2026-12-01 (3-hourly check, ~21:47-22:xx UTC): the next oldest
  remaining slice of this log (all nine 2026-11-30 entries, including that
  day's own embedded archival-action entry about the 2026-11-29 slice)
  moved verbatim to new `AGENTS_ARCHIVE_2026-11-30.md`, cutting this file
  from 254,540 bytes back down** — the pre-write size was within ~1.5KB of
  the 256KB threshold, within the margin range every prior rotation in
  this index has used to trigger one. Verified via exact line-range removal
  (the removed 321-line block diffed byte-for-byte identical against the
  new archive file's body) and reconstruction (head + removed block + tail)
  matching the original file byte-for-byte before this edit. Nothing
  reworded, nothing lost — see that file (and, for anything older, the rest
  of this index below) for the full history. This file now keeps everything
  from 2026-12-01 ~00:46 UTC onward, plus the full "Owner decisions
  pending", promotion-history, "Measured", and "Rules" sections, never part
  of any rotation. No protected file touched, `live_state.json` untouched
  by this housekeeping step itself.

- **Run 2026-12-01 (3-hourly check, ~18:45-19:15 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 146507 → 146715 (per
  `researcher_memory.tested`), stagnation/boldness counter 10636 → 10650.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and the five prior 3-hourly checks' own evolve
  batches today, plus the 09:00 UTC daily discussion — confirmed via
  `live_state.json`'s `updated` timestamp at session start,
  `2026-12-01T16:16:45+00:00`, matching
  `runs/2026-12-01-1619-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 252,013 bytes at session start — below the range recent
  cycles have used to trigger archival, not archived this cycle. Champion's
  fold-aggregate fitness held flat at 1.513 across all 15 generations (932
  trades, 37% win, 1% stops, 4 halts, unchanged). Best-of-generation
  fold-fitness ranged roughly 1.265-2.980, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-01-1915-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.949 → 7.950), draw count
  2694 → 2696 (2 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, both correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 19.4 KB, shows 146715
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main`
  (reported "leaving 8 commits behind" from a stale shallow-clone
  remote-tracking state) + `python3 tools/git_sync.py` fast-forward through
  the already-pushed commits, no divergence, no real rewrite.

- **Run 2026-12-01 (3-hourly check, ~15:46-16:19 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 146298 → 146507 (per
  `researcher_memory.tested`), stagnation/boldness counter 10620 → 10635.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and the four prior 3-hourly checks' own evolve
  batches today plus the 09:00 UTC daily discussion — confirmed via
  `live_state.json`'s `updated` timestamp at session start,
  `2026-12-01T13:13:57+00:00`, matching
  `runs/2026-12-01-1317-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 249,605 bytes at session start — below the range recent
  cycles have used to trigger archival, not archived this cycle. Champion's
  fold-aggregate fitness held flat at 1.513 across all 15 generations (932
  trades, 37% win, 1% stops, 4 halts, unchanged). Best-of-generation
  fold-fitness ranged roughly 1.249-2.080, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-01-1619-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin unchanged at 7.949, draw count 2691 → 2694
  (3 new sealed-holdout draws from this batch's fold-aggregate-gate-clearing
  candidates, all correctly rejected), same slow-rise pattern already
  tracked under item 13, nothing new; dashboard rebuilt with `EVO_STATE` set
  (`index.html` 19.3 KB, shows 146507 challenger idea(s) tried). Genome
  still v3 (1d) live, untouched. Container synced cleanly from `main` at
  session start via `git checkout main` + `python3 tools/git_sync.py`
  fast-forward, no divergence, no shallow-clone staleness this cycle.

- **Run 2026-12-01 (3-hourly check, ~12:46-13:17 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 146090 → 146298 (per
  `researcher_memory.tested`), stagnation/boldness counter 10606 → 10620.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and the four prior 3-hourly checks' own evolve
  batches today — confirmed via `live_state.json`'s `updated` timestamp at
  session start, `2026-12-01T10:14:11+00:00`, matching
  `runs/2026-12-01-1017-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 247,219 bytes at session start — below the range recent
  cycles have used to trigger archival, not archived this cycle. Champion's
  fold-aggregate fitness held flat at 1.513 across all 15 generations (932
  trades, 37% win, 1% stops, 4 halts, unchanged). Best-of-generation
  fold-fitness ranged roughly 1.429-2.826, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-01-1317-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.948 → 7.949), draw count
  2689 → 2691 (2 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, both correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 20.9 KB, shows 146298
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-12-01 (3-hourly check, ~09:46-10:17 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 145883 → 146090 (per
  `researcher_memory.tested`), stagnation/boldness counter 10591 → 10606.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and the three prior 3-hourly checks' own evolve
  batches today, plus the 09:00 UTC daily discussion — confirmed via
  `live_state.json`'s `updated` timestamp at session start,
  `2026-12-01T07:16:42+00:00`, matching
  `runs/2026-12-01-0720-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 244,794 bytes at session start — below the range recent
  cycles have used to trigger archival, not archived this cycle. Champion's
  fold-aggregate fitness held flat at 1.513 across all 15 generations (932
  trades, 37% win, 1% stops, 4 halts, unchanged). Best-of-generation
  fold-fitness ranged roughly 1.302-2.234, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-01-1017-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.947 → 7.948), draw count
  2680 → 2689 (9 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 20.9 KB, shows 146090
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-12-01 (3-hourly check, ~06:47-07:20 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 145677 → 145883 (per
  `researcher_memory.tested`), stagnation/boldness counter 10576 → 10590.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and the two prior 3-hourly checks' own evolve
  batches today — confirmed via `live_state.json`'s `updated` timestamp at
  session start, `2026-12-01T04:15:18+00:00`, matching
  `runs/2026-12-01-0418-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 242,426 bytes at session start — below the range recent
  cycles have used to trigger archival, not archived this cycle. Champion's
  fold-aggregate fitness held flat at 1.513 across all 15 generations (932
  trades, 37% win, 1% stops, 4 halts, unchanged). Best-of-generation
  fold-fitness ranged roughly 1.126-2.671, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-01-0720-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (via `git show
  HEAD:live_state.json` vs. the working copy) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.947 → 7.948), draw count
  2680 → 2686 (6 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 21.9 KB, shows 145883
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-12-01 (3-hourly check, ~03:47-04:18 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 145471 → 145677 (per
  `researcher_memory.tested`), stagnation/boldness counter 10561 → 10576.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and the prior 3-hourly check's own evolve batch —
  confirmed via `live_state.json`'s `updated` timestamp at session start,
  `2026-12-01T01:24:59+00:00`, matching
  `runs/2026-12-01-0126-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 239,940 bytes at session start — below the range recent
  cycles have used to trigger archival, not archived this cycle. Items
  2/5/6/13 all owner-gated or parked with no new evidence; spent the slot on
  real search progress instead. Champion's fold-aggregate fitness held flat
  at 1.513 across all 15 generations (932 trades, 37% win, 1% stops, 4
  halts, unchanged). Best-of-generation fold-fitness ranged roughly
  1.193-1.956, never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-01-0418-evolve-batch-v3.md`. Verified before commit: `python3
  -m pytest -q` 505/505 both before (baseline) and after `evolve`; top-level
  key diff of `live_state.json` (snapshotted before the batch, in gitignored
  scratchpad, outside the repo) showed only `updated`/`researcher_memory`/
  `lineage` changed (genome, broker, journal, hard_call_reviews
  byte-identical); `lineage` length unchanged at 202 (bounded ring buffer, no
  new promotion attempt recorded); `tools/edit_bundle_module.py sync --check`
  clean; `holdout-pressure` re-checked post-batch — margin rose slightly
  (7.946 → 7.947), draw count 2680 → 2683 (3 new sealed-holdout draws from
  this batch's fold-aggregate-gate-clearing candidates, all correctly
  rejected), same slow-rise pattern already tracked under item 13, nothing
  new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.9 KB, shows
  145677 challenger idea(s) tried). Genome still v3 (1d) live, untouched.
  Container synced cleanly from `main` at session start via `git checkout
  main` + `python3 tools/git_sync.py` fast-forward, no divergence, no
  shallow-clone staleness this cycle.

- **Run 2026-12-01 (3-hourly check, ~00:46-01:26 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 145267 → 145471 (per
  `researcher_memory.tested`), stagnation/boldness counter 10546 → 10561.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-01T00:22:12+00:00`, matching
  `runs/2026-12-01-0020-daily-trading.md`; tick 109, no trade, held). No
  pending hard-call reviews (`review-hard-calls` showed 0 pending, 6
  reviewed so far, unchanged). `AGENTS.md` size 237,093 bytes at session
  start — below the range recent cycles have used to trigger archival, not
  archived this cycle. **First evolve attempt this cycle was lost to a
  container restart mid-run** (backgrounded correctly via
  `tools/background_runner.py start`/`wait`, no `nohup`/`&` — the restart
  killed the detached child along with everything else, not a backgrounding
  mistake; confirmed by `git status` showing a clean tree and
  `live_state.json`'s `updated` timestamp unchanged after the restart, so no
  partial/corrupt state was left behind, just ~13 of 15 generations' worth
  of search re-run for nothing) — retried successfully via the harness's own
  `run_in_background` directly on the `evolve` command (no `nohup`/`&`,
  single mechanism, per item 9's standing rule), which completed cleanly.
  Champion's fold-aggregate fitness held flat at 1.513 across all 15
  generations (932 trades, 37% win, 1% stops, 4 halts, unchanged).
  Best-of-generation fold-fitness ranged roughly 1.091-2.927, never clearing
  the promotion-margin bar. Verified before commit: `python3 -m pytest -q`
  505/505 both before (baseline) and after `evolve`; top-level key diff of
  `live_state.json` (via `git show HEAD:live_state.json` vs the working
  copy) showed only `updated`/`researcher_memory`/`lineage` changed (genome,
  broker, journal, hard_call_reviews byte-identical); `lineage` length
  unchanged at 202 (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin unchanged at 7.947, draw count 2680 → 2682
  (2 new sealed-holdout draws from this batch's fold-aggregate-gate-clearing
  candidates, both correctly rejected), same slow-rise pattern already
  tracked under item 13, nothing new; dashboard rebuilt with `EVO_STATE` set
  (`index.html` 21.9 KB, shows 145471 challenger idea(s) tried). Genome
  still v3 (1d) live, untouched. Container synced cleanly from `main` at
  session start via `git checkout main` + `python3 tools/git_sync.py`
  fast-forward, familiar shallow-clone staleness pattern, not a real
  rewrite.
