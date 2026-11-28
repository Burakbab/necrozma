# Archived AGENTS.md slice — 2026-11-27 entries

Moved verbatim out of `AGENTS.md`'s "Current state" log on 2026-11-28
(3-hourly check, ~21:47 UTC) to keep that file under its working-size
budget. Nothing reworded, nothing lost. See `AGENTS.md` for the full
rotation index (the chain of "Archived ..." pointer entries) and anything
before or after this slice.

---

- **Run 2026-11-27 (3-hourly check, ~21:47-22:17 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 139456 → 139663 (per
  `researcher_memory.tested`), stagnation/boldness counter 10121 → 10136.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and by the prior six 3-hourly checks' own evolve
  batches — confirmed via `live_state.json`'s `updated` timestamp at session
  start, `2026-11-27T19:06:45+00:00`, matching
  `runs/2026-11-27-1909-evolve-batch-v3.md`). `AGENTS.md` size 252,928 bytes
  at session start — under the archival-trigger range recent cycles have
  used, not archived this cycle. Champion's fold-aggregate fitness held flat
  at 1.526 across all 15 generations (910 trades, 40% win, 1% stops, 4 halts,
  unchanged — no daily-bar roll this cycle). Best-of-generation fold-fitness
  ranged roughly 1.339-2.120, never clearing the promotion-margin bar.
  Backgrounded via the harness's own `run_in_background` option directly on
  the `evolve` command, no `nohup`/`&`, per item 9's standing rule — worked
  cleanly, no sandbox denial. A follow-up verification step (pytest +
  bundle-sync + holdout-pressure chained with a stray trailing `&` inside one
  Bash call) accidentally detached from the tool's own backgrounding — the
  exact anti-pattern item 9 warns about, just on a verification command
  instead of `evolve` itself. Caught immediately (the real pytest PID was
  still running after the tool reported the wrapper "completed") and worked
  around safely by polling the real log file for its own completion marker
  rather than trusting the wrapper's exit; no state touched by that
  verification step regardless, so no harm. See
  `runs/2026-11-27-2217-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.901 → 7.903), draw count
  2449 → 2460 (new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 21.2 KB, shows 139663
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` via `git checkout main` + `python3
  tools/git_sync.py` fast-forward through 48 already-pushed commits, no
  divergence, no shallow-clone staleness this cycle.

- **Run 2026-11-27 (3-hourly check, ~16:46-19:09 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 139247 → 139456 (per
  `researcher_memory.tested`), stagnation/boldness counter 10106 → 10120.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and by the prior five 3-hourly checks' own evolve
  batches — confirmed via `live_state.json`'s `updated` timestamp at session
  start, `2026-11-27T16:17:18+00:00`, matching
  `runs/2026-11-27-1620-evolve-batch-v3.md`). `AGENTS.md` size 250,638 bytes
  at session start — under the archival-trigger range recent cycles have
  used, not archived this cycle. Champion's fold-aggregate fitness held flat
  at 1.526 across all 15 generations (910 trades, 40% win, 1% stops, 4 halts,
  unchanged — no daily-bar roll this cycle). Best-of-generation fold-fitness
  ranged roughly 1.026-1.800, never clearing the promotion-margin bar.
  Backgrounded via the harness's own `run_in_background` option directly on
  the `evolve` command, no `nohup`/`&`, per item 9's standing rule — worked
  cleanly, no sandbox denial. See `runs/2026-11-27-1909-evolve-batch-v3.md`.
  Verified before commit: `python3 -m pytest -q` 505/505 both before
  (baseline) and after `evolve`; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the repo)
  showed only `updated`/`researcher_memory`/`lineage` changed (genome,
  broker, journal, hard_call_reviews byte-identical); `lineage` length
  unchanged at 202 (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin/draw count unchanged (7.903, 2457) since
  none of this batch's proposals cleared the fold-aggregate margin bar to
  even reach a sealed holdout draw; dashboard rebuilt with `EVO_STATE` set
  (`index.html` 21.2 KB, shows 139456 challenger idea(s) tried). Genome
  still v3 (1d) live, untouched. Container synced cleanly from `main` via
  `git checkout main` + `python3 tools/git_sync.py` fast-forward through 20
  already-pushed commits, no divergence, no shallow-clone staleness this
  cycle.

- **Run 2026-11-27 (3-hourly check, ~15:47-16:20 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 139039 → 139247 (per
  `researcher_memory.tested`), stagnation/boldness counter 10091 → 10106.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and by the prior four 3-hourly checks' own evolve
  batches — confirmed via `live_state.json`'s `updated` timestamp at session
  start, `2026-11-27T13:13:12+00:00`, matching
  `runs/2026-11-27-1316-evolve-batch-v3.md`). `AGENTS.md` size 248,084 bytes
  at session start — under the archival-trigger range recent cycles have
  used, not archived this cycle. Champion's fold-aggregate fitness held flat
  at 1.526 across all 15 generations (910 trades, 40% win, 1% stops, 4 halts,
  unchanged — no daily-bar roll this cycle). Best-of-generation fold-fitness
  ranged roughly 1.508-2.489, never clearing the promotion-margin bar.
  Backgrounded via the harness's own `run_in_background` option directly on
  the `evolve` command, no `nohup`/`&`, per item 9's standing rule — worked
  cleanly, no sandbox denial. See `runs/2026-11-27-1620-evolve-batch-v3.md`.
  Verified before commit: `python3 -m pytest -q` 505/505 both before
  (baseline) and after `evolve`; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the repo)
  showed only `updated`/`researcher_memory`/`lineage` changed (genome,
  broker, journal, hard_call_reviews byte-identical); `lineage` length
  unchanged at 202 (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.901 → 7.903), draw count
  2454 → 2457 (new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 21.2 KB, shows 139247
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` via `git checkout main` + `python3
  tools/git_sync.py` fast-forward through 45 already-pushed commits, no
  divergence, no shallow-clone staleness this cycle. Hit the recurring
  `pip3` vs `python3 -m pip` numpy/pandas split again — `python3 -m pip
  install -r requirements.txt -q` fixed it immediately, same as prior
  sessions.

- **Run 2026-11-27 (3-hourly check, ~12:47-13:16 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 138833 → 139039 (per
  `researcher_memory.tested`), stagnation/boldness counter 10076 → 10090.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and by the prior four 3-hourly checks' own evolve
  batches — confirmed via `live_state.json`'s `updated` timestamp at session
  start, `2026-11-27T10:16:14+00:00`, matching
  `runs/2026-11-27-1017-evolve-batch-v3.md`). `AGENTS.md` size 245,726 bytes
  at session start — comfortably under the archival-trigger range recent
  cycles have used, not archived this cycle. Champion's fold-aggregate
  fitness held flat at 1.526 across all 15 generations (910 trades, 40%
  win, 1% stops, 4 halts, unchanged — no daily-bar roll this cycle).
  Best-of-generation fold-fitness ranged roughly 0.963-2.315, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait`, no `nohup`/`&`, per item 9's
  standing rule — worked cleanly, no sandbox denial. See
  `runs/2026-11-27-1316-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.901 → 7.902), draw count
  2449 → 2454 (new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 21.5 KB, shows 139039
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` via `git checkout main` + `python3
  tools/git_sync.py` fast-forward through 44 already-pushed commits, no
  divergence, no shallow-clone staleness this cycle.

- **Run 2026-11-27 (3-hourly check, ~09:46-10:20 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 138628 → 138833 (per
  `researcher_memory.tested`), stagnation/boldness counter 10061 → 10076.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and by the prior three 3-hourly checks' own evolve
  batches — confirmed via `live_state.json`'s `updated` timestamp at session
  start, `2026-11-27T07:12:33+00:00`, matching
  `runs/2026-11-27-0715-evolve-batch-v3.md`). `AGENTS.md` size 243,401 bytes
  at session start — comfortably under the archival-trigger range recent
  cycles have used, not archived this cycle. Champion's fold-aggregate
  fitness held flat at 1.526 across all 15 generations (910 trades, 40%
  win, 1% stops, 4 halts, unchanged — no daily-bar roll this cycle).
  Best-of-generation fold-fitness ranged roughly 1.393-2.306, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait`, no `nohup`/`&`, per item 9's
  standing rule — worked cleanly, no sandbox denial. See
  `runs/2026-11-27-1017-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.901 → 7.902), draw count
  2449 → 2454 (new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 20.5 KB, shows 138833
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-11-27 (3-hourly check, ~06:46-07:15 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 138422 → 138628 (per
  `researcher_memory.tested`), stagnation/boldness counter 10046 → 10061.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and by the prior two 3-hourly checks' own evolve
  batches — confirmed via `live_state.json`'s `updated` timestamp at session
  start, `2026-11-27T04:10:56+00:00`, matching
  `runs/2026-11-27-0413-evolve-batch-v3.md`). `AGENTS.md` size 241,077 bytes
  at session start — comfortably under the archival-trigger range recent
  cycles have used, not archived this cycle. Champion's fold-aggregate
  fitness held flat at 1.526 across all 15 generations (910 trades, 40%
  win, 1% stops, 4 halts, unchanged — no daily-bar roll this cycle).
  Best-of-generation fold-fitness ranged roughly 1.307-2.484, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait`, no `nohup`/`&`, per item 9's
  standing rule — worked cleanly, no sandbox denial. See
  `runs/2026-11-27-0715-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.901 → 7.902), draw count
  2449 → 2451 (new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, both correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 20.5 KB, shows 138628
  challenger idea(s) tried). Genome still v3 (1d) live, untouched. Container
  synced cleanly from `main` via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-11-27 (3-hourly check, ~03:46-04:13 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 138218 → 138422 (per
  `researcher_memory.tested`), stagnation/boldness counter 10031 → 10046.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot and by the prior 3-hourly check's own evolve batch —
  confirmed via `live_state.json`'s `updated` timestamp at session start,
  `2026-11-27T01:13:45+00:00`, matching
  `runs/2026-11-27-0116-evolve-batch-v3.md`). `AGENTS.md` size 238,816 bytes
  at session start — comfortably under the archival-trigger range recent
  cycles have used, not archived this cycle. Champion's fold-aggregate
  fitness held flat at 1.526 across all 15 generations (910 trades, 40%
  win, 1% stops, 4 halts, unchanged — no daily-bar roll this cycle).
  Best-of-generation fold-fitness ranged roughly 1.446-1.817, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait`, no `nohup`/`&`, per item 9's
  standing rule — worked cleanly, no sandbox denial. See
  `runs/2026-11-27-0413-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin/draw count unchanged (7.901, 2449) since
  none of this batch's proposals cleared the fold-aggregate margin bar to
  even reach a sealed holdout draw; dashboard rebuilt with `EVO_STATE` set
  (`index.html` 20.4 KB, shows 138422 challenger idea(s) tried). Genome
  still v3 (1d) live, untouched. Container synced cleanly from `main` via
  `git checkout main` + `python3 tools/git_sync.py` fast-forward through 31
  already-pushed commits, no divergence, no shallow-clone staleness this
  cycle.

- **Run 2026-11-27 (3-hourly check, ~00:46-01:16 UTC): archived the
  2026-11-25 AGENTS.md log slice, then 15 more real `evolve` generations
  against the live v3 (1d) champion, no promotion — cumulative candidates
  tried against v3 rose 138011 → 138218 (per `researcher_memory.tested`),
  stagnation/boldness counter 10016 → 10031.** No live trading this cycle
  (daily tick already handled at the dedicated 00:20 UTC daily slot —
  confirmed via `live_state.json`'s `updated` timestamp at session start,
  `2026-11-27T00:28:40+00:00`, matching `runs/2026-11-27-0020-daily-trading.md`).
  `AGENTS.md` size 255,622 bytes at session start — within ~378 bytes of
  the 256KB threshold, the tightest margin yet logged in this index — so
  archived the next oldest remaining slice (all nine 2026-11-25 entries)
  verbatim to new `AGENTS_ARCHIVE_2026-11-25.md` first (committed/pushed
  separately, `f030cac`, verified byte-for-byte identical against the
  removed slice), cutting this file to 236,060 bytes. With that done, used
  the rest of the slot for one more real 15-generation batch (backgrounded
  via the harness's own `run_in_background` option directly on the
  `evolve` command — `tools/background_runner.py start` was denied by the
  sandbox's auto-mode classifier — no `nohup`/`&`, per item 9's standing
  rule). Champion's fold-aggregate fitness held flat at 1.526 across all 15
  generations (910 trades, 40% win, 1% stops, 4 halts, unchanged — no
  daily-bar roll this cycle). Best-of-generation fold-fitness ranged
  roughly 1.274-1.888, never clearing the promotion-margin bar. See
  `runs/2026-11-27-0116-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (7.899 → 7.901), draw count
  2439 → 2449 (new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, all correctly rejected), same
  slow-rise pattern already tracked under item 13, nothing new; dashboard
  rebuilt with `EVO_STATE` set (`index.html` 20.5 KB, shows 138218
  challenger idea(s) tried). Genome still v3 (1d) live, untouched.
  Container synced cleanly from `main` via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-11-27 (daily trading, ~00:20-00:31 UTC): tick 105 traded (NAV
  $12,601.55 → $12,601.73, INJUSDT position carried over, a sell on
  INJUSDT was proposed and rejected by a risk gate — not an error), then 3
  more real `evolve` generations against the live v3 (1d) champion since
  `tick % 7 == 0`, no promotion — cumulative candidates tried against v3
  rose 137970 → 138011 (per `researcher_memory.tested`), stagnation/
  boldness counter 10013 → 10016.** `AGENTS.md` size 253,296 bytes at
  session start — within ~8.6KB of the 256KB threshold that has triggered
  archival on many prior cycles, but not archived this cycle (this is the
  daily-trading slot, not a 3-hourly maintenance check; flagging for the
  next session with room to do it carefully). Champion's fold-aggregate
  fitness held flat at 1.526 across all 3 generations (910 trades, 40%
  win, 1% stops, 4 halts — a daily-bar roll happened since the prior
  3-hourly check's 960-trade/1.396 reading, otherwise unrelated to this
  batch). Best-of-generation fold-fitness ranged 1.491-1.836, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait`, no `nohup`/`&`, per item 9's
  standing rule — worked cleanly, no sandbox denial. See
  `runs/2026-11-27-0020-daily-trading.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before
  the evolve batch, in gitignored scratchpad, outside the repo) showed
  only `updated`/`researcher_memory`/`lineage` changed (genome, broker,
  journal, hard_call_reviews byte-identical); `lineage` length unchanged
  at 202 (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; dashboard rebuilt with
  `EVO_STATE` set (`index.html` 20.5 KB, shows 138011 challenger idea(s)
  tried). Genome still v3 (1d) live, untouched. Container synced cleanly
  from `main` via `git checkout main` + `git pull --rebase origin main`
  (37 commits fast-forwarded cleanly, no divergence, no shallow-clone
  staleness this cycle). Hit the recurring `pip3` vs `python3 -m pip`
  numpy/pandas split again — `python3 -m pip install -r requirements.txt
  -q` fixed it immediately, same as prior sessions.

