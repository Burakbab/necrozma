# Weekend all-hands, 2026-11-29 ~06:00-07:56 UTC

## Context

Repo synced cleanly from `main` via `git checkout main` + `python3
tools/git_sync.py` fast-forward through the 50 commits the prior session
had already pushed — no divergence, no shallow-clone staleness. `pip3
install -r requirements.txt` hit the now-familiar `pip3` vs `python3 -m pip`
numpy/pandas split; `python3 -m pip install -r requirements.txt -q` fixed
it immediately, same as every recent session.

Baseline health check before touching anything: `python3 -m pytest -q`
505/505; `summary` shows the live account at NAV $12,602.25 (+26.02% total
return, Sharpe 1.95, Sortino 2.84, maxDD -21.6%, 90 trades, not halted);
`review-hard-calls` reports 0 pending (6 reviewed total, unchanged);
`AGENTS.md` size 242,587 bytes at session start — comfortably under the
archival-trigger range recent rotations have used (typically ~250-258KB),
so no archival pass this cycle. `live_state.json` is 11.2MB, growing slowly
since the 2026-09-16 hash-identity fix (item 12) brought it down from
57.2MB to 7.2MB — still well-behaved, no action needed.

## What was reviewed before deciding what to work on

Walked every open "Next steps" item in `AGENTS.md` first, per the run
protocol:

- **Item 2** (4h-bar shadow evolution): resolved/parked by the owner
  2026-09-08 — redirect effort to item 4, not available as a redirect
  target itself any more.
- **Item 4** (LLM-backed consults, hard-call review): infrastructure is
  done and working; `review-hard-calls` shows 0 pending, nothing to do.
- **Item 5** (short selling): the 2026-11-08 write-up's own recommendation
  is explicit — three structurally different confirmation dimensions
  (temporal, cross-sectional, volatility-expansion) plus two regime-based
  combinations have all shown the same shape (an apparent in-sample
  sweet spot that fails or only partially survives out-of-sample
  validation, and none has ever profited in a real severe crash out of
  sample). Further sweeps inside the same signal family, on the same daily
  OHLCV data, are explicitly flagged as unlikely to be the highest-value
  use of a session's time without a genuinely new kind of input this repo
  has no way to source (measured borrow rate, on-chain data — no
  credentials mechanism by design). Not picked up this session; nothing
  changed since 2026-11-08 to revisit that read.
- **Item 6** (equities/FX): blocked on a human choosing a real data source
  (Alpaca vs. a free historical mirror) — no code has a reason to exist
  yet. Still open, still needs the owner, not something a scheduled
  session can resolve on its own.
- **Item 13** (`HOLDOUT_SIGMA` calibration): re-checked most recently
  2026-11-22 at `stagnation=9443` — sealed-holdout clears stayed 0/20 for
  both boldness arms, same as every prior check at every prior stagnation
  level (1801, 1821, 9443). Still the owner's risk-appetite call, not a
  scheduled session's decision; no new evidence to add this cycle beyond
  what's already recorded.

With every structural item either owner-gated, parked, or genuinely
exhausted of untried angles inside its current data constraints, this
session's highest-value use of the bigger weekend time budget was the
standing core task: push the real search further against the live v3
champion, at a scale bigger than a single 3-hourly check's usual 15
generations (consistent with the 2026-11-28 weekend all-hands' own choice
of a 40-generation batch for the same reason).

## What was done

**60 real `evolve` generations against the live v3 (1d) champion — no
promotion.** Cumulative candidates tried against v3 rose 142,056 → 142,882
(per `researcher_memory.tested`), stagnation/boldness counter 10,311 →
10,371. Champion's fold-aggregate fitness held completely flat at 0.817
across all 60 generations (946 trades, 36% win, 1% stops, 4 halts — same
real 4-year-ending-today window the last several cycles have reported,
consistent with the standing `fold-date-sensitivity` finding that this
number is as-of-date-dependent, not a regression). Best-of-generation
fold-fitness ranged roughly 0.791-2.698 across the 60 generations, several
individual proposals clearing the fold-aggregate bar on their own search
data but every one still losing on the sealed holdout once checked (see
`holdout-pressure` below) — never once clearing the full promotion bar.

Backgrounded via the harness's own `run_in_background` option directly on
the `evolve 60` command, no `nohup`/`&`, per item 9's standing rule — ran
cleanly for its full ~105 minutes (06:08-07:53 UTC), no detachment issues,
single mechanism throughout.

## Verification before commit

- `python3 -m pytest -q`: 505/505 both before (baseline, at session start)
  and after the batch.
- Top-level key diff of `live_state.json` (snapshotted before the batch,
  in gitignored scratchpad, outside the repo): only `updated` /
  `researcher_memory` / `lineage` changed. `genome`, `broker`, `journal`,
  `hard_call_reviews` byte-identical — direct dict comparison, not just a
  visual diff.
- `lineage` length unchanged at 202 (bounded ring buffer) — no new
  promotion attempt recorded.
- `tools/edit_bundle_module.py sync --check`: clean, bundle already
  matches real files.
- `holdout-pressure` re-checked post-batch: margin rose slightly (7.918 →
  7.931 at session end vs. the prior cycle's close), draw count rose
  2534 → 2599 — 65 new sealed-holdout draws from this batch's
  fold-aggregate-gate-clearing candidates, every one correctly rejected on
  the holdout. Same slow-rise pattern already tracked under item 13;
  nothing new.
- Dashboard rebuilt with `EVO_STATE` set (`index.html` 19.3 KB, shows
  142,882 challenger idea(s) tried).

Genome still v3 (1d) live, untouched throughout. No code changes this
session — a pure search cycle, same as most recent 3-hourly checks, just
at 4x their usual generation count given the weekend's bigger time
budget.

## Reading

Nothing here changes the picture item 13's 2026-10-10/11-22 analysis
already settled: the reason nothing clears the gate at 142,882 cumulative
candidates and a required holdout margin of ~7.93 reads as "search hasn't
found a genuinely much-better genome yet" rather than "the gate's
bookkeeping is unreasonable" — a 4x-larger batch than the usual 3-hourly
check's own 15 generations found the same flat 0.817 fitness and the same
pattern of individual fold-aggregate winners losing on the holdout draw,
not a different one. Doubling down on blind-search volume alone, without
a structurally new proposal mechanism or a new kind of input, looks to be
running into the same ceiling items 5 and 13 have already documented for
their own respective questions. No action item follows from this beyond
what's already on record: keep searching (it costs nothing and the
champion is in no danger), and the honest state of play — an undefeated
champion, a very large tested-candidate count, and a still-unmet
full-gate clearance — is unchanged from before this session.
