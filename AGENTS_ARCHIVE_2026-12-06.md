# AGENTS.md archive: 2026-12-06

Verbatim chronological "Current state" entries from `AGENTS.md`, covering
2026-12-06 ~00:46 UTC through 2026-12-06 ~22:12 UTC (all entries that day,
including the weekend all-hands 40-generation batch and its own embedded
archival-action entry about the 2026-12-05 slice). Moved here verbatim by
the 2026-12-10 3-hourly-check session to keep `AGENTS.md` under its 256KB
single-read limit — see that file's "Current state" section for the
archival-action entry recording this move, and for anything newer. For
anything older than 2026-12-06, see `AGENTS_ARCHIVE_2026-12-05.md` and the
chain of archive files it points to.

---

- **Run 2026-12-06 (3-hourly check, ~21:46-22:12 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 155115 → 155322 (per
  `researcher_memory.tested`), stagnation/boldness counter 11264 → 11278.**
  No live trading this cycle (daily tick already handled at 00:20 UTC, tick
  114; confirmed via `live_state.json`'s `updated` timestamp at session
  start, `2026-12-06T19:09:31+00:00`, matching the prior 3-hourly check's
  own evolve batch at ~19:09 UTC). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 190,414 bytes at session start — well under the margin
  range recent cycles have used to trigger archival, not archived this
  cycle. Champion's fold-aggregate fitness held flat at 0.916 across all 15
  generations (931 trades, 37% win, 1% stops, 4 halts, unchanged).
  Best-of-generation fold-fitness ranged roughly 1.136-2.124, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-06-2211-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.016 → 8.018), draw count
  3077 → 3093, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.4 KB,
  shows 155322 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both re-checked this
  week with nothing new); spent the slot on a clean routine search batch
  instead.

- **Run 2026-12-06 (3-hourly check, ~18:46-19:12 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 154909 → 155115 (per
  `researcher_memory.tested`), stagnation/boldness counter 11249 → 11263.**
  No live trading this cycle (daily tick already handled at 00:20 UTC, tick
  114; confirmed via `live_state.json`'s `updated` timestamp at session
  start, `2026-12-06T16:10:43+00:00`, matching the prior 3-hourly check's
  own evolve batch at ~16:13 UTC). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 187,863 bytes at session start — well under the margin
  range recent cycles have used to trigger archival, not archived this
  cycle. Champion's fold-aggregate fitness held flat at 0.916 across all 15
  generations (931 trades, 37% win, 1% stops, 4 halts, unchanged).
  Best-of-generation fold-fitness ranged roughly 0.934-2.176, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-06-1911-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.015 → 8.016), draw count
  3069 → 3077, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 20.4 KB,
  shows 155115 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both re-checked this
  week with nothing new); spent the slot on a clean routine search batch
  instead.

- **Run 2026-12-06 (3-hourly check, ~15:46-16:13 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 154704 → 154909 (per
  `researcher_memory.tested`), stagnation/boldness counter 11233 → 11249.**
  No live trading this cycle (daily tick already handled at 00:20 UTC, tick
  114; confirmed via `live_state.json`'s `updated` timestamp at session
  start, `2026-12-06T13:10:38+00:00`, matching the prior 3-hourly check's
  own evolve batch at ~13:13 UTC). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 185,312 bytes at session start — well under the margin
  range recent cycles have used to trigger archival, not archived this
  cycle. Champion's fold-aggregate fitness held flat at 0.916 across all 15
  generations (931 trades, 37% win, 1% stops, 4 halts, unchanged).
  Best-of-generation fold-fitness ranged roughly 1.040-1.992, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-06-1613-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.012 → 8.015), draw count
  3058 → 3069, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 20.4 KB,
  shows 154909 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both re-checked this
  week with nothing new); spent the slot on a clean routine search batch
  instead.

- **Run 2026-12-06 (3-hourly check, ~12:46-13:13 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 154496 → 154704 (per
  `researcher_memory.tested`), stagnation/boldness counter 11218 → 11233.**
  No live trading this cycle (daily tick already handled at 00:20 UTC, tick
  114; confirmed via `live_state.json`'s `updated` timestamp at session
  start, `2026-12-06T10:09:40+00:00`, matching the prior 3-hourly check's
  own evolve batch at ~10:12 UTC). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  Champion's fold-aggregate fitness held flat at 0.916 across all 15
  generations (931 trades, 37% win, 1% stops, 4 halts, unchanged).
  Best-of-generation fold-fitness ranged roughly 1.292-2.154, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-06-1313-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.007 → 8.012), draw count
  3022 → 3055, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 20.4 KB,
  shows 154704 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both re-checked this
  week with nothing new); spent the slot on a clean routine search batch
  instead.

- **Run 2026-12-06 (3-hourly check, ~09:46-10:12 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 154291 → 154496 (per
  `researcher_memory.tested`), stagnation/boldness counter 11203 → 11218.**
  No live trading this cycle (daily tick already handled at 00:20 UTC, tick
  114; confirmed via `live_state.json`'s `updated` timestamp at session
  start, `2026-12-06T06:58:42+00:00`, matching the prior 3-hourly check's
  own evolve batch at ~07:08 UTC). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  Champion's fold-aggregate fitness held flat at 0.916 across all 15
  generations (931 trades, 37% win, 1% stops, 4 halts, unchanged).
  Best-of-generation fold-fitness ranged roughly 1.234-1.760, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-06-1012-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; dashboard rebuilt with
  `EVO_STATE` set (`index.html` 21.4 KB, shows 154496 challenger idea(s)
  tried). Genome still v3 (1d) live, untouched. Container synced cleanly
  from `main` at session start via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle. No new structural work this cycle — item 5's
  actionable-without-owner-sign-off angles are exhausted per the
  2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's call, not
  a scheduled session's to re-litigate (both re-checked this week with
  nothing new); spent the slot on a clean routine search batch instead.

- **Run 2026-12-06 (3-hourly check, ~06:46-07:08 UTC): 15 more real
  `evolve` generations against the live v3 (1d) champion, run and fully
  verified locally — no promotion. Push collision with the concurrent
  weekend all-hands session below (same shape as 2026-12-05's own
  collision).** This session started from `tested`=153750 (same base as
  the weekend all-hands run) and ran its own clean 15-generation batch
  (→153955, stagnation 11164→11179, fitness held flat at 0.916,
  `python3 -m pytest -q` 505/505 before/after, `live_state.json` key diff
  genome-identical, `holdout-pressure` 8.001→8.003), but by the time it
  was ready to push, the weekend all-hands session (`evolve 40`, see
  directly below) had already landed its own larger batch from the same
  starting point plus an `AGENTS.md` archival. Rather than hand-splice
  two independently-run `researcher_memory`/`lineage` deltas (risking
  silently corrupting the bounded 202-entry lineage ring buffer's
  ordering), this session reset to the already-pushed state and did not
  merge its own tried-candidate records into the permanent file — no
  loss of consequence, since neither batch promoted and the
  genome/broker/journal were identical in both. Full writeup in
  `runs/2026-12-06-0708-evolve-batch-v3.md`. No live trading this cycle
  (daily tick already handled at 00:20 UTC, tick 114). No pending
  hard-call reviews.

- **Run 2026-12-06 (weekend all-hands, ~06:00-06:40 UTC): 40 more real
  `evolve` generations against the live v3 (1d) champion (2.5x a typical
  3-hourly batch, using the weekend's larger time budget), no promotion —
  cumulative candidates tried against v3 rose 153750 → 154291 (per
  `researcher_memory.tested`), stagnation/boldness counter 11164 → 11203.**
  No new structural thread opened this session — every actionable-without-
  owner-sign-off angle on the highest-value open item (item 5, short
  selling) has converged on the same non-dominance/no-crash-profit shape
  across three independent confirmation-signal families, and yesterday's
  session already closed off the one genuinely new kind of input available
  (measured funding rate — `fapi.binance.com` returns HTTP 451, Binance's
  own geo-restriction). Items 6/13 are explicitly the owner's call, not a
  scheduled session's to re-litigate. So this session spent its larger
  weekend budget on routine-but-thorough health checks plus a bigger-than-
  usual real search batch, rather than mining the same signal-search well
  again. Health checks (all read-only, before the evolve batch): 0 pending
  hard-call reviews (6 reviewed so far, unchanged); `holdout-pressure`
  margin 8.002 at 2994 cumulative draws going in, same slow-rise pattern
  item 13 already tracks; `live-benchmark` **+41.83% excess return** over
  113 real 1d bars (live +24.87% vs. buy-and-hold −16.96%), up from
  yesterday's +40.70% — continuing to strengthen, descriptive only, no
  trigger fires (see item 0); README.md's `## Status` and AMENDMENTS.md's
  last row both already correctly describe live v3 and the 2026-09-08
  drawdown-gate decision, nothing stale to fix. Champion's fold-aggregate
  fitness held flat at 0.916 across all 40 evolve generations (931 trades,
  37% win, 1% stops, 4 halts, unchanged). Best-of-generation fold-fitness
  ranged roughly 0.918-2.497, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — worked cleanly. See
  `runs/2026-12-06-0600-weekend-all-hands.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome dict confirmed
  byte-identical by direct equality check, broker/journal/hard_call_reviews
  untouched); `lineage` length unchanged at 202 (bounded ring buffer, no
  new promotion attempt recorded); `tools/edit_bundle_module.py sync
  --check` clean; `holdout-pressure` re-checked post-batch — margin rose
  slightly (8.002 → 8.007), draw count 2994 → 3022 (28 new sealed-holdout
  draws from this batch's fold-aggregate-gate-clearing candidates, all
  correctly rejected), same slow-rise pattern already tracked under item
  13, nothing new; `review-hard-calls` re-checked post-batch — still 0
  pending; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.8 KB,
  shows 154291 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. `AGENTS.md` size 247,766 bytes at session start — below the
  margin range recent cycles have used to trigger archival, not archived
  this cycle. Container synced cleanly from `main` at session start via
  `git checkout main` + `python3 tools/git_sync.py` fast-forward, no
  divergence, no shallow-clone staleness this cycle.

- **Run 2026-12-06 (3-hourly check, ~03:46-04:10 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 153542 → 153750 (per
  `researcher_memory.tested`), stagnation/boldness counter 11149 → 11163.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 114, plus the prior 3-hourly check's own evolve
  batch at ~00:46-01:09 UTC — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-06T01:07:15+00:00`, matching
  `runs/2026-12-06-0109-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 245,564 bytes at session start — below the margin range
  recent cycles have used to trigger archival, not archived this cycle.
  Champion's fold-aggregate fitness held flat at 0.916 across all 15
  generations (931 trades, 37% win, 1% stops, 4 halts, unchanged).
  Best-of-generation fold-fitness ranged roughly 0.934-1.931, never clearing
  the promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-06-0410-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `tools/edit_bundle_module.py sync
  --check` clean; `holdout-pressure` re-checked post-batch — margin rose
  slightly (7.999 → 8.002), draw count 2977 → 2994, same slow-rise pattern
  already tracked under item 13, nothing new; dashboard rebuilt with
  `EVO_STATE` set (`index.html` 22.9 KB, shows 153750 challenger idea(s)
  tried). Genome still v3 (1d) live, untouched. Container synced cleanly
  from `main` at session start via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-12-06 (3-hourly check, ~00:46-01:09 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 153337 → 153542 (per
  `researcher_memory.tested`), stagnation/boldness counter 11134 → 11149.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 114, sold NEARUSDT, `tick % 7 == 2` so no
  evolve batch there — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-06T00:22:32+00:00`, matching
  `runs/2026-12-06-0020-daily-trading.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 242,925 bytes at session start — below the margin range
  recent cycles have used to trigger archival, not archived this cycle.
  Champion's fold-aggregate fitness held flat at 0.916 across all 15
  generations (931 trades, 37% win, 1% stops, 4 halts, unchanged — a
  day-to-day drift from recent cycles' 1.099, consistent with the standing
  `fold-date-sensitivity` finding that the real evolve-time fold-aggregate
  score depends on the as-of date the sliding 4-year window ends on, not a
  regression). Best-of-generation fold-fitness ranged roughly 0.831-1.884,
  never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See `runs/2026-12-06-0109-evolve-batch-v3.md`.
  Verified before commit: `python3 -m pytest -q` 505/505 both before
  (baseline) and after `evolve`; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the
  repo) showed only `updated`/`researcher_memory`/`lineage` changed
  (genome, broker, journal, hard_call_reviews byte-identical); `lineage`
  length unchanged at 202 (bounded ring buffer, no new promotion attempt
  recorded); `tools/edit_bundle_module.py sync --check` clean;
  `holdout-pressure` re-checked post-batch — margin rose slightly (7.997 →
  7.999), draw count 2963 → 2977 (14 new sealed-holdout draws from this
  batch's fold-aggregate-gate-clearing candidates, all correctly rejected),
  same slow-rise pattern already tracked under item 13, nothing new;
  dashboard rebuilt with `EVO_STATE` set (`index.html` 21.8 KB, shows
  153542 challenger idea(s) tried). Genome still v3 (1d) live, untouched.
  Container synced cleanly from `main` at session start via `git checkout
  main` + `python3 tools/git_sync.py` fast-forward, no divergence, no
  shallow-clone staleness this cycle.



- **Archived 2026-12-06 (weekend all-hands, ~06:40 UTC): the next oldest
  remaining slice of this log (all nine 2026-12-05 entries, including that
  day's own two embedded archival-action entries about the 2026-12-03 and
  2026-12-04 slices) moved verbatim to new `AGENTS_ARCHIVE_2026-12-05.md`,
  cutting this file from 251,300 bytes back down** — the pre-write size was
  within ~4.7KB of the 256KB threshold, within the margin range every prior
  rotation in this index has used to trigger one. Verified via exact
  line-range removal (the removed 1106-line block diffed byte-for-byte
  identical against the new archive file's body, confirmed via `git diff`)
  and `python3 -m pytest -q` 505/505 unaffected (text-only change, no code
  touched). Nothing reworded, nothing lost — see that file (and, for
  anything older, the rest of this index below) for the full history. This
  file now keeps everything from 2026-12-06 ~00:46 UTC onward, plus the
  full "Owner decisions pending", promotion-history, "Measured", and
  "Rules" sections, never part of any rotation. No protected file touched,
  `live_state.json` untouched by this housekeeping step itself.
