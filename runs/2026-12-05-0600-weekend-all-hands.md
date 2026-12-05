# Weekend all-hands — 2026-12-05 ~06:00-07:08 UTC

## Scope decision

This weekend's "deep focus, fewer bigger things" slot had less headroom than most:
every structural item in `AGENTS.md`'s "Next steps" list is currently either
closed, parked pending a real new data source, or explicitly waiting on the
owner's risk-appetite call:

- Item 5 (short selling / short-timing signal search) — the 2026-11-08 writeup's
  own conclusion is that further search *inside the same family* (another
  price-only confirmation dimension, swept and OOS-checked the same way as
  dual-trend/breadth-trend/vol-expansion/dual-breadth-trend) is hitting a real
  ceiling and is "unlikely to be the highest-value use of a future session's
  time." It explicitly calls for "a different kind of input" instead — a
  genuinely measured crypto borrow rate, on-chain or order-book data — not
  another scalar-threshold sweep on the same daily OHLCV.
- Item 6 (equities/FX) — still blocked on a human picking a real data source
  (Alpaca vs. a free historical mirror); no code has a reason to exist yet.
- Item 13 (HOLDOUT_SIGMA calibration) — fully quantified in the 2026-10-10
  design pass; explicitly the owner's risk-appetite call, not something more
  diagnostics should re-litigate. Re-checked 2026-11-22 at 5x the stagnation
  level with the same 0/20 sealed-holdout-clear result; nothing new to add.

**Tried anyway, briefly**: item 5's own "different kind of input" suggestion —
a real, measured Binance funding rate instead of the modelled constant
`borrow_bps_per_bar` every result in that item's history has used — was worth
a five-minute check before falling back to routine work. `fapi.binance.com`
(Binance futures, where funding rates live) is geo-restricted from this
environment: direct `curl` returns HTTP 451 with Binance's own "restricted
location" message, not a proxy block. So that path is closed here too, same
as every other open item — confirmed, not assumed, and worth recording so a
future session doesn't re-spend time on the same dead end. (`data-api.
binance.vision`, the public *spot kline* mirror this repo already uses for
everything else, is unaffected and still reachable — only the futures/funding
endpoint is blocked.)

With no actionable structural work available without owner input, this
session's budget went to the literal first option STEP 3 offers: a real,
bigger-than-usual `evolve` batch, run and verified properly rather than a
pile of half-checked ideas.

## What ran

`python3 evotrader_bundle.py evolve 40` against the live v3 (1d) champion —
roughly 2.5x a typical 3-hourly check's 15-generation batch, using the extra
weekend time budget for one bigger, properly-verified run instead of several
smaller ones. Backgrounded via `tools/background_runner.py start`/`wait`
(no `nohup`/`&`), per item 9's standing rule. The first `wait` call hit its
own tool-level 30-minute background timeout and was stopped while the real
evolve process kept running detached underneath it (confirmed alive via
`kill -0` on the real PID, log still advancing past generation 27/40); a
second `wait` call picked it back up and returned the real exit code once
the process finished on its own. Total wall time for the 40 generations was
a little under an hour.

**Result: no promotion.** Champion's fold-aggregate fitness held flat at
1.099 across all 40 generations (952 trades, 38% win, 1% stops, 3 halts,
unchanged throughout). Cumulative candidates tried against v3 rose
152103 → 152650 (per `researcher_memory.tested`), stagnation/boldness
counter 11044 → 11084. Best-of-generation fold-fitness ranged roughly
1.099-2.990 across the 40 generations, never clearing the promotion-margin
bar — consistent with every batch logged this week, and with item 13's own
finding that the sealed-holdout margin (not weak search) is the dominant
force keeping v3 in place.

## Verification

- `python3 -m pytest -q`: 505/505 both before (baseline, confirmed clean at
  session start) and after the batch.
- Top-level key diff of `live_state.json` (snapshotted before the batch, in
  the gitignored scratchpad, outside the repo): only `updated` /
  `researcher_memory` / `lineage` changed. `genome`, `broker`, `journal`,
  `hard_call_reviews` all byte-identical before/after — direct dict equality
  check, not just a visual diff. `lineage` length unchanged at 202 (bounded
  ring buffer, no new promotion attempt recorded).
- `tools/edit_bundle_module.py sync --check`: clean, bundle matches the real
  files.
- `holdout-pressure` re-checked post-batch: margin rose slightly (7.989 →
  7.995), draw count 2915 → 2949 (34 new sealed-holdout draws from this
  batch's fold-aggregate-gate-clearing candidates, all correctly rejected) —
  same slow-rise pattern item 13 already tracks, nothing new.
- `live-benchmark` (recommended as routine for weekend sessions by the
  2026-11-21 all-hands, last checked 2026-11-21 at +28.20% excess): now
  **+40.70% excess return** over 112 real 1d bars (live account +25.03% vs.
  equal-weight buy-and-hold −15.68%), continuing to strengthen rather than
  reverse. Descriptive only — does not feed any gate — but worth recording
  since it's the number item 0's "Trigger 1" (persistent negative excess)
  depends on, and it remains firmly, growingly positive. No decision point
  reached.
- `review-hard-calls`: 0 pending, 6 reviewed so far — unchanged.
- Dashboard rebuilt with `EVO_STATE` set (`index.html` 20.7 KB, shows 152650
  challenger idea(s) tried, genome v3 correctly reflected).

Genome still v3 (1d) live, untouched throughout. No constitution change, no
`AMENDMENTS.md` row needed. `AGENTS.md` size at session start was 242,422
bytes — below the range recent rotations have used to trigger archival, so
no archival pass this cycle.

## Push collision with a concurrent 3-hourly check

By the time this session's batch finished and was ready to commit, a
concurrent 3-hourly check had already pushed its own independent
15-generation `evolve` batch, started from the exact same base state
(`tested`=152103) this session started from. Real collision, not a
force-push or rewritten history — `git push` was rejected, `git fetch`
confirmed `origin/main` had moved to a new commit with its own legitimate
evolve batch. `git pull --rebase` hit a genuine content conflict in
`AGENTS.md`, `index.html`, and `live_state.json` (both branches extended
`researcher_memory`/`lineage` independently from the same starting point).

Resolution: rather than hand-splice the two independently-run deltas into
`researcher_memory.tested` (straightforward, just a dedup set) and
`lineage` (a bounded 202-entry ring buffer of per-generation summaries that
several diagnostics — `succession-audit`, `fold-dd-blindspot
--also-version`, the dashboard's generation count — depend on having a
coherent chronological order), this session kept the already-pushed
3-hourly check's `live_state.json` as authoritative for the merge and did
not try to merge this session's own 547 additional tried-candidate records
into it. `AGENTS.md` was merged by hand (both batches' "Current state"
entries kept, in order), `index.html` was rebuilt fresh from the final
merged `live_state.json` rather than conflict-resolved by hand.

Net effect: this session's own 40-generation batch was real, fully run,
and fully verified against its own starting state (everything in the
"What ran"/"Verification" sections above is accurate as a description of
that local run) — but the permanent, pushed record of `researcher_memory`
going forward is the 3-hourly check's smaller batch (152103 → 152312,
stagnation → 11058), not this session's (→ 152650, stagnation → 11084).
No harm done: neither batch promoted, and `genome`/`broker`/`journal` were
byte-identical in both branches the whole time — the only thing not
carried forward is some redundant search bookkeeping. Flagging this
resolution explicitly rather than silently, since it's a reasonable
precedent for the next time two scheduled sessions collide on a live
`evolve` push: prefer keeping the already-pushed state authoritative over
hand-editing the bounded `lineage` ring buffer, unless a future session has
a concrete reason the lost bookkeeping actually matters.

## Reading

Nothing here moves the needle on the standing question (does a genome exist
that actually clears the fully-corrected gate) — forty more generations at
the same flat fitness is exactly the outcome item 13's analysis predicts
when the bottleneck is the cumulative holdout margin, not the search's own
quality. The one genuinely new thing attempted this session (checking
whether a real funding-rate data source had quietly become reachable) came
back negative, cleanly — that's still useful to know, since it closes off
a possible shortcut for item 5 without anyone needing to try it again.
Everything else this session did was verification-heavy routine: confirm
the account's live track record keeps looking healthy (`live-benchmark`),
confirm the search engine itself is still working correctly (tests, bundle
sync, state-diff), and bank one more properly-sized batch of search against
the champion.
