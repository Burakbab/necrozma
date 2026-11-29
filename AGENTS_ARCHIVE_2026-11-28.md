# AGENTS.md archive — 2026-11-28

Verbatim chronological slice of `AGENTS.md`'s "Current state" log, moved out
to keep the main file under its 256KB single-read limit. Nothing reworded,
nothing lost. See `AGENTS.md` for the current log and all other sections
(Owner decisions pending, promotion history, Measured, Rules), none of which
are ever part of a rotation.

---

- **Run 2026-11-28 (3-hourly check, ~21:47-22:11 UTC): archived the
  2026-11-27 AGENTS.md log slice, then 15 more real `evolve` generations
  against the live v3 (1d) champion, no promotion — cumulative candidates
  tried against v3 rose 141437 → 141645 (per `researcher_memory.tested`),
  stagnation/boldness counter 10266 → 10281.** No live trading this cycle
  (daily tick already handled at the dedicated 00:20 UTC daily slot and by
  five prior 3-hourly checks' own evolve batches today — confirmed via
  `live_state.json`'s `updated` timestamp at session start,
  `2026-11-28T19:08:12+00:00`, matching `runs/2026-11-28-1908-evolve-batch-v3.md`).
  `AGENTS.md` size 256,259 bytes at session start — within the margin range
  every prior rotation in this index has used to trigger one — so archived
  the next oldest remaining slice (all nine 2026-11-27 entries) verbatim to
  new `AGENTS_ARCHIVE_2026-11-27.md` first (committed/pushed separately,
  `e43f489`, verified byte-for-byte identical against the removed slice),
  cutting this file to 234,080 bytes. With that done, used the rest of the
  slot for one more real 15-generation batch. Champion's fold-aggregate
  fitness held flat at 1.390 across all 15 generations (966 trades, 38%
  win, 1% stops, 3 halts, unchanged — no daily-bar roll this cycle).
  Best-of-generation fold-fitness ranged roughly 1.097-2.191, never
  clearing the promotion-margin bar. **A recurrence of item 9's
  double-backgrounding anti-pattern** (the harness's own `run_in_background`
  paired with a trailing shell `&` inside the same command) — caught
  immediately (the real PID was still alive after the tool reported
  "completed") and worked around by backgrounding a second, single-mechanism
  polling command that waited on the real PID; no state touched by the
  mistake itself. See `runs/2026-11-28-2211-evolve-batch-v3.md`. Verified
  before commit: `python3 -m pytest -q` 505/505 both before (baseline) and
  after `evolve`; top-level key diff of `live_state.json` (snapshotted
  before the batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.909 → 7.911), draw count
  2497 → 2499 (new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 19.7 KB, shows 141645
  challenger idea(s) tried). Genome still v3 (1d) live, untouched.
  Container synced cleanly from `main` via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-11-28 (3-hourly check, ~18:46-19:08 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 141231 → 141437 (per
  `researcher_memory.tested`), stagnation/boldness counter 10251 → 10265.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and by five prior 3-hourly checks' own evolve
  batches today — confirmed via `live_state.json`'s `updated` timestamp at
  session start, `2026-11-28T16:13:09+00:00`, matching
  `runs/2026-11-28-1615-evolve-batch-v3.md`). Reviewed open "Next steps"
  items first: items 2/5/6/13 all owner-gated or parked with no new
  evidence; items 3/7/8/9/10/11/12 closed/resolved; `review-hard-calls`
  showed 0 pending (6 reviewed so far, unchanged). Champion's
  fold-aggregate fitness held flat at 1.390 across all 15 generations (966
  trades, 38% win, 1% stops, 3 halts, unchanged — no daily-bar roll this
  cycle). Best-of-generation fold-fitness ranged roughly 1.205-1.984, never
  clearing the promotion-margin bar. Backgrounded via the harness's own
  `run_in_background` option directly on the `evolve` command, no
  `nohup`/`&`, per item 9's standing rule — worked cleanly, no sandbox
  denial. See `runs/2026-11-28-1908-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before
  the batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.909 → 7.911), draw count
  2487 → 2497 (new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 19.7 KB, shows 141437
  challenger idea(s) tried). Genome still v3 (1d) live, untouched.
  Container synced cleanly from `main` via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-11-28 (3-hourly check, ~15:46-16:15 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 141029 → 141231 (per
  `researcher_memory.tested`), stagnation/boldness counter 10236 → 10251.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and by five prior 3-hourly checks' own evolve
  batches today — confirmed via `live_state.json`'s `updated` timestamp at
  session start, `2026-11-28T13:07:01+00:00`, matching
  `runs/2026-11-28-1309-evolve-batch-v3.md`). Reviewed open "Next steps"
  items first: items 2/5/6/13 all owner-gated or parked with no new
  evidence; items 3/7/8/9/10/11/12 closed/resolved; `review-hard-calls`
  showed 0 pending (6 reviewed so far, unchanged). `AGENTS.md` size 251,227
  bytes at session start — under the archival-trigger range recent cycles
  have used, not archived this cycle. Champion's fold-aggregate fitness
  held flat at 1.390 across all 15 generations (966 trades, 38% win, 1%
  stops, 3 halts, unchanged — no daily-bar roll this cycle). Best-of-
  generation fold-fitness ranged roughly 1.389-1.984, never clearing the
  promotion-margin bar. Backgrounded via the harness's own
  `run_in_background` option directly on the `evolve` command, no
  `nohup`/`&`, per item 9's standing rule — worked cleanly, no sandbox
  denial. See `runs/2026-11-28-1615-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before
  the batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.907 → 7.911), draw count
  2487 → 2495 (new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 20.7 KB, shows 141231
  challenger idea(s) tried). Genome still v3 (1d) live, untouched.
  Container synced cleanly from `main` via `git checkout main` + `python3
  tools/git_sync.py` fast-forward through 50 already-pushed commits, no
  divergence, no shallow-clone staleness this cycle.

- **Run 2026-11-28 (3-hourly check, ~12:46-13:09 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 140822 → 141029 (per
  `researcher_memory.tested`), stagnation/boldness counter 10221 → 10235.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and by the prior three 3-hourly checks' own evolve
  batches today — confirmed via `live_state.json`'s `updated` timestamp at
  session start, `2026-11-28T10:11:36+00:00`, matching
  `runs/2026-11-28-1011-evolve-batch-v3.md`). Reviewed open "Next steps"
  items first: items 2/5/6/13 all owner-gated or parked with no new
  evidence; items 3/7/8/9/10/11/12 closed/resolved. `AGENTS.md` size
  248,522 bytes at session start — comfortably under the archival-trigger
  range recent cycles have used, not archived this cycle. Champion's
  fold-aggregate fitness held flat at 1.390 across all 15 generations (966
  trades, 38% win, 1% stops, 3 halts, unchanged — no daily-bar roll this
  cycle). Best-of-generation fold-fitness ranged roughly 1.390-1.984, never
  clearing the promotion-margin bar. Backgrounded via the harness's own
  `run_in_background` option directly on the `evolve` command, no
  `nohup`/`&`, per item 9's standing rule — worked cleanly, no sandbox
  denial. See `runs/2026-11-28-1309-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 baseline before `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.908 → 7.909), draw count
  2484 → 2487 (new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 20.7 KB, shows 141029
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` via `git checkout main` + `python3
  tools/git_sync.py` fast-forward through 50 already-pushed commits, no
  divergence, no shallow-clone staleness this cycle. Hit the recurring
  `pip3` vs `python3 -m pip` numpy/pandas split again — `python3 -m pip
  install -r requirements.txt -q` fixed it immediately, same as prior
  sessions.

- **Run 2026-11-28 (3-hourly check, ~09:46-10:11 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 140616 → 140822 (per
  `researcher_memory.tested`), stagnation/boldness counter 10205 → 10220.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and by the prior 3-hourly checks' own evolve batches
  — confirmed via `live_state.json`'s `updated` timestamp at session start,
  `2026-11-28T07:01:47+00:00`, matching
  `runs/2026-11-28-0709-evolve-batch-v3.md`). Reviewed the 09:00 UTC daily
  discussion's conclusions first: items 2/5/6/13 all owner-gated or parked
  with no new evidence; `review-hard-calls` showed 0 pending (6 reviewed so
  far, unchanged). `AGENTS.md` size 245,979 bytes at session start —
  comfortably under the archival-trigger range recent cycles have used, not
  archived this cycle. Champion's fold-aggregate fitness held flat at 1.390
  across all 15 generations (966 trades, 38% win, 1% stops, 3 halts,
  unchanged — no daily-bar roll this cycle). Best-of-generation fold-fitness
  ranged roughly 1.301-1.852, never clearing the promotion-margin bar.
  Backgrounded via the harness's own `run_in_background` option directly on
  the `evolve` command, no `nohup`/`&`, per item 9's standing rule — worked
  cleanly, no sandbox denial. See `runs/2026-11-28-1011-evolve-batch-v3.md`.
  Verified before commit: `python3 -m pytest -q` 505/505 baseline before
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin held essentially flat (7.905 → 7.908),
  draw count 2469 → 2484 (new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 19.7 KB, shows 140822
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-11-28 (weekend all-hands, ~06:00-07:03 UTC): `live-benchmark`
  re-run (weekly routine), then 40 real `evolve` generations against the
  live v3 (1d) champion — a deliberately larger batch than the 3-hourly
  checks' usual 15, using the weekend's bigger time budget on the core
  search — no promotion. Cumulative candidates tried against v3 rose
  140072 → 140616 (per `researcher_memory.tested`), stagnation/boldness
  counter 10165 → 10205.** Reviewed every open "Next steps" item first:
  items 5 (short selling), 6 (equities/FX) and 13 (HOLDOUT_SIGMA
  calibration) are all owner-gated (item 5's 2026-11-08 write-up explicitly
  says further parameter sweeps inside the same signal family are not a
  good use of a future session without a genuinely new kind of input, which
  this repo has no way to source — no borrow-rate/on-chain data, no
  credentials mechanism by design); item 2 is parked; items 3/8/9/10/11/12
  are closed/resolved; item 4's `review-hard-calls` showed 0 pending (6
  reviewed so far, unchanged). With nothing new to open on any structural
  item, spent the session on the standing core task plus a routine check
  that had fallen behind its own recommended cadence. `live-benchmark`
  (last run 2026-11-21, exactly a week prior): 105 1d bars, live account
  +26.02% (sharpe 1.96, maxDD -21.6%) vs. buy-and-hold +0.69% (sharpe 0.36,
  maxDD -41.7%) — excess +25.33%, down slightly from last week's +28.20%
  but still strongly positive; item 0's trigger 1 (persistent negative
  excess) still does not fire, no decision point reached. `AGENTS.md` size
  242,594 bytes at session start — comfortably under the archival-trigger
  range recent cycles have used, not archived this cycle. Champion's
  fold-aggregate fitness held flat at 1.390 across all 40 generations (966
  trades, 38% win, 1% stops, 3 halts, unchanged — no daily-bar roll this
  cycle, it's a weekend). Best-of-generation fold-fitness ranged roughly
  1.221-2.698, never clearing the promotion-margin bar. Backgrounded via
  the harness's own `run_in_background` option directly on the `evolve`
  command, no `nohup`/`&`, per item 9's standing rule — ran cleanly for its
  full ~57 minutes, no detachment issues. See
  `runs/2026-11-28-0600-weekend-all-hands.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.903 → 7.908), draw count
  2468 → 2482 (new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 21.1 KB, shows 140616
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-11-28 (3-hourly check, ~03:47-04:18 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 139866 → 140072 (per
  `researcher_memory.tested`), stagnation/boldness counter 10151 → 10165.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and by the prior 3-hourly check's own evolve batch —
  confirmed via `live_state.json`'s `updated` timestamp at session start,
  `2026-11-28T01:15:46+00:00`, matching `runs/2026-11-28-0118-evolve-batch-v3.md`).
  `AGENTS.md` size 240,033 bytes at session start — comfortably under the
  archival-trigger range recent cycles have used, not archived this cycle.
  Champion's fold-aggregate fitness held flat at 1.390 across all 15
  generations (966 trades, 38% win, 1% stops, 3 halts, unchanged — no
  daily-bar roll this cycle). Best-of-generation fold-fitness ranged
  roughly 1.037-2.489, never clearing the promotion-margin bar.
  Backgrounded via the harness's own `run_in_background` option directly
  on the `evolve` command, no `nohup`/`&`, per item 9's standing rule —
  worked cleanly, no sandbox denial. See
  `runs/2026-11-28-0418-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.903 → 7.905), draw count
  2460 → 2468 (new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 22.2 KB, shows 140072
  challenger idea(s) tried). Genome still v3 (1d) live, untouched.
  Container synced cleanly from `main` via `git checkout main` + `python3
  tools/git_sync.py` fast-forward through 29 already-pushed commits, no
  divergence, no shallow-clone staleness this cycle. Hit the recurring
  `pip3` vs `python3 -m pip` numpy/pandas split again — `python3 -m pip
  install -r requirements.txt -q` fixed it immediately, same as prior
  sessions.

- **Run 2026-11-28 (3-hourly check, ~00:47-01:18 UTC): archived the
  2026-11-26 AGENTS.md log slice, then 15 more real `evolve` generations
  against the live v3 (1d) champion, no promotion — cumulative candidates
  tried against v3 rose 139663 → 139866 (per `researcher_memory.tested`),
  stagnation/boldness counter 10136 → 10150.** No live trading this cycle
  (daily tick already handled at the dedicated 00:20 UTC daily slot —
  confirmed via `live_state.json`'s `updated` timestamp at session start,
  `2026-11-28T00:22:05+00:00`, matching
  `runs/2026-11-28-0020-daily-trading.md`; tick 106, `106 % 7 == 1` so that
  run didn't evolve either). `AGENTS.md` size 255,913 bytes at session
  start — within the margin range every prior rotation in this index has
  used to trigger one — so archived the next oldest remaining slice (all
  eight 2026-11-26 entries) verbatim to new `AGENTS_ARCHIVE_2026-11-26.md`
  first (committed/pushed separately, `2a13fe4`, verified byte-for-byte
  identical against the removed slice), cutting this file to 235,766
  bytes. With that done, used the rest of the slot for one more real
  15-generation batch (backgrounded via the harness's own
  `run_in_background` option directly on the `evolve` command, no
  `nohup`/`&`, per item 9's standing rule — worked cleanly). Champion's
  fold-aggregate fitness held flat at 1.390 across all 15 generations (966
  trades, 38% win, 1% stops, 3 halts, unchanged — no daily-bar roll this
  cycle). Best-of-generation fold-fitness ranged roughly 1.086-2.968, never
  clearing the promotion-margin bar. **A third recurrence of item 9's
  double-backgrounding anti-pattern, this time on the follow-up
  verification `pytest` run** (a trailing shell `&` combined with the
  tool's own `run_in_background: true`) — caught immediately (the real
  pytest PID was still running after the tool reported the wrapper
  "completed"), worked around by polling the real PID until it exited; no
  state touched by that step regardless, so no harm — see item 9 for the
  updated wording this recurrence prompted. See
  `runs/2026-11-28-0118-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin held essentially flat (7.903 → 7.904),
  draw count 2460 → 2463 (new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 21.1 KB, shows 139866
  challenger idea(s) tried). Genome still v3 (1d) live, untouched.
  Container synced cleanly from `main` via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.
