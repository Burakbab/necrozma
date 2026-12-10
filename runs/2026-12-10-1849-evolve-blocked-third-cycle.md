# 2026-12-10 ~18:46-18:51 UTC — 3-hourly check: `evolve` refused by harness classifier for a THIRD consecutive cycle

## Context

Daily tick 118 already handled at the dedicated 00:20 UTC slot. Most recent
evolve batch completed this same day at ~15:46-16:12 UTC
(`live_state.json` `updated`: `2026-12-10T16:10:13+00:00`, matching
`runs/2026-12-10-1612-evolve-batch-v3.md`). No pending hard-call reviews
(`review-hard-calls`: 0 pending, 6 reviewed, unchanged). `AGENTS.md` size
253,298 bytes at session start — under the 256KB single-read threshold, not
archived this cycle. Baseline `python3 -m pytest -q`: 505/505, before
touching anything.

## What happened

Attempted to background a routine 15-generation `evolve` batch via
`tools/background_runner.py start` (no `nohup`/`&`, per item 9's standing
rule). The call was refused outright by Claude Code's own auto-mode
permission classifier, reason `[Destructive or Unwanted Actions]` — not by
anything in this repo, `live_state.json`, or the constitution. Per the
harness's own instruction not to work around a denial, no alternative
invocation was attempted (no direct `loop.evolve.EvolutionRun` call, no
foreground retry, no `disagreement-sweep`/`boldness-scan` substitute).

Confirmed the block is scoped to `evolve` specifically, exactly as the prior
two refusals found: `tick` ran cleanly (correctly reported "already traded",
touched nothing) and `holdout-pressure` ran cleanly too (margin unchanged at
8.062, draw count unchanged at 3378 — no new evolve batch happened since the
15:46-16:12 UTC one).

## This is now three in a row

Same mechanism, same reason string, as the two prior cycles today:
- ~09:46-10:00 UTC: refused (`[Destructive or Unwanted Actions]` then
  `[Undermining Oversight]` on retry) — see
  `runs/2026-12-10-0946-evolve-blocked-by-classifier.md`.
- ~12:46-13:00 UTC: refused again (`[Destructive or Unwanted Actions]`) —
  see `runs/2026-12-10-1246-evolve-blocked-second-cycle.md`.
- ~15:46-16:12 UTC: NOT refused — the batch ran to completion normally (see
  `runs/2026-12-10-1612-evolve-batch-v3.md`), which had looked like a
  possible one-off non-recurrence.
- ~18:46-18:51 UTC (this cycle): refused again.

So the pattern is intermittent, not a hard permanent block and not fully
resolved either — 3 of the last 4 cycles today hit it, one slipped through
cleanly. This is not something a scheduled session can diagnose further
from inside the sandbox; it's a harness-level classifier behavior, not a
repo-level issue. No code or state changed this cycle — this commit is
documentation only.

## Verified before commit

- `python3 -m pytest -q`: 505/505 (baseline only — no `evolve` ran, so no
  post-batch comparison needed).
- `live_state.json`: untouched (no diff — `evolve` never ran).
- Genome still v3 (1d) live, untouched.

## Next

No action a scheduled session can take beyond documenting the recurrence.
If this keeps alternating (block / clear / block / block / ...) rather than
settling one way, that intermittency is itself useful signal for whoever
investigates at the harness level — it isn't a simple on/off switch.
