# Weekend all-hands — 2026-12-12 ~06:00-08:00 UTC

## Context

Container started in detached HEAD; `git checkout main` + `python3
tools/git_sync.py` fast-forwarded cleanly to `035d627` at the start of this
run, no divergence, no shallow-clone staleness. `python3 -m pip install -r
requirements.txt -q` as usual.

Read `AGENTS.md` in full and skimmed the last ~2 weeks of `runs/` notes. The
weekday pattern is unambiguous: 15-generation `evolve` batches every 3
hours, fold-aggregate fitness flat at 1.389 for several cycles, stagnation
counter past 11,800, no promotion. Item 5 (short selling) has an exhausted
in-family search history (every confirmation-dimension variant tried —
regime-conditional, combined, asymmetric, dual-trend, breadth-trend,
vol-expansion, dual-breadth-trend — shows the same shape: an apparent
in-sample edge that doesn't reliably survive an out-of-sample tiling), and
the one named "different kind of input" alternative (a real measured
crypto funding/borrow rate) was found geo-blocked as of 2026-12-05. Items 6
(equities/FX data source) and 13 (holdout-sigma decay) are both explicitly
the owner's call. Given that, this session's plan was: clear the overdue
AGENTS.md housekeeping, run the routine `live-benchmark` check the owner's
item 0 recommends for weekend sessions, and spend the weekend's larger time
budget going deeper on the live real search (a longer `evolve` batch than
the weekday 15-generation cadence) rather than opening an already-exhausted
or owner-gated angle.

## What happened — including a real push collision

**1. AGENTS.md housekeeping.** File was 261,535 bytes at session start,
close to the 256KB single-read threshold. Archived the oldest remaining
chronological slice (all 2026-12-08 entries, 306 lines) verbatim to new
`AGENTS_ARCHIVE_2026-12-08.md`, verified via exact line-range diff.
Committed and pushed separately (`035d627`), ahead of the rest of this
session's work, since it was independently complete.

**2. First `evolve` batch, then a genuine collision.** Snapshotted
`live_state.json`, ran a 40-generation `evolve` batch
(`tools/background_runner.py`, no `nohup`/`&`), verified it cleanly
(pytest 505/505 before/after, top-level key diff showed only the expected
fields changed, genome byte-identical, `edit_bundle_module.py sync --check`
clean, `holdout-pressure`/dashboard re-checked), wrote the
AGENTS.md/run-note updates, committed, and tried to push. The push was
rejected (`fetch first`) — a concurrent 3-hourly check session had evolved
from the *same* starting checkpoint (`researcher_memory.tested` = 162792)
and pushed its own 15-generation result first. `git pull --rebase`
produced real conflicts in `live_state.json`, `AGENTS.md`, and `index.html`
— not the shallow-clone-staleness pattern `tools/git_sync.py` exists to fix
(that's a one-sided "local has nothing of its own" case), but a genuine
two-sided divergence: two sessions had each run real search from the same
base and produced different, equally valid, mutually incompatible
`researcher_memory`/`lineage` states.

**Resolution**: aborted the rebase rather than attempt a hand-merge of a
429,000-line JSON diff with no meaningful per-field merge semantics once
two independent evolutionary continuations exist from the same checkpoint.
Reset local `main` to `origin/main`, accepting the other session's
already-pushed result as canonical (first-pushed-wins — there is no
principled basis for preferring one session's "tried" record over the
other's, and the other session's was already live). This discarded this
session's own 40-generation batch's `live_state.json` changes. Nothing of
real value was lost: no promotion happened in either batch, nothing
touched cash/positions/the genome, and the ~550 dedup-memory entries from
the discarded batch cost nothing to re-explore later if the same mutation
patterns come up again.

**3. A fresh `evolve` batch on the canonical state.** Rather than stop
there, re-snapshotted the now-canonical `live_state.json` and ran a fresh
30-generation batch on top of it, so the session still delivers real
additional search depth despite the collision. Result: cumulative
candidates tried against v3 rose 162,995 → 163,409, stagnation/boldness
counter 11,837 → 11,867. Fold-aggregate fitness held flat at 1.389
throughout (913 trades, 36% win, 1% stops, 4 halts — identical to every
cycle today). Best-of-generation fold-fitness ranged roughly 1.444-3.370,
never clearing the promotion-margin bar. Backgrounded correctly via
`tools/background_runner.py`; the `wait` call hit the harness's own
30-minute background limit once and was stopped, but the real detached
process was confirmed alive via `kill -0` and the log file (generation
27/30 at that point), and a re-issued `wait` returned exit code 0 normally
once the full run finished (~5 minutes real time for this smaller batch).

**4. `live-benchmark` re-check.** Per item 0's standing recommendation for
weekend sessions: **+40.43% excess return over 119 real 1d bars**
(2026-08-14 to 2026-12-11, live account +24.87% vs. buy-and-hold -15.56%).
Essentially flat versus 2026-12-05's +40.70%/112 bars, still clearly above
2026-11-21's +28.20%/98 bars — the strengthening trend documented under
item 0 continues, no trigger fires, no decision point reached.

## Verification before this commit

- `python3 -m pytest -q`: 505/505, run as a fresh baseline immediately
  after the reset to `origin/main`, and again after the 30-generation
  batch.
- Top-level key diff of `live_state.json` against a pre-batch snapshot
  (post-reset, gitignored scratchpad, outside the repo): only
  `updated`/`researcher_memory`/`lineage` changed; `genome` byte-identical;
  `lineage` length unchanged at 202 (bounded ring buffer, no new promotion
  attempt recorded, consistent with "champion held" at every generation).
- `tools/edit_bundle_module.py sync --check`: clean.
- `holdout-pressure` re-checked post-batch: margin 8.069 → 8.070, draw
  count 3427 → 3434 — same slow-rise pattern item 13 already tracks,
  nothing new.
- Dashboard rebuilt with `EVO_STATE` set: `index.html` 20.8 KB.
- Genome still v3 (1d) live, untouched throughout both batches (the
  discarded one and the kept one).

## Why not something else structurally

Every actionable-without-owner-sign-off angle on item 5 (short selling) has
already been tried and out-of-sample-checked across seven sessions
(2026-09-26 through 2026-11-08): every variant shows an apparent in-sample
edge at some parameter value that doesn't reliably survive a tiling it
wasn't tuned on, and none has ever profited in a real severe crash. The
2026-12-05 session closed off the one concretely-named next step (a real
measured funding/borrow rate) as unreachable from this environment
(`fapi.binance.com` returns HTTP 451). Opening an eighth variant in the
same family would very likely add an eighth data point to an already-clear
pattern, not move the question forward — the 2026-11-08 writeup's own
recommendation said as much. Items 6 and 13 are both repeatedly flagged as
the owner's call, with no named trigger having fired for either. Given
that, this session's judgment was that real progress this weekend meant
going deeper on the live search itself and clearing the overdue
housekeeping, rather than manufacturing a new diagnostic whose likely
answer is already known — and, once the collision happened, recovering
cleanly and still delivering a genuine second batch rather than either
forcing a risky hand-merge or giving up on the session's search goal
entirely.

## Next steps for whoever picks this up

Nothing new is queued beyond what AGENTS.md's "Next steps" already lists.
The live search has now tried over 163,000 candidates against an
undefeated v3 and found nothing that clears the fold-aggregate-plus-
sealed-holdout bar in over 11,800 consecutive generations of stagnation.
Per item 13's own design pass, this isn't on its own evidence of a
mis-calibrated gate — the margin's growth is modest on any realistic
horizon, and even the (explicitly rejected) full periodic reset only gets
the ratio down to ~2.15x, not to parity — so the honest read is that search
hasn't found a genuinely better genome yet, not that the bookkeeping is
unreasonable.

**Process note for future sessions**: this is the first time two sessions
actually collided mid-evolve on the same `live_state.json` checkpoint
(rather than the shallow-clone staleness `tools/git_sync.py` already
handles). If it happens again: `git pull --rebase` showing a real conflict
in `live_state.json` itself (not a clean fast-forward) means two
independent real evolutions have diverged from the same base — abort the
rebase, reset to whichever side already pushed (first-pushed-wins; there
is no principled per-field merge for this file once that's happened), and
re-run your own batch fresh on top of the canonical state rather than
attempting to hand-merge the JSON or forcing your own version through.
Nothing of real value is lost by discarding an un-promoted batch's
dedup-memory additions — no promotion, no trade, no genome change ever
happens inside an `evolve` call that doesn't find a winner, so the only
cost is some redundant future re-exploration of already-tried mutations.
