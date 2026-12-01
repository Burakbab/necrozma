# AGENTS.md archive: 2026-11-30 `Current state` entries

Moved verbatim out of `AGENTS.md`'s `Current state` log on 2026-12-01 (3-hourly
check, ~21:47 UTC) to keep that file under its ~256KB single-read limit.
Nothing reworded, nothing lost. These are all nine 2026-11-30 3-hourly-check
entries (and the embedded 2026-11-30 ~15:46 UTC archival-action entry that
itself moved the 2026-11-29 entries out). For anything older, see
`AGENTS_ARCHIVE_2026-11-29.md` and the chain of archive files it points to.

- **Run 2026-11-30 (3-hourly check, ~21:47-22:21 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 145061 → 145267 (per
  `researcher_memory.tested`), stagnation/boldness counter 10531 → 10545.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and by eight prior 3-hourly checks' own evolve
  batches today, plus the 09:00 UTC daily discussion and 20:30 UTC daily
  evaluation — confirmed via `live_state.json`'s `updated` timestamp at
  session start, `2026-11-30T19:15:04+00:00`, matching
  `runs/2026-11-30-1918-evolve-batch-v3.md`). Reviewed open items first:
  items 2/5/6/13 all owner-gated or parked with no new evidence (per the
  20:30 UTC evaluation's own review). `AGENTS.md` size 234,592 bytes at
  session start — below the range recent cycles have used to trigger
  archival, not archived this cycle. Champion's fold-aggregate fitness held
  flat at 1.462 across all 15 generations (931 trades, 38% win, 1% stops, 3
  halts, unchanged). Best-of-generation fold-fitness ranged roughly
  1.352-2.854, never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-11-30-2221-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.946 → 7.947), draw count
  2678 → 2680 (2 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, both correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 19.4 KB, shows 145267
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward, familiar shallow-clone
  staleness pattern, not a real rewrite.

- **Run 2026-11-30 (3-hourly check, ~18:47-19:18 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 144860 → 145061 (per
  `researcher_memory.tested`), stagnation/boldness counter 10516 → 10531.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and by five prior 3-hourly checks' own evolve
  batches today — confirmed via `live_state.json`'s `updated` timestamp at
  session start, `2026-11-30T16:14:40+00:00`, matching
  `runs/2026-11-30-1617-evolve-batch-v3.md`). Reviewed open items first:
  items 2/5/6/13 all owner-gated or parked with no new evidence;
  `review-hard-calls` showed 0 pending (6 reviewed so far, unchanged).
  `AGENTS.md` size 231,298 bytes at session start — below the range recent
  cycles have used to trigger archival, not archived this cycle; spent the
  slot on real search progress instead. Champion's fold-aggregate fitness
  held flat at 1.462 across all 15 generations (931 trades, 38% win, 1%
  stops, 3 halts, unchanged). Best-of-generation fold-fitness ranged
  roughly 1.098-2.927, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — worked cleanly. Hit the
  recurring `pip3` vs `python3 -m pip` numpy/pandas split again — `python3
  -m pip install -r requirements.txt -q` fixed it immediately, same as
  prior sessions. See `runs/2026-11-30-1918-evolve-batch-v3.md`. Verified
  before commit: `python3 -m pytest -q` 505/505 both before (baseline) and
  after `evolve`; top-level key diff of `live_state.json` (snapshotted
  before the batch, in gitignored scratchpad, outside the repo) showed
  only `updated`/`researcher_memory`/`lineage` changed (genome, broker,
  journal, hard_call_reviews byte-identical); `lineage` length unchanged at
  202 (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.945 → 7.946), draw count
  2669 → 2678 (9 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 20.4 KB, shows 145061
  challenger idea(s) tried). Genome still v3 (1d) live, untouched.
  Container synced cleanly from `main` at session start (`git checkout
  main` reported "leaving 51 commits behind, not connected to any of your
  branches" from a stale shallow-clone remote-tracking state, then `python3
  tools/git_sync.py` fast-forwarded cleanly — the familiar shallow-clone
  staleness pattern, not a real rewrite).

- **Archived 2026-11-30 (3-hourly check, ~15:46-16:xx UTC): the next oldest
  remaining slice of this log (all nine 2026-11-29 entries) moved verbatim
  to new `AGENTS_ARCHIVE_2026-11-29.md`, cutting this file from 255,165
  bytes back down** — the pre-write size was within the margin range every
  prior rotation in this index has used to trigger one. Verified via exact
  line-range removal (the removed 407-line block diffed byte-for-byte
  identical against the new archive file's body) and `python3 -m pytest -q`
  505/505 unaffected (text-only change, no code touched). Nothing
  reworded, nothing lost — see that file (and, for anything older, the rest
  of this index below) for the full history. This file now keeps everything
  from 2026-11-30 ~00:46 UTC onward, plus the full "Owner decisions
  pending", promotion-history, "Measured", and "Rules" sections, never part
  of any rotation. No protected file touched, `live_state.json` untouched
  by this housekeeping step itself.

- **Run 2026-11-30 (3-hourly check, ~15:46-16:17 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 144654 → 144860 (per
  `researcher_memory.tested`), stagnation/boldness counter 10500 → 10515.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and by three prior 3-hourly checks' own evolve
  batches today — confirmed via `live_state.json`'s `updated` timestamp at
  session start, `2026-11-30T13:15:31+00:00`, matching
  `runs/2026-11-30-1318-evolve-batch-v3.md`). Reviewed open items first:
  items 2/5/6/13 all owner-gated or parked with no new evidence;
  `review-hard-calls` showed 0 pending (6 reviewed so far, unchanged).
  Container synced via `git checkout main` (reported "up to date" from
  stale shallow-clone remote-tracking state) + an explicit `git fetch`
  that then showed a "forced update" + `python3 tools/git_sync.py`
  fast-forward through 52 already-pushed commits — the familiar
  shallow-clone staleness pattern, not a real rewrite, resolved cleanly.
  `AGENTS.md` size 255,165 bytes at session start — within the margin
  range every prior rotation in this index has used to trigger one, so
  archived the next oldest remaining slice (all nine 2026-11-29 entries)
  to new `AGENTS_ARCHIVE_2026-11-29.md` first (verified byte-for-byte
  identical removal, `pytest` baseline 505/505 unaffected), cutting this
  file to 227,197 bytes, then used the rest of the slot for the evolve
  batch. Champion's fold-aggregate fitness held flat at 1.462 across all
  15 generations (931 trades, 38% win, 1% stops, 3 halts, unchanged).
  Best-of-generation fold-fitness ranged roughly 0.860-2.664, never
  clearing the promotion-margin bar. Backgrounded via the harness's own
  `run_in_background` option directly on the `evolve` command, no
  `nohup`/`&`, per item 9's standing rule — worked cleanly. See
  `runs/2026-11-30-1617-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before
  the batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin unchanged at 7.945, draw count 2673 →
  2674 (one new sealed-holdout draw from this batch's
  fold-aggregate-gate-clearing candidates, correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 20.9 KB, shows 144860
  challenger idea(s) tried). Genome still v3 (1d) live, untouched.
  Archival commit (`f819af5`) was pushed separately, ahead of this entry,
  per a stop hook's prompt to land uncommitted changes rather than hold
  them for a combined commit.

- **Run 2026-11-30 (3-hourly check, ~12:47-13:18 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 144446 → 144654 (per
  `researcher_memory.tested`), stagnation/boldness counter 10486 → 10500.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and by three prior 3-hourly checks' own evolve
  batches today — confirmed via `live_state.json`'s `updated` timestamp at
  session start, `2026-11-30T10:19:00+00:00`, matching
  `runs/2026-11-30-1021-evolve-batch-v3.md`). Reviewed open items first:
  items 2/5/6/13 all owner-gated or parked with no new evidence;
  `review-hard-calls` showed 0 pending (6 reviewed so far, unchanged).
  `AGENTS.md` size 252,670 bytes at session start — within the margin range
  recent cycles have used to trigger archival, but spent the slot on real
  search progress instead this cycle. Champion's fold-aggregate fitness held
  flat at 1.462 across all 15 generations (931 trades, 38% win, 1% stops, 3
  halts, unchanged). Best-of-generation fold-fitness ranged roughly
  1.211-1.993, never clearing the promotion-margin bar. Backgrounded via the
  harness's own `run_in_background` option directly on the `evolve` command,
  no `nohup`/`&`, per item 9's standing rule — worked cleanly. See
  `runs/2026-11-30-1318-evolve-batch-v3.md`. Verified before commit: `python3
  -m pytest -q` 505/505 both before (baseline) and after `evolve`; top-level
  key diff of `live_state.json` (snapshotted before the batch, in gitignored
  scratchpad, outside the repo) showed only `updated`/`researcher_memory`/
  `lineage` changed (genome, broker, journal, hard_call_reviews
  byte-identical); `lineage` length unchanged at 202 (bounded ring buffer, no
  new promotion attempt recorded); `tools/edit_bundle_module.py sync --check`
  clean; `holdout-pressure` re-checked post-batch — margin unchanged at
  7.945, draw count 2664 → 2673 (new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 20.4 KB, shows 144654 challenger
  idea(s) tried). Genome still v3 (1d) live, untouched. Container synced
  cleanly from `main` via `git checkout main` + `python3 tools/git_sync.py`
  fast-forward, no divergence, no shallow-clone staleness this cycle.

- **Run 2026-11-30 (3-hourly check, ~09:47-10:21 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 144241 → 144446 (per
  `researcher_memory.tested`), stagnation/boldness counter 10471 → 10485.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and by two prior 3-hourly checks' own evolve batches
  today — confirmed via `live_state.json`'s `updated` timestamp at session
  start, `2026-11-30T07:15:50+00:00`, matching
  `runs/2026-11-30-0718-evolve-batch-v3.md`). Reviewed open items first:
  items 2/5/6/13 all owner-gated or parked with no new evidence;
  `review-hard-calls` showed 0 pending (6 reviewed so far, unchanged).
  `AGENTS.md` size 250,198 bytes at session start — below the range recent
  cycles have used to trigger archival, not archived this cycle. Champion's
  fold-aggregate fitness held flat at 1.462 across all 15 generations (931
  trades, 38% win, 1% stops, 3 halts, unchanged). Best-of-generation
  fold-fitness ranged roughly 1.219-2.854, never clearing the
  promotion-margin bar — no candidate even reached a sealed-holdout check
  this batch. Backgrounded via the harness's own `run_in_background` option
  directly on the `evolve` command, no `nohup`/`&`, per item 9's standing
  rule — worked cleanly. See `runs/2026-11-30-1021-evolve-batch-v3.md`.
  Verified before commit: `python3 -m pytest -q` 505/505 both before
  (baseline) and after `evolve`; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the
  repo) showed only `updated`/`researcher_memory`/`lineage` changed
  (genome, broker, journal, hard_call_reviews byte-identical); `lineage`
  length unchanged at 202 (bounded ring buffer, no new promotion attempt
  recorded); `tools/edit_bundle_module.py sync --check` clean;
  `holdout-pressure` re-checked post-batch — margin and draw count
  unchanged at 7.945/2670 (consistent with no candidate from this batch
  reaching the sealed holdout), same slow-rise pattern already tracked
  under item 13, nothing new; dashboard rebuilt with `EVO_STATE` set
  (`index.html` 19.4 KB, shows 144446 challenger idea(s) tried). Genome
  still v3 (1d) live, untouched. Container synced cleanly from `main` via
  `git checkout main` + `python3 tools/git_sync.py` fast-forward, no
  divergence, no shallow-clone staleness this cycle.

- **Run 2026-11-30 (3-hourly check, ~06:47-07:18 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 144036 → 144241 (per
  `researcher_memory.tested`), stagnation/boldness counter 10456 → 10470.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and the prior 3-hourly check's own evolve batch —
  confirmed via `live_state.json`'s `updated` timestamp at session start,
  `2026-11-30T04:07:49+00:00`, matching
  `runs/2026-11-30-0410-evolve-batch-v3.md`). Reviewed open items first:
  items 2/5/6/13 all owner-gated or parked with no new evidence;
  `review-hard-calls` showed 0 pending (6 reviewed so far, unchanged).
  `AGENTS.md` size 247,737 bytes at session start — comfortably under the
  archival-trigger range recent cycles have used, not archived this cycle.
  Champion's fold-aggregate fitness held flat at 1.462 across all 15
  generations (931 trades, 38% win, 1% stops, 3 halts, unchanged).
  Best-of-generation fold-fitness ranged roughly 1.024-2.854, never
  clearing the promotion-margin bar. Backgrounded via the harness's own
  `run_in_background` option directly on the `evolve` command, no
  `nohup`/`&`, per item 9's standing rule — worked cleanly. See
  `runs/2026-11-30-0718-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.944 → 7.945), draw count
  2666 → 2670 (new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 20.8 KB, shows 144241
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-11-30 (3-hourly check, ~03:47-04:10 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 143830 → 144036 (per
  `researcher_memory.tested`), stagnation/boldness counter 10441 → 10455.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and the prior 3-hourly check's own evolve batch —
  confirmed via `live_state.json`'s `updated` timestamp at session start,
  `2026-11-30T01:15:14+00:00`, matching
  `runs/2026-11-30-0115-evolve-batch-v3.md`). Reviewed open items first:
  items 2/5/6/13 all owner-gated or parked with no new evidence;
  `review-hard-calls` showed 0 pending (6 reviewed so far, unchanged).
  `AGENTS.md` size 245,053 bytes at session start — comfortably under the
  archival-trigger range recent cycles have used, not archived this cycle.
  Champion's fold-aggregate fitness held flat at 1.462 across all 15
  generations (931 trades, 38% win, 1% stops, 3 halts, unchanged).
  Best-of-generation fold-fitness ranged roughly 1.203-2.854, never
  clearing the promotion-margin bar. Backgrounded via the harness's own
  `run_in_background` option directly on the `evolve` command, no
  `nohup`/`&`, per item 9's standing rule — worked cleanly. Hit the
  recurring `pip3` vs `python3 -m pip` numpy/pandas split again —
  `python3 -m pip install -r requirements.txt -q` fixed it immediately,
  same as prior sessions. See `runs/2026-11-30-0410-evolve-batch-v3.md`.
  Verified before commit: `python3 -m pytest -q` 505/505 both before
  (baseline) and after `evolve`; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the
  repo) showed only `updated`/`researcher_memory`/`lineage` changed
  (genome, broker, journal, hard_call_reviews byte-identical); `lineage`
  length unchanged at 202 (bounded ring buffer, no new promotion attempt
  recorded); `tools/edit_bundle_module.py sync --check` clean;
  `holdout-pressure` re-checked post-batch — margin rose slightly (7.944 →
  7.945), draw count 2666 → 2669 (new sealed-holdout draws from this
  batch's fold-aggregate-gate-clearing candidates, all correctly
  rejected), same slow-rise pattern already tracked under item 13, nothing
  new; dashboard rebuilt with `EVO_STATE` set (`index.html` 20.8 KB, shows
  144036 challenger idea(s) tried). Genome still v3 (1d) live, untouched.
  Container synced cleanly from `main` via `git checkout main` + `python3
  tools/git_sync.py` fast-forward through 53 already-pushed commits at
  session start, no divergence, no shallow-clone staleness this cycle.

- **Run 2026-11-30 (3-hourly check, ~00:46-01:15 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 143626 → 143830 (per
  `researcher_memory.tested`), stagnation/boldness counter 10426 → 10441.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-11-30T00:21:59+00:00`, matching
  `runs/2026-11-30-0020-daily-trading.md`; tick 108, no trade, 100% cash).
  Reviewed open items first: items 2/5/6/13 all owner-gated or parked with
  no new evidence; `review-hard-calls` showed 0 pending (6 reviewed so
  far, unchanged). `AGENTS.md` size 242,572 bytes at session start —
  comfortably under the archival-trigger range recent cycles have used,
  not archived this cycle. Champion's fold-aggregate fitness held flat at
  1.462 across all 15 generations (931 trades, 38% win, 1% stops, 3 halts,
  unchanged). Best-of-generation fold-fitness ranged roughly 1.225-2.854,
  never clearing the promotion-margin bar. Backgrounded via the harness's
  own `run_in_background` option directly on the `evolve` command, no
  `nohup`/`&`, per item 9's standing rule — worked cleanly. See
  `runs/2026-11-30-0115-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin unchanged at 7.944, draw count 2666 → 2668
  (2 new sealed-holdout draws from this batch's fold-aggregate-gate-clearing
  candidates, both correctly rejected), same slow-rise pattern already
  tracked under item 13, nothing new; dashboard rebuilt with `EVO_STATE` set
  (`index.html` 21.8 KB, shows 143830 challenger idea(s) tried). Genome
  still v3 (1d) live, untouched. Container synced cleanly from `main` via
  `git checkout main` + `python3 tools/git_sync.py` fast-forward through 52
  already-pushed commits at session start, no divergence, no shallow-clone
  staleness this cycle.
