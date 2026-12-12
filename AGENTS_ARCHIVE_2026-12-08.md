# AGENTS.md archive — 2026-12-08

Chronological slice of AGENTS.md's "Current state" log, archived
2026-12-12 (weekend all-hands) to keep the live file under its 256KB
single-read limit. Moved verbatim, nothing reworded, nothing lost.
See AGENTS.md itself (and the rest of its archive index) for anything
older or newer.

- **Run 2026-12-08 (3-hourly check, ~21:46-22:11 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 158424 → 158631 (per
  `researcher_memory.tested`), stagnation/boldness counter 11504 → 11519.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 116, plus seven prior 3-hourly checks' own
  evolve batches earlier today and the 09:00 UTC daily discussion and the
  20:30 UTC daily evaluation in between — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-08T19:07:05+00:00`,
  matching `runs/2026-12-08-1911-evolve-batch-v3.md`). No pending hard-call
  reviews (`review-hard-calls` showed 0 pending, 6 reviewed so far,
  unchanged). Champion's fold-aggregate fitness held flat at 0.980 across
  all 15 generations (938 trades, 38% win, 1% stops, 3 halts, unchanged
  from the prior cycle today). Best-of-generation fold-fitness ranged
  roughly 0.910-2.188, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — worked cleanly. See
  `runs/2026-12-08-2211-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.052 → 8.054), draw count
  3298 → 3324, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.6 KB,
  shows 158631 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both already re-checked
  this week); spent the slot on a clean routine search batch instead.

- **Run 2026-12-08 (3-hourly check, ~18:46-19:11 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 158217 → 158424 (per
  `researcher_memory.tested`), stagnation/boldness counter 11488 → 11504.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 116, plus six prior 3-hourly checks' own
  evolve batches earlier today and the 09:00 UTC daily discussion in
  between — confirmed via `live_state.json`'s `updated` timestamp at
  session start, `2026-12-08T16:13:27+00:00`, matching
  `runs/2026-12-08-1613-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  Champion's fold-aggregate fitness held flat at 0.980 across all 15
  generations (938 trades, 38% win, 1% stops, 3 halts, unchanged from the
  prior cycle today). Best-of-generation fold-fitness ranged roughly
  0.980-3.132, never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — the `wait` call itself exceeded its 10-minute foreground
  timeout and was moved to background by the harness, completion
  notification arrived cleanly with exit code 0. See
  `runs/2026-12-08-1911-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.050 → 8.052), draw count
  3298 → 3309, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 20.6 KB,
  shows 158424 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both already re-checked
  this week per today's own 09:00 UTC daily discussion); spent the slot on
  a clean routine search batch instead.

- **Run 2026-12-08 (3-hourly check, ~15:47-16:13 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 158009 → 158217 (per
  `researcher_memory.tested`), stagnation/boldness counter 11473 → 11488.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 116, plus the prior four 3-hourly checks' own
  evolve batches earlier today and the 09:00 UTC daily discussion in
  between — confirmed via `live_state.json`'s `updated` timestamp at
  session start, `2026-12-08T13:05:58+00:00`, matching
  `runs/2026-12-08-1308-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  Champion's fold-aggregate fitness held flat at 0.980 across all 15
  generations (938 trades, 38% win, 1% stops, 3 halts, unchanged from the
  prior cycle today). Best-of-generation fold-fitness ranged roughly
  0.980-1.887, never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See `runs/2026-12-08-1613-evolve-batch-v3.md`.
  Verified before commit: `python3 -m pytest -q` 505/505 both before
  (baseline) and after `evolve`; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the
  repo) showed only `updated`/`researcher_memory`/`lineage` changed
  (genome, broker, journal, hard_call_reviews byte-identical); `lineage`
  length unchanged at 202 (bounded ring buffer, no new promotion attempt
  recorded); `tools/edit_bundle_module.py sync --check` clean;
  `holdout-pressure` re-checked post-batch — margin rose slightly
  (8.049 → 8.050), draw count 3287 → 3298, same slow-rise pattern already
  tracked under item 13, nothing new; dashboard rebuilt with `EVO_STATE`
  set (`index.html` 20.6 KB, shows 158217 challenger idea(s) tried).
  Genome still v3 (1d) live, untouched. Container synced cleanly from
  `main` at session start via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle. No new structural work this cycle — item 5's
  actionable-without-owner-sign-off angles are exhausted per the
  2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's call, not
  a scheduled session's to re-litigate (both already re-checked this week
  per today's own 09:00 UTC daily discussion); spent the slot on a clean
  routine search batch instead.

- **Run 2026-12-08 (3-hourly check, ~12:46-13:08 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 157801 → 158009 (per
  `researcher_memory.tested`), stagnation/boldness counter 11458 → 11473.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 116, plus the prior two 3-hourly checks' own
  evolve batches and the 09:00 UTC daily discussion in between — confirmed
  via `live_state.json`'s `updated` timestamp at session start,
  `2026-12-08T10:07:28+00:00`, matching `runs/2026-12-08-1010-evolve-batch-v3.md`).
  No pending hard-call reviews (`review-hard-calls` showed 0 pending, 6
  reviewed so far, unchanged). Champion's fold-aggregate fitness held flat
  at 0.980 across all 15 generations (938 trades, 38% win, 1% stops, 3
  halts, unchanged from the prior cycle today). Best-of-generation
  fold-fitness ranged roughly 0.995-1.857, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-08-1308-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before
  the batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.047 → 8.049), draw count
  3278 → 3287, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 22.1 KB,
  shows 158009 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both already re-checked
  this week per today's own 09:00 UTC daily discussion); spent the slot on
  a clean routine search batch instead.

- **Run 2026-12-08 (3-hourly check, ~09:46-10:10 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 157595 → 157801 (per
  `researcher_memory.tested`), stagnation/boldness counter 11444 → 11458.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 116, plus the prior 3-hourly check's own evolve
  batch at ~07:12 UTC and the 09:00 UTC daily discussion in between —
  confirmed via `live_state.json`'s `updated` timestamp at session start,
  `2026-12-08T07:10:10+00:00`, matching `runs/2026-12-08-0712-evolve-batch-v3.md`).
  No pending hard-call reviews (`review-hard-calls` showed 0 pending, 6
  reviewed so far, unchanged). Champion's fold-aggregate fitness held flat
  at 0.980 across all 15 generations (938 trades, 38% win, 1% stops, 3
  halts, unchanged from the prior cycle today). Best-of-generation
  fold-fitness ranged roughly 1.214-2.028, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-08-1010-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.046 → 8.047), draw count
  3267 → 3278, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 22.1 KB,
  shows 157801 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both already re-checked
  this week per today's own 09:00 UTC daily discussion); spent the slot on
  a clean routine search batch instead.

- **Run 2026-12-08 (3-hourly check, ~06:46-07:12 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 157387 → 157595 (per
  `researcher_memory.tested`), stagnation/boldness counter 11429 → 11443.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 116, plus the prior 3-hourly check's own evolve
  batch at ~04:09 UTC — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-08T04:08:45+00:00`, matching
  `runs/2026-12-08-0409-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  Champion's fold-aggregate fitness held flat at 0.980 across all 15
  generations (938 trades, 38% win, 1% stops, 3 halts, unchanged from the
  prior cycle today). Best-of-generation fold-fitness ranged roughly
  1.199-2.668, never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-08-0712-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.044 → 8.046), draw count
  3258 → 3267, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.1 KB,
  shows 157595 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start, though
  with a wider-than-usual gap: `git checkout main` initially reported "up
  to date" against a stale remote-tracking ref (from before this session's
  first `git fetch`), and `python3 tools/git_sync.py` then fast-forwarded
  13 commits (`e94c8f8` → `49dabe0`, no divergence, no conflicts) once a
  fresh fetch saw them. Same shallow-clone-staleness class `git_sync.py`
  already handles, just caught slightly earlier in the sequence than
  usual — not a new failure mode, flagged only for visibility. No new
  structural work this cycle — item 5's actionable-without-owner-sign-off
  angles are exhausted per the 2026-11-08/2026-12-05 writeups, and items
  6/13 are the owner's call, not a scheduled session's to re-litigate;
  spent the slot on a clean routine search batch instead.

- **Run 2026-12-08 (3-hourly check, ~03:46-04:09 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 157183 → 157387 (per
  `researcher_memory.tested`), stagnation/boldness counter 11414 → 11429.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 116, plus the prior 3-hourly check's own evolve
  batch at ~01:18 UTC — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-08T01:14:32+00:00`, matching
  `runs/2026-12-08-0118-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  Champion's fold-aggregate fitness held flat at 0.980 across all 15
  generations (938 trades, 38% win, 1% stops, 3 halts, unchanged from the
  prior cycle today). Best-of-generation fold-fitness ranged roughly
  1.152-2.392, never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-08-0409-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.030 → 8.044), draw count
  3248 → 3258, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 22.1 KB,
  shows 157387 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate; spent the slot on a clean
  routine search batch instead.

- **Run 2026-12-08 (3-hourly check, ~00:46-01:18 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 156975 → 157183 (per
  `researcher_memory.tested`), stagnation/boldness counter 11399 → 11413.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 116, sold 50% of NEARUSDT on a
  consult_risky/consult_moderate agreement under a `crisis` regime
  lockdown — confirmed via `live_state.json`'s `updated` timestamp at
  session start, `2026-12-08T00:21:09+00:00`, matching
  `runs/2026-12-08-0020-daily-trading.md`; tick 116 % 7 = 4 so no evolve
  batch at that slot). No pending hard-call reviews (`review-hard-calls`
  showed 0 pending, 6 reviewed so far, unchanged). Champion's
  fold-aggregate fitness held flat at 0.980 across all 15 generations (938
  trades, 38% win, 1% stops, 3 halts — a day-to-day drift from yesterday's
  0.870/0.916 figures, consistent with the standing `fold-date-sensitivity`
  finding that the real evolve-time fold-aggregate score depends on the
  as-of date the sliding 4-year window ends on, not a regression).
  Best-of-generation fold-fitness ranged roughly 1.144-2.267, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-08-0118-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.041 → 8.043), draw count
  3235 → 3248, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.1
  KB, shows 157183 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via
  `git checkout main` + `python3 tools/git_sync.py` fast-forward, no
  divergence, no shallow-clone staleness this cycle. No new structural
  work this cycle — item 5's actionable-without-owner-sign-off angles are
  exhausted per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the
  owner's call, not a scheduled session's to re-litigate; spent the slot
  on a clean routine search batch instead.
