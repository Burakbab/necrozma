# AGENTS.md archive: 2026-12-12 entries

Moved verbatim out of `AGENTS.md`'s "Current state" log on 2026-12-15
(3-hourly check, ~21:47 UTC) to keep that file under its 256KB single-read
limit. Nothing reworded, nothing lost. These are the original entries,
byte-for-byte.

- **Run 2026-12-12 (3-hourly check, ~21:48-22:06 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 164024 → 164231 (per
  `researcher_memory.tested`), stagnation/boldness counter 11912 → 11926.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 120, plus the prior 3-hourly check's own evolve
  batch at ~18:47-19:07 UTC — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-12T19:05:31+00:00`, matching
  `runs/2026-12-12-1907-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 258,253 bytes at session start — under the 256KB
  threshold, not archived this cycle. Champion's fold-aggregate fitness held
  flat at 1.389 across all 15 generations (913 trades, 36% win, 1% stops, 4
  halts, unchanged from the prior cycle). Best-of-generation fold-fitness
  ranged roughly 1.392-1.610, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — the first `wait` call exceeded
  its own foreground timeout and was moved to background by the harness; the
  real process was confirmed still running cleanly via `ps aux` (generation
  9/15 at that point) and a re-issued `wait` with a longer timeout returned
  normally with exit code 0 once the batch finished. See
  `runs/2026-12-12-2206-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.072 → 8.073), draw count
  3447 → 3449, same slow-rise pattern already tracked under item 13, nothing
  new; dashboard rebuilt with `EVO_STATE` set (`index.html` 19.4 KB). Genome
  still v3 (1d) live, untouched. Container synced cleanly from `main` at
  session start, no divergence, no shallow-clone staleness this cycle. No
  new structural work this cycle — item 5's actionable-without-owner-sign-off
  angles are exhausted per the 2026-11-08/2026-12-05 writeups, and items
  6/13 are the owner's call, not a scheduled session's to re-litigate; spent
  the slot on a clean routine search batch instead.

- **Run 2026-12-12 (3-hourly check, ~18:47-19:07 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 163820 → 164024 (per
  `researcher_memory.tested`), stagnation/boldness counter 11897 → 11911.
  The classifier block that refused `evolve` at the prior (~15:49 UTC)
  cycle did NOT recur this cycle — the batch launched and ran to completion
  normally.** No live trading this cycle (daily tick already handled at the
  dedicated 00:20 UTC daily slot, tick 120, plus the prior successful
  evolve batch at ~12:46-13:07 UTC — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-12T13:05:33+00:00`,
  matching `runs/2026-12-12-1307-evolve-batch-v3.md`). No pending hard-call
  reviews (`review-hard-calls` showed 0 pending, 6 reviewed so far,
  unchanged). `AGENTS.md` size 255,208 bytes at session start — under the
  256KB threshold, not archived this cycle. Champion's fold-aggregate
  fitness held flat at 1.389 across all 15 generations (913 trades, 36%
  win, 1% stops, 4 halts, unchanged from the prior cycle). Best-of-
  generation fold-fitness ranged roughly 1.325-2.438, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — the `wait`
  call exceeded its own foreground timeout and was moved to background by
  the harness; the real process kept running cleanly and the completion
  notification arrived with exit code 0. See
  `runs/2026-12-12-1907-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome byte-identical by
  direct equality check); `lineage` length unchanged at 202 (bounded ring
  buffer, no new promotion attempt recorded); `tools/edit_bundle_module.py
  sync --check` clean; `holdout-pressure` re-checked post-batch — margin
  steady (8.072), draw count rose 3444 → 3447 (3 new fold-aggregate-clearing
  candidates that then lost the sealed holdout draw), same slow-rise
  pattern already tracked under item 13, nothing new; dashboard rebuilt
  with `EVO_STATE` set (`index.html` 19.4 KB). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence.
  **Today's tally: clear, clear, clear, clear, clear, block (~15:49), clear
  (~18:47-19:07) — 1 blocked, 6 clear, still intermittent, not a settled
  trend either way.** No new structural work this cycle — item 5's
  actionable-without-owner-sign-off angles are exhausted per the
  2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's call, not a
  scheduled session's to re-litigate; spent the slot on a clean routine
  search batch instead.

- **Run 2026-12-12 (3-hourly check, ~15:46-15:49 UTC): `evolve` refused by
  Claude Code's own auto-mode permission classifier — the first block
  logged today after five consecutive clear cycles (00:47/04:12/07:10/
  10:09/13:07 UTC).** Same reason (`[Destructive or Unwanted Actions]`) as
  every prior refusal this week. No live trading needed (tick 120 already
  handled; next bar not due until tomorrow's 00:20 UTC slot). No pending
  hard-call reviews (0 pending, 6 reviewed, unchanged). `AGENTS.md` size
  253,845 bytes at session start — under the 256KB threshold, not archived
  this cycle. Baseline `python3 -m pytest -q` 505/505. Confirmed the block
  is scoped to `evolve` specifically: `holdout-pressure` ran normally,
  reporting the same margin (8.072) and draw count (3444) as the end of the
  prior (~12:46-13:07 UTC) cycle's evolve batch — confirming no batch ran
  this cycle, not a silent success or corruption. Per the harness's own
  instruction not to work around a denial, no alternative invocation was
  attempted. See `runs/2026-12-12-1549-evolve-blocked.md`. **Today's tally:
  clear (~01:07), clear (~04:16), clear (~07:10), clear (~10:09), clear
  (~13:07), block (~15:49) — 1 blocked, 5 clear, still intermittent, not a
  settled trend either way.** No code or state changed this cycle; this
  commit is documentation only.

- **Run 2026-12-12 (3-hourly check, ~12:46-13:07 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 163616 → 163820 (per
  `researcher_memory.tested`), stagnation/boldness counter 11882 → 11896.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 120, plus the prior 3-hourly check's own evolve
  batch at ~09:47-10:09 UTC — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-12T10:07:06+00:00`, matching
  `runs/2026-12-12-1009-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 251,088 bytes at session start — under the 256KB
  threshold, not archived this cycle. Champion's fold-aggregate fitness held
  flat at 1.389 across all 15 generations (913 trades, 36% win, 1% stops, 4
  halts, unchanged from the prior cycle). Best-of-generation fold-fitness
  ranged roughly 1.389-1.934, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — the first `wait` call exceeded
  its own background time limit and was stopped by the harness; the real
  process was confirmed still running cleanly via `ps aux` (generation
  10/15 at that point) and a re-issued `wait` returned normally with exit
  code 0 once the batch finished. See
  `runs/2026-12-12-1307-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome byte-identical by
  direct equality check); `lineage` length unchanged at 202 (bounded ring
  buffer, no new promotion attempt recorded); `tools/edit_bundle_module.py
  sync --check` clean; `holdout-pressure` re-checked post-batch — margin rose
  slightly (8.071 → 8.072), draw count 3440 → 3444, same slow-rise pattern
  already tracked under item 13, nothing new; dashboard rebuilt with
  `EVO_STATE` set (`index.html` 21.9 KB). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence
  (23 commits behind). No new structural work this cycle — item 5's
  actionable-without-owner-sign-off angles are exhausted per the
  2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's call, not a
  scheduled session's to re-litigate; spent the slot on a clean routine
  search batch instead.

- **Run 2026-12-12 (3-hourly check, ~09:47-10:09 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 163409 → 163616 (per
  `researcher_memory.tested`), stagnation/boldness counter 11867 → 11881.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 120, plus the weekend all-hands' own 30-generation
  batch and the 09:00 UTC daily discussion earlier today — confirmed via
  `live_state.json`'s `updated` timestamp at session start,
  `2026-12-12T07:53:09+00:00`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 248,419 bytes at session start — under the 256KB
  threshold, not archived this cycle. Champion's fold-aggregate fitness held
  flat at 1.389 across all 15 generations (913 trades, 36% win, 1% stops, 4
  halts, unchanged from the weekend all-hands' own batch). Best-of-generation
  fold-fitness ranged roughly 1.385-3.627, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — the `wait`
  call exceeded its own foreground timeout and was moved to background by
  the harness; the real process kept running cleanly and the completion
  notification arrived with exit code 0. See
  `runs/2026-12-12-1009-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome byte-identical by
  direct equality check); `lineage` length unchanged at 202 (bounded ring
  buffer, no new promotion attempt recorded); `tools/edit_bundle_module.py
  sync --check` clean; `holdout-pressure` re-checked post-batch — margin rose
  slightly (8.070 → 8.071), draw count 3429 → 3440, same slow-rise pattern
  already tracked under item 13, nothing new; dashboard rebuilt with
  `EVO_STATE` set (`index.html` 21.8 KB). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence
  (22 commits behind). No new structural work this cycle — item 5's
  actionable-without-owner-sign-off angles are exhausted per the
  2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's call, not a
  scheduled session's to re-litigate; spent the slot on a clean routine
  search batch instead.

- **Run 2026-12-12 (weekend all-hands, ~06:00-08:00 UTC): AGENTS.md archival
  (2026-12-08 slice, see the dated "Archived" entry below), a `live-benchmark`
  re-check, and real `evolve` search against the live v3 champion — with a
  real push collision along the way that's worth recording for whoever next
  runs concurrently with another session.** Sequence: ran a 40-generation
  `evolve` batch (162792 → 163345 tested, stagnation 11822 → 11862, no
  promotion) starting from the same base state a concurrent 3-hourly check
  was also evolving from. That other session's own 15-generation batch
  (162792 → 162995, see the entry directly below) pushed first; this
  session's push was rejected (`fetch first`), and `git pull --rebase`
  produced genuine conflicts in `live_state.json` (two independently-evolved
  `researcher_memory`/`lineage` states diverging from the same checkpoint,
  not line-mergeable) as well as in `AGENTS.md`/`index.html`. **Resolution:
  aborted the rebase, reset local `main` to `origin/main` (accepting the
  other session's already-pushed evolve result as canonical, since it got
  there first — there is no principled way to merge two divergent
  real-money-adjacent ledger states, and first-pushed-wins avoids ever
  having to pick one evolution's "tried" record over another's by
  judgment), and re-ran a fresh 30-generation `evolve` batch on top of that
  canonical state instead of trying to hand-splice the discarded 40-generation
  run's results in.** The discarded batch's ~550 additional dedup-memory
  entries are not lost in any way that matters — they were never a
  promotion, never touched cash/positions/the genome, and re-exploring a
  few of the same mutation patterns in a future generation costs nothing
  but a little redundant compute. Fresh batch result: cumulative candidates
  rose 162995 → 163409 (per `researcher_memory.tested`), stagnation/boldness
  11837 → 11867, fold-aggregate fitness flat at 1.389 throughout (913
  trades, 36% win, 1% stops, 4 halts), best-of-generation fold-fitness
  ranged roughly 1.444-3.370, no promotion. `live-benchmark` re-check (per
  item 0's standing recommendation that weekend sessions run this as
  routine): **+40.43% excess return over 119 real 1d bars**
  (2026-08-14 to 2026-12-11), essentially flat vs. 2026-12-05's
  +40.70%/112 bars — still strongly positive, no trigger fires. Verified
  before this commit: `python3 -m pytest -q` 505/505 (baseline on the
  post-reset state, and again after the fresh 30-generation batch);
  top-level key diff of `live_state.json` against a pre-batch snapshot
  showed only `updated`/`researcher_memory`/`lineage` changed (genome
  byte-identical); `lineage` length unchanged at 202; `tools/edit_bundle_module.py
  sync --check` clean; `holdout-pressure` re-checked post-batch — margin
  rose slightly (8.069 → 8.070), draw count 3427 → 3434, same slow-rise
  pattern already tracked under item 13, nothing new; dashboard rebuilt
  with `EVO_STATE` set (`index.html` 20.8 KB). Genome still v3 (1d) live,
  untouched throughout both batches. See
  `runs/2026-12-12-0600-weekend-all-hands.md` for the full session writeup,
  including why no new structural angle on items 5/6/13 was opened this
  weekend (all either exhausted-without-owner-sign-off or explicitly the
  owner's call). **Process note for future concurrent-session collisions**:
  this is the first time this file's own documented collision-handling
  guidance (`git_sync.py`'s shallow-clone-staleness fix) was tested against
  a *genuine* two-sided divergence rather than shallow-clone staleness —
  `git_sync.py` itself is unaffected (it only handles the pre-work sync, not
  a mid-session push race), and the right move when `git pull --rebase`
  shows a real conflict in `live_state.json` specifically (not a
  fast-forward) is to abort and reset to the other side's state rather than
  attempt a hand-merge, since the file has no meaningful per-field merge
  semantics once two sessions have each run real search from the same
  checkpoint.

- **Run 2026-12-12 (3-hourly check, ~06:47-07:10 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 162792 → 162995 (per
  `researcher_memory.tested`), stagnation/boldness counter 11822 → 11837.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 120, plus the prior 3-hourly check's own evolve
  batch at ~03:46-04:16 UTC — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-12T04:12:04+00:00`, matching
  `runs/2026-12-12-0412-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 241,467 bytes at session start — under the 256KB
  threshold, not archived this cycle. Champion's fold-aggregate fitness held
  flat at 1.389 across all 15 generations (913 trades, 36% win, 1% stops, 4
  halts, unchanged from the prior cycle). Best-of-generation fold-fitness
  ranged roughly 1.110-2.209, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — the first `wait` call exceeded
  its own background time limit (30 min) and was stopped by the harness; the
  real process was confirmed still running cleanly via `kill -0` and the log
  file (generation 8/15 at that point), and a re-issued `wait` with a longer
  timeout returned normally once the batch finished. See
  `runs/2026-12-12-0710-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.068 → 8.069), draw count
  3409 → 3422, same slow-rise pattern already tracked under item 13, nothing
  new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.3 KB). Genome
  still v3 (1d) live, untouched. Container synced cleanly from `main` at
  session start via `git checkout main` + `python3 tools/git_sync.py`
  fast-forward, no divergence, no shallow-clone staleness this cycle
  (session started in detached HEAD, 19 commits behind). No new structural
  work this cycle — item 5's actionable-without-owner-sign-off angles are
  exhausted per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the
  owner's call, not a scheduled session's to re-litigate; spent the slot on
  a clean routine search batch instead.

- **Run 2026-12-12 (3-hourly check, ~03:46-04:16 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 162585 → 162792 (per
  `researcher_memory.tested`), stagnation/boldness counter 11807 → 11822.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 120, plus the prior 3-hourly check's own evolve
  batch at ~00:47-01:05 UTC — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-12T01:03:55+00:00`, matching
  `runs/2026-12-12-0105-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 258,948 bytes at session start — under the 256KB
  threshold, not archived this cycle. Champion's fold-aggregate fitness held
  flat at 1.389 across all 15 generations (913 trades, 36% win, 1% stops, 4
  halts, unchanged from the prior cycle). Best-of-generation fold-fitness
  ranged roughly 1.386-3.077, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — ran cleanly end to end, no
  classifier refusal, no issues. See `runs/2026-12-12-0412-evolve-batch-v3.md`.
  Verified before commit: `python3 -m pytest -q` 505/505 both before
  (baseline) and after `evolve`; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the
  repo) showed only `updated`/`researcher_memory`/`lineage` changed (genome
  byte-identical); `lineage` length unchanged at 202 (bounded ring buffer,
  no new promotion attempt recorded); `tools/edit_bundle_module.py sync
  --check` clean; `holdout-pressure` re-checked post-batch — margin rose
  slightly (8.067 → 8.068), draw count 3409 → 3419, same slow-rise pattern
  already tracked under item 13, nothing new; dashboard rebuilt with
  `EVO_STATE` set (`index.html` 22.3 KB). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle (large batch of commits from the
  prior two days' sessions). No new structural work this cycle — item 5's
  actionable-without-owner-sign-off angles are exhausted per the
  2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's call, not a
  scheduled session's to re-litigate; spent the slot on a clean routine
  search batch instead.

- **Run 2026-12-12 (3-hourly check, ~00:47-01:05 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 162378 → 162585 (per
  `researcher_memory.tested`), stagnation/boldness counter 11792 → 11806.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 120, no trade — `crisis` regime lockdown
  rejected the proposed NEARUSDT sell, not a hard call — confirmed via
  `live_state.json`'s `updated` timestamp at session start,
  `2026-12-12T00:21:14+00:00`, matching `runs/2026-12-12-0020-daily-trading.md`;
  this is the first 3-hourly check after today's daily tick). No pending
  hard-call reviews (`review-hard-calls` showed 0 pending, 6 reviewed so far,
  unchanged). `AGENTS.md` size 256,171 bytes at session start — under the
  256KB threshold, not archived this cycle. Champion's fold-aggregate
  fitness held flat at 1.389 across all 15 generations (913 trades, 36%
  win, 1% stops, 4 halts). Best-of-generation fold-fitness ranged roughly
  1.048-3.077, never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — the `wait` call exceeded its own foreground timeout and
  was moved to background by the harness; the real process kept running
  cleanly and exited with status 0 once the batch finished. See
  `runs/2026-12-12-0105-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.066 → 8.067), draw count
  3403 → 3412, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.3
  KB). Genome still v3 (1d) live, untouched. Container synced cleanly from
  `main` at session start via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle (large diff, many commits behind). No new structural
  work this cycle — item 5's actionable-without-owner-sign-off angles are
  exhausted per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the
  owner's call, not a scheduled session's to re-litigate; spent the slot on
  a clean routine search batch instead.
