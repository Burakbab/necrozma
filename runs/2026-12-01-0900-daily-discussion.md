# Daily discussion — 2026-12-01 ~09:04 UTC

Scheduled daily check-in, separate from the 00:20 UTC daily trading run and
the 3-hourly evolve-batch checks. Read `AGENTS.md` ("Current state", "Owner
decisions pending", "Next steps") and skimmed the last several `runs/*.md`
entries (back through yesterday's weekend-all-hands-adjacent batches) before
writing this.

## State at session start

- `live_state.json`: genome v3 (1d) live, `updated` 2026-12-01T07:16:42Z,
  matching `runs/2026-12-01-0720-evolve-batch-v3.md` (the prior 3-hourly
  check's own evolve batch — no live trading since; the daily tick was
  already handled at 00:20 UTC).
- `researcher_memory.tested` = 145,883 cumulative candidates against v3;
  stagnation/boldness counter = 10,591.
- `hard_call_reviews`: 6 recorded, unchanged for weeks (last `review-hard-calls`
  checks have consistently shown 0 pending).
- Constitution verified `726dfa4bac85891a`, unchanged.
- `lineage`: 202 entries (bounded ring buffer, no new promotion attempt
  recorded).
- `AGENTS.md` size: 244,794 bytes — below the range recent 3-hourly sessions
  have used to trigger an archival rotation (they've generally acted in the
  ~251-258KB band). Not archived here.
- Container synced cleanly from `main` at session start via `git checkout
  main` + `python3 tools/git_sync.py` fast-forward (4 commits, all from
  today's earlier evolve batches and daily tick) — no divergence, no
  shallow-clone staleness this cycle.

## Open items — nothing new to raise

Checked every numbered item under "Next steps" and the "Owner decisions
pending" section against what's actually changed since yesterday's identical
check. Nothing crosses into "needs an owner decision today":

- **Item 2 (4h-bar shadow evolution)** — resolved/parked 2026-09-08. No new
  evidence since; redirect target is item 4, not revisited.
- **Item 5 (short selling)** — the 2026-11-08 write-up (three confirmation
  dimensions tried, all showing the same non-dominance/doesn't-survive-OOS
  shape) still stands as the latest evidence and still recommends against
  further sweeps inside the same signal family without a genuinely new kind
  of input. Nothing new tried since. Still owner-gated for the actual
  open-a-short wiring decision; no fresh evidence changes that gate today.
- **Item 6 (equities/FX)** — still blocked on a human picking a real data
  source (Alpaca vs. a free mirror). Unchanged, nothing to add.
- **Item 13 (`HOLDOUT_SIGMA` calibration)** — last re-checked 2026-11-22 at
  5x the original stagnation level; sealed-holdout clears stayed 0/0/0 across
  all three `boldness-scan` runs to date. Still the owner's risk-appetite
  call; no new angle to add.
- Items 3, 7, 8, 9, 10, 11, 12 remain closed/resolved with no open follow-up.

The v3-drawdown disclosure (under "Owner decisions pending") remains live on
the public dashboard per the 2026-09-08 decision; not re-litigated.

## What's actually happening day to day

Champion v3 continues to hold against real, unconstrained `evolve` search —
145,883 cumulative candidates tried, zero promotions since 2026-08-16.
Fold-aggregate fitness has held flat (1.513 as of the most recent batch) for
several consecutive 3-hourly cycles; `holdout-pressure`'s margin is rising
only slowly (per the already-tracked item 13 pattern). This is consistent
with item 13's own standing diagnosis: the bottleneck reads as "search hasn't
found a genuinely better genome yet," not a mechanical gate problem. Nothing
in the last 24 hours of 3-hourly batches changes that picture.

## Conclusion

No owner decision needed today. Routine continues: 3-hourly evolve batches
against v3, daily tick, periodic `AGENTS.md` archival as needed.
