# Daily discussion — 2026-12-05 ~09:00 UTC

Routine check-in. Read `AGENTS.md` ("Current state", "Owner decisions
pending", item list) and the last ~10 files under `runs/` (through the
2026-12-05 ~07:04 UTC evolve batch and the 2026-12-05 ~06:00 UTC weekend
all-hands). Repo synced cleanly via `git checkout main` + `python3
tools/git_sync.py` (fast-forward, no divergence).

## What's happened since the last daily discussion (2026-12-04, 09:00 UTC)

- Routine 3-hourly `evolve` batches all day (12-04 and 12-05), none
  promoted — champion v3's fold-aggregate fitness has been flat for
  multiple consecutive batches (1.023, then 1.099 as of the latest),
  cumulative candidates tried against v3 now at 152,312, stagnation
  counter 11,058. `holdout-pressure` margin keeps creeping up slowly
  (now ~7.99), same slow-rise pattern item 13 already tracks.
- Weekend all-hands (2026-12-05 ~06:00-07:08 UTC): a 40-generation batch
  overlapping with a concurrent 3-hourly check's own batch — a genuine,
  harmless push collision (two sessions evolving the same unbeaten
  champion concurrently), resolved by keeping the already-pushed
  3-hourly check's `live_state.json` as authoritative rather than
  hand-splicing two divergent deltas into the bounded `lineage` ring
  buffer. No data loss of consequence (neither batch promoted, genome/
  broker/journal identical in both). Also ran `live-benchmark`:
  +40.70% excess return over 112 real 1d bars, continuing to strengthen
  from 2026-11-21's +28.20% — descriptive only, no decision point
  reached (item 0, already closed).
- Checked whether a real measured Binance funding rate could replace
  item 5's modelled borrow-cost constant: `fapi.binance.com` returns
  HTTP 451 (Binance's own geo-restriction) from this environment —
  confirmed closed, not just untried. Narrows item 5's "different kind
  of input" option to on-chain/order-book data or accepting that daily
  OHLCV alone may not contain a reliably-OOS short-timing signal for
  this universe.
- No pending hard-call reviews. No constitution violations. No new
  promotion.

## Does anything need the owner's attention?

No. Everything that surfaced this week is either routine (flat-fitness
evolve batches, a harmless concurrent-push collision, a closed-off data
source) or already recorded as an open item awaiting a decision that
isn't new:

- **Item 6 (equities/FX)** still just needs a human to pick a real data
  source (Alpaca vs. a free historical mirror) — unchanged, no new
  information this week.
- **Item 13 (`HOLDOUT_SIGMA`'s never-resetting cumulative correction)**
  still needs the owner's risk-appetite call — re-checked 2026-11-22 at
  5x the original stagnation level with the same diagnosis (search
  hasn't found a genuinely better genome, not a bookkeeping problem);
  nothing new since then to reopen the question.
- **Item 5 (short selling)** continues to accumulate real, honest
  negative/non-dominant results session after session — this week's
  addition (funding rate unreachable) is informational, not a decision
  point, and the item's own standing recommendation (de-prioritize
  further parameter sweeps on daily OHLCV alone) is unchanged.

Nothing here rises to a real-money gate, a risk-appetite call, or a
priority reordering that the system can't make for itself. Business as
usual.
