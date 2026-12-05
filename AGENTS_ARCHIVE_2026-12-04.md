# AGENTS.md archive — 2026-12-04 entries

Moved verbatim out of `AGENTS.md`'s "Current state" log on 2026-12-05
(3-hourly check, ~15:46 UTC) to keep that file under its 256KB single-read
limit, per the same rotation pattern as every prior `AGENTS_ARCHIVE_*.md`
file. Nothing reworded, nothing lost. For anything older than this, see
`AGENTS_ARCHIVE_2026-12-03.md` and the chain of archive files it points to.

- **Run 2026-12-04 (3-hourly check, ~21:46-22:12 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 151494 → 151695 (per
  `researcher_memory.tested`), stagnation/boldness counter 10999 → 11014.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, plus seven prior 3-hourly checks' own evolve batches
  today and the 09:00 UTC daily discussion and 20:30 UTC daily evaluation —
  confirmed via `live_state.json`'s `updated` timestamp at session start,
  `2026-12-04T19:05:25+00:00`, matching `runs/2026-12-04-1907-evolve-batch-v3.md`).
  No pending hard-call reviews (`review-hard-calls` showed 0 pending, 6
  reviewed so far, unchanged). `AGENTS.md` size 252,815 bytes at session
  start — below the range recent cycles have used to trigger archival, not
  archived this cycle. Champion's fold-aggregate fitness held flat at 1.023
  across all 15 generations (928 trades, 38% win, 1% stops, 4 halts,
  unchanged). Best-of-generation fold-fitness ranged roughly 0.880-2.027,
  never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See `runs/2026-12-04-2212-evolve-batch-v3.md`.
  Verified before commit: `python3 -m pytest -q` 505/505 both before
  (baseline) and after `evolve`; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the
  repo) showed only `updated`/`researcher_memory`/`lineage` changed
  (genome, broker, journal, hard_call_reviews byte-identical); `lineage`
  length unchanged at 202 (bounded ring buffer, no new promotion attempt
  recorded); `tools/edit_bundle_module.py sync --check` clean;
  `holdout-pressure` re-checked post-batch — margin rose slightly (7.984 →
  7.986), draw count 2886 → 2901 (15 new sealed-holdout draws from this
  batch's fold-aggregate-gate-clearing candidates, all correctly rejected),
  same slow-rise pattern already tracked under item 13, nothing new;
  dashboard rebuilt with `EVO_STATE` set (`index.html` 19.2 KB, shows
  151695 challenger idea(s) tried). Genome still v3 (1d) live, untouched.
  Container synced cleanly from `main` at session start via `git checkout
  main` + `python3 tools/git_sync.py` fast-forward, no divergence, no
  shallow-clone staleness this cycle.

- **Run 2026-12-04 (3-hourly check, ~18:46-19:07 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 151289 → 151494 (per
  `researcher_memory.tested`), stagnation/boldness counter 10984 → 10998.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, plus six prior 3-hourly checks' own evolve batches
  today and the 09:00 UTC daily discussion — confirmed via
  `live_state.json`'s `updated` timestamp at session start,
  `2026-12-04T16:15:40+00:00`, matching `runs/2026-12-04-1619-evolve-batch-v3.md`).
  No pending hard-call reviews (`review-hard-calls` showed 0 pending, 6
  reviewed so far, unchanged). `AGENTS.md` size 250,055 bytes at session
  start — below the range recent cycles have used to trigger archival, not
  archived this cycle. Champion's fold-aggregate fitness held flat at 1.023
  across all 15 generations (928 trades, 38% win, 1% stops, 4 halts,
  unchanged). Best-of-generation fold-fitness ranged roughly 1.160-2.475,
  never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — the first `wait` call hit its own tool-level 30-minute
  background timeout and was stopped while the real evolve process kept
  running detached (confirmed alive via `kill -0`, log still advancing at
  generation 10/15); a second `wait` call picked it back up to completion —
  single backgrounding mechanism throughout, nothing paired with a shell
  `&`. See `runs/2026-12-04-1907-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.982 → 7.984), draw count
  2878 → 2886 (8 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 20.2 KB, shows 151494
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-12-04 (3-hourly check, ~15:46-16:19 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 151085 → 151289 (per
  `researcher_memory.tested`), stagnation/boldness counter 10968 → 10983.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, plus five prior 3-hourly checks' own evolve batches
  today and the 09:00 UTC daily discussion — confirmed via
  `live_state.json`'s `updated` timestamp at session start,
  `2026-12-04T13:11:34+00:00`, matching `runs/2026-12-04-1314-evolve-batch-v3.md`).
  No pending hard-call reviews (`review-hard-calls` showed 0 pending, 6
  reviewed so far, unchanged). `AGENTS.md` size 247,428 bytes at session
  start — below the range recent cycles have used to trigger archival, not
  archived this cycle. Champion's fold-aggregate fitness held flat at 1.023
  across all 15 generations (928 trades, 38% win, 1% stops, 4 halts,
  unchanged). Best-of-generation fold-fitness ranged roughly 1.126-1.947,
  never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly, though this batch ran noticeably slower
  than usual (~29 minutes for 15 generations vs. the typical ~20-25 min);
  confirmed alive and making steady progress throughout via direct
  log/PID checks, no stall. See `runs/2026-12-04-1619-evolve-batch-v3.md`.
  Verified before commit: `python3 -m pytest -q` 505/505 both before
  (baseline) and after `evolve`; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the
  repo) showed only `updated`/`researcher_memory`/`lineage` changed
  (genome, broker, journal, hard_call_reviews byte-identical); `lineage`
  length unchanged at 202 (bounded ring buffer, no new promotion attempt
  recorded); `tools/edit_bundle_module.py sync --check` clean;
  `holdout-pressure` re-checked post-batch — margin rose slightly (7.980 →
  7.982), draw count 2869 → 2878 (9 new sealed-holdout draws from this
  batch's fold-aggregate-gate-clearing candidates, all correctly rejected),
  same slow-rise pattern already tracked under item 13, nothing new;
  dashboard rebuilt with `EVO_STATE` set (`index.html` 20.7 KB, shows
  151289 challenger idea(s) tried). Genome still v3 (1d) live, untouched.
  Container synced cleanly from `main` at session start via `git checkout
  main` + `python3 tools/git_sync.py` fast-forward, no divergence, no
  shallow-clone staleness this cycle.

- **Run 2026-12-04 (3-hourly check, ~12:47-13:14 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 150881 → 151085 (per
  `researcher_memory.tested`), stagnation/boldness counter 10953 → 10968.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, plus four prior 3-hourly checks' own evolve batches
  today and the 09:00 UTC daily discussion — confirmed via
  `live_state.json`'s `updated` timestamp at session start,
  `2026-12-04T10:17:12+00:00`, matching `runs/2026-12-04-1017-evolve-batch-v3.md`).
  No pending hard-call reviews (`review-hard-calls` showed 0 pending, 6
  reviewed so far, unchanged). `AGENTS.md` size 244,998 bytes at session
  start — below the range recent cycles have used to trigger archival, not
  archived this cycle. Champion's fold-aggregate fitness held flat at 1.023
  across all 15 generations (928 trades, 38% win, 1% stops, 4 halts,
  unchanged). Best-of-generation fold-fitness ranged roughly 1.291-1.863,
  never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See `runs/2026-12-04-1314-evolve-batch-v3.md`.
  Verified before commit: `python3 -m pytest -q` 505/505 both before
  (baseline) and after `evolve`; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the
  repo) showed only `updated`/`researcher_memory`/`lineage` changed
  (genome, broker, journal, hard_call_reviews byte-identical); `lineage`
  length unchanged at 202 (bounded ring buffer, no new promotion attempt
  recorded); `tools/edit_bundle_module.py sync --check` clean;
  `holdout-pressure` re-checked post-batch — margin rose slightly (7.978 →
  7.981), draw count 2850 → 2869 (19 new sealed-holdout draws from this
  batch's fold-aggregate-gate-clearing candidates, all correctly rejected),
  same slow-rise pattern already tracked under item 13, nothing new;
  dashboard rebuilt with `EVO_STATE` set (`index.html` 19.6 KB, shows 151085
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward (11 files), no divergence, no
  shallow-clone staleness this cycle.

- **Run 2026-12-04 (3-hourly check, ~09:47-10:17 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 150679 → 150881 (per
  `researcher_memory.tested`), stagnation/boldness counter 10939 → 10953.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, plus three prior 3-hourly checks' own evolve batches
  today and the 09:00 UTC daily discussion — confirmed via
  `live_state.json`'s `updated` timestamp at session start,
  `2026-12-04T07:08:41+00:00`, matching `runs/2026-12-04-0711-evolve-batch-v3.md`).
  No pending hard-call reviews (`review-hard-calls` showed 0 pending, 6
  reviewed so far, unchanged). `AGENTS.md` size 242,533 bytes at session
  start — below the range recent cycles have used to trigger archival, not
  archived this cycle. Champion's fold-aggregate fitness held flat at 1.023
  across all 15 generations (928 trades, 38% win, 1% stops, 4 halts,
  unchanged). Best-of-generation fold-fitness ranged roughly 1.015-2.332,
  never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly, no permission-classifier denial this
  time. See `runs/2026-12-04-1017-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.976 → 7.978), draw count
  2839 → 2850 (11 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 19.6 KB, shows 150881
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-12-04 (3-hourly check, ~06:47-07:11 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 150475 → 150679 (per
  `researcher_memory.tested`), stagnation/boldness counter 10924 → 10939.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, plus the prior 3-hourly check's own evolve batch at
  ~03:46-04:10 UTC — confirmed via `live_state.json`'s `updated` timestamp
  at session start, `2026-12-04T04:08:09+00:00`, matching
  `runs/2026-12-04-0410-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 239,891 bytes at session start — below the range recent
  cycles have used to trigger archival, not archived this cycle. Champion's
  fold-aggregate fitness held flat at 1.023 across all 15 generations (928
  trades, 38% win, 1% stops, 4 halts, unchanged). Best-of-generation
  fold-fitness ranged roughly 1.026-2.288, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly (the `wait` tool call itself got auto-backgrounded by the harness
  on its own foreground timeout while the real evolve process kept running
  detached, consistent with item 9: a single backgrounding mechanism,
  nothing paired with a shell `&`). See
  `runs/2026-12-04-0711-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.974 → 7.976), draw count
  2832 → 2839 (7 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 19.6 KB, shows 150679
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-12-04 (3-hourly check, ~03:46-04:10 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 150271 → 150475 (per
  `researcher_memory.tested`), stagnation/boldness counter 10909 → 10924.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, plus the prior 3-hourly check's own evolve batch at
  ~00:46-01:18 UTC — confirmed via `live_state.json`'s `updated` timestamp
  at session start, `2026-12-04T01:08:03+00:00`, matching
  `runs/2026-12-04-0118-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 237,198 bytes at session start — below the range recent
  cycles have used to trigger archival, not archived this cycle. Champion's
  fold-aggregate fitness held flat at 1.023 across all 15 generations (928
  trades, 38% win, 1% stops, 4 halts, unchanged). Best-of-generation
  fold-fitness ranged roughly 1.038-2.037, never clearing the
  promotion-margin bar. `tools/background_runner.py start` was denied
  outright by the auto-mode permission classifier this cycle (same shape
  item 9 already documents for 2026-12-03 ~00:48 UTC) — worked around via
  that item's documented fallback: ran `evotrader_bundle.py evolve 15`
  directly, which the harness auto-backgrounded on its own 120s foreground
  timeout (no `nohup`/`&`, single mechanism), and it completed cleanly. See
  `runs/2026-12-04-0410-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.973 → 7.974), draw count
  2824 → 2832 (8 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 19.6 KB, shows 150475
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward (3 commits), no divergence, no
  shallow-clone staleness this cycle.

- **Run 2026-12-04 (3-hourly check, ~00:46-01:xx UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 150065 → 150271 (per
  `researcher_memory.tested`), stagnation/boldness counter 10893 → 10908.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, which also ran its own small `evolve 3` batch per
  its tick-mod-7 rule — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-04T00:27:10+00:00`, matching
  `runs/2026-12-04-0020-daily-trading.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 253,846 bytes at session start — within the margin range
  recent cycles have used to trigger archival, so archived the next oldest
  remaining slice (all nine 2026-12-02 entries) to new
  `AGENTS_ARCHIVE_2026-12-02.md` first (verified byte-for-byte identical
  removal and full reconstruction match), cutting this file to 234,266
  bytes, then used the rest of the slot for the evolve batch. Champion's
  fold-aggregate fitness held flat at 1.023 across all 15 generations (928
  trades, 38% win, 1% stops, 4 halts, unchanged). Best-of-generation
  fold-fitness ranged roughly 1.043-1.885, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly (the `wait` tool call itself got auto-backgrounded twice by the
  harness on its own foreground timeout while the real evolve process kept
  running detached, consistent with item 9: a single backgrounding
  mechanism, nothing paired with a shell `&`). See
  `runs/2026-12-04-0118-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.971 → 7.973), draw count
  2814 → 2824 (10 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 19.6 KB, shows 150271
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward (5 commits), no divergence, no
  shallow-clone staleness this cycle.
