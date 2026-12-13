# AGENTS.md archive — 2026-12-09

Moved verbatim from AGENTS.md's "Current state" log on 2026-12-13 (daily
trading run, ~00:20-00:21 UTC) to keep that file under its 256KB single-read
limit. Nothing reworded, nothing lost. These are all the 2026-12-09 dated
entries, in original chronological order (most recent first, matching the
live file's own ordering).

---

- **Run 2026-12-09 (3-hourly check, ~21:46-22:15 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 160068 → 160275 (per
  `researcher_memory.tested`), stagnation/boldness counter 11624 → 11639.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 117, plus five prior 3-hourly checks' own
  evolve batches earlier today and the 09:00/20:30 UTC daily
  discussion/evaluation slots — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-09T19:13:51+00:00`, matching
  `runs/2026-12-09-1917-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 256,937 bytes at session start — within ~5.2KB of the
  256KB single-read threshold recent cycles have used to trigger archival,
  not archived this cycle (a routine 3-hourly check isn't the slot to spend
  on a careful chronological-cut housekeeping pass; flagging again for the
  next session with room to spend most of its slot on it). Champion's
  fold-aggregate fitness held flat at 1.194 across all 15 generations (905
  trades, 36% win, 1% stops, 4 halts, unchanged from the prior cycle today).
  Best-of-generation fold-fitness ranged roughly 1.201-2.478, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly, no recurrence of the item-9 mistake shape
  this cycle. See `runs/2026-12-09-2147-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.059 → 8.061), draw count
  3361 → 3371, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.7 KB,
  shows 160275 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate; spent the slot on a clean
  routine search batch instead.

- **Run 2026-12-09 (3-hourly check, ~18:47-19:17 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 159862 → 160068 (per
  `researcher_memory.tested`), stagnation/boldness counter 11608 → 11623.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 117, plus four prior 3-hourly checks' own
  evolve batches earlier today — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-09T16:14:30+00:00`,
  matching `runs/2026-12-09-1617-evolve-batch-v3.md`). No pending
  hard-call reviews (`review-hard-calls` showed 0 pending, 6 reviewed so
  far, unchanged). `AGENTS.md` size 253,441 bytes at session start — close
  to but still under the 256KB single-read threshold recent cycles have
  used to trigger archival, not archived this cycle (flagging for the next
  session with room to spend most of its slot on housekeeping). Champion's
  fold-aggregate fitness held flat at 1.194 across all 15 generations (905
  trades, 36% win, 1% stops, 4 halts, unchanged from the prior cycle
  today). Best-of-generation fold-fitness ranged roughly 1.226-1.743, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule for the `evolve` call itself — worked cleanly. **New
  occurrence of item 9's recurring mistake, caught live**: launching the
  separate post-batch verification `pytest` run, this session combined a
  trailing shell `&` with the tool's own `run_in_background: true` on the
  same command — the tool reported it "completed" in under a second
  (it had only run the `echo $!`) while the real `pytest` process kept
  running detached for its full ~2.5 minutes. Caught immediately via `ps
  aux` showing the real PID still alive, then waited correctly by polling
  `kill -0 <pid>` instead of trusting the false completion signal. No harm
  — see `runs/2026-12-09-1917-evolve-batch-v3.md` for the full writeup;
  not a new doc/code change, item 9 already covers this exact failure
  shape and fix. Verified before commit: `python3 -m pytest -q` 505/505
  both before (baseline) and after `evolve`, confirmed via the real
  process's actual exit; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the
  repo) showed only `updated`/`researcher_memory`/`lineage` changed
  (genome byte-identical by direct equality check); `lineage` length
  unchanged at 202 (bounded ring buffer, no new promotion attempt
  recorded); `tools/edit_bundle_module.py sync --check` clean;
  `holdout-pressure` re-checked post-batch — margin rose slightly
  (8.059 → 8.060), draw count 3357 → 3361, same slow-rise pattern already
  tracked under item 13, nothing new; dashboard rebuilt with `EVO_STATE`
  set (`index.html` 20.6 KB, shows 160068 challenger idea(s) tried).
  Genome still v3 (1d) live, untouched. Container synced cleanly from
  `main` at session start via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle. No new structural work this cycle — item 5's
  actionable-without-owner-sign-off angles are exhausted per the
  2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's call, not
  a scheduled session's to re-litigate; spent the slot on a clean routine
  search batch instead.

- **Run 2026-12-09 (3-hourly check, ~15:46-16:17 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 159656 → 159862 (per
  `researcher_memory.tested`), stagnation/boldness counter 11594 → 11608.
  New finding: the first two `evolve` attempts this cycle hit Binance's own
  temporary-IP-ban response (`HTTP 418`) on the cold fetch (`state/cache/`
  starts empty every fresh container, so the first `evolve`/`tick` each
  session re-fetches all 27 symbols × 4y from `data-api.binance.vision` in
  one burst) — confirmed via direct `curl -I` (`retry-after: 397` then
  `176`), not a code bug. Polling until a plain GET returned 200 and
  retrying unblocked cleanly both times; the third attempt ran clean.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 117, plus three prior 3-hourly checks' own
  evolve batches earlier today — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-09T13:03:54+00:00`,
  matching `runs/2026-12-09-1305-evolve-batch-v3.md`). No pending
  hard-call reviews (`review-hard-calls` showed 0 pending, 6 reviewed so
  far, unchanged). `AGENTS.md` size 249,866 bytes at session start — under
  the margin range recent cycles have used to trigger archival, not
  archived this cycle. Champion's fold-aggregate fitness held flat at 1.194
  across all 15 generations (905 trades, 36% win, 1% stops, 4 halts,
  unchanged from the prior cycle today). Best-of-generation fold-fitness
  ranged roughly 1.078-2.296, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — worked cleanly once the
  Binance ban cleared. See `runs/2026-12-09-1617-evolve-batch-v3.md`.
  Verified before commit: `python3 -m pytest -q` 505/505 both before
  (baseline) and after `evolve`; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the
  repo) showed only `updated`/`researcher_memory`/`lineage` changed
  (genome, broker byte-identical by direct equality check); `lineage`
  length unchanged at 202 (bounded ring buffer, no new promotion attempt
  recorded); `tools/edit_bundle_module.py sync --check` clean;
  `holdout-pressure` re-checked post-batch — margin rose slightly
  (8.058 → 8.059), draw count 3348 → 3357, same slow-rise pattern already
  tracked under item 13, nothing new; dashboard rebuilt with `EVO_STATE`
  set (`index.html` 20.6 KB, shows 159862 challenger idea(s) tried).
  Genome still v3 (1d) live, untouched. Container synced cleanly from
  `main` at session start via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle. No new structural work this cycle — item 5's
  actionable-without-owner-sign-off angles are exhausted per the
  2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's call, not
  a scheduled session's to re-litigate; spent the slot on a clean routine
  search batch plus documenting the new Binance-418-ban finding above. If
  that ban starts recurring multiple times per *day* (not just within one
  cold-start session), that's the trigger for a future session to actually
  patch `core/market.py`'s `_get()` retry/backoff to honor `Retry-After`
  for a 418 specifically — not fixed this cycle, since it hasn't recurred
  often enough yet to justify touching a file this many other sessions
  share.

- **Run 2026-12-09 (3-hourly check, ~12:46-13:05 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 159453 → 159656 (per
  `researcher_memory.tested`), stagnation/boldness counter 11579 → 11594.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 117, plus two prior 3-hourly checks' own
  evolve batches earlier today — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-09T10:06:09+00:00`,
  matching `runs/2026-12-09-1008-evolve-batch-v3.md`). No pending
  hard-call reviews (`review-hard-calls` showed 0 pending, 6 reviewed so
  far, unchanged). `AGENTS.md` size 247,043 bytes at session start — under
  the margin range recent cycles have used to trigger archival, not
  archived this cycle. Champion's fold-aggregate fitness held flat at
  1.194 across all 15 generations (905 trades, 36% win, 1% stops, 4 halts,
  unchanged from the prior cycle today). Best-of-generation fold-fitness
  ranged roughly 0.841-2.850, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — the `wait` call exceeded its
  own foreground timeout and was moved to background by the harness; the
  real process kept running cleanly throughout and the notification
  arrived with exit code 0. See `runs/2026-12-09-1305-evolve-batch-v3.md`.
  Verified before commit: `python3 -m pytest -q` 505/505 both before
  (baseline) and after `evolve`; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the
  repo) showed only `updated`/`researcher_memory`/`lineage` changed
  (genome, broker, journal, hard_call_reviews byte-identical); `lineage`
  length unchanged at 202 (bounded ring buffer, no new promotion attempt
  recorded); `tools/edit_bundle_module.py sync --check` clean;
  `holdout-pressure` re-checked post-batch — margin rose slightly
  (8.057 → 8.058), draw count 3339 → 3349, same slow-rise pattern already
  tracked under item 13, nothing new; dashboard rebuilt with `EVO_STATE`
  set (`index.html` 22.0 KB, shows 159656 challenger idea(s) tried).
  Genome still v3 (1d) live, untouched. Container synced cleanly from
  `main` at session start via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle. No new structural work this cycle — item 5's
  actionable-without-owner-sign-off angles are exhausted per the
  2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's call, not
  a scheduled session's to re-litigate (both already re-checked recently);
  spent the slot on a clean routine search batch instead.

- **Run 2026-12-09 (3-hourly check, ~09:46-10:08 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 159249 → 159453 (per
  `researcher_memory.tested`), stagnation/boldness counter 11564 → 11578.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 117, plus two prior 3-hourly checks' own
  evolve batches earlier today — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-09T07:15:15+00:00`,
  matching `runs/2026-12-09-0720-evolve-batch-v3.md`). No pending
  hard-call reviews (`review-hard-calls` showed 0 pending, 6 reviewed so
  far, unchanged). `AGENTS.md` size 244,181 bytes at session start — under
  the margin range recent cycles have used to trigger archival, not
  archived this cycle. Champion's fold-aggregate fitness held flat at
  1.194 across all 15 generations (905 trades, 36% win, 1% stops, 4 halts,
  unchanged from the prior cycle today). Best-of-generation fold-fitness
  ranged roughly 1.072-2.850, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — both the `wait` call and a
  follow-up polling loop exceeded their own foreground timeout and were
  moved to background by the harness; the real process kept running
  cleanly throughout and both notifications arrived with exit code 0. See
  `runs/2026-12-09-1008-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.057 → 8.058), draw count
  3344 → 3349, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 23.1 KB,
  shows 159453 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both already re-checked
  recently); spent the slot on a clean routine search batch instead.

- **Run 2026-12-09 (3-hourly check, ~07:11-07:20 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 159043 → 159249 (per
  `researcher_memory.tested`), stagnation/boldness counter 11549 → 11564.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 117, plus the prior two 3-hourly checks' own
  evolve batches earlier today — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-09T04:06:14+00:00`, matching
  `runs/2026-12-09-0408-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 241,362 bytes at session start — under the margin range
  recent cycles have used to trigger archival, not archived this cycle.
  Champion's fold-aggregate fitness held flat at 1.194 across all 15
  generations (905 trades, 36% win, 1% stops, 4 halts, unchanged from the
  prior cycle today). Best-of-generation fold-fitness ranged roughly
  1.223-1.899, never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — the `wait` call exceeded its foreground timeout and was
  moved to background by the harness; the real process kept running
  cleanly and the re-issued `wait` returned exit code 0 normally. See
  `runs/2026-12-09-0720-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.057 → 8.057), draw count
  3340 → 3344, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 23.1 KB,
  shows 159249 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both already re-checked
  recently); spent the slot on a clean routine search batch instead.

- **Run 2026-12-09 (3-hourly check, ~03:46-04:08 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 158837 → 159043 (per
  `researcher_memory.tested`), stagnation/boldness counter 11534 → 11548.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 117, plus the prior 3-hourly check's own evolve
  batch at ~01:11 UTC — confirmed via `live_state.json`'s `updated` timestamp
  at session start, `2026-12-09T01:08:56+00:00`, matching
  `runs/2026-12-09-0111-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 238,551 bytes at session start — under the margin range
  recent cycles have used to trigger archival, not archived this cycle.
  Champion's fold-aggregate fitness held flat at 1.194 across all 15
  generations (905 trades, 36% win, 1% stops, 4 halts, unchanged from the
  prior cycle today). Best-of-generation fold-fitness ranged roughly
  1.099-2.322, never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — the `wait` call exceeded its foreground timeout and was
  moved to background by the harness; the real process kept running
  cleanly and a re-issued `wait` returned exit code 0 normally. See
  `runs/2026-12-09-0408-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.055 → 8.057), draw count
  3332 → 3340, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 23.1 KB,
  shows 159043 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both already re-checked
  recently); spent the slot on a clean routine search batch instead.

- **Run 2026-12-09 (3-hourly check, ~00:46-01:11 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 158631 → 158837 (per
  `researcher_memory.tested`), stagnation/boldness counter 11519 → 11533.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 117 — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-09T00:21:22+00:00`,
  matching `runs/2026-12-09-0020-daily-trading.md`; this is the first
  3-hourly check after today's daily tick). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  Champion's fold-aggregate fitness held flat at 1.194 across all 15
  generations (905 trades, 36% win, 1% stops, 4 halts — a day-to-day drift
  from yesterday's 0.980 figure, consistent with the standing
  `fold-date-sensitivity` finding that the real evolve-time fold-aggregate
  score depends on the as-of date the sliding 4-year window ends on, not a
  regression). Best-of-generation fold-fitness ranged roughly 1.191-2.188,
  never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — the first `wait` call was wrapped in a 590s `timeout`
  that expired before the ~9.5-minute batch finished (harmless, confirmed
  the real child process was still running cleanly via `ps`, then re-ran
  `wait` with no outer timeout and it returned normally). See
  `runs/2026-12-09-0111-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.053 → 8.055), draw count
  3324 → 3332, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 22.1 KB,
  shows 158837 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. `AGENTS.md` size 235,468 bytes at
  session start — under the margin range recent cycles have used to
  trigger archival, not archived this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both already re-checked
  recently); spent the slot on a clean routine search batch instead.

