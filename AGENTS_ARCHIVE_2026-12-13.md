# AGENTS.md archive — 2026-12-13 entries

Moved verbatim out of `AGENTS.md`'s "Current state" log on 2026-12-17
(3-hourly check, ~06:46-06:50 UTC) to keep that file under its 256KB
single-read limit. Nothing reworded, nothing lost.

- **Run 2026-12-13 (3-hourly check, ~21:47-22:08 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 165801 → 166009 (per
  `researcher_memory.tested`), stagnation/boldness counter 12042 → 12056.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 121, plus the prior 3-hourly check's own evolve
  batch at ~18:46-19:08 UTC — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-13T19:06:51+00:00`, matching
  `runs/2026-12-13-1908-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 257,700 bytes at session start — under the 256KB
  threshold, not archived this cycle. Champion's fold-aggregate fitness held
  flat at 1.132 across all 15 generations (964 trades, 39% win, 1% stops, 3
  halts, unchanged from the prior cycle). Best-of-generation fold-fitness
  ranged roughly 1.289-2.862, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — ran cleanly end to end, no
  classifier refusal, exit code 0, ~20 minutes. See
  `runs/2026-12-13-2208-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker
  byte-identical); `lineage` length unchanged at 202 (bounded ring buffer,
  no new promotion attempt recorded); `tools/edit_bundle_module.py sync
  --check` clean; `holdout-pressure` re-checked post-batch — margin rose
  slightly (8.084 → 8.086), draw count 3530 → 3543, same slow-rise pattern
  already tracked under item 13, nothing new; dashboard rebuilt with
  `EVO_STATE` set (`index.html` 19.4 KB). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence
  (10 commits behind, started in detached HEAD). No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate; spent the slot on a clean
  routine search batch instead.

- **Run 2026-12-13 (3-hourly check, ~18:46-19:08 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 165593 → 165801 (per
  `researcher_memory.tested`), stagnation/boldness counter 12027 → 12041.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 121, plus the prior 3-hourly check's own evolve
  batch at ~15:47-16:11 UTC — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-13T16:08:47+00:00`, matching
  `runs/2026-12-13-1611-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 255,143 bytes at session start — under the 256KB
  threshold, not archived this cycle. Champion's fold-aggregate fitness held
  flat at 1.132 across all 15 generations (964 trades, 39% win, 1% stops, 3
  halts, unchanged from the prior cycle). Best-of-generation fold-fitness
  ranged roughly 1.363-2.226, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — ran cleanly end to end, no
  classifier refusal, exit code 0, ~20 minutes. See
  `runs/2026-12-13-1908-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker
  byte-identical); `lineage` length unchanged at 202 (bounded ring buffer,
  no new promotion attempt recorded); `tools/edit_bundle_module.py sync
  --check` clean; `holdout-pressure` re-checked post-batch — margin rose
  slightly (8.083 → 8.084), draw count 3521 → 3530, same slow-rise pattern
  already tracked under item 13, nothing new; dashboard rebuilt with
  `EVO_STATE` set (`index.html` 20.5 KB). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence
  (9 commits behind, started in detached HEAD). No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate; spent the slot on a clean
  routine search batch instead.

- **Run 2026-12-13 (3-hourly check, ~15:47-16:11 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 165387 → 165593 (per
  `researcher_memory.tested`), stagnation/boldness counter 12012 → 12026.
  The classifier block that refused `evolve` at the prior (~12:46-12:50 UTC)
  cycle did NOT recur this cycle — the batch launched and ran to completion
  normally.** No live trading this cycle (daily tick already handled at the
  dedicated 00:20 UTC daily slot, tick 121, plus the prior 3-hourly check's
  own evolve batch at ~09:47-10:09 UTC — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-13T10:08:17+00:00`, matching
  `runs/2026-12-13-1009-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 252,467 bytes at session start — under the 256KB
  threshold, not archived this cycle. Champion's fold-aggregate fitness held
  flat at 1.132 across all 15 generations (964 trades, 39% win, 1% stops, 3
  halts, unchanged from the prior cycle). Best-of-generation fold-fitness
  ranged roughly 1.132-2.053, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — ran cleanly end to end, no
  classifier refusal, exit code 0, ~24 minutes. See
  `runs/2026-12-13-1611-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker
  byte-identical); `lineage` length unchanged at 202 (bounded ring buffer,
  no new promotion attempt recorded); `tools/edit_bundle_module.py sync
  --check` clean; `holdout-pressure` re-checked post-batch — margin rose
  slightly (8.080 → 8.082), draw count 3503 → 3516, same slow-rise pattern
  already tracked under item 13, nothing new; dashboard rebuilt with
  `EVO_STATE` set (`index.html` 19.4 KB). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence.
  No new structural work this cycle — item 5's actionable-without-owner-
  sign-off angles are exhausted per the 2026-11-08/2026-12-05 writeups, and
  items 6/13 are the owner's call, not a scheduled session's to re-litigate;
  spent the slot on a clean routine search batch instead.

- **Run 2026-12-13 (3-hourly check, ~12:46-12:50 UTC): `evolve` refused by
  Claude Code's own auto-mode permission classifier — the same intermittent
  block logged repeatedly this week, not a new mechanism.** Same reason
  (`[Destructive or Unwanted Actions]`) as every prior refusal. No live
  trading needed (tick 121 already handled; next bar not due until
  tomorrow's 00:20 UTC slot). No pending hard-call reviews (0 pending, 6
  reviewed, unchanged). Baseline `python3 -m pytest -q` 505/505. Confirmed
  the block is scoped to `evolve` specifically: `summary` and
  `holdout-pressure` (margin 8.080, draw count 3503, consistent with the
  state the prior ~09:47-10:09 UTC cycle's evolve batch already reached, not
  a new change) both ran normally. Per the harness's own instruction not to
  work around a denial, no alternative invocation was attempted. See
  `runs/2026-12-13-1247-evolve-blocked.md`. No code or state changed this
  cycle; this commit is documentation only.

- **Run 2026-12-13 (3-hourly check, ~09:47-10:09 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 165186 → 165387 (per
  `researcher_memory.tested`), stagnation/boldness counter 11996 → 12011.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 121, plus the weekend all-hands' own
  40-generation batch at ~06:00-06:30 UTC and the 09:00 UTC daily discussion
  — confirmed via `live_state.json`'s `updated` timestamp at session start,
  `2026-12-13T06:53:59+00:00`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 248,642 bytes at session start — under the 256KB
  threshold, not archived this cycle. Champion's fold-aggregate fitness held
  flat at 1.132 across all 15 generations (964 trades, 39% win, 1% stops, 3
  halts, unchanged from the weekend all-hands' own batch). Best-of-generation
  fold-fitness ranged roughly 1.112-2.862, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — the first
  `wait` call exceeded its own foreground timeout and was moved to
  background (via the tool's own `run_in_background`, no shell `&`
  combined with it); the real process was confirmed still running cleanly
  via `ps aux` (generation 8/15 at that point) and a re-issued `wait`
  returned normally with exit code 0 once the batch finished. See
  `runs/2026-12-13-1009-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.067 → 8.068), draw count
  3413 → 3419, same slow-rise pattern already tracked under item 13, nothing
  new; dashboard rebuilt with `EVO_STATE` set (`index.html` 20.5 KB). Genome
  still v3 (1d) live, untouched. Container synced cleanly from `main` at
  session start via `git checkout main` + `python3 tools/git_sync.py`
  fast-forward, no divergence (6 commits behind). No new structural work
  this cycle — item 5's actionable-without-owner-sign-off angles are
  exhausted per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the
  owner's call, not a scheduled session's to re-litigate; spent the slot on
  a clean routine search batch instead.

- **Run 2026-12-13 (weekend all-hands, ~06:00-06:30 UTC): a deeper 40-generation
  `evolve` batch against the live v3 (1d) champion (bigger than a 3-hourly
  check's usual 15, per this slot's larger time budget), no promotion, plus
  a routine `live-benchmark` re-check — no new structural work opened, same
  conclusion the last several weekend/3-hourly sessions have already
  recorded.** Cumulative candidates tried against v3 rose 164638 → 165186
  (per `researcher_memory.tested`), stagnation/boldness counter 11956 →
  11996. Champion's fold-aggregate fitness held flat at 1.132 across all 40
  generations (964 trades, 39% win, 1% stops, 3 halts, unchanged from the
  prior cycle). Best-of-generation fold-fitness ranged roughly 1.125-2.629,
  never clearing the promotion-margin bar. `live-benchmark` re-check (per
  item 0's standing recommendation that weekend sessions run this as
  routine): **+40.75% excess return over 120 real 1d bars**
  (2026-08-14 to 2026-12-12), essentially flat vs. the prior 3-hourly
  check's own trajectory (+40.70%/112 bars on 2026-12-05) — still strongly
  positive, no trigger fires. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — ran cleanly
  end to end, no classifier refusal, exit code 0, ~25 minutes for the full
  40 generations. Verified before commit: `python3 -m pytest -q` 505/505
  both before (baseline) and after `evolve`; top-level key diff of
  `live_state.json` (snapshotted before the batch, in gitignored
  scratchpad, outside the repo) showed only `updated`/`researcher_memory`/
  `lineage` changed (genome, broker, journal, hard_call_reviews
  byte-identical); `lineage` length unchanged at 202 (bounded ring buffer,
  no new promotion attempt recorded); genome version unchanged at 3;
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.076 → 8.079), draw count
  3471 → 3497, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 20.5
  KB). Genome still v3 (1d) live, untouched. Container synced cleanly from
  `main` at session start via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence (4 commits behind, all
  from the prior day's 3-hourly checks and daily tick). No pending
  hard-call reviews (`review-hard-calls` showed 0 pending, 6 reviewed so
  far, unchanged). `AGENTS.md` size 244,739 bytes at session start — well
  under the 256KB threshold, not archived this cycle (already archived
  earlier today at the 00:20 UTC daily-trading run). **Why no new
  structural angle was opened this weekend**: re-read the full "Next
  steps" list before starting — item 5 (short selling) was declared
  running into a real ceiling as of the 2026-11-08 writeup (three
  independently-constructed confirmation signals all showed the same
  in-sample-sweet-spot-fails-out-of-sample shape, and no variant tried has
  ever profited in a real severe crash), and the one remaining
  alternative-input idea it named (a measured crypto borrow rate instead
  of the modelled constant) was checked and closed 2026-12-05 — Binance's
  real funding-rate endpoint (`fapi.binance.com`) returns HTTP 451
  (geo-restricted), not reachable from this environment; item 6
  (equities/FX) and item 13 (holdout-sigma decay/reset) both remain
  explicitly the owner's call, already quantified, not a scheduled
  session's to re-litigate. With no unexplored angle that doesn't need
  either new data this environment can't reach or an owner decision,
  this slot's highest-value use was the routine search batch (sized up for
  the extra time budget) plus the recommended live-benchmark check, done
  cleanly and verified, rather than forcing a new angle that would just
  re-confirm an already-closed finding.

- **Run 2026-12-13 (3-hourly check, ~03:46-04:07 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 164433 → 164638 (per
  `researcher_memory.tested`), stagnation/boldness counter 11942 → 11956.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 121, plus the prior 3-hourly check's own evolve
  batch at ~00:46-01:08 UTC — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-13T01:05:48+00:00`, matching
  `runs/2026-12-13-0108-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 241,961 bytes at session start — under the 256KB
  threshold, not archived this cycle. Champion's fold-aggregate fitness held
  flat at 1.132 across all 15 generations (964 trades, 39% win, 1% stops, 3
  halts, unchanged from the prior cycle). Best-of-generation fold-fitness
  ranged roughly 1.132-2.032, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — the first `wait` call exceeded
  its own foreground timeout and was moved to background by the harness; the
  real process was confirmed still running cleanly via `ps aux` (generation
  9/15 at that point) and a re-issued `wait` with a longer timeout returned
  normally with exit code 0 once the batch finished. See
  `runs/2026-12-13-0407-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.074 → 8.076), draw count
  3459 → 3471, same slow-rise pattern already tracked under item 13, nothing
  new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.3 KB). Genome
  still v3 (1d) live, untouched. Container synced cleanly from `main` at
  session start via `git checkout main` + `python3 tools/git_sync.py`
  fast-forward, no divergence. No new structural work this cycle — item 5's
  actionable-without-owner-sign-off angles are exhausted per the
  2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's call, not a
  scheduled session's to re-litigate; spent the slot on a clean routine
  search batch instead.

- **Run 2026-12-13 (3-hourly check, ~00:46-01:08 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 164231 → 164433 (per
  `researcher_memory.tested`), stagnation/boldness counter 11927 → 11942.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 121, no trade — confirmed via
  `live_state.json`'s `updated` timestamp at session start,
  `2026-12-13T00:21:17+00:00`, matching `runs/2026-12-13-0020-daily-trading.md`;
  this is the first 3-hourly check after today's daily tick). No pending
  hard-call reviews (`review-hard-calls` showed 0 pending, 6 reviewed so far,
  unchanged). `AGENTS.md` size 239,224 bytes at session start — under the
  256KB threshold, not archived this cycle. Champion's fold-aggregate
  fitness held flat at 1.132 across all 15 generations (964 trades, 39%
  win, 1% stops, 3 halts — a day-to-day drift from the prior cycle's 1.389,
  consistent with the standing `fold-date-sensitivity` finding that the
  real evolve-time fold-aggregate score depends on the as-of date the
  sliding 4-year window ends on, not a regression). Best-of-generation
  fold-fitness ranged roughly 1.132-2.411, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — ran cleanly
  end to end, no classifier refusal, exit code 0. See
  `runs/2026-12-13-0108-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.073 → 8.074), draw count
  3449 → 3459, same slow-rise pattern already tracked under item 13, nothing
  new; dashboard rebuilt with `EVO_STATE` set (`index.html` 19.8 KB). Genome
  still v3 (1d) live, untouched. Container synced cleanly from `main` at
  session start via `git checkout main` + `python3 tools/git_sync.py`
  fast-forward, no divergence. No new structural work this cycle — item 5's
  actionable-without-owner-sign-off angles are exhausted per the
  2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's call, not a
  scheduled session's to re-litigate; spent the slot on a clean routine
  search batch instead.

- **Run 2026-12-13 (daily trading, ~00:20-00:21 UTC): tick 121, no trade —
  `crisis` regime lockdown rejected the proposed NEARUSDT sell, same pattern
  as tick 120.** NAV $12,486.08 → $12,486.32 (position unchanged: 29.43
  NEARUSDT, cash $12,456.90). Decision journal: regime `crisis`, breadth 0%,
  both `consult_risky`/`consult_moderate` proposed selling NEARUSDT
  (leadership lost, trend -16.8%, rsi 36, agreement 0.67), order rejected by
  the crisis-regime lockdown (scale 0.00) before reaching the broker —
  `hard_call.is_hard_call: false`, not flagged. 121 % 7 = 2, so no `evolve`
  batch this cycle per the daily-run protocol (3-hourly checks already cover
  evolve cadence). `review-hard-calls` showed 0 pending, 6 reviewed,
  unchanged. `AGENTS.md` size 261,001 bytes at session start — under the
  256KB (262,144 byte) threshold but close; this entry is kept short rather
  than archived, since a routine daily-trading slot isn't the place to spend
  time on a careful chronological-cut housekeeping pass — flagging again for
  the next 3-hourly/weekend session with room to do it properly. Dashboard
  rebuilt (`index.html` 19.4 KB). Genome still v3 (1d) live, untouched.
  Container synced cleanly from `main` at session start, fast-forward, no
  divergence. Constitution verified `726dfa4bac85891a`, unchanged.
