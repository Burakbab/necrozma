# 3-hourly check, 2026-12-13 ~12:46-12:50 UTC: `evolve` refused by the harness classifier

## Summary

Routine 3-hourly check. `evolve 15` against the live v3 (1d) champion was
refused by Claude Code's own auto-mode permission classifier
(`[Destructive or Unwanted Actions]`) before the process ever started —
same intermittent block this file's AGENTS.md "Current state" log has
recorded repeatedly over the last several days (e.g. 2026-12-12 ~15:49 UTC,
2026-12-11 ~18:47 and ~12:47 UTC, 2026-12-10 three times). No live state
changed.

## What happened

1. Session start: `git checkout main` + `python3 tools/git_sync.py` fast-forwarded
   cleanly, 7 commits behind, no divergence.
2. `python3 -m pip install -r requirements.txt -q` — clean.
3. `review-hard-calls`: 0 pending, 6 reviewed — unchanged.
4. `summary`: ran normally, no trade needed (daily tick 121 already handled
   at 00:20 UTC; next bar not due until tomorrow's slot).
5. Baseline `python3 -m pytest -q`: **505/505 passed**.
6. Snapshotted `live_state.json` to scratchpad before attempting the batch.
7. `tools/background_runner.py start -- python3 evotrader_bundle.py evolve 15`
   was **refused by the harness's own permission classifier**, reason
   `[Destructive or Unwanted Actions]`, before any child process launched.
8. Per the harness's own instruction not to work around a denial, no
   alternative invocation was attempted (no retry, no direct
   `loop.evolve.EvolutionRun` call, no different wrapper).
9. Confirmed the block is scoped to `evolve` specifically and nothing else
   is broken: `holdout-pressure` ran normally afterward (margin 8.080, draw
   count 3503 — consistent with the state already reached by the prior
   (~09:47-10:09 UTC) cycle's successful evolve batch, not a new change).

## Reading

Same intermittent pattern already tracked in AGENTS.md's "Current state"
log and item 9's history — not a settled "broken" or "fixed" state, just
another data point. No code or state changed this cycle; this commit is
documentation only.
