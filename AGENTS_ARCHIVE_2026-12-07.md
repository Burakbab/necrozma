# AGENTS.md archive: 2026-12-07

Verbatim chronological "Current state" entries from `AGENTS.md`, covering
2026-12-07 ~00:46 UTC through 2026-12-07 ~22:11 UTC (all entries that day).
Moved here verbatim by the 2026-12-11 3-hourly-check session to keep
`AGENTS.md` under its 256KB single-read limit — see that file's
"Current state" section for the archival-action entry recording this
move, and for anything newer. For anything older than 2026-12-07, see
`AGENTS_ARCHIVE_2026-12-06.md` and the chain of archive files it points
to.

---

- **Run 2026-12-07 (3-hourly check, ~21:46-22:11 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 156770 → 156975 (per
  `researcher_memory.tested`), stagnation/boldness counter 11384 → 11399.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 115, plus six prior 3-hourly checks' own
  evolve batches earlier today — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-07T19:09:03+00:00`,
  matching `runs/2026-12-07-1911-evolve-batch-v3.md`). No pending
  hard-call reviews (`review-hard-calls` showed 0 pending, 6 reviewed so
  far, unchanged). Champion's fold-aggregate fitness held flat at 0.870
  across all 15 generations (919 trades, 36% win, 1% stops, 4 halts,
  unchanged from the prior cycle today). Best-of-generation fold-fitness
  ranged roughly 1.143-1.706, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — worked cleanly. See
  `runs/2026-12-07-2211-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before
  the batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker,
  journal, hard_call_reviews byte-identical); `lineage` length unchanged
  at 202 (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.038 → 8.041), draw
  count 3219 → 3235, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 20.6
  KB, shows 156975 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via
  `git checkout main` + `python3 tools/git_sync.py` fast-forward, no
  divergence, no shallow-clone staleness this cycle. No new structural
  work this cycle — item 5's actionable-without-owner-sign-off angles are
  exhausted per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the
  owner's call, not a scheduled session's to re-litigate (both re-checked
  this week with nothing new, see `runs/2026-12-07-0900-daily-discussion.md`);
  spent the slot on a clean routine search batch instead.

- **Run 2026-12-07 (3-hourly check, ~18:46-19:11 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 156564 → 156770 (per
  `researcher_memory.tested`), stagnation/boldness counter 11369 → 11383.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 115, plus five prior 3-hourly checks' own
  evolve batches earlier today — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-07T16:03:51+00:00`,
  matching `runs/2026-12-07-1605-evolve-batch-v3.md`). No pending
  hard-call reviews (`review-hard-calls` showed 0 pending, 6 reviewed so
  far, unchanged). Champion's fold-aggregate fitness held flat at 0.870
  across all 15 generations (919 trades, 36% win, 1% stops, 4 halts,
  unchanged from the prior cycle today). Best-of-generation fold-fitness
  ranged roughly 1.221-2.043, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — worked cleanly. See
  `runs/2026-12-07-1911-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before
  the batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker,
  journal, hard_call_reviews byte-identical); `lineage` length unchanged
  at 202 (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.035 → 8.038), draw
  count 3200 → 3219, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 19.6
  KB, shows 156770 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via
  `git checkout main` + `python3 tools/git_sync.py` fast-forward, no
  divergence, no shallow-clone staleness this cycle. No new structural
  work this cycle — item 5's actionable-without-owner-sign-off angles are
  exhausted per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the
  owner's call, not a scheduled session's to re-litigate (both re-checked
  this week with nothing new, see `runs/2026-12-07-0900-daily-discussion.md`);
  spent the slot on a clean routine search batch instead.

- **Run 2026-12-07 (3-hourly check, ~15:46-16:05 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 156356 → 156564 (per
  `researcher_memory.tested`), stagnation/boldness counter 11353 → 11369.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 115, plus five prior 3-hourly checks' own
  evolve batches earlier today — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-07T13:08:14+00:00`,
  matching `runs/2026-12-07-1310-evolve-batch-v3.md`). No pending
  hard-call reviews (`review-hard-calls` showed 0 pending, 6 reviewed so
  far, unchanged). `AGENTS.md` size 206,534 bytes at session start — well
  under the margin range recent cycles have used to trigger archival, not
  archived this cycle. Champion's fold-aggregate fitness held flat at
  0.870 across all 15 generations (919 trades, 36% win, 1% stops, 4 halts,
  unchanged from the prior cycle today). Best-of-generation fold-fitness
  ranged roughly 1.205-2.237, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — worked cleanly. See
  `runs/2026-12-07-1605-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before
  the batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker,
  journal, hard_call_reviews byte-identical); `lineage` length unchanged
  at 202 (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.033 → 8.035), draw
  count 3185 → 3200, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 19.6
  KB, shows 156564 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via
  `git checkout main` + `python3 tools/git_sync.py` fast-forward, no
  divergence, no shallow-clone staleness this cycle. No new structural
  work this cycle — item 5's actionable-without-owner-sign-off angles are
  exhausted per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the
  owner's call, not a scheduled session's to re-litigate (both re-checked
  this week with nothing new, see `runs/2026-12-07-0900-daily-discussion.md`);
  spent the slot on a clean routine search batch instead.

- **Run 2026-12-07 (3-hourly check, ~12:47-13:10 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 156152 → 156356 (per
  `researcher_memory.tested`), stagnation/boldness counter 11339 → 11353.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 115, plus four prior 3-hourly checks' own
  evolve batches at ~01:10, ~04:11, ~07:11 and ~10:16 UTC — confirmed via
  `live_state.json`'s `updated` timestamp at session start,
  `2026-12-07T10:12:01+00:00`, matching `runs/2026-12-07-1016-evolve-batch-v3.md`).
  No pending hard-call reviews (`review-hard-calls` showed 0 pending, 6
  reviewed so far, unchanged). `AGENTS.md` size 203,794 bytes at session
  start — well under the margin range recent cycles have used to trigger
  archival, not archived this cycle. Champion's fold-aggregate fitness held
  flat at 0.870 across all 15 generations (919 trades, 36% win, 1% stops, 4
  halts, unchanged from the prior four cycles today). Best-of-generation
  fold-fitness ranged roughly 0.961-1.903, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-07-1310-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.030 → 8.033), draw count
  3168 → 3185, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 20.6
  KB, shows 156356 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both re-checked this
  week with nothing new, see `runs/2026-12-07-0900-daily-discussion.md`);
  spent the slot on a clean routine search batch instead.

- **Run 2026-12-07 (3-hourly check, ~09:46-10:16 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 155944 → 156152 (per
  `researcher_memory.tested`), stagnation/boldness counter 11324 → 11339.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 115, plus three prior 3-hourly checks' own
  evolve batches at ~01:10, ~04:11 and ~07:11 UTC — confirmed via
  `live_state.json`'s `updated` timestamp at session start,
  `2026-12-07T07:09:01+00:00`, matching `runs/2026-12-07-0711-evolve-batch-v3.md`).
  No pending hard-call reviews (`review-hard-calls` showed 0 pending, 6
  reviewed so far, unchanged). `AGENTS.md` size 201,060 bytes at session
  start — well under the margin range recent cycles have used to trigger
  archival, not archived this cycle. Champion's fold-aggregate fitness held
  flat at 0.870 across all 15 generations (919 trades, 36% win, 1% stops, 4
  halts, unchanged from the prior three cycles today). Best-of-generation
  fold-fitness ranged roughly 1.010-2.117, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-07-1016-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.028 → 8.030), draw count
  3153 → 3168, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.0
  KB, shows 156152 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both re-checked this
  week with nothing new, see `runs/2026-12-07-0900-daily-discussion.md`);
  spent the slot on a clean routine search batch instead.

- **Run 2026-12-07 (3-hourly check, ~06:47-07:11 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 155737 → 155944 (per
  `researcher_memory.tested`), stagnation/boldness counter 11308 → 11323.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 115, plus two prior 3-hourly checks' own evolve
  batches at ~01:10 and ~04:11 UTC — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-07T04:09:25+00:00`,
  matching `runs/2026-12-07-0411-evolve-batch-v3.md`). No pending hard-call
  reviews (`review-hard-calls` showed 0 pending, 6 reviewed so far,
  unchanged). `AGENTS.md` size 198,433 bytes at session start — well under
  the margin range recent cycles have used to trigger archival, not
  archived this cycle. Champion's fold-aggregate fitness held flat at 0.870
  across all 15 generations (919 trades, 36% win, 1% stops, 4 halts,
  unchanged from the prior two cycles today). Best-of-generation
  fold-fitness ranged roughly 1.274-2.150, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-07-0711-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.024 → 8.028), draw count
  3127 → 3153, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.1
  KB, shows 155944 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate; spent the slot on a clean
  routine search batch instead.

- **Run 2026-12-07 (3-hourly check, ~03:46-04:11 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 155530 → 155737 (per
  `researcher_memory.tested`), stagnation/boldness counter 11294 → 11308.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 115, plus the prior 3-hourly check's own evolve
  batch at ~01:10 UTC — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-07T01:06:40+00:00`, matching
  `runs/2026-12-07-0110-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 195,819 bytes at session start — well under the margin
  range recent cycles have used to trigger archival, not archived this
  cycle. Champion's fold-aggregate fitness held flat at 0.870 across all 15
  generations (919 trades, 36% win, 1% stops, 4 halts, unchanged from the
  prior two cycles today). Best-of-generation fold-fitness ranged roughly
  1.187-2.197, never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-07-0411-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.021 → 8.024), draw count
  3111 → 3127, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 22.1 KB,
  shows 155737 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate; spent the slot on a clean
  routine search batch instead.

- **Run 2026-12-07 (3-hourly check, ~00:46-01:10 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 155322 → 155530 (per
  `researcher_memory.tested`), stagnation/boldness counter 11279 → 11293.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 115, sold NEARUSDT, `tick % 7 == 3` so no
  evolve batch there — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-07T00:21:18+00:00`, matching
  `runs/2026-12-07-0020-daily-trading.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 192,965 bytes at session start — well under the margin
  range recent cycles have used to trigger archival, not archived this
  cycle. Champion's fold-aggregate fitness held flat at 0.870 across all 15
  generations (919 trades, 36% win, 1% stops, 4 halts — a day-to-day drift
  from the prior cycle's 0.916, consistent with the standing
  `fold-date-sensitivity` finding that the real evolve-time fold-aggregate
  score depends on the as-of date the sliding 4-year window ends on, not a
  regression). Best-of-generation fold-fitness ranged roughly 1.211-2.197,
  never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-07-0110-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.018 → 8.021), draw count
  3093 → 3111, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.1
  KB, shows 155530 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both re-checked this
  week with nothing new); spent the slot on a clean routine search batch
  instead.

