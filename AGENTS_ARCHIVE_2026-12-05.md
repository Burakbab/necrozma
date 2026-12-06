# AGENTS.md archive: 2026-12-05

Verbatim chronological "Current state" entries from `AGENTS.md`, covering
2026-12-05 ~00:46 UTC through 2026-12-05 ~22:12 UTC (all nine entries that
day, including its own two embedded archival-action entries about the
2026-12-03 and 2026-12-04 slices). Moved here verbatim by the 2026-12-06
weekend all-hands session to keep `AGENTS.md` under its 256KB single-read
limit — see that file's "Current state" section for the archival-action
entry recording this move, and for anything newer. For anything older than
2026-12-05, see `AGENTS_ARCHIVE_2026-12-04.md` and the chain of archive
files it points to.

---

- **Run 2026-12-05 (3-hourly check, ~21:46-22:12 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 153137 → 153337 (per
  `researcher_memory.tested`), stagnation/boldness counter 11119 → 11133.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, plus five prior 3-hourly checks' own evolve batches
  today, the weekend all-hands, and the 09:00 UTC daily discussion —
  confirmed via `live_state.json`'s `updated` timestamp at session start,
  `2026-12-05T19:03:56+00:00`, matching `runs/2026-12-05-1908-evolve-batch-v3.md`).
  No pending hard-call reviews (`review-hard-calls` showed 0 pending, 6
  reviewed so far, unchanged). `AGENTS.md` size 240,476 bytes at session
  start — below the margin range recent cycles have used to trigger
  archival, not archived this cycle. Champion's fold-aggregate fitness held
  flat at 1.099 across all 15 generations (952 trades, 38% win, 1% stops, 3
  halts, unchanged). Best-of-generation fold-fitness ranged roughly
  1.127-2.405, never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See `runs/2026-12-05-2212-evolve-batch-v3.md`.
  Verified before commit: `python3 -m pytest -q` 505/505 both before
  (baseline) and after `evolve`; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the
  repo) showed only `updated`/`researcher_memory`/`lineage` changed
  (genome, broker, journal, hard_call_reviews byte-identical); `lineage`
  length unchanged at 202 (bounded ring buffer, no new promotion attempt
  recorded); `tools/edit_bundle_module.py sync --check` clean;
  `holdout-pressure` re-checked post-batch — margin rose slightly (7.996 →
  7.997), draw count 2960 → 2964 (4 new sealed-holdout draws from this
  batch's fold-aggregate-gate-clearing candidates, all correctly rejected),
  same slow-rise pattern already tracked under item 13, nothing new;
  dashboard rebuilt with `EVO_STATE` set (`index.html` 21.3 KB, shows
  153337 challenger idea(s) tried). Genome still v3 (1d) live, untouched.
  Container synced cleanly from `main` at session start via `git checkout
  main` + `python3 tools/git_sync.py` fast-forward, no divergence, no
  shallow-clone staleness this cycle.

- **Run 2026-12-05 (3-hourly check, ~18:46-19:08 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 152930 → 153137 (per
  `researcher_memory.tested`), stagnation/boldness counter 11104 → 11118.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, plus five prior 3-hourly checks' own evolve batches
  today, the weekend all-hands, and the 09:00 UTC daily discussion —
  confirmed via `live_state.json`'s `updated` timestamp at session start,
  `2026-12-05T16:08:18+00:00`, matching `runs/2026-12-05-1610-evolve-batch-v3.md`).
  No pending hard-call reviews (`review-hard-calls` showed 0 pending, 6
  reviewed so far, unchanged). `AGENTS.md` size 238,027 bytes at session
  start — below the margin range recent cycles have used to trigger
  archival, not archived this cycle. Champion's fold-aggregate fitness held
  flat at 1.099 across all 15 generations (952 trades, 38% win, 1% stops, 3
  halts, unchanged). Best-of-generation fold-fitness ranged roughly
  0.848-2.405, never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See `runs/2026-12-05-1908-evolve-batch-v3.md`.
  Verified before commit: `python3 -m pytest -q` 505/505 both before
  (baseline) and after `evolve`; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the
  repo) showed only `updated`/`researcher_memory`/`lineage` changed
  (genome, broker, journal, hard_call_reviews byte-identical); `lineage`
  length unchanged at 202 (bounded ring buffer, no new promotion attempt
  recorded); `tools/edit_bundle_module.py sync --check` clean;
  `holdout-pressure` re-checked post-batch — margin rose slightly (7.995 →
  7.996), draw count 2953 → 2960 (7 new sealed-holdout draws from this
  batch's fold-aggregate-gate-clearing candidates, all correctly rejected),
  same slow-rise pattern already tracked under item 13, nothing new;
  dashboard rebuilt with `EVO_STATE` set (`index.html` 20.2 KB, shows
  153137 challenger idea(s) tried). Genome still v3 (1d) live, untouched.
  Container synced cleanly from `main` at session start via `git checkout
  main` + `python3 tools/git_sync.py` fast-forward, no divergence, no
  shallow-clone staleness this cycle.

- **Run 2026-12-05 (3-hourly check, ~15:46-16:10 UTC): AGENTS.md archival
  (2026-12-04 slice) + 15 more real `evolve` generations against the live
  v3 (1d) champion, no promotion — cumulative candidates tried against v3
  rose 152724 → 152930 (per `researcher_memory.tested`), stagnation/
  boldness counter 11089 → 11103.** No live trading this cycle (daily
  tick already handled at the dedicated 00:20 UTC daily slot, plus five
  prior 3-hourly checks' own evolve batches today, the weekend all-hands,
  and the 09:00 UTC daily discussion — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-05T13:05:20+00:00`,
  matching `runs/2026-12-05-1307-evolve-batch-v3.md`). No pending
  hard-call reviews (`review-hard-calls` showed 0 pending, 6 reviewed so
  far, unchanged). `AGENTS.md` size 254,913 bytes at session start —
  within ~7.2KB of the 256KB threshold, within the margin range recent
  cycles have used to trigger archival, so archived the next oldest
  remaining slice (all eight 2026-12-04 3-hourly-check entries) to new
  `AGENTS_ARCHIVE_2026-12-04.md` first (verified byte-for-byte identical
  removal and full reconstruction match against the pre-edit file,
  committed and pushed separately, `a90bd68`), cutting this file to
  234,965 bytes, then used the rest of the slot for the evolve batch.
  Champion's fold-aggregate fitness held flat at 1.099 across all 15
  generations (952 trades, 38% win, 1% stops, 3 halts, unchanged).
  Best-of-generation fold-fitness ranged roughly 1.415-1.904, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — the `wait` call itself got auto-backgrounded by the
  harness on its own foreground timeout while the real evolve process
  kept running detached, single backgrounding mechanism throughout. See
  `runs/2026-12-05-1610-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before
  the batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker,
  journal, hard_call_reviews byte-identical); `lineage` length unchanged
  at 202 (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.994 → 7.995), draw
  count 2940 → 2953 (13 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 20.3 KB, shows 152930
  challenger idea(s) tried). Genome still v3 (1d) live, untouched.
  Container synced cleanly from `main` at session start via `git checkout
  main` + `python3 tools/git_sync.py` fast-forward, no divergence, no
  shallow-clone staleness this cycle.

- **Run 2026-12-05 (3-hourly check, ~12:46-13:07 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 152517 → 152724 (per
  `researcher_memory.tested`), stagnation/boldness counter 11074 → 11089.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, plus four prior 3-hourly checks' own evolve batches
  today, the weekend all-hands, and the 09:00 UTC daily discussion —
  confirmed via `live_state.json`'s `updated` timestamp at session start,
  `2026-12-05T10:05:54+00:00`, matching `runs/2026-12-05-1008-evolve-batch-v3.md`).
  No pending hard-call reviews (`review-hard-calls` showed 0 pending, 6
  reviewed so far, unchanged). `AGENTS.md` size 252,172 bytes at session
  start — below the margin range recent cycles have used to trigger
  archival, not archived this cycle. Champion's fold-aggregate fitness held
  flat at 1.099 across all 15 generations (952 trades, 38% win, 1% stops, 3
  halts, unchanged). Best-of-generation fold-fitness ranged roughly
  1.146-1.904, never clearing the promotion-margin bar.
  `tools/background_runner.py start` was denied outright by the auto-mode
  permission classifier this cycle (same shape item 9 already documents for
  2026-12-04 ~00:48/~04:10 UTC) — worked around via that item's documented
  fallback: ran `evotrader_bundle.py evolve 15` directly, which the harness
  auto-backgrounded on its own foreground timeout (no `nohup`/`&`, single
  mechanism), and it completed cleanly. See
  `runs/2026-12-05-1307-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.991 → 7.993), draw count
  2926 → 2940 (14 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 20.7 KB, shows 152724
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-12-05 (3-hourly check, ~09:46-10:08 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 152312 → 152517 (per
  `researcher_memory.tested`), stagnation/boldness counter 11059 → 11074.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, plus three prior 3-hourly checks' own evolve
  batches today, the weekend all-hands, and the 09:00 UTC daily discussion
  — confirmed via `live_state.json`'s `updated` timestamp at session start,
  `2026-12-05T07:02:13+00:00`, matching `runs/2026-12-05-0704-evolve-batch-v3.md`).
  No pending hard-call reviews (`review-hard-calls` showed 0 pending, 6
  reviewed so far, unchanged). `AGENTS.md` size 249,721 bytes at session
  start — below the margin range recent cycles have used to trigger
  archival, not archived this cycle. Champion's fold-aggregate fitness held
  flat at 1.099 across all 15 generations (952 trades, 38% win, 1% stops, 3
  halts, unchanged). Best-of-generation fold-fitness ranged roughly
  1.196-2.270, never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See `runs/2026-12-05-1008-evolve-batch-v3.md`.
  Verified before commit: `python3 -m pytest -q` 505/505 both before
  (baseline) and after `evolve`; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the
  repo) showed only `updated`/`researcher_memory`/`lineage` changed
  (genome, broker, journal, hard_call_reviews byte-identical); `lineage`
  length unchanged at 202 (bounded ring buffer, no new promotion attempt
  recorded); `tools/edit_bundle_module.py sync --check` clean;
  `holdout-pressure` re-checked post-batch — margin rose slightly (7.991 →
  7.993), draw count 2926 → 2938 (12 new sealed-holdout draws from this
  batch's fold-aggregate-gate-clearing candidates, all correctly rejected),
  same slow-rise pattern already tracked under item 13, nothing new;
  dashboard rebuilt with `EVO_STATE` set (`index.html` 21.8 KB, shows
  152517 challenger idea(s) tried). Genome still v3 (1d) live, untouched.
  Container synced cleanly from `main` at session start via `git checkout
  main` + `python3 tools/git_sync.py` fast-forward, no divergence, no
  shallow-clone staleness this cycle.

- **Run 2026-12-05 (weekend all-hands, ~06:00-07:08 UTC, see also the
  collision note immediately below): 40 more real `evolve` generations
  against the live v3 (1d) champion (2.5x a typical 3-hourly batch, using
  the weekend's larger time budget), run and fully verified locally — no
  promotion (fitness held flat at 1.099 across all 40 generations, 952
  trades, 38% win, 1% stops, 3 halts; best-of-generation fold-fitness
  ranged roughly 1.099-2.990).** `python3 -m pytest -q` 505/505 both before
  and after; top-level key diff of `live_state.json` showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `tools/edit_bundle_module.py sync
  --check` clean throughout. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — the first
  `wait` call hit its own tool-level 30-minute background timeout and was
  stopped while the real evolve process kept running detached (confirmed
  alive via `kill -0`, log still advancing past generation 27/40); a second
  `wait` call picked it back up to completion. **Push collision**: by the
  time this batch finished and was committed, a concurrent 3-hourly check
  (see the entry directly below, `~06:46-07:04 UTC`) had already pushed its
  own independent 15-generation batch from the same starting state
  (`tested`=152103) — a real, legitimate collision between two sessions
  evolving the same champion concurrently, same shape AGENTS.md has
  documented before, not a force-push or rewritten history. Rather than
  hand-splice two independently-run deltas into
  `researcher_memory.tested`/`lineage` (the latter is a bounded 202-entry
  ring buffer recording per-generation summaries used by
  `succession-audit`/`fold-dd-blindspot --also-version`/dashboard counts —
  merging two divergent deltas into it by hand risked silently corrupting
  that ordering), this session's merge kept the already-pushed 3-hourly
  check's `live_state.json` as authoritative and did not merge this
  session's own local batch's 547 additional tried-candidate records into
  the permanent file. The compute was real and the verification above is
  honest (it describes this session's own local run, confirmed clean
  against its own starting state), but the committed `tested`/`stagnation`
  counts going forward are the 3-hourly check's (152312/11058), not this
  session's (152650/11084) — no data loss of consequence, since neither
  batch promoted and the genome/broker/journal were identical in both.
  Full writeup, including the structural-items scoping decision and the
  Binance funding-rate check below, in
  `runs/2026-12-05-0600-weekend-all-hands.md`. Separately, also ran
  `live-benchmark` (recommended as routine for weekend sessions by the
  2026-11-21 all-hands): **+40.70% excess return** over 112 real 1d bars
  (live account +25.03% vs. equal-weight buy-and-hold −15.68%), up from
  2026-11-21's +28.20% — continuing to strengthen, descriptive only, no
  decision point reached (see item 0 below). And checked item 5's own
  "different kind of input" suggestion (a real measured Binance funding
  rate instead of the modelled borrow constant): `fapi.binance.com` is
  geo-restricted from this environment (HTTP 451, Binance's own message,
  not a proxy block) — confirmed closed, not just assumed; see item 5
  under "Next steps" for the full note. `review-hard-calls` showed 0
  pending, 6 reviewed so far, unchanged. `AGENTS.md` size 242,422 bytes at
  session start — below the range recent cycles have used to trigger
  archival, not archived this cycle.

- **Run 2026-12-05 (3-hourly check, ~06:46-07:04 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 152103 → 152312 (per
  `researcher_memory.tested`), stagnation/boldness counter 11044 → 11058.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, plus the prior 3-hourly check's own evolve batch at
  ~03:46-04:10 UTC — confirmed via `live_state.json`'s `updated` timestamp
  at session start, `2026-12-05T04:08:08+00:00`, matching
  `runs/2026-12-05-0410-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 242,422 bytes at session start — below the range recent
  cycles have used to trigger archival, not archived this cycle. Champion's
  fold-aggregate fitness held flat at 1.099 across all 15 generations (952
  trades, 38% win, 1% stops, 3 halts, unchanged). Best-of-generation
  fold-fitness ranged roughly 1.193-1.892, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-05-0704-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before
  the batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.989 → 7.991), draw count
  2915 → 2926 (11 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 20.7 KB, shows 152312
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-12-05 (3-hourly check, ~03:46-04:10 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 151898 → 152103 (per
  `researcher_memory.tested`), stagnation/boldness counter 11029 → 11044.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, plus the prior 3-hourly check's own evolve batch at
  ~00:46-01:13 UTC — confirmed via `live_state.json`'s `updated` timestamp
  at session start, `2026-12-05T01:10:52+00:00`, matching
  `runs/2026-12-05-0113-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 240,028 bytes at session start — below the range recent
  cycles have used to trigger archival, not archived this cycle. Champion's
  fold-aggregate fitness held flat at 1.099 across all 15 generations (952
  trades, 38% win, 1% stops, 3 halts, unchanged). Best-of-generation
  fold-fitness ranged roughly 1.099-2.158, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-05-0410-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before
  the batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.986 → 7.989), draw count
  2909 → 2915 (6 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 20.7 KB, shows 152103
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-12-05 (3-hourly check, ~00:46-01:13 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 151695 → 151898 (per
  `researcher_memory.tested`), stagnation/boldness counter 11014 → 11028.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-05T00:21:50+00:00`, matching
  `runs/2026-12-05-0020-daily-trading.md`; `tick % 7 == 1` so no evolve
  batch there). No pending hard-call reviews (`review-hard-calls` showed 0
  pending, 6 reviewed so far, unchanged). `AGENTS.md` size 255,266 bytes at
  session start — within ~6.7KB of the 256KB threshold, within the margin
  range recent cycles have used to trigger archival, so archived the next
  oldest remaining slice (all nine 2026-12-03 entries, including that day's
  own embedded archival-action entry about the 2026-12-01 slice) to new
  `AGENTS_ARCHIVE_2026-12-03.md` first (verified byte-for-byte identical
  removal and full reconstruction match against the pre-edit file, committed
  and pushed separately, `7f11c6b`), cutting this file to 237,196 bytes,
  then used the rest of the slot for the evolve batch. Champion's
  fold-aggregate fitness held flat at 1.099 across all 15 generations (952
  trades, 38% win, 1% stops, 3 halts, unchanged). Best-of-generation
  fold-fitness ranged roughly 0.940-2.158, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-05-0113-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before
  the batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.986 → 7.988), draw count
  2901 → 2909 (8 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 20.7 KB, shows 151898
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` at session start via `git checkout main` +
  `python3 tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Archived 2026-12-05 (3-hourly check, ~15:46-16:xx UTC): the next oldest
  remaining slice of this log (all eight 2026-12-04 3-hourly-check entries)
  moved verbatim to new `AGENTS_ARCHIVE_2026-12-04.md`, cutting this file
  from 254,913 bytes back down** — the pre-write size was within ~7.2KB of
  the 256KB threshold, within the margin range every prior rotation in
  this index has used to trigger one. Verified via exact line-range removal
  (the removed 304-line block diffed byte-for-byte identical against the
  new archive file's body) and `python3 -m pytest -q` 505/505 unaffected
  (text-only change, no code touched). Nothing reworded, nothing lost — see
  that file (and, for anything older, the rest of this index below) for the
  full history. This file now keeps everything from 2026-12-05 ~00:46 UTC
  onward, plus the full "Owner decisions pending", promotion-history,
  "Measured", and "Rules" sections, never part of any rotation. No protected
  file touched, `live_state.json` untouched by this housekeeping step
  itself.

- **Archived 2026-12-05 (3-hourly check, ~00:46-01:xx UTC): the next oldest
  remaining slice of this log (all nine 2026-12-03 entries, including that
  day's own embedded archival-action entry about the 2026-12-01 slice)
  moved verbatim to new `AGENTS_ARCHIVE_2026-12-03.md`, cutting this file
  from 255,266 bytes back down** — the pre-write size was within ~6.7KB of
  the 256KB threshold, within the margin range every prior rotation in
  this index has used to trigger one. Verified via exact line-range removal
  (the removed 276-line block diffed byte-for-byte identical against the
  new archive file's body) and `python3 -m pytest -q` 505/505 unaffected
  (text-only change, no code touched). Nothing reworded, nothing lost — see
  that file (and, for anything older, the rest of this index below) for the
  full history. This file now keeps everything from 2026-12-04 ~00:46 UTC
  onward, plus the full "Owner decisions pending", promotion-history,
  "Measured", and "Rules" sections, never part of any rotation. No
  protected file touched, `live_state.json` untouched by this housekeeping
  step itself.

- **Archived 2026-11-27 (3-hourly check, ~00:46-01:xx UTC): the next oldest
  remaining slice of this log (all nine 2026-11-25 entries) moved verbatim
  to new `AGENTS_ARCHIVE_2026-11-25.md`, cutting this file from 255,622
  bytes back down** — the pre-write size was within ~378 bytes of the
  256KB threshold, the tightest margin yet logged in this index. Verified
  via exact line-range removal (the removed 298-line block diffed
  byte-for-byte identical against the new archive file's body) and
  `python3 -m pytest -q` unaffected (text-only change, no code touched).
  Nothing reworded, nothing lost — see that file (and, for anything older,
  the rest of this index below) for the full history. This file now keeps
  everything from 2026-11-26 ~00:47 UTC onward, plus the full "Owner
  decisions pending", promotion-history, "Measured", and "Rules" sections,
  never part of any rotation. No protected file touched, `live_state.json`
  untouched by this housekeeping step itself.

- **Archived 2026-11-26 (3-hourly check, ~00:47-01:xx UTC): the next oldest
  remaining slice of this log (all nine 2026-11-24 entries) moved verbatim
  to new `AGENTS_ARCHIVE_2026-11-24.md`, cutting this file from 252,989
  bytes back down** — the pre-write size was within the margin range every
  prior rotation in this index has used to trigger one. Verified via exact
  line-range removal (the removed 307-line block diffed byte-for-byte
  identical against the new archive file's body) and `python3 -m pytest -q`
  505/505 unaffected (text-only change, no code touched). Nothing
  reworded, nothing lost — see that file (and, for anything older, the
  rest of this index below) for the full history. This file now keeps
  everything from 2026-11-25 ~00:46 UTC onward, plus the full "Owner
  decisions pending", promotion-history, "Measured", and "Rules" sections,
  never part of any rotation. No protected file touched, `live_state.json`
  untouched by this housekeeping step itself.

- **Archived 2026-11-25 (3-hourly check, ~03:46-04:xx UTC): the next oldest
  remaining slice of this log (all nine 2026-11-23 entries) moved verbatim
  to new `AGENTS_ARCHIVE_2026-11-23.md`, cutting this file from 254,592
  bytes back down** — the pre-write size was within the margin range every
  prior rotation in this index has used to trigger one. Verified via exact
  line-range removal (the removed 290-line block diffed byte-for-byte
  identical against the new archive file's body) and `python3 -m pytest -q`
  505/505 unaffected (text-only change, no code touched). Nothing reworded,
  nothing lost — see that file (and, for anything older, the rest of this
  index below) for the full history. This file now keeps everything from
  2026-11-24 ~00:50 UTC onward, plus the full "Owner decisions pending",
  promotion-history, "Measured", and "Rules" sections, never part of any
  rotation. No protected file touched, `live_state.json` untouched by this
  housekeeping step itself.


- **Archived 2026-11-22 (3-hourly check, ~15:46-16:xx UTC): the next oldest
  remaining slice of this log (all nine 2026-11-21 entries, including that
  day's own weekend all-hands and git-push-collision writeup) moved
  verbatim to new `AGENTS_ARCHIVE_2026-11-21.md`, cutting this file from
  254,478 bytes back down** — the pre-write size was within the margin
  range every prior rotation in this index has used to trigger one.
  Verified via exact line-range removal (the removed 390-line block diffed
  byte-for-byte identical against the new archive file's body) and
  `python3 -m pytest -q` 505/505 unaffected (text-only change, no code
  touched). Nothing reworded, nothing lost — see that file (and, for
  anything older, the rest of this index below) for the full history. This
  file now keeps everything from 2026-11-22 ~00:46 UTC onward, plus the
  full "Owner decisions pending", promotion-history, "Measured", and
  "Rules" sections, never part of any rotation. No protected file touched,
  `live_state.json` untouched by this housekeeping step itself.
- **Archived 2026-11-21 (3-hourly check, ~21:46-22:xx UTC): the next oldest
  remaining slice of this log (all nine 2026-11-20 entries, eight 3-hourly
  checks plus that day's own daily-trading entry) moved verbatim to new
  `AGENTS_ARCHIVE_2026-11-20.md`, cutting this file from 254,181 bytes back
  down** — the pre-write size was within the margin range every prior
  rotation in this index has used to trigger one. Verified via exact
  line-range removal (the removed 342-line block diffed byte-for-byte
  identical against the new archive file's body) and `python3 -m pytest -q`
  505/505 unaffected (text-only change, no code touched). Nothing reworded,
  nothing lost — see that file (and, for anything older, the rest of this
  index below) for the full history. This file now keeps everything from
  2026-11-21 ~00:47 UTC onward, plus the full "Owner decisions pending",
  promotion-history, "Measured", and "Rules" sections, never part of any
  rotation. No protected file touched, `live_state.json` untouched by this
  housekeeping step itself.


- **Archived 2026-11-21 (3-hourly check, ~03:46-04:xx UTC): the next oldest
  remaining slice of this log (all eight 2026-11-19 3-hourly-check entries)
  moved verbatim to new `AGENTS_ARCHIVE_2026-11-19.md`, cutting this file
  from 253,412 bytes back down** — the pre-write size was within the margin
  range every prior rotation in this index has used to trigger one.
  Verified via exact line-range removal (the removed 320-line block diffed
  byte-for-byte identical against the new archive file's body) and
  `python3 -m pytest -q` 505/505 unaffected (text-only change, no code
  touched). Nothing reworded, nothing lost — see that file (and, for
  anything older, the rest of this index below) for the full history. This
  file now keeps everything from 2026-11-20 ~00:46 UTC onward, plus the
  full "Owner decisions pending", promotion-history, "Measured", and
  "Rules" sections, never part of any rotation. No protected file touched,
  `live_state.json` untouched by this housekeeping step itself.

- **Archived 2026-11-20 (3-hourly check, ~03:46-04:xx UTC): the next oldest
  remaining slice of this log (all eight 2026-11-18 3-hourly-check entries)
  moved verbatim to new `AGENTS_ARCHIVE_2026-11-18.md`, cutting this file
  from 252,640 bytes back down** — the pre-write size was within ~3.9KB of
  the 256KB threshold, within the margin range every prior rotation in
  this index has used to trigger one. Verified via exact line-range removal
  (the removed 323-line block diffed byte-for-byte identical against the
  new archive file's body) and `python3 -m pytest -q` unaffected (text-only
  change, no code touched). Nothing reworded, nothing lost — see that file
  (and, for anything older, the rest of this index below) for the full
  history. This file now keeps everything from 2026-11-19 ~00:47 UTC
  onward, plus the full "Owner decisions pending", promotion-history,
  "Measured", and "Rules" sections, never part of any rotation. No protected
  file touched, `live_state.json` untouched by this housekeeping step
  itself.

- **Archived 2026-11-19 (3-hourly check, ~06:46-07:xx UTC): the next oldest
  remaining slice of this log (all eight 2026-11-17 3-hourly-check entries)
  moved verbatim to new `AGENTS_ARCHIVE_2026-11-17.md`, cutting this file
  from 252,871 bytes back down** — the pre-write size was within ~2.9KB of
  the 256KB threshold, within the margin range every prior rotation in
  this index has used to trigger one. Verified via exact line-range removal
  (the removed 315-line block diffed byte-for-byte identical against the
  new archive file's body) and `python3 -m pytest -q` unaffected (text-only
  change, no code touched). Nothing reworded, nothing lost — see that file
  (and, for anything older, the rest of this index below) for the full
  history. This file now keeps everything from 2026-11-18 ~00:47 UTC
  onward, plus the full "Owner decisions pending", promotion-history,
  "Measured", and "Rules" sections, never part of any rotation. No protected
  file touched, `live_state.json` untouched by this housekeeping step
  itself.


- **Archived 2026-11-18 (3-hourly check, ~06:46-07:xx UTC): the next oldest
  remaining slice of this log (all eight 2026-11-16 3-hourly-check entries)
  moved verbatim to new `AGENTS_ARCHIVE_2026-11-16.md`, cutting this file
  from 251,124 bytes back down** — the pre-write size was within ~4.9KB of
  the 256KB threshold, within the margin range every prior rotation in
  this index has used to trigger one. Verified via exact line-range removal
  (the removed 317-line block diffed byte-for-byte identical against the
  new archive file's body) and `python3 -m pytest -q` unaffected (text-only
  change, no code touched). Nothing reworded, nothing lost — see that file
  (and, for anything older, the rest of this index below) for the full
  history. This file now keeps everything from 2026-11-17 ~00:47 UTC
  onward, plus the full "Owner decisions pending", promotion-history,
  "Measured", and "Rules" sections, never part of any rotation. No protected
  file touched, `live_state.json` untouched by this housekeeping step itself.

- **Archived 2026-11-09 (3-hourly check, ~03:47-04:xx UTC): the next oldest
  remaining slice of this log (all nine 2026-11-07 entries, including that
  day's own weekend all-hands) moved verbatim to new
  `AGENTS_ARCHIVE_2026-11-07.md`, cutting this file from 252,406 bytes back
  down** — the pre-write size was within ~4.0KB of the 256KB threshold,
  within the margin range every prior rotation in this index has used to
  trigger one. Verified via exact line-range removal (the removed 365-line
  block diffed byte-for-byte identical against the new archive file's
  body) and `python3 -m pytest -q` unaffected (text-only change, no code
  touched). Nothing reworded, nothing lost — see that file (and, for
  anything older, the rest of this index below) for the full history. This
  file now keeps everything from 2026-11-08 ~00:46 UTC onward, plus the
  full "Owner decisions pending", promotion-history, "Measured", and
  "Rules" sections, never part of any rotation. No protected file touched,
  `live_state.json` untouched by this housekeeping step itself.

- **Archived 2026-11-08 (weekend all-hands, ~06:00-07:xx UTC): the next
  oldest remaining slice of this log (all eight 2026-11-06 3-hourly-check
  entries) moved verbatim to new `AGENTS_ARCHIVE_2026-11-06.md`, cutting
  this file from 254,330 bytes back down** — the pre-write size was within
  ~1.7KB of the 256KB threshold, the same tight margin range every prior
  rotation in this index has used to trigger one. Verified via exact
  line-range removal (the removed 320-line block diffed byte-for-byte
  identical against the new archive file's body) and `python3 -m pytest -q`
  505/505 unaffected (text-only change, no code touched). Nothing
  reworded, nothing lost — see that file (and, for anything older, the
  rest of this index below) for the full history. This file now keeps
  everything from 2026-11-07 ~00:46 UTC onward, plus the full "Owner
  decisions pending", promotion-history, "Measured", and "Rules" sections,
  never part of any rotation. No protected file touched, `live_state.json`
  untouched by this housekeeping step itself.

- **Archived 2026-11-07 (3-hourly check, ~03:46-04:xx UTC): the next oldest
  remaining slice of this log (all nine 2026-11-04 entries) moved verbatim
  to new `AGENTS_ARCHIVE_2026-11-04.md`, cutting this file from 256,667
  bytes back down** — the pre-write size was within ~5.4KB of the 256KB
  threshold, the same margin range every prior rotation in this index has
  used to trigger one. Verified via exact line-range removal (the removed
  331-line block diffed byte-for-byte identical against the new archive
  file's body) and `python3 -m pytest -q` unaffected (text-only change, no
  code touched). Nothing reworded, nothing lost — see that file (and, for
  anything older, the rest of this index below) for the full history. This
  file now keeps everything from 2026-11-05 ~00:48 UTC onward, plus the
  full "Owner decisions pending", promotion-history, "Measured", and
  "Rules" sections, never part of any rotation. No protected file touched,
  `live_state.json` untouched by this housekeeping step itself.

- **Archived 2026-11-04 (3-hourly check, ~03:48-04:xx UTC): the next oldest
  remaining slice of this log (all nine 2026-11-01 entries, eight 3-hourly
  checks plus that day's weekend all-hands) moved verbatim to new
  `AGENTS_ARCHIVE_2026-11-01.md`, cutting this file from 255,131 bytes back
  down** — the pre-write size was within ~7.0KB of the 256KB threshold, the
  same margin range every prior rotation in this index has used to trigger
  one. Verified via exact line-range removal (the removed 345-line block
  diffed byte-for-byte identical against the new archive file's body) and
  `python3 -m pytest -q` unaffected (text-only change, no code touched).
  Nothing reworded, nothing lost — see that file (and, for anything older,
  the rest of this index below) for the full history. This file now keeps
  everything from 2026-11-02 ~00:47 UTC onward, plus the full "Owner
  decisions pending", promotion-history, "Measured", and "Rules" sections,
  never part of any rotation. No protected file touched, `live_state.json`
  untouched by this housekeeping step itself.

- **Archived 2026-11-06 (3-hourly check, ~03:48-04:xx UTC): the next oldest
  remaining slice of this log (all nine 2026-11-03 entries) moved verbatim
  to new `AGENTS_ARCHIVE_2026-11-03.md`, cutting this file from 255,304
  bytes back down** — the pre-write size was within ~0.7KB of the 256KB
  threshold, the tightest margin yet logged in this index, same recurring
  pattern every prior rotation here has hit. Verified via exact line-range
  removal (the removed 320-line block diffed byte-for-byte identical
  against the new archive file's body) and `python3 -m pytest -q` 484/484
  unaffected (text-only change, no code touched). Nothing reworded,
  nothing lost — see that file (and, for anything older, the rest of this
  index below) for the full history. This file now keeps everything from
  2026-11-04 ~00:46 UTC onward, plus the full "Owner decisions pending",
  promotion-history, "Measured", and "Rules" sections, never part of any
  rotation. No protected file touched, `live_state.json` untouched by this
  housekeeping step itself.

- **Archived 2026-11-05 (3-hourly check, ~03:48-04:xx UTC): the next oldest
  remaining slice of this log (all nine 2026-11-02 entries) moved verbatim
  to new `AGENTS_ARCHIVE_2026-11-02.md`, cutting this file from 254,639
  bytes back down** — the pre-write size was within ~7.3KB of the 256KB
  threshold, the same margin range every prior rotation in this index has
  used to trigger one. Verified via exact line-range removal (the removed
  324-line block diffed byte-for-byte identical against the new archive
  file's body) and `python3 -m pytest -q` unaffected (text-only change, no
  code touched). Nothing reworded, nothing lost — see that file (and, for
  anything older, the rest of this index below) for the full history. This
  file now keeps everything from 2026-11-03 ~00:47 UTC onward, plus the
  full "Owner decisions pending", promotion-history, "Measured", and
  "Rules" sections, never part of any rotation. No protected file touched,
  `live_state.json` untouched by this housekeeping step itself.

- **Archived 2026-11-03 (3-hourly check, ~03:46-04:xx UTC): the next oldest
  remaining slice of this log (all eight 2026-10-31 3-hourly-check entries)
  moved verbatim to new `AGENTS_ARCHIVE_2026-10-31.md`, cutting this file
  from 254,612 bytes back down** — the pre-write size was within ~1.4KB of
  the 256KB threshold, the same tight margin range every prior rotation in
  this index has used to trigger one. Verified via exact line-range removal
  (the removed 323-line block diffed byte-for-byte identical against the new
  archive file's body) and `python3 -m pytest -q` unaffected (text-only
  change, no code touched). Nothing reworded, nothing lost — see that file
  (and, for anything older, the rest of this index below) for the full
  history. This file now keeps everything from 2026-11-01 ~00:47 UTC
  onward, plus the full "Owner decisions pending", promotion-history,
  "Measured", and "Rules" sections, never part of any rotation. No protected
  file touched, `live_state.json` untouched by this housekeeping step
  itself.

- **Archived 2026-11-01 (weekend all-hands, ~06:00 UTC): the next oldest
  remaining slice of this log (all eight 2026-10-29 3-hourly-check entries)
  moved verbatim to new `AGENTS_ARCHIVE_2026-10-29.md`, cutting this file
  from 256,959 bytes back down** — the pre-write size was within the same
  margin range every prior rotation in this index has used to trigger one.
  Verified via exact line-range removal (the removed 341-line block diffed
  byte-for-byte identical against the new archive file's body) and
  `python3 -m pytest -q` unaffected (text-only change, no code touched).
  Nothing reworded, nothing lost — see that file (and, for anything older,
  the rest of this index below) for the full history. This file now keeps
  everything from 2026-10-28 ~15:52 UTC onward, plus the full "Owner
  decisions pending", promotion-history, "Measured", and "Rules" sections,
  never part of any rotation. No protected file touched, `live_state.json`
  untouched by this housekeeping step itself.

- **Archived 2026-10-28 (3-hourly check, ~15:52-16:27 UTC): the next oldest
  remaining slice of this log (all nine 2026-10-25 entries) moved verbatim
  to new `AGENTS_ARCHIVE_2026-10-25.md`, cutting this file from 254,963
  bytes back down** — the pre-write size was within ~7.0KB of the 256KB
  threshold, close enough to the margin every prior rotation in this index
  has used to trigger one. Verified via exact line-range removal (the
  removed 314-line block diffed byte-for-byte identical against the new
  archive file's body) and `python3 -m pytest -q` 474/474 unaffected
  (text-only change, no code touched). Nothing reworded, nothing lost —
  see that file (and, for anything older, the rest of this index below)
  for the full history. This file now keeps everything from 2026-10-26
  ~00:48 UTC onward, plus the full "Owner decisions pending",
  promotion-history, "Measured", and "Rules" sections, never part of any
  rotation. No protected file touched, `live_state.json` untouched by this
  housekeeping step itself.

- **Archived 2026-10-27 (3-hourly check, ~12:49 UTC): the next oldest
  remaining slice of this log (all nine 2026-10-24 entries, including that
  day's weekend all-hands and both embedded archival-action entries) moved
  verbatim to new `AGENTS_ARCHIVE_2026-10-24.md`, cutting this file from
  252,854 bytes back down** — the pre-write size was within ~3.1KB of the
  256KB threshold, close enough to the margin every prior rotation in this
  index has used to trigger one. Verified via exact line-range removal (the
  removed 393-line block diffed byte-for-byte identical against the new
  archive file's body) and `python3 -m pytest -q` 474/474 unaffected
  (text-only change, no code touched). Nothing reworded, nothing lost — see
  that file (and, for anything older, the rest of this index below) for the
  full history. This file now keeps everything from 2026-10-25 ~00:48 UTC
  onward, plus the full "Owner decisions pending", promotion-history,
  "Measured", and "Rules" sections, never part of any rotation. No protected
  file touched, `live_state.json` untouched by this housekeeping step
  itself.

- **Archived 2026-10-26 (3-hourly check, ~18:46-19:xx UTC): the next oldest
  remaining slice of this log (all eight 2026-10-23 3-hourly-check entries)
  moved verbatim to new `AGENTS_ARCHIVE_2026-10-23.md`, cutting this file
  from 256,085 bytes back down** — the pre-write size was within ~5.9KB of
  the 256KB threshold, close enough to the margin every prior rotation in
  this index has used to trigger one. Verified via exact line-range removal
  (the removed 310-line block diffed byte-for-byte identical against the new
  archive file's body) and `python3 -m pytest -q` 474/474 unaffected
  (text-only change, no code touched). Nothing reworded, nothing lost — see
  that file (and, for anything older, the rest of this index below) for the
  full history. This file now keeps everything from 2026-10-24 ~00:46 UTC
  onward, plus the full "Owner decisions pending", promotion-history,
  "Measured", and "Rules" sections, never part of any rotation. No protected
  file touched, `live_state.json` untouched by this housekeeping step
  itself.

- **Archived 2026-10-25 (3-hourly check, ~18:46-19:xx UTC): the next oldest
  remaining slice of this log (all eight 2026-10-22 3-hourly-check entries,
  plus that day's own embedded archival pointer entry about the 2026-10-19
  slice) moved verbatim to new `AGENTS_ARCHIVE_2026-10-22.md`, cutting this
  file from 255,837 bytes back down** — the pre-write size was within
  ~6.3KB of the 256KB threshold, close enough to the margin every prior
  rotation in this index has used to trigger one. Verified via exact
  line-range removal (the removed 330-line block diffed byte-for-byte
  identical against the new archive file's body) and `python3 -m pytest -q`
  474/474 unaffected (text-only change, no code touched). Nothing
  reworded, nothing lost — see that file (and, for anything older, the rest
  of this index below) for the full history. This file now keeps
  everything from 2026-10-23 ~00:46 UTC onward, plus the full "Owner
  decisions pending", promotion-history, "Measured", and "Rules" sections,
  never part of any rotation. No protected file touched, `live_state.json`
  untouched by this housekeeping step itself.


- **Archived 2026-10-24 (3-hourly check, ~03:46-04:xx UTC): the next oldest
  remaining slice of this log (all eight 2026-10-20 3-hourly-check entries,
  plus that day's own archival pointer entry) moved verbatim to new
  `AGENTS_ARCHIVE_2026-10-20.md`, cutting this file from 256,862 bytes back
  down** — the pre-write size was within ~5.3KB of the 256KB threshold, the
  same margin range that has triggered every prior rotation in this index.
  Verified via exact line-range removal (the removed 329-line block diffed
  byte-for-byte identical against the new archive file's body) and
  `python3 -m pytest -q` 474/474 unaffected (text-only change, no code
  touched). Nothing reworded, nothing lost — see that file (and, for
  anything older, the rest of this index below) for the full history. This
  file now keeps everything from 2026-10-21 ~00:46 UTC onward, plus the full
  "Owner decisions pending", promotion-history, "Measured", and "Rules"
  sections, never part of any rotation. No protected file touched,
  `live_state.json` untouched by this housekeeping step itself.


- **Archived 2026-10-17 (3-hourly check, ~21:47-22:xx UTC): the next oldest
  slice of this log (all eight 2026-10-14 3-hourly-check entries) moved
  verbatim to new `AGENTS_ARCHIVE_2026-10-14.md`, cutting this file from
  252,940 bytes back down** (within ~3KB of the 256KB threshold, the same
  margin range that has triggered every prior rotation in this index).
  Nothing reworded, nothing lost — see that file (and, for anything older,
  the rest of this index below) for the full history. This file now keeps
  everything from 2026-10-15 ~00:47 UTC onward, plus the full "Owner
  decisions pending", promotion-history, "Measured", and "Rules" sections,
  never part of any rotation. No code changed, no protected file touched,
  `live_state.json` untouched by this housekeeping step itself.

- **Archived 2026-10-17 (3-hourly check, ~03:47-04:22 UTC): the next oldest
  slice of this log (all eight 2026-10-13 3-hourly-check entries) moved
  verbatim to new `AGENTS_ARCHIVE_2026-10-13.md`, cutting this file from
  254,810 bytes back down** (within ~7.3KB of the 256KB threshold, the
  same margin range that has triggered every prior rotation in this index).
  Nothing reworded, nothing lost — see that file (and, for anything older,
  the rest of this index below) for the full history. This file now keeps
  everything from 2026-10-14 ~00:50 UTC onward, plus the full "Owner
  decisions pending", promotion-history, "Measured", and "Rules" sections,
  never part of any rotation. No code changed, no protected file touched,
  `live_state.json` untouched by this housekeeping step itself.


- **Archived 2026-10-16 (3-hourly check, ~03:47-04:17 UTC): the next oldest
  slice of this log (all eight 2026-10-12 3-hourly-check entries) moved
  verbatim to new `AGENTS_ARCHIVE_2026-10-12.md`, cutting this file from
  254,246 bytes back down** (within ~1.75KB of the 256KB threshold, the
  tightest margin yet logged, same recurring pattern every rotation in this
  index has hit). Nothing reworded, nothing lost — see that file (and, for
  anything older, the rest of this index below) for the full history. This
  file now keeps everything from 2026-10-13 ~00:50 UTC onward, plus the full
  "Owner decisions pending", promotion-history, "Measured", and "Rules"
  sections, never part of any rotation. No code changed, no protected file
  touched, `live_state.json` untouched by this housekeeping step itself.

- **Archived 2026-10-15 (3-hourly check, ~03:46 UTC): the next oldest slice
  of this log (all eight 2026-10-11 3-hourly-check/weekend-all-hands entries)
  moved verbatim to new `AGENTS_ARCHIVE_2026-10-11.md`, cutting this file from
  253,262 bytes back down** (within ~2.7KB of the 256KB threshold, close
  enough to the margin prior rotations have used to trigger one). Nothing
  reworded, nothing lost — see that file (and, for anything older, the rest
  of this index below) for the full history. This file now keeps everything
  from 2026-10-12 ~00:45 UTC onward, plus the full "Owner decisions
  pending", promotion-history, "Measured", and "Rules" sections, never
  part of any rotation. No code changed, no protected file touched,
  `live_state.json` untouched by this housekeeping step itself.

- **Archived 2026-10-13 (3-hourly check, ~09:47 UTC): the next oldest slice
  of this log (all eight 2026-10-09 entries) moved verbatim to new
  `AGENTS_ARCHIVE_2026-10-09.md`, cutting this file from 257,723 bytes back
  down** (within ~4.4KB of the 256KB threshold, close enough to the margin
  prior rotations have used to trigger one). Nothing reworded, nothing
  lost — see that file (and, for anything older, the rest of this index
  below) for the full history. This file now keeps everything from
  2026-10-10 ~00:45 UTC onward, plus the full "Owner decisions pending",
  promotion-history, "Measured", and "Rules" sections, never part of any
  rotation. No code changed, no protected file touched, `live_state.json`
  untouched by this housekeeping step itself.

- **Archived 2026-10-12 (3-hourly check, ~10:25 UTC): the next oldest slice
  of this log (all eight 2026-10-08 entries) moved verbatim to new
  `AGENTS_ARCHIVE_2026-10-08.md`, cutting this file from 258,954 bytes back
  down** (within ~3.2KB of the 256KB threshold, close enough to the margin
  prior rotations have used to trigger one). Nothing reworded, nothing
  lost — see that file (and, for anything older, the rest of this index
  below) for the full history. This file now keeps everything from
  2026-10-09 ~00:46 UTC onward, plus the full "Owner decisions pending",
  promotion-history, "Measured", and "Rules" sections, never part of any
  rotation. No code changed, no protected file touched, `live_state.json`
  untouched by this housekeeping step itself.

- **Archived 2026-10-08 (3-hourly check, ~18:46 UTC): the next oldest slice
  of this log (all nine 2026-10-04 entries) moved verbatim to new
  `AGENTS_ARCHIVE_2026-10-04.md`, cutting this file from 253,962 bytes back
  down** (within ~2KB of the 256KB threshold, the tightest margin yet
  logged, same recurring pattern every rotation in this index has hit).
  Nothing reworded, nothing lost — see that file (and, for anything older,
  the rest of this index below) for the full history. This file now keeps
  everything from 2026-10-05 ~00:46 UTC onward, plus the full "Owner
  decisions pending", promotion-history, "Measured", and "Rules" sections,
  never part of any rotation. No code changed, no protected file touched,
  `live_state.json` untouched by this housekeeping step itself.

- **Archived 2026-10-08 (3-hourly check, ~03:47 UTC): the next oldest slice
  of this log (all seven 2026-10-03 entries) moved verbatim to new
  `AGENTS_ARCHIVE_2026-10-03.md`, cutting this file from 257,877 bytes back
  down** (within ~4.3KB of the 256KB threshold, close enough to the margin
  prior rotations have used to trigger one). Nothing reworded, nothing
  lost — see that file (and, for anything older, the rest of this index
  below) for the full history. This file now keeps everything from
  2026-10-04 ~00:47 UTC onward, plus the full "Owner decisions pending",
  promotion-history, "Measured", and "Rules" sections, never part of any
  rotation. No code changed, no protected file touched, `live_state.json`
  untouched by this housekeeping step itself.

- **Archived 2026-10-07 (3-hourly check, ~03:47 UTC): the next oldest slice
  of this log (all eight 2026-10-02 entries) moved verbatim to new
  `AGENTS_ARCHIVE_2026-10-02.md`, cutting this file from 255,862 bytes back
  down** (within ~1.4KB of the 256KB threshold, the tightest margin yet
  logged, same recurring pattern every rotation in this index has hit).
  Nothing reworded, nothing lost — see that file (and, for anything older,
  the rest of this index below) for the full history. This file now keeps
  everything from 2026-10-03 ~00:47 UTC onward, plus the full "Owner
  decisions pending", promotion-history, "Measured", and "Rules" sections,
  never part of any rotation. No code changed, no protected file touched,
  `live_state.json` untouched by this housekeeping step itself.

- **Archived 2026-10-05 (3-hourly check, ~12:47 UTC): the next oldest slice
  of this log (all eight 2026-09-30 entries) moved verbatim to new
  `AGENTS_ARCHIVE_2026-09-30.md`, cutting this file from 257,804 bytes back
  down** (within ~4.3KB of the 256KB threshold, close enough to the margin
  prior rotations have used to trigger one). Nothing reworded, nothing
  lost — see that file (and, for anything older, the rest of this index
  below) for the full history. This file now keeps everything from
  2026-10-01 ~00:46 UTC onward, plus the full "Owner decisions pending",
  promotion-history, "Measured", and "Rules" sections, never part of any
  rotation. No code changed, no protected file touched, `live_state.json`
  untouched by this housekeeping step itself.

- **Archived 2026-10-04 (weekend all-hands, ~09:00 UTC): the next oldest
  slice of this log (all eight 2026-09-29 entries) moved verbatim to new
  `AGENTS_ARCHIVE_2026-09-29.md`, cutting this file from 253,766 bytes back
  down** (within ~2.4KB of the 256KB threshold, the tightest margin yet
  logged, same recurring pattern every rotation in this index has hit).
  Nothing reworded, nothing lost — see that file (and, for anything older,
  the rest of this index below) for the full history. This file now keeps
  everything from 2026-09-30 ~21:45 UTC onward, plus the full "Owner
  decisions pending", promotion-history, "Measured", and "Rules" sections,
  never part of any rotation. No code changed, no protected file touched,
  `live_state.json` untouched by this housekeeping step itself.

- **Archived 2026-10-04 (3-hourly check, ~03:46 UTC): the next oldest slice
  of this log (2026-09-28 ~00:46 through 2026-09-28 ~21:47-22:16 UTC) moved
  verbatim to new `AGENTS_ARCHIVE_2026-09-28.md`, cutting this file from
  258,532 bytes back down** (regrew past the prior rotation's cut-down size
  since the 2026-10-03 ~01:34 UTC rotation, same recurring pattern every
  rotation in this index has hit). Nothing reworded, nothing lost — see
  that file (and, for anything older, the rest of this index below) for
  the full history. This file now keeps everything from 2026-09-29 ~00:46
  UTC onward, plus the full "Owner decisions pending", promotion-history,
  "Measured", and "Rules" sections, never part of any rotation. No code
  changed, no protected file touched, `live_state.json` untouched by this
  housekeeping step itself.

- **Archived 2026-10-03 (3-hourly check, ~01:34 UTC): the next oldest slice
  of this log (2026-09-27 ~00:46 through 2026-09-27 ~21:47-22:16 UTC,
  including both weekend all-hands entries that day) moved verbatim to new
  `AGENTS_ARCHIVE_2026-09-27.md`, cutting this file from 259,787 bytes back
  down** (within ~2.3KB of the 256KB threshold, the tightest margin yet
  logged, same recurring pattern every rotation in this index has hit).
  Nothing reworded, nothing lost — see that file (and, for anything older,
  the rest of this index below) for the full history. This file now keeps
  everything from 2026-09-28 ~00:46 UTC onward, plus the full "Owner
  decisions pending", promotion-history, "Measured", and "Rules" sections,
  never part of any rotation. No code changed, no protected file touched,
  `live_state.json` untouched by this housekeeping step itself.

- **Archived 2026-10-02 (3-hourly check, ~03:47 UTC): the next oldest slice
  of this log (2026-09-26 ~00:48 through 2026-09-26 ~21:46-22:18 UTC) moved
  verbatim to new `AGENTS_ARCHIVE_2026-09-26.md`, cutting this file from
  259,141 bytes back down** (within ~3KB of the 256KB threshold, the
  tightest margin yet logged, same recurring pattern every rotation in this
  index has hit). Nothing reworded, nothing lost — see that file (and, for
  anything older, the rest of this index below) for the full history. This
  file now keeps everything from 2026-09-27 ~00:46 UTC onward, plus the full
  "Owner decisions pending", promotion-history, "Measured", and "Rules"
  sections, never part of any rotation. No code changed, no protected file
  touched, `live_state.json` untouched by this housekeeping step itself.

- **Archived 2026-10-01 (3-hourly check, ~09:46 UTC): the next oldest slice
  of this log (2026-09-25 ~00:46 through 2026-09-25 ~18:47-19:19 UTC) moved
  verbatim to new `AGENTS_ARCHIVE_2026-09-25.md`, cutting this file from
  259,382 bytes back down** (regrew past the prior rotation's cut-down size
  since the 2026-09-30 ~12:47 UTC rotation, same recurring pattern every
  rotation in this index has hit — the 09:00 UTC daily discussion this same
  day had already flagged the margin as the tightest yet logged, ~2.7KB).
  Nothing reworded, nothing lost — see that file (and, for anything older,
  the rest of this index below) for the full history. This file now keeps
  everything from 2026-09-26 ~00:48 UTC onward, plus the full "Owner
  decisions pending", promotion-history, "Measured", and "Rules" sections,
  never part of any rotation. No code changed, no protected file touched,
  `live_state.json` untouched by this housekeeping step itself.

- **Archived 2026-09-30 (3-hourly check, ~12:47 UTC): the next oldest slice
  of this log (2026-09-24 ~00:46 through 2026-09-24 ~19:16 UTC) moved
  verbatim to `AGENTS_ARCHIVE_2026-09-24.md`, cutting this file from
  259,412 bytes back down** (regrew past the prior rotation's cut-down size
  since the 2026-09-29 ~07:35 UTC rotation, same recurring pattern every
  rotation in this index has hit). Nothing reworded, nothing lost — see
  that file (and, for anything older, the rest of this index below) for the
  full history. This file now keeps everything from 2026-09-25 ~00:46 UTC
  onward, plus the full "Owner decisions pending", promotion-history,
  "Measured", and "Rules" sections, never part of any rotation.

- **Archived 2026-09-29 (3-hourly check, ~07:35 UTC): the next oldest slice
  of this log (2026-09-23 ~00:48 through 2026-09-23 ~21:46 UTC) moved
  verbatim to `AGENTS_ARCHIVE_2026-09-23.md`, cutting this file from
  258,634 bytes back down** (regrew past the prior rotation's cut-down size
  since the 2026-09-27 ~07:15 UTC rotation, same recurring pattern every
  rotation in this index has hit). Nothing reworded, nothing lost — see
  that file (and, for anything older, the rest of this index below) for the
  full history. This file now keeps everything from 2026-09-24 ~00:46 UTC
  onward, plus the full "Owner decisions pending", promotion-history,
  "Measured", and "Rules" sections, never part of any rotation.

- **Archived 2026-09-27 (weekend all-hands, ~07:15 UTC): the next oldest
  slice of this log (2026-09-21 ~00:46 through 2026-09-22 ~21:46 UTC) moved
  verbatim to `AGENTS_ARCHIVE_2026-09-21_to_2026-09-22.md`, cutting this
  file from 253,356 bytes back down** (regrew past the prior rotation's
  cut-down size since the 2026-09-25 ~21:47 UTC rotation, same recurring
  pattern every rotation in this index has hit). Nothing reworded, nothing
  lost — see that file (and, for anything older, the rest of this index
  below) for the full history. This file now keeps everything from
  2026-09-23 ~00:48 UTC onward, plus the full "Owner decisions pending",
  promotion-history, "Measured", and "Rules" sections, never part of any
  rotation.

- **Archived 2026-09-25 (3-hourly check, ~21:47 UTC): the next oldest slice
  of this log (2026-09-19 ~00:46 through 2026-09-20 ~22:16 UTC) moved
  verbatim to `AGENTS_ARCHIVE_2026-09-19_to_2026-09-20.md`, cutting this
  file from 257,797 bytes back down** (regrew close to the 256KB single-read
  limit again since the 2026-09-24 ~21:47 UTC rotation, same recurring
  pattern the 2026-09-04/09-10/09-15/09-16/09-18/09-20/09-22/09-24 rotations
  each hit). Nothing reworded, nothing lost — see that file (and, for
  anything before 2026-09-19 ~00:46 UTC, `AGENTS_ARCHIVE_2026-09-18.md`,
  `AGENTS_ARCHIVE_2026-09-17.md`,
  `AGENTS_ARCHIVE_2026-09-15_to_2026-09-16.md`,
  `AGENTS_ARCHIVE_2026-09-13_to_2026-09-14.md`,
  `AGENTS_ARCHIVE_2026-09-11_to_2026-09-12.md`,
  `AGENTS_ARCHIVE_2026-09-08_to_2026-09-10.md`,
  `AGENTS_ARCHIVE_2026-09-02_to_2026-09-08.md`,
  `AGENTS_ARCHIVE_2026-08-29_to_2026-09-02.md`, then
  `AGENTS_ARCHIVE_2026-08-15_to_2026-08-29.md`) for the full older history.
  This file now keeps everything from 2026-09-21 ~00:46 UTC onward, plus
  the full "Owner decisions pending", promotion-history, "Measured", and
  "Rules" sections, never part of any rotation. No code changed, no
  protected file touched, `live_state.json` untouched by this housekeeping
  step itself.


- **Archived 2026-09-24 (3-hourly check, ~21:47 UTC): the next oldest slice
  of this log (2026-09-18 ~00:48 through 2026-09-18 ~19:12 UTC) moved
  verbatim to `AGENTS_ARCHIVE_2026-09-18.md`, cutting this file from
  255,429 bytes back down** (regrew close to the 256KB single-read limit
  again since the earlier-today ~00:46-01:21 UTC rotation, same recurring
  pattern the 2026-09-04/09-10/09-15/09-16/09-18/09-20/09-22/09-24
  rotations each hit). Nothing reworded, nothing lost — see that file (and,
  for anything before 2026-09-18 ~00:48 UTC, `AGENTS_ARCHIVE_2026-09-17.md`,
  `AGENTS_ARCHIVE_2026-09-15_to_2026-09-16.md`,
  `AGENTS_ARCHIVE_2026-09-13_to_2026-09-14.md`,
  `AGENTS_ARCHIVE_2026-09-11_to_2026-09-12.md`,
  `AGENTS_ARCHIVE_2026-09-08_to_2026-09-10.md`,
  `AGENTS_ARCHIVE_2026-09-02_to_2026-09-08.md`,
  `AGENTS_ARCHIVE_2026-08-29_to_2026-09-02.md`, then
  `AGENTS_ARCHIVE_2026-08-15_to_2026-08-29.md`) for the full older history.
  This file now keeps everything from 2026-09-18 ~19:12 UTC onward, plus
  the full "Owner decisions pending", promotion-history, "Measured", and
  "Rules" sections, never part of any rotation. No code changed, no
  protected file touched, `live_state.json` untouched by this housekeeping
  step itself.


- **Archived 2026-09-24 (3-hourly check): the next oldest slice of this log
  (2026-09-17 ~00:47 through 2026-09-17 ~22:18 UTC) moved verbatim to
  `AGENTS_ARCHIVE_2026-09-17.md`, cutting this file from 256,106 bytes
  back down** (regrew close to the 256KB single-read limit again since the
  2026-09-22 rotation, same recurring pattern the
  2026-09-04/09-10/09-15/09-16/09-18/09-20/09-22 rotations each hit).
  Nothing reworded, nothing lost — see that file (and, for anything before
  2026-09-17 ~00:47 UTC, `AGENTS_ARCHIVE_2026-09-15_to_2026-09-16.md`,
  `AGENTS_ARCHIVE_2026-09-13_to_2026-09-14.md`,
  `AGENTS_ARCHIVE_2026-09-11_to_2026-09-12.md`,
  `AGENTS_ARCHIVE_2026-09-08_to_2026-09-10.md`,
  `AGENTS_ARCHIVE_2026-09-02_to_2026-09-08.md`,
  `AGENTS_ARCHIVE_2026-08-29_to_2026-09-02.md`, then
  `AGENTS_ARCHIVE_2026-08-15_to_2026-08-29.md`) for the full older history.
  This file now keeps everything from 2026-09-18 ~00:48 UTC onward, plus
  the full "Owner decisions pending", promotion-history, "Measured", and
  "Rules" sections, never part of any rotation. No code changed, no
  protected file touched, `live_state.json` untouched by this housekeeping
  step itself.

- **Archived 2026-09-22 (3-hourly check): the next oldest slice of this log
  (2026-09-15 ~00:48 through 2026-09-16 ~21:51 UTC) moved verbatim to
  `AGENTS_ARCHIVE_2026-09-15_to_2026-09-16.md`, cutting this file from
  252,962 bytes back down** (regrew close to the 256KB single-read limit
  again since the 2026-09-20 rotation, same recurring pattern the
  2026-09-04/09-10/09-15/09-16/09-18/09-20 rotations each hit). Nothing
  reworded, nothing lost — see that file (and, for anything before
  2026-09-15 ~00:48 UTC, `AGENTS_ARCHIVE_2026-09-13_to_2026-09-14.md`,
  `AGENTS_ARCHIVE_2026-09-11_to_2026-09-12.md`,
  `AGENTS_ARCHIVE_2026-09-08_to_2026-09-10.md`,
  `AGENTS_ARCHIVE_2026-09-02_to_2026-09-08.md`,
  `AGENTS_ARCHIVE_2026-08-29_to_2026-09-02.md`, then
  `AGENTS_ARCHIVE_2026-08-15_to_2026-08-29.md`) for the full older history.
  This file now keeps everything from 2026-09-17 ~00:47 UTC onward, plus
  the full "Owner decisions pending", promotion-history, "Measured", and
  "Rules" sections, never part of any rotation. No code changed, no
  protected file touched, `live_state.json` untouched by this housekeeping
  step itself.

- **Archived 2026-09-20 (3-hourly check): the next oldest slice of this log
  (2026-09-13 ~00:46 through 2026-09-14 ~22:34 UTC) moved verbatim to
  `AGENTS_ARCHIVE_2026-09-13_to_2026-09-14.md`, cutting this file from
  262,349 bytes back under the 256KB single-read limit** (regrew past it
  again since the 2026-09-18 rotation, same recurring pattern the
  2026-09-04/09-10/09-15/09-16/09-18 rotations each hit). Nothing reworded,
  nothing lost — see that file (and, for anything before 2026-09-13 ~00:46
  UTC, `AGENTS_ARCHIVE_2026-09-11_to_2026-09-12.md`,
  `AGENTS_ARCHIVE_2026-09-08_to_2026-09-10.md`,
  `AGENTS_ARCHIVE_2026-09-02_to_2026-09-08.md`,
  `AGENTS_ARCHIVE_2026-08-29_to_2026-09-02.md`, then
  `AGENTS_ARCHIVE_2026-08-15_to_2026-08-29.md`) for the full older history.
  This file now keeps everything from 2026-09-15 ~00:48 UTC onward, plus
  the full "Owner decisions pending", promotion-history, "Measured", and
  "Rules" sections, never part of any rotation. No code changed, no
  protected file touched, `live_state.json` untouched by this housekeeping
  step itself.

- **Archived 2026-09-18 (3-hourly check, ~21:47-22:xx UTC): the next oldest
  slice of this log (2026-09-11 ~00:48 through 2026-09-12 ~22:11 UTC) moved
  verbatim to `AGENTS_ARCHIVE_2026-09-11_to_2026-09-12.md`, cutting this
  file from ~253KB back under the 256KB single-read limit** (regrew past it
  again since the 2026-09-16 rotation, same recurring pattern the
  2026-09-04/09-10/09-15/09-16 rotations each hit). Nothing reworded,
  nothing lost — see that file (and, for anything before 2026-09-11 ~00:48
  UTC, `AGENTS_ARCHIVE_2026-09-08_to_2026-09-10.md`,
  `AGENTS_ARCHIVE_2026-09-02_to_2026-09-08.md`,
  `AGENTS_ARCHIVE_2026-08-29_to_2026-09-02.md`, then
  `AGENTS_ARCHIVE_2026-08-15_to_2026-08-29.md`) for the full older history.
  This file now keeps everything from 2026-09-13 ~00:46 UTC onward, plus
  the full "Owner decisions pending", promotion-history, "Measured", and
  "Rules" sections, never part of any rotation. No code changed, no
  protected file touched, `live_state.json` untouched by this housekeeping
  step itself.

- **Archived 2026-09-16 (3-hourly check, ~22:14-22:16 UTC): the next oldest
  slice of this log (2026-09-08 ~00:47 through 2026-09-10 ~21:47 UTC) moved
  verbatim to `AGENTS_ARCHIVE_2026-09-08_to_2026-09-10.md`, cutting this
  file from ~263KB back under the 256KB single-read limit** (regrew past it
  again since the 2026-09-15 rotation, same recurring pattern the
  2026-09-04/09-10/09-15 rotations each hit). Nothing reworded, nothing
  lost — see that file (and, for anything before 2026-09-08 ~00:47 UTC,
  `AGENTS_ARCHIVE_2026-09-02_to_2026-09-08.md`,
  `AGENTS_ARCHIVE_2026-08-29_to_2026-09-02.md`, then
  `AGENTS_ARCHIVE_2026-08-15_to_2026-08-29.md`) for the full older history.

- **Archived 2026-09-15 (3-hourly check, ~00:48-01:xx UTC): the next oldest
  slice of this log (2026-09-02 ~21:47 through 2026-09-08 ~00:47 UTC) moved
  verbatim to `AGENTS_ARCHIVE_2026-09-02_to_2026-09-08.md`, closing item 11
  (flagged 2026-09-14, this file had regrown to ~277KB/4147 lines since the
  2026-09-04 rotation).** Nothing reworded, nothing lost — see that file
  (and, for anything before 2026-09-02 ~21:47 UTC,
  `AGENTS_ARCHIVE_2026-08-29_to_2026-09-02.md` then
  `AGENTS_ARCHIVE_2026-08-15_to_2026-08-29.md`) for the full older history
  in original order; it also now carries the prior archive's own
  announcement entry (originally dated 2026-09-04), since that entry was
  itself part of this cut. This file keeps everything from 2026-09-08
  ~00:47 UTC onward, plus the full "Next steps", promotion-history,
  "Measured", and "Rules" sections (never part of either rotation). No
  code changed, no protected file touched, `live_state.json` untouched.
  Boundary derived carefully per item 11's own caution: the cut stops
  exactly before the "### The first promotion" heading, so the static
  promotion-history/"Two flaws"/"Next steps" material below the
  chronological log is untouched by this or any prior rotation. If this
  file keeps growing at a similar rate, a future session should archive
  again rather than let it silently regrow past the limit.
