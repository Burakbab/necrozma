# Agent operating context

This is the working memory for the scheduled agents that run this repo
unattended. It replaces the old `docs/` folder, which is now local-only and not
in version control — **do not expect `docs/` to exist in a fresh clone.**

If you are a scheduled run: read this file first, do the work, then update the
**Current state** and **Next steps** sections here before you commit. This file
is how you talk to the next run. Nothing else persists except `live_state.json`.

---

## Run protocol

Every scheduled run, in order:

1. **Git identity** (local config, never global):
   ```
   git config user.name "Burk"
   git config user.email "81077487+Burakbab@users.noreply.github.com"
   ```
   Use the noreply address. Never commit a personal email address — not in
   commit metadata, not in file contents. This is a standing rule.

   **Never** add a `Co-Authored-By` trailer or any AI-identity signature to a
   commit. Also a standing rule, not optional.

2. **Get onto the branch, then pull.** The cloud clone starts in **detached
   HEAD**, so a bare `git pull` fails with "You are not currently on a branch":
   ```
   git checkout main
   git pull --rebase origin main
   ```
   Several routines share this repo and collide otherwise. If that reports
   local `main` and `origin/main` as diverged (sometimes phrased as "no common
   ancestor"), **this is almost always the cloud clone's shallow fetch (a
   fixed commit depth), not a real force-push** — six-plus independent
   sessions between 2026-09-02 and 2026-09-03 (~19:00, ~21:47, ~00:46,
   ~03:46, the 09:00 UTC daily discussion, and the 21:46 UTC 3-hourly check)
   all hit this and traced it to shallow-clone staleness, not rewritten
   history. `tools/git_sync.py` (added 2026-09-03, tested:
   `tests/test_git_sync.py`, 7 tests against real local git repos) now runs
   the fix for you:
   ```
   python3 tools/git_sync.py
   ```
   It unshallows if needed, checks for a real merge-base, and fast-forwards
   if one exists (nothing discarded, nothing lost) — only falling back to
   `git reset --hard origin/main` if the fetch still shows a genuine rewrite
   (no merge-base at all even with full history), and refusing to do even
   that if the working tree is dirty (prints a message instead of clobbering
   uncommitted work). The equivalent by hand:
   ```
   git fetch --unshallow origin   # or: git fetch --depth=200 origin main
   git merge-base main origin/main
   ```
   If a merge-base is found (it always has been so far), local `main` has no
   commits of its own — `git merge --ff-only origin/main` applies cleanly,
   nothing discarded, nothing lost. Only fall back to `git reset --hard
   origin/main` if the unshallowed fetch still shows a genuine rewrite (no
   merge-base at all even with full history) — `origin/main` is authoritative
   in that case. Never force-push.

3. **`python3 -m pip install -r requirements.txt -q`** — the cloud sandbox
   starts bare with no numpy/pandas. Use `python3 -m pip`, not plain `pip3`:
   `pip3 install ...` has silently failed to make numpy importable across
   many sessions (recurring friction point flagged again 2026-11-30 20:30
   UTC daily evaluation — see that run note), while `python3 -m pip` has
   fixed it immediately every single time it's been tried as the
   workaround. This step's wording was changed to the working form directly
   so future sessions don't have to rediscover the fix.

4. **Do the work** (see the per-routine task, and Next steps below).

5. **Rebuild the dashboard** if state changed:
   ```
   EVO_STATE="$(pwd)/live_state.json" python3 evotrader_dashboard.py
   ```
   This writes `index.html` at the repo root, which GitHub Pages serves as the
   public site. It is written for a general audience, not for us — plain
   language, jargon explained, caveats included. Keep it that way: if you add a
   panel, add the one-line explanation and any glossary entry alongside it.

6. **Write a run note** — one NEW dated file at `runs/YYYY-MM-DD-HHMM-<slug>.md`.
   Never append to a shared file; concurrent runs clobber each other. Keep run
   notes **technical**: NAV, decisions, what changed, what you tried and why.
   No personal content — this directory is public.

7. **If this run promoted a new live champion** (`live_state.json`'s genome
   version increased), update `README.md`'s `## Status` section in the same
   commit — name the new version and why. That section is hand-written prose,
   not generated, and it renders on the repo's GitHub landing page
   (`github.com/.../tree/main`), which is a different surface from the
   generated dashboard `index.html`. It does not update itself: it said
   "genome v2" for a day after the v2→v3 promotion because nothing was
   responsible for touching it. Mandatory, not optional — same standing as
   the `AMENDMENTS.md` rule below.

8. **Update this file's Current state / Next steps**, then commit and push.

### Commands

```
python3 evotrader_bundle.py tick        # one live paper tick, real prices
python3 evotrader_bundle.py summary     # account status, no trading
python3 evotrader_bundle.py signals     # today's decision in plain language
python3 evotrader_bundle.py evolve N    # N generations of self-improvement
                                         # (long-running: background this command directly if
                                         #  needed, NEVER `nohup ... &` in one tool call — see
                                         #  Next-steps item 9, hit 5+ times this week already)
python3 evotrader_bundle.py anatomy     # P&L post-mortem on every closed trade
python3 evotrader_bundle.py consults    # are the three consults actually independent?
python3 evotrader_bundle.py costs       # fee/slippage perturbation sensitivity
python3 evotrader_bundle.py regime      # what market regime does each fold/holdout window contain?
python3 evotrader_bundle.py hard-calls  # how often would agents.judges.flag_hard_call fire?
python3 evotrader_bundle.py review-hard-calls  # list/record verdicts on flagged bars
python3 evotrader_bundle.py holdout-pressure  # real fold-aggregate winners the sealed holdout has rejected
python3 evotrader_bundle.py fold-scheme       # fold-count sensitivity of fold-aggregate fitness
python3 evotrader_bundle.py fold-date-sensitivity  # does the real evolve() fold-aggregate fitness depend on which day it's run?
python3 evotrader_bundle.py rolling-folds     # overlapping fixed-width windows vs the disjoint fold split
python3 evotrader_bundle.py fitness-decomp    # split aggregate_fitness into its mean term vs consistency-penalty term across fold schemes
python3 evotrader_bundle.py drawdown          # which date range actually drives maxDD, ranked by depth
python3 evotrader_bundle.py correlation-universe  # full-universe pairwise return correlation by fold/holdout
python3 evotrader_bundle.py holdout-noise         # block-bootstrap sigma of a sealed-holdout fitness score
python3 evotrader_bundle.py fold-dd-blindspot     # does the fold-merged maxDD gate see drawdowns spanning a fold boundary?
python3 evotrader_bundle.py succession-audit      # would each past real champion pass today's dd-corrected drawdown gate if reinstated?
python3 evotrader_bundle.py promotion-excess-check  # did either real promotion depend on raw fitness vs. excess-return disagreeing?
python3 evotrader_bundle.py live-benchmark        # the live account's own real return vs. equal-weight buy-and-hold, same real window
python3 evotrader_bundle.py boldness-scan         # does capping the stagnation-driven boldness change fold/holdout gate-clear odds?
python3 evotrader_bundle.py short-headroom        # how much real upside is on the table from shorting, before wiring any short-opening signal?
```

`anatomy`, `consults`, `costs`, `regime` and `hard-calls` are diagnostics:
they replay history and report, they never touch `live_state.json` or the
champion. `anatomy`/`consults`/`costs`/`hard-calls` take a few minutes
(`costs` replays history once per cost scenario, so longer). `regime` is
cheap — no genome or council involved, just equal-weight buy-and-hold over
each walk-forward fold and the sealed holdout — and takes `--interval
1h|4h|1d` to inspect a bar size other than the champion's own.

`tick` refuses to trade the same bar twice — if it prints `already traded`, that
is the idempotency guard working correctly, not an error. It decides on the last
*closed* daily bar, which is why the daily run fires at 00:20 UTC.

`review-hard-calls` is not a diagnostic like the five above: run with no args
it's read-only (lists flagged-but-unreviewed bars), but `--tick N --verdict
'...'` deliberately writes a review record onto `live_state.json` — the one
intentional exception to "diagnostics never touch state" in this list. It
never touches trading, cash, positions, or the genome, only the
`hard_call_reviews` field.

`holdout-pressure` is the cheapest diagnostic here — it never runs a
backtest or touches market data, just reads `acct.lineage` (already in
`live_state.json`) and reports every individual real challenger that has
cleared the fold-aggregate gate against the current champion and then lost
at the sealed holdout, since that champion's promotion. Run it after any
`evolve` call that doesn't promote, to see whether the champion is holding
because nothing better exists or because a lucky holdout draw is entrenching
it against genuinely fold-superior challengers (see "Current state").

`correlation-universe` is read-only, same cost class as `regime` (~80s: one
`load_universe` call, no backtest, no Council). For each walk-forward fold and
the sealed holdout it samples `--samples` points (default 8) spaced through
the window, computes the full pairwise Pearson correlation matrix of
`--lookback`-bar (default 30, matching the `correlation_lookback` gene's
default) raw returns across every universe symbol at each point
(`loop.engine.pairwise_correlation_stats`), and reports the mean/range per
window. Genome-independent (raw price correlation, not any consult or
genome signal) — exists to check what `agents.judges.RiskJudge.
_correlation_scale` never looks at: the live mechanism only ever compares a
buy candidate against symbols already *held*, never the wider universe. See
"Current state" for the first result and what it means for AGENTS.md item 3's
open drop-vs-build decision.

`correlation-universe --realized` adds the portfolio-realized half of that
same question: not "how correlated is the universe" but "how correlated are
the symbols the champion actually holds *together*". Runs one real
full-history backtest (same cost class as `anatomy`/`consults`/`costs` — a
few minutes, heavier than the ~80s base command) and reconstructs the held
set per bar via the new `loop.engine.holding_mask` (a pure function built
from `run_backtest`'s own `closed_trades`/`open_positions` records — no
genome, broker, or replay access, just timestamp bookkeeping; tested,
`tests/test_holding_mask.py`, 10 new tests, full suite 104 passed up from
94), then feeds each bar's held subset through the same
`pairwise_correlation_stats` used above and prints a directly-comparable
held-only-vs-universe-wide table per fold/holdout window. Still read-only:
never touches `live_state.json` or the champion. See "Current state" for the
first result.

`fold-date-sensitivity` re-evaluates the live champion under the exact same
`loop.evolve.Evaluator(data, n_folds=N_FOLDS).evaluate(genome)` call `evolve`
makes internally, at `--shift N` (default 7) different "as-of" dates walking
back from today, each with its own trailing-4y-ending-"as-of" window built
the same way `market.load_universe(..., 4.0)` builds it live. Answers
whether the `history-perturb --boundary-shift` day-1-allocation artifact has
any bearing on real promotion decisions (it does — see "Current state").
Read-only, full replay per shift (same cost class as `fold-scheme`).
`--also-version N` works the same as every other diagnostic here.

`fold-scheme` re-evaluates the live champion under alternative `n_folds`
counts (via `loop.evolve.Evaluator`, which already accepted `n_folds` as a
constructor argument — no engine or constitution change) and reports how
much one outlier calendar fold dominates `aggregate_fitness` at each count.
Read-only, full replay per scheme (same cost class as `regime`/`costs`). Only
valid for relative comparison across fold counts on the same data snapshot —
its absolute `aggregate_fitness` numbers will not match a champion's
recorded promotion-time fold-aggregate fitness (different sliding 4-year
window). See "Current state" for the first result. `--also-version N`
reconstructs a past champion (by version) from `live_state.json`'s own
`lineage` and runs the same sweep on it alongside the live champion, for
checking whether a fold-scheme finding is genome-specific or general —
e.g. `fold-scheme --also-version 2`. See "Current state" 2026-08-18 for
why the outlier-gap column is guaranteed identical across any champion
(it's buy-and-hold-only) while `aggregate_fitness` is the column that
actually differs.

`holdout-noise` answers `constitution.holdout_accepts()`'s own docstring —
"measure the sigma before trusting the number" — for real: one real backtest
over the sealed holdout window (same cost class as `costs --holdout`), then
pure-numpy block-bootstrap resampling of that backtest's own `nav_history`
(`--n-boot` draws, default 1000, no market reload or genome re-evaluation per
draw, so this step itself is fast). Reports the empirical standard deviation
of the resulting `fitness()` distribution next to
`constitution.MULTIPLE_TESTING_SIGMA`, the constant `required_margin()`
assumes. First result (2026-08-20): ~24-25x, not 1x — see "Current state".
`--also-version N` works the same way as `fold-scheme`/`correlation-universe`.
Convergence checked 2026-08-20 at `--n-boot` up to 50000: stable by ~5000
draws at refined per-champion estimates v3 ≈25.5x / v1 ≈18.5x / v2 ≈15.1x —
see "Current state".

`history-perturb` sweeps start-date sensitivity: `--years Y1,Y2,...` (default
2/3/4/5/6) runs nested scenarios all ending "now"; `--independent
[--window-years Y]` (default 2.0) instead tiles fixed-width, non-overlapping
windows walking backward from "now" over the full available history per
symbol, so each window is a genuinely independent draw rather than sharing
the same recent stretch. Both modes take `--also-version N`. Read-only, same
cost class as `costs`/`universe-perturb` (one real backtest per scenario/
window). First `--independent` result (2026-08-25): champion v3 beats
benchmark in 4 of 5 independent windows spanning 2017-2024, but hard-fails
in the most recent one (2024-2026) — see "Current state". `--independent
--sub-slice N [--sub-slice-window I]` splits window `I` (default: the most
recent) into `N` equal contiguous sub-windows and backtests each separately
(reuses the already-loaded history, no new data loading). `--independent
--drawdown [--sub-slice-window I]` instead runs one continuous backtest over
window `I` and reports `loop.engine.drawdown_episodes` (peak/trough
date, depth, recovery) for it, so a maxDD that a sub-slice view spreads
across several locally-shallow pieces can still be pinned to its real,
possibly cross-boundary, peak-to-trough span. Both flags require
`--independent`. See "Current state" for the first `--sub-slice` and
`--drawdown` results on window 5. `--independent --anatomy
[--sub-slice-window I]` (added 2026-08-27) runs the same already-tested
`loop.engine.trade_anatomy` the plain `anatomy` command uses, scoped to
window `I` instead of the full `[0,1]` history — the per-trade breakdown
(entry agent, exit mechanism, regime, holding period, worst/best trades)
none of the other window-5 flags provide. Also requires `--independent`.
See "Current state" for the first result.

`fold-dd-blindspot` explains the "-34.1% vs -46.5% maxDD" reproducibility question
`universe-perturb` and `drawdown` kept raising: `loop.evolve.Evaluator._merge`
computes the merged max_dd the acceptance gates check as the worst of the 3
folds' own independently-backtested local peak-to-troughs, never one continuous
replay across a fold boundary — so a drawdown that straddles two folds is
structurally invisible to `accepts()`/`fitness()` no matter how real it is.
Prints each fold's own local max_dd, the gate-visible merged number, and one
unbroken `run_backtest` over the identical search span next to each other so
the gap is visible directly, plus the same comparison over the full [0,1]
history (what `universe-perturb`/`drawdown`/`anatomy` report). Read-only, same
cost class as `fold-scheme` (one backtest per fold plus two continuous
replays). `--also-version N` same convention as the other diagnostics. First
result (2026-08-22): v3's gate sees -34.1%, one continuous replay of the exact
same span sees -46.5% — the entire discrepancy the previous two sessions spent
investigating as a possible data bug. See "Current state".

`succession-audit` extends `fold-dd-blindspot`'s per-champion comparison to
every real champion this account has had at once, discovered from
`acct.lineage` (no `--also-version` flag needed), and adds the
`dd_corrected_stats()`/`fitness()` numbers a real promotion decision would
actually gate on, not just the raw maxDD figures. Same cost class as
`fold-dd-blindspot` times the number of known champions (3 as of 2026-08-22:
~2 minutes). Answers the "what would replace a demoted champion" half of the
still-open demotion/rollback question with facts, not a decision — see
"Current state" for the first result (no real champion currently clears the
gate, v2 for a different reason than v1/v3).

`rolling-folds` is the untried alternative `fold-scheme`'s own notes have
flagged since 2026-08-18: instead of raising `Evaluator`'s `n_folds` (which
shrinks every window as count rises), `loop.evolve.rolling_folds(search_end,
base_n_folds, overlap)` keeps window width fixed at whatever
`Evaluator.folds()` uses for `base_n_folds` and slides that fixed-size window
across the searchable region by `(1 - overlap) * width` per step, feeding the
result into `Evaluator.evaluate(g, folds=...)` (already accepted a custom
fold list, no `Evaluator`/constitution change needed). `--overlap` (default
`0.5`), `--base-n-folds` (default `N_FOLDS`) and `--also-version N` (same
convention as `fold-scheme`/`correlation-universe`) control it. Read-only,
same cost class as `fold-scheme`. First result (2026-08-20): shrinks the raw
outlier gap but does **not** stabilize `aggregate_fitness` — see "Current
state" for why this is real negative evidence, not a null result.

`fitness-decomp` follows `rolling-folds` directly: it splits
`aggregate_fitness` into the two terms `Evaluator.evaluate` builds it from —
`mean(fold_fits)` and the `FOLD_CONSISTENCY_WEIGHT * std(fold_fits)`
consistency penalty (`loop.evolve.fitness_decomposition`, a pure identity:
`mean_term - penalty_term` reconstructs `aggregate_fitness` exactly, tested).
`rolling-folds` could only see the aggregate swing, not *which term* drove it;
this evaluates the live champion (and `--also-version N`) under five schemes
(disjoint `n_folds` 3/5, rolling overlap 0.5/0.7/0.85) and prints the
mean/penalty split plus each term's across-scheme range. Read-only, same cost
class as `fold-scheme`/`rolling-folds` (one backtest per window per scheme).
First result (2026-08-20): the **mean term** varies more than the penalty term
across schemes, for both v3 and v1 — see "Current state".

`boldness-scan` (added 2026-09-20, weekend all-hands) tests whether
`agents.researcher.Researcher.perturb`'s `boldness` argument -- fed directly
from the champion's stagnation counter, unbounded, and already saturated
(every gene mutated at once, mostly-uniform-random) by boldness ~82 per
`perturb`'s own docstring -- still does anything useful once stagnation is
in the hundreds or thousands (the live champion's is 1801). Runs
`loop.evolve.boldness_scan`: two identically-seeded shadow searches from the
same real champion + `researcher_memory`, one with boldness left unbounded
(mirrors production) and one capped at `--cap` (default 20), reporting how
often each arm's best candidate clears the fold-aggregate gate and the
sealed holdout. Read-only, same contract as `disagreement-sweep` (never
saves, never promotes for real). Same cost class as a real `evolve` batch,
times two (one full shadow search per arm). `--generations` (default 20),
`--cap`, `--seed`, `--n-blind`, `--fresh` (blank-slate `researcher_memory`
instead of the live one) all match `disagreement-sweep`'s own flag
conventions. Run twice so far, both seeded from the same real
`researcher_memory` (tested=25025/stagnation=1801/holdout_draws=522) but at
different generation counts and by two independent sessions that collided on
the same idea within the same hour: a 15-generation run found capping showed
no clear fold-gate advantage (3/15 vs 2/15, capped ahead) and, more
importantly, that the actual bottleneck is the sealed-holdout margin itself
(7.076 at 523 cumulative draws) rather than the boldness mechanism -- a real
4.199-fold-fitness / holdout-beating candidate still failed by a wide margin;
a 20-generation run found the same pattern at a different length (3/20
uncapped vs 4/20 capped, 0/20 vs 0/20 on the sealed holdout). **Re-run
2026-11-22 (weekend all-hands) at a 5x-higher stagnation level** (9443 vs
1801, seeded from the real live `researcher_memory`): fold-gate clears rose
for both arms (10/20 uncapped, 8/20 capped — the uncapped arm now leads,
reversing which arm led in September) but **sealed-holdout clears stayed
0/20 for both arms**, same as every prior run. The fold-gate-clear rise is
most plausibly the different real 4-year-ending-today evaluation window
(per `fold-date-sensitivity`'s own standing finding that fold-aggregate
fitness is as-of-date-dependent), not a boldness effect — so the one
number that's actually comparable across all three runs, and the one that
matters, is sealed-holdout clears, which has now been 0/0/0 across 15-, 20-,
and 20-generation runs at three very different stagnation levels (1801,
1821, 9443). See "Current state" for all three results in full.

`short-headroom` (added 2026-09-26, weekend all-hands) answers the question a
real short-opening proposal would need first, per item 5's still-open
"whether/how the Researcher should be allowed to propose short positions":
is there real theoretical upside on the table at all? New
`loop.engine.benchmark_sell_short` (`tests/test_short_headroom_benchmark.py`,
8 tests, full suite 434/434) is a static, un-managed, equal-weight short of
the champion's own universe over the same `regime`/fold/holdout windows,
using real `PaperBroker.short()`/`.mark()`/`.cover()` mechanics (the
genome's own `fee_bps`/`slippage_bps`, plus a stated-assumption
`--borrow-bps-per-bar`, default 3.0 -- a modelled constant in the same
family as fee/slippage, NOT a measured real crypto borrow rate) instead of
`benchmark_buy_hold`'s zero-cost raw math, so the gap between a zero-cost
run and a real-cost run isolates cost drag directly. Read-only and
genome-independent in the same sense `regime` is (reuses its exact windows
and universe/interval/cash, no council, no mutation, no `live_state.json`
touch) -- never more than a reason to consider designing the real,
owner-gated wiring, never itself that design. First result (2026-09-26):
3 of the champion's 4 real windows (folds 1/2, holdout) are bull markets
where a naked equal-weight short would have been catastrophic (-85% to
-158%, i.e. a leverage-free short can still lose far more than the starting
capital when the underlying rallies hard enough, since the loss is
unbounded on the upside) -- only fold 3 (buy&hold -39.1%) is a window where
shorting would have helped, capturing +69% of the theoretical edge
(+26.8% real vs the -39.1%/+39.1% zero-cost headroom) after realistic
costs. Reading: the theoretical edge is real but concentrated in one out of
four real windows, and a *static* short is reckless the rest of the time --
this sharpens rather than resolves the still-open Phase 2 question, and
argues that any real design would need a regime-conditional entry signal
(not a permanent short overlay) before it could be worth the five-file
integration surface the 2026-08-30 design pass scoped. Does not decide
whether to build that signal; see AGENTS.md item 5 for the full history and
what would still need owner sign-off (a short-exposure cap, and whether
`MAX_DD_HARD_FAIL` needs a short-specific instrument, per that design pass).

If a run reports **CONSTITUTION MODIFIED**, stop. Do not re-seal it. Investigate
and check `AMENDMENTS.md` first.

---

## Where things live

| path | what it is |
|---|---|
| `evotrader_bundle.py` | **the live path** — the entire runtime flattened into one file (agents, judges, broker, evolution loop). Every scheduled run executes this, not the real files below. |
| `core/`, `agents/`, `loop/`, `constitution/` | real, normally-importable copies of every module `evotrader_bundle.py` embeds in `_SRC`, added 2026-08-23 (weekend all-hands) as item 7's unflatten — see "Current state" and `runs/2026-08-23-0600-weekend-all-hands.md`. **Not the live path**: only the equivalence test and `run_from_files.py` import these; `evotrader_bundle.py` is untouched and still what every scheduled command actually runs. Kept byte-identical to the bundle's `_SRC` entries by `tests/test_unflattened_files_match_bundle.py` — edit a module with `tools/edit_bundle_module.py`, then hand-sync (or re-extract) the real file, or the test fails. |
| `run_from_files.py` | read-only CLI entrypoint (`summary`/`signals`/`holdout-pressure`/`regime`) that runs against the real files above instead of the bundle, added 2026-08-23 (3-hourly check) as a safe first step of item 7's cutover, extended the same day with two more read-only diagnostics — see "Current state" and `runs/2026-08-23-0946-run-from-files-entrypoint.md` / `runs/2026-08-23-1254-run-from-files-diagnostics.md`. **Not wired into any scheduled run** — `evotrader_bundle.py` is still what every scheduled command executes. |
| `evotrader_dashboard.py` | dashboard builder (zero external deps, hand-rolled SVG) |
| `evotrader.manifest` | constitution checksum (`726dfa4bac85891a` as of 2026-09-08's short-selling amendment — rotates on every constitution change, don't hardcode-trust this table over the file itself) — the anti-tampering seal |
| `live_state.json` | **the account**: cash, positions, trade ledger, NAV history, current genome, evolution lineage, researcher memory |
| `AMENDMENTS.md` | the constitution amendment log — every gate change, argued in writing |
| `runs/` | one dated note per scheduled run |
| `tools/edit_bundle_module.py` | extract/reinsert a module's source from `evotrader_bundle.py`'s embedded `_SRC` dict for editing without hand-touching its giant single-line strings — see item 7 and `runs/2026-08-20-0348-bundle-edit-tool.md`. Also now the intended way to keep `core/`/`agents/`/`loop/`/`constitution/` in sync after a bundle edit. |
| `index.html` | generated public dashboard, served by GitHub Pages — rebuilt each run, never hand-edited |
| `README.md` | hand-written, renders on the GitHub repo page — its `## Status` section names the current genome version and must be updated on every promotion (see Run protocol step 7) |

`live_state.json` is the irreplaceable one. Everything else can be rebuilt.

## No credentials, anywhere

Prices come from Binance's public market-data endpoint: no API key, no signup, no
KYC. The portfolio is tracked in `live_state.json`, which *is* the ledger. There
is no brokerage account in this design and there does not need to be one.

---

## Owner decisions pending

Three of the four items below (2, 5, and the v3 drawdown question) were
resolved by the owner on 2026-09-08, after sitting since 2026-09-02/09-05
with no response. Recorded here with the decision and what changed as a
result, so a future session doesn't re-litigate them. Item 6 is still open.

- **v3's true drawdown breaches its own safety gate (found 2026-08-22,
  decided 2026-09-08): leave it live, keep searching, show the risk
  openly.** `succession-audit` had already checked the alternative: neither
  v1 nor v2 clears the corrected `dd_corrected_stats()` gate either (each
  fails for a different reason), so demoting to either one trades a known
  problem for a different known problem rather than fixing anything.
  Decision: v3 stays champion, search for a genome that actually clears the
  fully-corrected gate continues (this *is* the real bar for v4 now, not
  parity with v3's grandfathered status), and the drawdown breach is
  surfaced on the public dashboard rather than left as a fact only visible
  in this file and `AMENDMENTS.md`'s 2026-08-22 row. **Done 2026-09-08 (same
  commit as the decision, `f34f5fc`): `evotrader_dashboard.py`'s "Honest
  caveats" panel carries a "Known issue, being tracked openly" paragraph
  naming the fold-boundary drawdown bug, that the fix revealed the live
  ruleset breaches its own gate, and why it hasn't been pulled — verified
  present in the current file 2026-09-09. This pointer was stale (still said
  "not yet done") for about a day; caught by the 2026-09-09 ~15:47 UTC
  3-hourly check while looking for the highest-value open item.
- **Item 2 (4h-bar shadow evolution), decided 2026-09-08: parked, redirect
  effort.** The `consv1 + trailing_stop + ramp` stack's real gate pass
  turned out to be boundary-fragile (fails 4-6 of 7 nearby-day shifts) and
  the underlying candidate is deterministic regardless of seed — not real
  signal. Do not run another 4h-bar generation against this recipe. Redirect
  cycles to item 4 (LLM-backed consults) — item 5 is no longer available as
  a redirect target, see below.
- **Item 5 (short selling), decided 2026-09-08: shipped.** Owner approved
  re-applying the 2026-08-30 design verbatim. Re-implemented against the
  current `core/portfolio.py` (18 tests, `tests/test_short_selling.py`, full
  suite 384/384), `evotrader.manifest` re-sealed `8b74865634b1db07` →
  `726dfa4bac85891a`, `AMENDMENTS.md` row added same commit. `live_state.json`
  untouched throughout — this is broker mechanics only, **not yet wired into
  any agent or the council**. Whether/how the Researcher should be allowed
  to propose short positions is a separate, un-scoped design question, not
  decided by this shipment.
- **Item 6 (equities/FX) — still needs a data source picked.** No code has a
  reason to exist yet: `.env.example` already stages unused Alpaca
  paper-trading credentials with zero references anywhere in the repo,
  which looks like a forgotten or anticipatory placeholder rather than a
  decision already made. A human needs to either confirm Alpaca is the
  intended source or name a free historical-data mirror instead (analogous
  to `data-api.binance.vision`) before the first isolated fetcher slice is
  worth writing.
- **Item 13 (new 2026-09-20) — is `HOLDOUT_SIGMA`'s never-resetting
  cumulative multiple-testing correction still well-calibrated at 500+
  draws against one undefeated champion?** See item 13 under "Next steps"
  below for the full writeup; not decided here, just cross-referenced so it
  isn't only findable inside a "Current state" log entry.

---

## Current state

- **Run 2026-12-10 (3-hourly check, ~00:46-01:06 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 160275 → 160481 (per
  `researcher_memory.tested`), stagnation/boldness counter 11639 → 11653.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 118 — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-10T00:21:31+00:00`,
  matching `runs/2026-12-10-0020-daily-trading.md`; this is the first
  3-hourly check after today's daily tick). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 259,869 bytes at session start — under the 256KB
  (262,144 byte) single-read threshold, not archived this cycle. Champion's
  fold-aggregate fitness held flat at 1.358 across all 15 generations (932
  trades, 38% win, 1% stops, 3 halts — a day-to-day drift from yesterday's
  1.194 figure, consistent with the standing `fold-date-sensitivity` finding
  that the real evolve-time fold-aggregate score depends on the as-of date
  the sliding 4-year window ends on, not a regression). Best-of-generation
  fold-fitness ranged roughly 1.056-2.380, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — the `wait`
  call exceeded its own foreground timeout and was moved to background by
  the harness; the real process kept running cleanly and the completion
  notification arrived with exit code 0. See
  `runs/2026-12-10-0146-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome byte-identical by
  direct equality check); `lineage` length unchanged at 202 (bounded ring
  buffer, no new promotion attempt recorded); `tools/edit_bundle_module.py
  sync --check` clean; `holdout-pressure` re-checked post-batch — margin rose
  slightly (8.061 → 8.062), draw count 3371 → 3373, same slow-rise pattern
  already tracked under item 13, nothing new; dashboard rebuilt with
  `EVO_STATE` set (`index.html` 21.0 KB, shows 160481 challenger idea(s)
  tried). Genome still v3 (1d) live, untouched. Container synced cleanly
  from `main` at session start via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle. No new structural work this cycle — item 5's
  actionable-without-owner-sign-off angles are exhausted per the
  2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's call, not
  a scheduled session's to re-litigate; spent the slot on a clean routine
  search batch instead.

- **Run 2026-12-09 (3-hourly check, ~21:46-22:15 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 160068 → 160275 (per
  `researcher_memory.tested`), stagnation/boldness counter 11624 → 11639.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 117, plus five prior 3-hourly checks' own
  evolve batches earlier today and the 09:00/20:30 UTC daily
  discussion/evaluation slots — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-09T19:13:51+00:00`, matching
  `runs/2026-12-09-1917-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 256,937 bytes at session start — within ~5.2KB of the
  256KB single-read threshold recent cycles have used to trigger archival,
  not archived this cycle (a routine 3-hourly check isn't the slot to spend
  on a careful chronological-cut housekeeping pass; flagging again for the
  next session with room to spend most of its slot on it). Champion's
  fold-aggregate fitness held flat at 1.194 across all 15 generations (905
  trades, 36% win, 1% stops, 4 halts, unchanged from the prior cycle today).
  Best-of-generation fold-fitness ranged roughly 1.201-2.478, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly, no recurrence of the item-9 mistake shape
  this cycle. See `runs/2026-12-09-2147-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.059 → 8.061), draw count
  3361 → 3371, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.7 KB,
  shows 160275 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate; spent the slot on a clean
  routine search batch instead.

- **Run 2026-12-09 (3-hourly check, ~18:47-19:17 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 159862 → 160068 (per
  `researcher_memory.tested`), stagnation/boldness counter 11608 → 11623.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 117, plus four prior 3-hourly checks' own
  evolve batches earlier today — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-09T16:14:30+00:00`,
  matching `runs/2026-12-09-1617-evolve-batch-v3.md`). No pending
  hard-call reviews (`review-hard-calls` showed 0 pending, 6 reviewed so
  far, unchanged). `AGENTS.md` size 253,441 bytes at session start — close
  to but still under the 256KB single-read threshold recent cycles have
  used to trigger archival, not archived this cycle (flagging for the next
  session with room to spend most of its slot on housekeeping). Champion's
  fold-aggregate fitness held flat at 1.194 across all 15 generations (905
  trades, 36% win, 1% stops, 4 halts, unchanged from the prior cycle
  today). Best-of-generation fold-fitness ranged roughly 1.226-1.743, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule for the `evolve` call itself — worked cleanly. **New
  occurrence of item 9's recurring mistake, caught live**: launching the
  separate post-batch verification `pytest` run, this session combined a
  trailing shell `&` with the tool's own `run_in_background: true` on the
  same command — the tool reported it "completed" in under a second
  (it had only run the `echo $!`) while the real `pytest` process kept
  running detached for its full ~2.5 minutes. Caught immediately via `ps
  aux` showing the real PID still alive, then waited correctly by polling
  `kill -0 <pid>` instead of trusting the false completion signal. No harm
  — see `runs/2026-12-09-1917-evolve-batch-v3.md` for the full writeup;
  not a new doc/code change, item 9 already covers this exact failure
  shape and fix. Verified before commit: `python3 -m pytest -q` 505/505
  both before (baseline) and after `evolve`, confirmed via the real
  process's actual exit; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the
  repo) showed only `updated`/`researcher_memory`/`lineage` changed
  (genome byte-identical by direct equality check); `lineage` length
  unchanged at 202 (bounded ring buffer, no new promotion attempt
  recorded); `tools/edit_bundle_module.py sync --check` clean;
  `holdout-pressure` re-checked post-batch — margin rose slightly
  (8.059 → 8.060), draw count 3357 → 3361, same slow-rise pattern already
  tracked under item 13, nothing new; dashboard rebuilt with `EVO_STATE`
  set (`index.html` 20.6 KB, shows 160068 challenger idea(s) tried).
  Genome still v3 (1d) live, untouched. Container synced cleanly from
  `main` at session start via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle. No new structural work this cycle — item 5's
  actionable-without-owner-sign-off angles are exhausted per the
  2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's call, not
  a scheduled session's to re-litigate; spent the slot on a clean routine
  search batch instead.

- **Run 2026-12-09 (3-hourly check, ~15:46-16:17 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 159656 → 159862 (per
  `researcher_memory.tested`), stagnation/boldness counter 11594 → 11608.
  New finding: the first two `evolve` attempts this cycle hit Binance's own
  temporary-IP-ban response (`HTTP 418`) on the cold fetch (`state/cache/`
  starts empty every fresh container, so the first `evolve`/`tick` each
  session re-fetches all 27 symbols × 4y from `data-api.binance.vision` in
  one burst) — confirmed via direct `curl -I` (`retry-after: 397` then
  `176`), not a code bug. Polling until a plain GET returned 200 and
  retrying unblocked cleanly both times; the third attempt ran clean.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 117, plus three prior 3-hourly checks' own
  evolve batches earlier today — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-09T13:03:54+00:00`,
  matching `runs/2026-12-09-1305-evolve-batch-v3.md`). No pending
  hard-call reviews (`review-hard-calls` showed 0 pending, 6 reviewed so
  far, unchanged). `AGENTS.md` size 249,866 bytes at session start — under
  the margin range recent cycles have used to trigger archival, not
  archived this cycle. Champion's fold-aggregate fitness held flat at 1.194
  across all 15 generations (905 trades, 36% win, 1% stops, 4 halts,
  unchanged from the prior cycle today). Best-of-generation fold-fitness
  ranged roughly 1.078-2.296, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — worked cleanly once the
  Binance ban cleared. See `runs/2026-12-09-1617-evolve-batch-v3.md`.
  Verified before commit: `python3 -m pytest -q` 505/505 both before
  (baseline) and after `evolve`; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the
  repo) showed only `updated`/`researcher_memory`/`lineage` changed
  (genome, broker byte-identical by direct equality check); `lineage`
  length unchanged at 202 (bounded ring buffer, no new promotion attempt
  recorded); `tools/edit_bundle_module.py sync --check` clean;
  `holdout-pressure` re-checked post-batch — margin rose slightly
  (8.058 → 8.059), draw count 3348 → 3357, same slow-rise pattern already
  tracked under item 13, nothing new; dashboard rebuilt with `EVO_STATE`
  set (`index.html` 20.6 KB, shows 159862 challenger idea(s) tried).
  Genome still v3 (1d) live, untouched. Container synced cleanly from
  `main` at session start via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle. No new structural work this cycle — item 5's
  actionable-without-owner-sign-off angles are exhausted per the
  2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's call, not
  a scheduled session's to re-litigate; spent the slot on a clean routine
  search batch plus documenting the new Binance-418-ban finding above. If
  that ban starts recurring multiple times per *day* (not just within one
  cold-start session), that's the trigger for a future session to actually
  patch `core/market.py`'s `_get()` retry/backoff to honor `Retry-After`
  for a 418 specifically — not fixed this cycle, since it hasn't recurred
  often enough yet to justify touching a file this many other sessions
  share.

- **Run 2026-12-09 (3-hourly check, ~12:46-13:05 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 159453 → 159656 (per
  `researcher_memory.tested`), stagnation/boldness counter 11579 → 11594.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 117, plus two prior 3-hourly checks' own
  evolve batches earlier today — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-09T10:06:09+00:00`,
  matching `runs/2026-12-09-1008-evolve-batch-v3.md`). No pending
  hard-call reviews (`review-hard-calls` showed 0 pending, 6 reviewed so
  far, unchanged). `AGENTS.md` size 247,043 bytes at session start — under
  the margin range recent cycles have used to trigger archival, not
  archived this cycle. Champion's fold-aggregate fitness held flat at
  1.194 across all 15 generations (905 trades, 36% win, 1% stops, 4 halts,
  unchanged from the prior cycle today). Best-of-generation fold-fitness
  ranged roughly 0.841-2.850, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — the `wait` call exceeded its
  own foreground timeout and was moved to background by the harness; the
  real process kept running cleanly throughout and the notification
  arrived with exit code 0. See `runs/2026-12-09-1305-evolve-batch-v3.md`.
  Verified before commit: `python3 -m pytest -q` 505/505 both before
  (baseline) and after `evolve`; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the
  repo) showed only `updated`/`researcher_memory`/`lineage` changed
  (genome, broker, journal, hard_call_reviews byte-identical); `lineage`
  length unchanged at 202 (bounded ring buffer, no new promotion attempt
  recorded); `tools/edit_bundle_module.py sync --check` clean;
  `holdout-pressure` re-checked post-batch — margin rose slightly
  (8.057 → 8.058), draw count 3339 → 3349, same slow-rise pattern already
  tracked under item 13, nothing new; dashboard rebuilt with `EVO_STATE`
  set (`index.html` 22.0 KB, shows 159656 challenger idea(s) tried).
  Genome still v3 (1d) live, untouched. Container synced cleanly from
  `main` at session start via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle. No new structural work this cycle — item 5's
  actionable-without-owner-sign-off angles are exhausted per the
  2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's call, not
  a scheduled session's to re-litigate (both already re-checked recently);
  spent the slot on a clean routine search batch instead.

- **Run 2026-12-09 (3-hourly check, ~09:46-10:08 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 159249 → 159453 (per
  `researcher_memory.tested`), stagnation/boldness counter 11564 → 11578.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 117, plus two prior 3-hourly checks' own
  evolve batches earlier today — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-09T07:15:15+00:00`,
  matching `runs/2026-12-09-0720-evolve-batch-v3.md`). No pending
  hard-call reviews (`review-hard-calls` showed 0 pending, 6 reviewed so
  far, unchanged). `AGENTS.md` size 244,181 bytes at session start — under
  the margin range recent cycles have used to trigger archival, not
  archived this cycle. Champion's fold-aggregate fitness held flat at
  1.194 across all 15 generations (905 trades, 36% win, 1% stops, 4 halts,
  unchanged from the prior cycle today). Best-of-generation fold-fitness
  ranged roughly 1.072-2.850, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — both the `wait` call and a
  follow-up polling loop exceeded their own foreground timeout and were
  moved to background by the harness; the real process kept running
  cleanly throughout and both notifications arrived with exit code 0. See
  `runs/2026-12-09-1008-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.057 → 8.058), draw count
  3344 → 3349, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 23.1 KB,
  shows 159453 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both already re-checked
  recently); spent the slot on a clean routine search batch instead.

- **Run 2026-12-09 (3-hourly check, ~07:11-07:20 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 159043 → 159249 (per
  `researcher_memory.tested`), stagnation/boldness counter 11549 → 11564.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 117, plus the prior two 3-hourly checks' own
  evolve batches earlier today — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-09T04:06:14+00:00`, matching
  `runs/2026-12-09-0408-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 241,362 bytes at session start — under the margin range
  recent cycles have used to trigger archival, not archived this cycle.
  Champion's fold-aggregate fitness held flat at 1.194 across all 15
  generations (905 trades, 36% win, 1% stops, 4 halts, unchanged from the
  prior cycle today). Best-of-generation fold-fitness ranged roughly
  1.223-1.899, never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — the `wait` call exceeded its foreground timeout and was
  moved to background by the harness; the real process kept running
  cleanly and the re-issued `wait` returned exit code 0 normally. See
  `runs/2026-12-09-0720-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.057 → 8.057), draw count
  3340 → 3344, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 23.1 KB,
  shows 159249 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both already re-checked
  recently); spent the slot on a clean routine search batch instead.

- **Run 2026-12-09 (3-hourly check, ~03:46-04:08 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 158837 → 159043 (per
  `researcher_memory.tested`), stagnation/boldness counter 11534 → 11548.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 117, plus the prior 3-hourly check's own evolve
  batch at ~01:11 UTC — confirmed via `live_state.json`'s `updated` timestamp
  at session start, `2026-12-09T01:08:56+00:00`, matching
  `runs/2026-12-09-0111-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 238,551 bytes at session start — under the margin range
  recent cycles have used to trigger archival, not archived this cycle.
  Champion's fold-aggregate fitness held flat at 1.194 across all 15
  generations (905 trades, 36% win, 1% stops, 4 halts, unchanged from the
  prior cycle today). Best-of-generation fold-fitness ranged roughly
  1.099-2.322, never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — the `wait` call exceeded its foreground timeout and was
  moved to background by the harness; the real process kept running
  cleanly and a re-issued `wait` returned exit code 0 normally. See
  `runs/2026-12-09-0408-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.055 → 8.057), draw count
  3332 → 3340, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 23.1 KB,
  shows 159043 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both already re-checked
  recently); spent the slot on a clean routine search batch instead.

- **Run 2026-12-09 (3-hourly check, ~00:46-01:11 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 158631 → 158837 (per
  `researcher_memory.tested`), stagnation/boldness counter 11519 → 11533.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 117 — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-09T00:21:22+00:00`,
  matching `runs/2026-12-09-0020-daily-trading.md`; this is the first
  3-hourly check after today's daily tick). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  Champion's fold-aggregate fitness held flat at 1.194 across all 15
  generations (905 trades, 36% win, 1% stops, 4 halts — a day-to-day drift
  from yesterday's 0.980 figure, consistent with the standing
  `fold-date-sensitivity` finding that the real evolve-time fold-aggregate
  score depends on the as-of date the sliding 4-year window ends on, not a
  regression). Best-of-generation fold-fitness ranged roughly 1.191-2.188,
  never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — the first `wait` call was wrapped in a 590s `timeout`
  that expired before the ~9.5-minute batch finished (harmless, confirmed
  the real child process was still running cleanly via `ps`, then re-ran
  `wait` with no outer timeout and it returned normally). See
  `runs/2026-12-09-0111-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.053 → 8.055), draw count
  3324 → 3332, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 22.1 KB,
  shows 158837 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. `AGENTS.md` size 235,468 bytes at
  session start — under the margin range recent cycles have used to
  trigger archival, not archived this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both already re-checked
  recently); spent the slot on a clean routine search batch instead.

- **Run 2026-12-08 (3-hourly check, ~21:46-22:11 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 158424 → 158631 (per
  `researcher_memory.tested`), stagnation/boldness counter 11504 → 11519.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 116, plus seven prior 3-hourly checks' own
  evolve batches earlier today and the 09:00 UTC daily discussion and the
  20:30 UTC daily evaluation in between — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-08T19:07:05+00:00`,
  matching `runs/2026-12-08-1911-evolve-batch-v3.md`). No pending hard-call
  reviews (`review-hard-calls` showed 0 pending, 6 reviewed so far,
  unchanged). Champion's fold-aggregate fitness held flat at 0.980 across
  all 15 generations (938 trades, 38% win, 1% stops, 3 halts, unchanged
  from the prior cycle today). Best-of-generation fold-fitness ranged
  roughly 0.910-2.188, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — worked cleanly. See
  `runs/2026-12-08-2211-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.052 → 8.054), draw count
  3298 → 3324, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.6 KB,
  shows 158631 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both already re-checked
  this week); spent the slot on a clean routine search batch instead.

- **Run 2026-12-08 (3-hourly check, ~18:46-19:11 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 158217 → 158424 (per
  `researcher_memory.tested`), stagnation/boldness counter 11488 → 11504.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 116, plus six prior 3-hourly checks' own
  evolve batches earlier today and the 09:00 UTC daily discussion in
  between — confirmed via `live_state.json`'s `updated` timestamp at
  session start, `2026-12-08T16:13:27+00:00`, matching
  `runs/2026-12-08-1613-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  Champion's fold-aggregate fitness held flat at 0.980 across all 15
  generations (938 trades, 38% win, 1% stops, 3 halts, unchanged from the
  prior cycle today). Best-of-generation fold-fitness ranged roughly
  0.980-3.132, never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — the `wait` call itself exceeded its 10-minute foreground
  timeout and was moved to background by the harness, completion
  notification arrived cleanly with exit code 0. See
  `runs/2026-12-08-1911-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.050 → 8.052), draw count
  3298 → 3309, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 20.6 KB,
  shows 158424 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both already re-checked
  this week per today's own 09:00 UTC daily discussion); spent the slot on
  a clean routine search batch instead.

- **Run 2026-12-08 (3-hourly check, ~15:47-16:13 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 158009 → 158217 (per
  `researcher_memory.tested`), stagnation/boldness counter 11473 → 11488.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 116, plus the prior four 3-hourly checks' own
  evolve batches earlier today and the 09:00 UTC daily discussion in
  between — confirmed via `live_state.json`'s `updated` timestamp at
  session start, `2026-12-08T13:05:58+00:00`, matching
  `runs/2026-12-08-1308-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  Champion's fold-aggregate fitness held flat at 0.980 across all 15
  generations (938 trades, 38% win, 1% stops, 3 halts, unchanged from the
  prior cycle today). Best-of-generation fold-fitness ranged roughly
  0.980-1.887, never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See `runs/2026-12-08-1613-evolve-batch-v3.md`.
  Verified before commit: `python3 -m pytest -q` 505/505 both before
  (baseline) and after `evolve`; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the
  repo) showed only `updated`/`researcher_memory`/`lineage` changed
  (genome, broker, journal, hard_call_reviews byte-identical); `lineage`
  length unchanged at 202 (bounded ring buffer, no new promotion attempt
  recorded); `tools/edit_bundle_module.py sync --check` clean;
  `holdout-pressure` re-checked post-batch — margin rose slightly
  (8.049 → 8.050), draw count 3287 → 3298, same slow-rise pattern already
  tracked under item 13, nothing new; dashboard rebuilt with `EVO_STATE`
  set (`index.html` 20.6 KB, shows 158217 challenger idea(s) tried).
  Genome still v3 (1d) live, untouched. Container synced cleanly from
  `main` at session start via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle. No new structural work this cycle — item 5's
  actionable-without-owner-sign-off angles are exhausted per the
  2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's call, not
  a scheduled session's to re-litigate (both already re-checked this week
  per today's own 09:00 UTC daily discussion); spent the slot on a clean
  routine search batch instead.

- **Run 2026-12-08 (3-hourly check, ~12:46-13:08 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 157801 → 158009 (per
  `researcher_memory.tested`), stagnation/boldness counter 11458 → 11473.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 116, plus the prior two 3-hourly checks' own
  evolve batches and the 09:00 UTC daily discussion in between — confirmed
  via `live_state.json`'s `updated` timestamp at session start,
  `2026-12-08T10:07:28+00:00`, matching `runs/2026-12-08-1010-evolve-batch-v3.md`).
  No pending hard-call reviews (`review-hard-calls` showed 0 pending, 6
  reviewed so far, unchanged). Champion's fold-aggregate fitness held flat
  at 0.980 across all 15 generations (938 trades, 38% win, 1% stops, 3
  halts, unchanged from the prior cycle today). Best-of-generation
  fold-fitness ranged roughly 0.995-1.857, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-08-1308-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before
  the batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.047 → 8.049), draw count
  3278 → 3287, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 22.1 KB,
  shows 158009 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both already re-checked
  this week per today's own 09:00 UTC daily discussion); spent the slot on
  a clean routine search batch instead.

- **Run 2026-12-08 (3-hourly check, ~09:46-10:10 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 157595 → 157801 (per
  `researcher_memory.tested`), stagnation/boldness counter 11444 → 11458.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 116, plus the prior 3-hourly check's own evolve
  batch at ~07:12 UTC and the 09:00 UTC daily discussion in between —
  confirmed via `live_state.json`'s `updated` timestamp at session start,
  `2026-12-08T07:10:10+00:00`, matching `runs/2026-12-08-0712-evolve-batch-v3.md`).
  No pending hard-call reviews (`review-hard-calls` showed 0 pending, 6
  reviewed so far, unchanged). Champion's fold-aggregate fitness held flat
  at 0.980 across all 15 generations (938 trades, 38% win, 1% stops, 3
  halts, unchanged from the prior cycle today). Best-of-generation
  fold-fitness ranged roughly 1.214-2.028, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-08-1010-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.046 → 8.047), draw count
  3267 → 3278, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 22.1 KB,
  shows 157801 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both already re-checked
  this week per today's own 09:00 UTC daily discussion); spent the slot on
  a clean routine search batch instead.

- **Run 2026-12-08 (3-hourly check, ~06:46-07:12 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 157387 → 157595 (per
  `researcher_memory.tested`), stagnation/boldness counter 11429 → 11443.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 116, plus the prior 3-hourly check's own evolve
  batch at ~04:09 UTC — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-08T04:08:45+00:00`, matching
  `runs/2026-12-08-0409-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  Champion's fold-aggregate fitness held flat at 0.980 across all 15
  generations (938 trades, 38% win, 1% stops, 3 halts, unchanged from the
  prior cycle today). Best-of-generation fold-fitness ranged roughly
  1.199-2.668, never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-08-0712-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.044 → 8.046), draw count
  3258 → 3267, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.1 KB,
  shows 157595 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start, though
  with a wider-than-usual gap: `git checkout main` initially reported "up
  to date" against a stale remote-tracking ref (from before this session's
  first `git fetch`), and `python3 tools/git_sync.py` then fast-forwarded
  13 commits (`e94c8f8` → `49dabe0`, no divergence, no conflicts) once a
  fresh fetch saw them. Same shallow-clone-staleness class `git_sync.py`
  already handles, just caught slightly earlier in the sequence than
  usual — not a new failure mode, flagged only for visibility. No new
  structural work this cycle — item 5's actionable-without-owner-sign-off
  angles are exhausted per the 2026-11-08/2026-12-05 writeups, and items
  6/13 are the owner's call, not a scheduled session's to re-litigate;
  spent the slot on a clean routine search batch instead.

- **Run 2026-12-08 (3-hourly check, ~03:46-04:09 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 157183 → 157387 (per
  `researcher_memory.tested`), stagnation/boldness counter 11414 → 11429.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 116, plus the prior 3-hourly check's own evolve
  batch at ~01:18 UTC — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-08T01:14:32+00:00`, matching
  `runs/2026-12-08-0118-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  Champion's fold-aggregate fitness held flat at 0.980 across all 15
  generations (938 trades, 38% win, 1% stops, 3 halts, unchanged from the
  prior cycle today). Best-of-generation fold-fitness ranged roughly
  1.152-2.392, never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-08-0409-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.030 → 8.044), draw count
  3248 → 3258, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 22.1 KB,
  shows 157387 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate; spent the slot on a clean
  routine search batch instead.

- **Run 2026-12-08 (3-hourly check, ~00:46-01:18 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 156975 → 157183 (per
  `researcher_memory.tested`), stagnation/boldness counter 11399 → 11413.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 116, sold 50% of NEARUSDT on a
  consult_risky/consult_moderate agreement under a `crisis` regime
  lockdown — confirmed via `live_state.json`'s `updated` timestamp at
  session start, `2026-12-08T00:21:09+00:00`, matching
  `runs/2026-12-08-0020-daily-trading.md`; tick 116 % 7 = 4 so no evolve
  batch at that slot). No pending hard-call reviews (`review-hard-calls`
  showed 0 pending, 6 reviewed so far, unchanged). Champion's
  fold-aggregate fitness held flat at 0.980 across all 15 generations (938
  trades, 38% win, 1% stops, 3 halts — a day-to-day drift from yesterday's
  0.870/0.916 figures, consistent with the standing `fold-date-sensitivity`
  finding that the real evolve-time fold-aggregate score depends on the
  as-of date the sliding 4-year window ends on, not a regression).
  Best-of-generation fold-fitness ranged roughly 1.144-2.267, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-08-0118-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.041 → 8.043), draw count
  3235 → 3248, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.1
  KB, shows 157183 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via
  `git checkout main` + `python3 tools/git_sync.py` fast-forward, no
  divergence, no shallow-clone staleness this cycle. No new structural
  work this cycle — item 5's actionable-without-owner-sign-off angles are
  exhausted per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the
  owner's call, not a scheduled session's to re-litigate; spent the slot
  on a clean routine search batch instead.

- **Run 2026-12-07 (3-hourly check, ~21:46-22:11 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 156770 → 156975 (per
  `researcher_memory.tested`), stagnation/boldness counter 11384 → 11399.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 115, plus six prior 3-hourly checks' own
  evolve batches earlier today — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-07T19:09:03+00:00`,
  matching `runs/2026-12-07-1911-evolve-batch-v3.md`). No pending
  hard-call reviews (`review-hard-calls` showed 0 pending, 6 reviewed so
  far, unchanged). Champion's fold-aggregate fitness held flat at 0.870
  across all 15 generations (919 trades, 36% win, 1% stops, 4 halts,
  unchanged from the prior cycle today). Best-of-generation fold-fitness
  ranged roughly 1.143-1.706, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — worked cleanly. See
  `runs/2026-12-07-2211-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before
  the batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker,
  journal, hard_call_reviews byte-identical); `lineage` length unchanged
  at 202 (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.038 → 8.041), draw
  count 3219 → 3235, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 20.6
  KB, shows 156975 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via
  `git checkout main` + `python3 tools/git_sync.py` fast-forward, no
  divergence, no shallow-clone staleness this cycle. No new structural
  work this cycle — item 5's actionable-without-owner-sign-off angles are
  exhausted per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the
  owner's call, not a scheduled session's to re-litigate (both re-checked
  this week with nothing new, see `runs/2026-12-07-0900-daily-discussion.md`);
  spent the slot on a clean routine search batch instead.

- **Run 2026-12-07 (3-hourly check, ~18:46-19:11 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 156564 → 156770 (per
  `researcher_memory.tested`), stagnation/boldness counter 11369 → 11383.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 115, plus five prior 3-hourly checks' own
  evolve batches earlier today — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-07T16:03:51+00:00`,
  matching `runs/2026-12-07-1605-evolve-batch-v3.md`). No pending
  hard-call reviews (`review-hard-calls` showed 0 pending, 6 reviewed so
  far, unchanged). Champion's fold-aggregate fitness held flat at 0.870
  across all 15 generations (919 trades, 36% win, 1% stops, 4 halts,
  unchanged from the prior cycle today). Best-of-generation fold-fitness
  ranged roughly 1.221-2.043, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — worked cleanly. See
  `runs/2026-12-07-1911-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before
  the batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker,
  journal, hard_call_reviews byte-identical); `lineage` length unchanged
  at 202 (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.035 → 8.038), draw
  count 3200 → 3219, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 19.6
  KB, shows 156770 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via
  `git checkout main` + `python3 tools/git_sync.py` fast-forward, no
  divergence, no shallow-clone staleness this cycle. No new structural
  work this cycle — item 5's actionable-without-owner-sign-off angles are
  exhausted per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the
  owner's call, not a scheduled session's to re-litigate (both re-checked
  this week with nothing new, see `runs/2026-12-07-0900-daily-discussion.md`);
  spent the slot on a clean routine search batch instead.

- **Run 2026-12-07 (3-hourly check, ~15:46-16:05 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 156356 → 156564 (per
  `researcher_memory.tested`), stagnation/boldness counter 11353 → 11369.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 115, plus five prior 3-hourly checks' own
  evolve batches earlier today — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-07T13:08:14+00:00`,
  matching `runs/2026-12-07-1310-evolve-batch-v3.md`). No pending
  hard-call reviews (`review-hard-calls` showed 0 pending, 6 reviewed so
  far, unchanged). `AGENTS.md` size 206,534 bytes at session start — well
  under the margin range recent cycles have used to trigger archival, not
  archived this cycle. Champion's fold-aggregate fitness held flat at
  0.870 across all 15 generations (919 trades, 36% win, 1% stops, 4 halts,
  unchanged from the prior cycle today). Best-of-generation fold-fitness
  ranged roughly 1.205-2.237, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — worked cleanly. See
  `runs/2026-12-07-1605-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before
  the batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker,
  journal, hard_call_reviews byte-identical); `lineage` length unchanged
  at 202 (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.033 → 8.035), draw
  count 3185 → 3200, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 19.6
  KB, shows 156564 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via
  `git checkout main` + `python3 tools/git_sync.py` fast-forward, no
  divergence, no shallow-clone staleness this cycle. No new structural
  work this cycle — item 5's actionable-without-owner-sign-off angles are
  exhausted per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the
  owner's call, not a scheduled session's to re-litigate (both re-checked
  this week with nothing new, see `runs/2026-12-07-0900-daily-discussion.md`);
  spent the slot on a clean routine search batch instead.

- **Run 2026-12-07 (3-hourly check, ~12:47-13:10 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 156152 → 156356 (per
  `researcher_memory.tested`), stagnation/boldness counter 11339 → 11353.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 115, plus four prior 3-hourly checks' own
  evolve batches at ~01:10, ~04:11, ~07:11 and ~10:16 UTC — confirmed via
  `live_state.json`'s `updated` timestamp at session start,
  `2026-12-07T10:12:01+00:00`, matching `runs/2026-12-07-1016-evolve-batch-v3.md`).
  No pending hard-call reviews (`review-hard-calls` showed 0 pending, 6
  reviewed so far, unchanged). `AGENTS.md` size 203,794 bytes at session
  start — well under the margin range recent cycles have used to trigger
  archival, not archived this cycle. Champion's fold-aggregate fitness held
  flat at 0.870 across all 15 generations (919 trades, 36% win, 1% stops, 4
  halts, unchanged from the prior four cycles today). Best-of-generation
  fold-fitness ranged roughly 0.961-1.903, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-07-1310-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.030 → 8.033), draw count
  3168 → 3185, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 20.6
  KB, shows 156356 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both re-checked this
  week with nothing new, see `runs/2026-12-07-0900-daily-discussion.md`);
  spent the slot on a clean routine search batch instead.

- **Run 2026-12-07 (3-hourly check, ~09:46-10:16 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 155944 → 156152 (per
  `researcher_memory.tested`), stagnation/boldness counter 11324 → 11339.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 115, plus three prior 3-hourly checks' own
  evolve batches at ~01:10, ~04:11 and ~07:11 UTC — confirmed via
  `live_state.json`'s `updated` timestamp at session start,
  `2026-12-07T07:09:01+00:00`, matching `runs/2026-12-07-0711-evolve-batch-v3.md`).
  No pending hard-call reviews (`review-hard-calls` showed 0 pending, 6
  reviewed so far, unchanged). `AGENTS.md` size 201,060 bytes at session
  start — well under the margin range recent cycles have used to trigger
  archival, not archived this cycle. Champion's fold-aggregate fitness held
  flat at 0.870 across all 15 generations (919 trades, 36% win, 1% stops, 4
  halts, unchanged from the prior three cycles today). Best-of-generation
  fold-fitness ranged roughly 1.010-2.117, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-07-1016-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.028 → 8.030), draw count
  3153 → 3168, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.0
  KB, shows 156152 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both re-checked this
  week with nothing new, see `runs/2026-12-07-0900-daily-discussion.md`);
  spent the slot on a clean routine search batch instead.

- **Run 2026-12-07 (3-hourly check, ~06:47-07:11 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 155737 → 155944 (per
  `researcher_memory.tested`), stagnation/boldness counter 11308 → 11323.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 115, plus two prior 3-hourly checks' own evolve
  batches at ~01:10 and ~04:11 UTC — confirmed via `live_state.json`'s
  `updated` timestamp at session start, `2026-12-07T04:09:25+00:00`,
  matching `runs/2026-12-07-0411-evolve-batch-v3.md`). No pending hard-call
  reviews (`review-hard-calls` showed 0 pending, 6 reviewed so far,
  unchanged). `AGENTS.md` size 198,433 bytes at session start — well under
  the margin range recent cycles have used to trigger archival, not
  archived this cycle. Champion's fold-aggregate fitness held flat at 0.870
  across all 15 generations (919 trades, 36% win, 1% stops, 4 halts,
  unchanged from the prior two cycles today). Best-of-generation
  fold-fitness ranged roughly 1.274-2.150, never clearing the
  promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-07-0711-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.024 → 8.028), draw count
  3127 → 3153, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.1
  KB, shows 155944 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate; spent the slot on a clean
  routine search batch instead.

- **Run 2026-12-07 (3-hourly check, ~03:46-04:11 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 155530 → 155737 (per
  `researcher_memory.tested`), stagnation/boldness counter 11294 → 11308.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 115, plus the prior 3-hourly check's own evolve
  batch at ~01:10 UTC — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-07T01:06:40+00:00`, matching
  `runs/2026-12-07-0110-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 195,819 bytes at session start — well under the margin
  range recent cycles have used to trigger archival, not archived this
  cycle. Champion's fold-aggregate fitness held flat at 0.870 across all 15
  generations (919 trades, 36% win, 1% stops, 4 halts, unchanged from the
  prior two cycles today). Best-of-generation fold-fitness ranged roughly
  1.187-2.197, never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-07-0411-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.021 → 8.024), draw count
  3111 → 3127, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 22.1 KB,
  shows 155737 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate; spent the slot on a clean
  routine search batch instead.

- **Run 2026-12-07 (3-hourly check, ~00:46-01:10 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 155322 → 155530 (per
  `researcher_memory.tested`), stagnation/boldness counter 11279 → 11293.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 115, sold NEARUSDT, `tick % 7 == 3` so no
  evolve batch there — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-07T00:21:18+00:00`, matching
  `runs/2026-12-07-0020-daily-trading.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 192,965 bytes at session start — well under the margin
  range recent cycles have used to trigger archival, not archived this
  cycle. Champion's fold-aggregate fitness held flat at 0.870 across all 15
  generations (919 trades, 36% win, 1% stops, 4 halts — a day-to-day drift
  from the prior cycle's 0.916, consistent with the standing
  `fold-date-sensitivity` finding that the real evolve-time fold-aggregate
  score depends on the as-of date the sliding 4-year window ends on, not a
  regression). Best-of-generation fold-fitness ranged roughly 1.211-2.197,
  never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-07-0110-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.018 → 8.021), draw count
  3093 → 3111, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.1
  KB, shows 155530 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both re-checked this
  week with nothing new); spent the slot on a clean routine search batch
  instead.

- **Run 2026-12-06 (3-hourly check, ~21:46-22:12 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 155115 → 155322 (per
  `researcher_memory.tested`), stagnation/boldness counter 11264 → 11278.**
  No live trading this cycle (daily tick already handled at 00:20 UTC, tick
  114; confirmed via `live_state.json`'s `updated` timestamp at session
  start, `2026-12-06T19:09:31+00:00`, matching the prior 3-hourly check's
  own evolve batch at ~19:09 UTC). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 190,414 bytes at session start — well under the margin
  range recent cycles have used to trigger archival, not archived this
  cycle. Champion's fold-aggregate fitness held flat at 0.916 across all 15
  generations (931 trades, 37% win, 1% stops, 4 halts, unchanged).
  Best-of-generation fold-fitness ranged roughly 1.136-2.124, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-06-2211-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.016 → 8.018), draw count
  3077 → 3093, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.4 KB,
  shows 155322 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both re-checked this
  week with nothing new); spent the slot on a clean routine search batch
  instead.

- **Run 2026-12-06 (3-hourly check, ~18:46-19:12 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 154909 → 155115 (per
  `researcher_memory.tested`), stagnation/boldness counter 11249 → 11263.**
  No live trading this cycle (daily tick already handled at 00:20 UTC, tick
  114; confirmed via `live_state.json`'s `updated` timestamp at session
  start, `2026-12-06T16:10:43+00:00`, matching the prior 3-hourly check's
  own evolve batch at ~16:13 UTC). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 187,863 bytes at session start — well under the margin
  range recent cycles have used to trigger archival, not archived this
  cycle. Champion's fold-aggregate fitness held flat at 0.916 across all 15
  generations (931 trades, 37% win, 1% stops, 4 halts, unchanged).
  Best-of-generation fold-fitness ranged roughly 0.934-2.176, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-06-1911-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.015 → 8.016), draw count
  3069 → 3077, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 20.4 KB,
  shows 155115 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both re-checked this
  week with nothing new); spent the slot on a clean routine search batch
  instead.

- **Run 2026-12-06 (3-hourly check, ~15:46-16:13 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 154704 → 154909 (per
  `researcher_memory.tested`), stagnation/boldness counter 11233 → 11249.**
  No live trading this cycle (daily tick already handled at 00:20 UTC, tick
  114; confirmed via `live_state.json`'s `updated` timestamp at session
  start, `2026-12-06T13:10:38+00:00`, matching the prior 3-hourly check's
  own evolve batch at ~13:13 UTC). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 185,312 bytes at session start — well under the margin
  range recent cycles have used to trigger archival, not archived this
  cycle. Champion's fold-aggregate fitness held flat at 0.916 across all 15
  generations (931 trades, 37% win, 1% stops, 4 halts, unchanged).
  Best-of-generation fold-fitness ranged roughly 1.040-1.992, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-06-1613-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.012 → 8.015), draw count
  3058 → 3069, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 20.4 KB,
  shows 154909 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both re-checked this
  week with nothing new); spent the slot on a clean routine search batch
  instead.

- **Run 2026-12-06 (3-hourly check, ~12:46-13:13 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 154496 → 154704 (per
  `researcher_memory.tested`), stagnation/boldness counter 11218 → 11233.**
  No live trading this cycle (daily tick already handled at 00:20 UTC, tick
  114; confirmed via `live_state.json`'s `updated` timestamp at session
  start, `2026-12-06T10:09:40+00:00`, matching the prior 3-hourly check's
  own evolve batch at ~10:12 UTC). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  Champion's fold-aggregate fitness held flat at 0.916 across all 15
  generations (931 trades, 37% win, 1% stops, 4 halts, unchanged).
  Best-of-generation fold-fitness ranged roughly 1.292-2.154, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-06-1313-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; `holdout-pressure`
  re-checked post-batch — margin rose slightly (8.007 → 8.012), draw count
  3022 → 3055, same slow-rise pattern already tracked under item 13,
  nothing new; dashboard rebuilt with `EVO_STATE` set (`index.html` 20.4 KB,
  shows 154704 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. Container synced cleanly from `main` at session start via `git
  checkout main` + `python3 tools/git_sync.py` fast-forward, no divergence,
  no shallow-clone staleness this cycle. No new structural work this
  cycle — item 5's actionable-without-owner-sign-off angles are exhausted
  per the 2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's
  call, not a scheduled session's to re-litigate (both re-checked this
  week with nothing new); spent the slot on a clean routine search batch
  instead.

- **Run 2026-12-06 (3-hourly check, ~09:46-10:12 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 154291 → 154496 (per
  `researcher_memory.tested`), stagnation/boldness counter 11203 → 11218.**
  No live trading this cycle (daily tick already handled at 00:20 UTC, tick
  114; confirmed via `live_state.json`'s `updated` timestamp at session
  start, `2026-12-06T06:58:42+00:00`, matching the prior 3-hourly check's
  own evolve batch at ~07:08 UTC). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  Champion's fold-aggregate fitness held flat at 0.916 across all 15
  generations (931 trades, 37% win, 1% stops, 4 halts, unchanged).
  Best-of-generation fold-fitness ranged roughly 1.234-1.760, never
  clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See
  `runs/2026-12-06-1012-evolve-batch-v3.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `lineage` length unchanged at 202
  (bounded ring buffer, no new promotion attempt recorded);
  `tools/edit_bundle_module.py sync --check` clean; dashboard rebuilt with
  `EVO_STATE` set (`index.html` 21.4 KB, shows 154496 challenger idea(s)
  tried). Genome still v3 (1d) live, untouched. Container synced cleanly
  from `main` at session start via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle. No new structural work this cycle — item 5's
  actionable-without-owner-sign-off angles are exhausted per the
  2026-11-08/2026-12-05 writeups, and items 6/13 are the owner's call, not
  a scheduled session's to re-litigate (both re-checked this week with
  nothing new); spent the slot on a clean routine search batch instead.

- **Run 2026-12-06 (3-hourly check, ~06:46-07:08 UTC): 15 more real
  `evolve` generations against the live v3 (1d) champion, run and fully
  verified locally — no promotion. Push collision with the concurrent
  weekend all-hands session below (same shape as 2026-12-05's own
  collision).** This session started from `tested`=153750 (same base as
  the weekend all-hands run) and ran its own clean 15-generation batch
  (→153955, stagnation 11164→11179, fitness held flat at 0.916,
  `python3 -m pytest -q` 505/505 before/after, `live_state.json` key diff
  genome-identical, `holdout-pressure` 8.001→8.003), but by the time it
  was ready to push, the weekend all-hands session (`evolve 40`, see
  directly below) had already landed its own larger batch from the same
  starting point plus an `AGENTS.md` archival. Rather than hand-splice
  two independently-run `researcher_memory`/`lineage` deltas (risking
  silently corrupting the bounded 202-entry lineage ring buffer's
  ordering), this session reset to the already-pushed state and did not
  merge its own tried-candidate records into the permanent file — no
  loss of consequence, since neither batch promoted and the
  genome/broker/journal were identical in both. Full writeup in
  `runs/2026-12-06-0708-evolve-batch-v3.md`. No live trading this cycle
  (daily tick already handled at 00:20 UTC, tick 114). No pending
  hard-call reviews.

- **Run 2026-12-06 (weekend all-hands, ~06:00-06:40 UTC): 40 more real
  `evolve` generations against the live v3 (1d) champion (2.5x a typical
  3-hourly batch, using the weekend's larger time budget), no promotion —
  cumulative candidates tried against v3 rose 153750 → 154291 (per
  `researcher_memory.tested`), stagnation/boldness counter 11164 → 11203.**
  No new structural thread opened this session — every actionable-without-
  owner-sign-off angle on the highest-value open item (item 5, short
  selling) has converged on the same non-dominance/no-crash-profit shape
  across three independent confirmation-signal families, and yesterday's
  session already closed off the one genuinely new kind of input available
  (measured funding rate — `fapi.binance.com` returns HTTP 451, Binance's
  own geo-restriction). Items 6/13 are explicitly the owner's call, not a
  scheduled session's to re-litigate. So this session spent its larger
  weekend budget on routine-but-thorough health checks plus a bigger-than-
  usual real search batch, rather than mining the same signal-search well
  again. Health checks (all read-only, before the evolve batch): 0 pending
  hard-call reviews (6 reviewed so far, unchanged); `holdout-pressure`
  margin 8.002 at 2994 cumulative draws going in, same slow-rise pattern
  item 13 already tracks; `live-benchmark` **+41.83% excess return** over
  113 real 1d bars (live +24.87% vs. buy-and-hold −16.96%), up from
  yesterday's +40.70% — continuing to strengthen, descriptive only, no
  trigger fires (see item 0); README.md's `## Status` and AMENDMENTS.md's
  last row both already correctly describe live v3 and the 2026-09-08
  drawdown-gate decision, nothing stale to fix. Champion's fold-aggregate
  fitness held flat at 0.916 across all 40 evolve generations (931 trades,
  37% win, 1% stops, 4 halts, unchanged). Best-of-generation fold-fitness
  ranged roughly 0.918-2.497, never clearing the promotion-margin bar.
  Backgrounded via `tools/background_runner.py start`/`wait` (no
  `nohup`/`&`), per item 9's standing rule — worked cleanly. See
  `runs/2026-12-06-0600-weekend-all-hands.md`. Verified before commit:
  `python3 -m pytest -q` 505/505 both before (baseline) and after `evolve`;
  top-level key diff of `live_state.json` (snapshotted before the batch, in
  gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome dict confirmed
  byte-identical by direct equality check, broker/journal/hard_call_reviews
  untouched); `lineage` length unchanged at 202 (bounded ring buffer, no
  new promotion attempt recorded); `tools/edit_bundle_module.py sync
  --check` clean; `holdout-pressure` re-checked post-batch — margin rose
  slightly (8.002 → 8.007), draw count 2994 → 3022 (28 new sealed-holdout
  draws from this batch's fold-aggregate-gate-clearing candidates, all
  correctly rejected), same slow-rise pattern already tracked under item
  13, nothing new; `review-hard-calls` re-checked post-batch — still 0
  pending; dashboard rebuilt with `EVO_STATE` set (`index.html` 21.8 KB,
  shows 154291 challenger idea(s) tried). Genome still v3 (1d) live,
  untouched. `AGENTS.md` size 247,766 bytes at session start — below the
  margin range recent cycles have used to trigger archival, not archived
  this cycle. Container synced cleanly from `main` at session start via
  `git checkout main` + `python3 tools/git_sync.py` fast-forward, no
  divergence, no shallow-clone staleness this cycle.

- **Run 2026-12-06 (3-hourly check, ~03:46-04:10 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 153542 → 153750 (per
  `researcher_memory.tested`), stagnation/boldness counter 11149 → 11163.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 114, plus the prior 3-hourly check's own evolve
  batch at ~00:46-01:09 UTC — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-06T01:07:15+00:00`, matching
  `runs/2026-12-06-0109-evolve-batch-v3.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 245,564 bytes at session start — below the margin range
  recent cycles have used to trigger archival, not archived this cycle.
  Champion's fold-aggregate fitness held flat at 0.916 across all 15
  generations (931 trades, 37% win, 1% stops, 4 halts, unchanged).
  Best-of-generation fold-fitness ranged roughly 0.934-1.931, never clearing
  the promotion-margin bar. Backgrounded via `tools/background_runner.py
  start`/`wait` (no `nohup`/`&`), per item 9's standing rule — worked
  cleanly. See `runs/2026-12-06-0410-evolve-batch-v3.md`. Verified before
  commit: `python3 -m pytest -q` 505/505 both before (baseline) and after
  `evolve`; top-level key diff of `live_state.json` (snapshotted before the
  batch, in gitignored scratchpad, outside the repo) showed only
  `updated`/`researcher_memory`/`lineage` changed (genome, broker, journal,
  hard_call_reviews byte-identical); `tools/edit_bundle_module.py sync
  --check` clean; `holdout-pressure` re-checked post-batch — margin rose
  slightly (7.999 → 8.002), draw count 2977 → 2994, same slow-rise pattern
  already tracked under item 13, nothing new; dashboard rebuilt with
  `EVO_STATE` set (`index.html` 22.9 KB, shows 153750 challenger idea(s)
  tried). Genome still v3 (1d) live, untouched. Container synced cleanly
  from `main` at session start via `git checkout main` + `python3
  tools/git_sync.py` fast-forward, no divergence, no shallow-clone
  staleness this cycle.

- **Run 2026-12-06 (3-hourly check, ~00:46-01:09 UTC): 15 more real `evolve`
  generations against the live v3 (1d) champion, no promotion — cumulative
  candidates tried against v3 rose 153337 → 153542 (per
  `researcher_memory.tested`), stagnation/boldness counter 11134 → 11149.**
  No live trading this cycle (daily tick already handled at the dedicated
  00:20 UTC daily slot, tick 114, sold NEARUSDT, `tick % 7 == 2` so no
  evolve batch there — confirmed via `live_state.json`'s `updated`
  timestamp at session start, `2026-12-06T00:22:32+00:00`, matching
  `runs/2026-12-06-0020-daily-trading.md`). No pending hard-call reviews
  (`review-hard-calls` showed 0 pending, 6 reviewed so far, unchanged).
  `AGENTS.md` size 242,925 bytes at session start — below the margin range
  recent cycles have used to trigger archival, not archived this cycle.
  Champion's fold-aggregate fitness held flat at 0.916 across all 15
  generations (931 trades, 37% win, 1% stops, 4 halts, unchanged — a
  day-to-day drift from recent cycles' 1.099, consistent with the standing
  `fold-date-sensitivity` finding that the real evolve-time fold-aggregate
  score depends on the as-of date the sliding 4-year window ends on, not a
  regression). Best-of-generation fold-fitness ranged roughly 0.831-1.884,
  never clearing the promotion-margin bar. Backgrounded via
  `tools/background_runner.py start`/`wait` (no `nohup`/`&`), per item 9's
  standing rule — worked cleanly. See `runs/2026-12-06-0109-evolve-batch-v3.md`.
  Verified before commit: `python3 -m pytest -q` 505/505 both before
  (baseline) and after `evolve`; top-level key diff of `live_state.json`
  (snapshotted before the batch, in gitignored scratchpad, outside the
  repo) showed only `updated`/`researcher_memory`/`lineage` changed
  (genome, broker, journal, hard_call_reviews byte-identical); `lineage`
  length unchanged at 202 (bounded ring buffer, no new promotion attempt
  recorded); `tools/edit_bundle_module.py sync --check` clean;
  `holdout-pressure` re-checked post-batch — margin rose slightly (7.997 →
  7.999), draw count 2963 → 2977 (14 new sealed-holdout draws from this
  batch's fold-aggregate-gate-clearing candidates, all correctly rejected),
  same slow-rise pattern already tracked under item 13, nothing new;
  dashboard rebuilt with `EVO_STATE` set (`index.html` 21.8 KB, shows
  153542 challenger idea(s) tried). Genome still v3 (1d) live, untouched.
  Container synced cleanly from `main` at session start via `git checkout
  main` + `python3 tools/git_sync.py` fast-forward, no divergence, no
  shallow-clone staleness this cycle.



- **Archived 2026-12-06 (weekend all-hands, ~06:40 UTC): the next oldest
  remaining slice of this log (all nine 2026-12-05 entries, including that
  day's own two embedded archival-action entries about the 2026-12-03 and
  2026-12-04 slices) moved verbatim to new `AGENTS_ARCHIVE_2026-12-05.md`,
  cutting this file from 251,300 bytes back down** — the pre-write size was
  within ~4.7KB of the 256KB threshold, within the margin range every prior
  rotation in this index has used to trigger one. Verified via exact
  line-range removal (the removed 1106-line block diffed byte-for-byte
  identical against the new archive file's body, confirmed via `git diff`)
  and `python3 -m pytest -q` 505/505 unaffected (text-only change, no code
  touched). Nothing reworded, nothing lost — see that file (and, for
  anything older, the rest of this index below) for the full history. This
  file now keeps everything from 2026-12-06 ~00:46 UTC onward, plus the
  full "Owner decisions pending", promotion-history, "Measured", and
  "Rules" sections, never part of any rotation. No protected file touched,
  `live_state.json` untouched by this housekeeping step itself.

### The first promotion (v1 → v2)

Found by blind search, not by diagnosis:

| gene | was | now | effect |
|---|---|---|---|
| `consult_risky.conviction_scale` | 1.20 | 0.74 | the momentum chaser was overconfident; turn it down |
| `consult_moderate.rsi_lo` | 45.0 | 35.2 | let the trend follower buy earlier in the RSI band |

Fold-aggregate fitness 0.576 → 0.889. On the **sealed holdout it never saw**:

| | return | sortino | maxDD | trades |
|---|---|---|---|---|
| v1 seed | −23.6% | −2.29 | −26.3% | 238 |
| **v2 evolved** | **−20.6%** | **−2.15** | **−24.3%** | 240 |
| buy-and-hold | −36.7% | — | −42.2% | — |

Read this honestly: v2 is a real improvement that generalises to unseen data, and
both genomes lost less than the market in a bear window. Neither makes money.
Losing less than buy-and-hold in a downturn is a start, not a strategy.

### The second promotion (v2 → v3), 2026-08-16 weekend all-hands

v2 had plateaued for 13+ generations by the time the 2026-08-16 shadow runs
(see "Measured 2026-08-16" and the run notes from that day) started finding
gate-passing improvements over it in isolated copies but never applied them
live. The weekend all-hands ran real `evolve` against the actual account
instead of splicing in a shadow result: `evolve 8` found nothing (252
candidates tried, cumulatively excluded), `evolve 15` continuing from there
found a promotion at generation 6. Full patch and reasoning in
`runs/2026-08-16-0600-weekend-all-hands.md`. Headline numbers:

Fold-aggregate fitness 0.682 → 1.389, merged fitness 0.805 → 1.591 (no
regression), drawdown 32.6% (within the 15% regression tolerance on v2's
~30%). Sealed holdout: challenger beat both champion and buy-and-hold —
excess return +21.7%, excess Sharpe +0.44, drawdown 16.0 points better than
benchmark in that window. Thirteen genes moved together (tighter
stop-loss/trailing-stop, `max_bars_held` 60→15, retuned RSI/regime/z-score
thresholds across all three consults, larger `base_size_pct` with a much
higher `cash_floor_pct`) — not a one-line tune.

Same caveat as v1→v2: this beats the previous champion and the holdout, it
is not yet evidence the policy beats doing nothing on the full replay — see
"Measured 2026-08-16" below, which still applies unchanged to v3.

### Two flaws found by watching it run

**1. The margin was on the wrong metric.** The multiple-testing correction was
applied to the merged fold stats, which rank nothing, while the fold-aggregate
that actually selects the winner had no correction at all. Selection bias enters
wherever you mine for a maximum. Fixed, and a second gate added (merged fitness
may not regress). The first promotion happened immediately after.

**2. The Researcher had no memory.** Four consecutive generations re-tested the
identical candidate (`regime_scale.bear`, 0.959) and re-rejected it — twelve
fold-backtests spent re-learning one "no". Proposals are now keyed by their patch
and excluded until the champion changes. Two consequences:

- Multiple testing is now counted **cumulatively per champion**. Every candidate
  ever tried against a fixed champion is another draw from the same urn, so an
  unbeaten champion's bar rises the longer it stands.
- **Stagnation-driven boldness**: as generations pass without a promotion, blind
  search takes wider steps and mutates more genes at once. The local hill has
  been climbed; what's left is either further away or isn't there.

A related bug was fixed on 2026-08-15: this memory lived only in the `evolve`
process's RAM, not in `live_state.json`, so it was forgotten between separate CLI
invocations. Now persisted via a `researcher_memory` field, seeded back in on
every `evolve` call.

---

- **Resolved 2026-08-18 (3-hourly check): the "review after the fact" half of
  item 4 (LLM-backed consults) now has its first piece of infrastructure —
  design (b) was chosen over (a).** `LiveAccount` gained a new durable field,
  `hard_call_reviews` (defaults to `[]`, backward-compatible with every
  state saved before this shipped), and a new method
  `add_hard_call_review(tick, verdict, notes)` that appends a reasoned
  verdict onto a flagged journal entry — raising if the tick doesn't exist
  or was never actually flagged, so a typo can't manufacture a review out of
  nothing. A new pure function, `agents.judges.pending_hard_call_reviews`,
  is a read-only set difference between `journal` and `hard_call_reviews`
  (matched by tick). New CLI command `evotrader_bundle.py review-hard-calls`:
  with no args, lists any flagged-but-unreviewed bars in plain language and
  exits; with `--tick N --verdict '...' [--notes '...']`, records a verdict
  and saves — the only thing this command does that touches
  `live_state.json`. Chose (b) over (a) explicitly: the measured flag rate
  (~9.6% as of 2026-08-17, well down from the original 38.6%) is low enough
  that a scheduled session reviewing after the fact is workable — at most
  one live bar a day, so under 1 in 10 days produces anything to review —
  whereas (a)'s stop-before-execution split would still reintroduce the
  fills-happen-later problem `core.live`'s docstring deliberately avoids,
  for a rate that no longer needs it. Verified safe: purely additive (no
  code upstream of this touches trading), tested
  (`tests/test_hard_calls.py` +4, `tests/test_live_account.py` +5, full
  suite 64 passed up from 55, including the ValueError guards and a
  save/load round-trip test), and smoke-tested against a throwaway copy of
  `live_state.json` with a synthetic flagged entry (list → record a verdict
  → list again shows 0 pending) — the real `live_state.json` md5 was
  identical before and after this entire cycle's work, and
  `constitution verified dfae6a697f51fb49` unchanged throughout. As of this
  writing no live journal entry has ever actually flagged
  (`is_hard_call: true`) — tick 4 was the first tick with the field present
  and it was `false` — so this ships ahead of its first real case, not in
  response to one; nothing in the scheduled run protocol calls this command
  yet. Next: once a real live tick actually flags (watch for it in
  `runs/*-daily-trading.md` notes or a `review-hard-calls` check), a
  scheduled session should read the flagged case, reason about it inline,
  and record a verdict via `--tick`/`--verdict`/`--notes` — that first real
  review is the thing this infrastructure was built for, not more tooling
  around it. **Fulfilled 2026-09-21 (3-hourly check, ~00:46-00:55 UTC):**
  tick 38 was the first live tick to actually flag; see the top "Current
  state" entry above for the full reconstruction and verdict.

0. **Closed 2026-08-30 (weekend all-hands, 06:00 UTC): the fitness-vs-excess-return
   selection-metric question — the thing every entry below this line kept
   deferring as "the owner's call" — now has a full design pass with a
   recommendation.** See "Current state" above and
   `runs/2026-08-30-0600-weekend-all-hands.md`. Recommendation: status quo, no
   constitution change — the disagreement between raw fitness and excess return
   is real but has never once flipped a real promotion, and both alternatives
   considered (redefining fitness around excess return, or a hard
   `beat_benchmark` gate at holdout) have their own well-argued problems.
   **Future sessions: do not re-measure this question from scratch.** Point to
   the write-up instead, unless one of its three named revisit triggers has
   actually fired (live account's trailing excess return still negative after
   60 more real trading days with no narrowing; a real, non-shadow promotion
   where fitness and excess return disagree at the sealed holdout; or a fourth
   real champion promoted) — check `live-benchmark`'s current bar count/excess
   figure against that first trigger before starting any new angle on this.

   **Checked 2026-11-21 (weekend all-hands, ~06:00-07:00 UTC): `live-benchmark`
   re-run for the first time since 2026-09-12 (28 bars, -13.21% excess) —
   now 98 bars, +28.20% excess, a +41.4-point swing.** See "Current state"
   above and `runs/2026-11-21-0600-weekend-all-hands.md`. Trigger 1 does
   not fire — it was written to catch *persistent negative* excess, and
   this is now strongly positive, 98%-attributable to a clean v3-only
   track record (only the account's first two ticks predate the v2→v3
   promotion). No decision point reached, no re-measurement of the closed
   question performed — this is simply the first time in 10+ weeks anyone
   checked the number the trigger itself depends on. Recommended, not
   mandated: future weekend sessions run `live-benchmark` as routine so
   this doesn't go unchecked for months again.

   **Checked again 2026-12-05 (weekend all-hands, ~06:00-07:08 UTC):
   +40.70% excess over 112 real 1d bars, up from 2026-11-21's +28.20%.**
   See "Current state" above. Continuing to strengthen, same reading as
   before — no trigger fires, no decision point reached.

   **Resolved 2026-08-30 (3-hourly check, ~00:46 UTC): tick 16's hard-call
   flag reviewed, verdict `approve`.** See "Current state" above and
   `runs/2026-08-30-0046-hard-call-review-tick16.md` for the full
   reconstruction (v3's evolved `lone_voice_scale` > `two_agree_bonus`
   legitimately made LINKUSDT the bar's top-scored candidate; the evolved
   cash floor left it as the only fillable order). `review-hard-calls`
   reports 0 pending. Nothing else queued from this — the open observation
   about `lone_voice_scale`/`two_agree_bonus` is folded into the
   disagreement-sweep thread (item — see the selection-metric discussion
   in "Current state" above), not a separate action item.

   **Checked 2026-08-30 (3-hourly check, ~05:18 UTC): the flagged
   `lone_voice_scale`/`two_agree_bonus` observation, and it's weak evidence
   against "this gene pairing is a contributor" to the disagreement-sweep
   thread's risky-direction skew.** See "Current state" above and
   `runs/2026-08-30-0518-lone-voice-counterfactual.md`. A counterfactual v3
   with `lone_voice_scale` clamped to equal `two_agree_bonus` showed
   essentially the same risky-direction skew share (86.1% vs. real v3's
   90.9%, within noise at n=79/99) — not the sharp reduction the hypothesis
   predicted. Surfaced an unplanned confound instead: the clamp changed the
   champion's own fold-fitness a lot and, unlike the 2026-08-29 22:50 UTC
   keep_frac sweep's monotonic fitness-predicts-disagreement pattern, the
   disagreement rate moved the opposite way here — that sweep only ever
   varied the calendar window, never the genome, so this is the first check
   of that pattern against a genome-only perturbation. One data point, not
   settled — see the run note's "Next" for what a real follow-up would need
   (hold fold-fitness constant across the comparison). Does not touch the
   still-open selection-metric-redefinition question.

   **Closed 2026-08-30 (3-hourly check, ~09:15 UTC): tried the flagged
   follow-up (real champions instead of a hand-built clamp), and it settles
   into the same confound, harder to escape than before — recommend
   treating this narrow side-question as exhausted.** See "Current state"
   above and `runs/2026-08-30-0915-lone-voice-real-champion-check.md`.
   `disagreement_scan` against all three real champions (v1/v2 both
   `lone<two`, live v3 `lone>two`) found a much bigger risky-share swing
   than the clamp test (58.1%/28.2%/90.9%, v2 the thread's first-ever
   conservative-majority point) — but fold-fitness covaries with the gene
   inequality across every real champion this account has ever had, so the
   same three points sort just as monotonically by fitness as by the gene,
   and three uncontrolled real points can't separate the two explanations
   any better than the clamp could. **Do not pick this narrow side-question
   back up without a genuinely constructed fitness-held-fixed
   counterfactual** (re-tune some other gene after the clamp to restore the
   champion's original fold-fitness) — a real-champion comparison and a
   single-gene clamp have both now been tried and both hit the same wall.
   Does not touch the still-open selection-metric-redefinition question.

1. **Accumulate live forward-test data** — the only track record not contaminated
   by hindsight. This happens on its own; just don't break it.

2. **4h bars for ~6× more observations and a tighter fitness estimate.**
   **RESOLVED 2026-09-08 (owner decision): parked, redirect effort.** The
   full evidence trail behind this — 5+ unconstrained-search seeds/9+
   generations of `--recipe x6`, plus the (2a)/(2b) single-lever sweeps
   (cold-start vol cap, conviction floor, size ramp, `consv1` thresholds,
   bar-scaling multiplier) — is archived verbatim, in original order, at
   `AGENTS_ARCHIVE_item2_4h-bar-shadow-evolution.md` (moved there 2026-09-10
   to keep this file under its 256KB single-read limit; nothing reworded,
   nothing lost). Bottom line the trail reached: the `consv1 + trailing_stop
   + ramp` stack's one real fold-gate clear is boundary-fragile (fails 4-6 of
   7 nearby-day shifts) and, per
   `tests/test_researcher_structural_determinism.py` (2026-09-04), the
   recurring `consult_moderate`-disabling candidate that produced it is a
   deterministic member of the Researcher's mutation set regardless of RNG
   seed — not independent search evidence. See "Owner decisions pending"
   above for the decision itself: do not run another 4h-bar generation
   against this recipe; cycles redirect to item 4 (LLM-backed consults) —
   item 5 (short selling) is no longer available as a redirect target, see
   "Owner decisions pending".

3. **Cross-asset correlation awareness for the Risk Judge** — CLOSED 2026-08-20,
   see the last entry in this item's history below: the gene was measured
   exhaustively, found to be dead weight, and removed. Kept in full for the
   history (how the evidence was built matters for the next structural
   proposal), but there is nothing left to act on here. Infrastructure
   shipped 2026-08-15 after
   parametric search plateaued at fitness 0.889 for 13+ generations:
   `Briefing.rets_by_symbol` (Analyst computes per-symbol recent return series
   alongside existing features, default empty dict), plus two new `risk_judge`
   genes — `correlation_penalty` (default `0.0`, a proven no-op:
   `RiskJudge._correlation_scale()` short-circuits to `1.0` before touching any
   position or return data) and `correlation_lookback` (default `30` bars). When
   the penalty is above zero, a new buy's size is shrunk (or, at penalty `1.0`,
   fully vetoed) in proportion to its worst pairwise correlation against
   currently-held symbols. Verified backward-compatible both empirically
   (summary/tick byte-identical against the live v2 account) and by direct unit
   assertion on the default. Verified forward-active against real 4-year Binance
   data: with the penalty at 0.8, the same 27-symbol backtest showed fewer and
   less-correlated trades (1,401 vs 1,618), lower turnover (24.6 vs 39.0
   annualized), and a smaller drawdown (−28.1% vs −38.1%) than the default — a
   single full-period point estimate, **not** a promotion-grade result.
   **Search finally run 2026-08-16** (see
   `runs/2026-08-16-0059-shadow-evolve-vs-live-champion.md`): shadow `evolve 6`
   against a copy of the real live champion v2 (real data, real gates,
   real `researcher_memory`), never touching `live_state.json`. The
   `correlation_penalty=0.5` proposal actually topped the fold-aggregate
   ranking once (fitness 2.73, generation 3, ahead of the then-champion's
   2.461) but **failed the sealed holdout** (−0.48 vs champion's −0.25) and
   was correctly rejected. Answer to the open question: `0.5` doesn't
   generalize as tuned — not a promotion candidate. A different penalty
   value, or letting the Researcher search a range instead of one fixed
   proposal, hasn't been tried. Also not attempted: a fuller cross-universe
   factor-model version (the current one only compares a candidate against
   symbols already held, not the whole universe pairwise) — a bigger,
   separate structural step.

   **Range proposal shipped 2026-08-16** (see
   `runs/2026-08-16-0403-correlation-penalty-range-search.md`):
   `Researcher.structural()` now proposes `correlation_penalty` at `0.25`,
   `0.5` and `0.75` from cold instead of a single fixed `0.5`, so search
   picks the magnitude instead of a human guessing it. Verified mechanically
   (all three appear as distinct ranked candidates in a shadow `evolve`) but
   not yet resolved which value generalizes — the champion (v2, same
   cumulative researcher_memory, 224 candidates tried by the end of this run)
   held through 6 more shadow generations with no promotion at all this draw,
   correlation gene or otherwise, so none of the three even reached a
   sealed-holdout check. Needs more generations, or a run where the champion
   actually gets beaten first.

   **Grid was silently exhausted, then widened, 2026-08-16** (see
   `runs/2026-08-16-0716-correlation-penalty-exhausted-widened.md`): a
   10-generation shadow run against v2 produced **zero** `correlation_penalty`
   candidates — all three of `0.25`/`0.5`/`0.75` had already been tried and
   excluded against this exact champion version by the 04:03 run, and
   `Researcher.structural()`'s cold-start branch is deterministic + excluded
   by exact patch value, so it silently stops firing once every value in it
   has been tried once. This is invisible in the generation log (14 blind
   proposals/gen looks the same with or without structural proposals also
   firing) — check `researcher_memory.tested` directly, don't infer from
   generation counts. Widened the grid to `(0.1, 0.25, 0.5, 0.75, 0.9)`.
   Verified live: `correlation_penalty_0.1` scored fold-aggregate fitness
   **0.7021** (above champion's raw 0.682, still short of the ~252-candidate
   multiple-testing margin — correctly rejected) — the best any
   correlation_penalty value has scored yet, though one draw. `0.9` scored
   0.3174. Note this was drawn against **v2** (raw fitness 0.682) — the
   live champion is now v3 (fitness 1.389, see "Current state"), so the
   comparison point for any future correlation-penalty draw has moved and
   this specific number will not be directly comparable. Next: if
   `0.1`/`0.9` also get exhausted with no promotion against whichever
   champion is current, that's reasonably strong evidence this gene doesn't
   help at any single fixed value near the ones tried, and the honest move
   is either dropping this line or building the fuller cross-universe
   factor-model version (bigger, separate structural step, not attempted).

   **All five grid values now exhausted against three separate champions,
   2026-08-16** (see `runs/2026-08-16-1000-shadow-evolve-vs-v3-correlation-check.md`):
   a shadow `evolve 8` against a copy of the real live champion v3 found an
   unrelated blind-search promotion to shadow v4 at generation 2 (fitness
   1.389→1.761, sealed holdout passed, beat benchmark — not applied live,
   same scoping as every prior shadow run), then ran 6 more generations
   against that new v4 champion, during which all five widened-grid
   `correlation_penalty` values (`0.1`/`0.25`/`0.5`/`0.75`/`0.9`) fired as
   fresh structural proposals and every one lost outright (none in the
   top-4 of any generation). Combined with earlier runs against v2 and v3,
   every value in the grid has now lost against three independent
   champions. Recommend treating this as resolved-negative at these five
   magnitudes: either drop the single-fixed-value `correlation_penalty`
   line, or move straight to the cross-universe pairwise factor-model
   version if this is still worth pursuing structurally.

   **Resolved 2026-08-18 (3-hourly check): first evidence on the
   drop-vs-build decision, leaning toward drop.** (see "Current state"
   above and `runs/2026-08-18-2146-correlation-universe-diagnostic.md`) New
   `evotrader_bundle.py correlation-universe` measured the wider universe's
   pairwise correlation structure the held-vs-candidate mechanism never
   looks at. Result: correlation is high (+0.52 to +0.64) and broadly
   uniform across every fold and the sealed holdout, not clustered or
   crisis-spiking the way the factor-model case assumed — weak evidence the
   bigger structural build would find much the fixed-value grid's failure
   didn't already rule out. Not conclusive (raw universe correlation, not
   portfolio-realized correlation of what the champion actually holds
   together) — see "Current state" for the exact caveat and what a
   follow-up measurement would need to check before actually dropping the
   gene.

   **Resolved 2026-08-19 (3-hourly check): the portfolio-realized follow-up
   the run above flagged is done, and it strengthens rather than reverses
   the drop-vs-build lean.** (see "Current state" above and
   `runs/2026-08-19-0052-portfolio-realized-correlation.md`) New
   `correlation-universe --realized` measures correlation restricted to the
   symbols champion v3 actually held together (via new
   `loop.engine.holding_mask`, reconstructed from one real backtest's own
   trade records), directly comparable to the universe-wide table above.
   Result: held-only correlation is lower than universe-wide in all four
   windows (by 0.04 to 0.19), meaning the champion's own position selection
   already lands on a less-correlated subset than the universe average —
   there is no concentration problem visible for a correlation-aware sizing
   rule to have caught, on this champion's actual trading history. Two
   independent measurements (universe structure, portfolio-realized
   structure) now both favor drop over build. Not fully closed: this is
   still one champion's one set of entry/exit rules — see "Current state"
   for exactly what a next check would need (a differently-tuned genome, not
   another read of the same one) before treating this as settled enough to
   actually delete `correlation_penalty`/`correlation_lookback`/
   `_correlation_scale`.

   **Resolved 2026-08-19 (3-hourly check): checked against a genuinely
   different genome (v1, the seed), not just another read of v3.** (see
   "Current state" above and
   `runs/2026-08-19-0350-correlation-realized-second-genome.md`) New
   `correlation-universe --realized --also-version N` reuses
   `_reconstruct_champion_genome` (already verified for `fold-scheme
   --also-version`) to run the same held-set measurement against any past
   champion. v1's held-only correlation is lower than universe-wide in every
   window too, same shape as v3 despite 13+ generations of unrelated tuning
   between them. Three independent measurements (universe-wide, v3
   portfolio-realized, v1 portfolio-realized) now agree — this is the
   "different genome" check the prior run asked for. Still open: v2 as a
   third real data point (one line, `--also-version 2`, not run yet), and
   whether a genome deliberately designed to concentrate would show a
   different picture (an adversarial-style check, not attempted).

   **Resolved 2026-08-19 (3-hourly check): v2 checked too — all three real
   champions now agree, this data source is exhausted.** (see "Current
   state" above and
   `runs/2026-08-19-0648-correlation-realized-third-genome.md`) Same
   one-line `--also-version 2` re-run, no code change. v2's held-only
   correlation is lower than universe-wide in every window too. Four
   independent measurements (universe-wide, v3/v1/v2 portfolio-realized) all
   lean the same way; there is no fourth real champion to check until a new
   promotion happens. Still open: the adversarial-genome check (deliberately
   built/mutated to concentrate exposure) is the only remaining way to add a
   genuinely new data point to this question.

   **Resolved 2026-08-19 (3-hourly check): the adversarial-genome check is
   done, and it's the first result that doesn't just re-confirm "no
   concentration."** (see "Current state" above and
   `runs/2026-08-19-0951-correlation-adversarial-genome.md`) New
   `_adversarial_concentration_genome(base)` + `correlation-universe
   --realized --adversarial` builds a genome from v3 with every consult's
   selectivity gate loosened to near pass-through and every position
   limit raised, `correlation_penalty` left at its inert default `0.0`.
   In fold 3/holdout its held-set correlation gap below universe-wide
   shrinks 6-9x versus v3's own gap in those windows; fold 1/2 barely move.
   This closes the "genuinely different genome" question for item 3 — the
   remaining open questions are narrower (a sector-targeted adversarial
   genome instead of blanket-loosened selectivity, and whether this
   genome's concentration actually costs it fitness) rather than "has an
   adversarial genome been tried at all."

   **Resolved 2026-08-19 (3-hourly check): yes, the concentration costs
   fitness — a lot.** (see "Current state" above and
   `runs/2026-08-19-1258-correlation-adversarial-fitness-cost.md`) The
   adversarial genome's full-history maxDD is -52.6% (v3: -34.1%), crossing
   `MAX_DD_HARD_FAIL` and giving it `fitness = -inf` — it would never clear
   a real search's acceptance gate. Sharpens "drop the line" from "no real
   champion needed it" to "the drawdown/fitness gates already in place would
   catch this kind of concentration on their own." Still open: whether a
   genome can concentrate *without* failing those other gates (tight
   per-symbol selectivity, no diversification requirement) — not tried, and
   would be the first case for keeping `correlation_penalty` rather than
   dropping it.

   **Resolved 2026-08-19 (3-hourly check): tried the narrower construction,
   and it fails the same gate anyway, more severely.** (see "Current state"
   above and
   `runs/2026-08-19-1552-correlation-adversarial-tight-concentration.md`) New
   `_adversarial_concentration_genome_tight` leaves every consult entry gate
   untouched and forces concentration purely through
   `risk_judge.max_positions`/`max_position_pct`/`cash_floor_pct` (6 slots
   → 3, larger each). Result: held-set correlation is the highest measured
   yet — fold 2 (+0.561) is the first window where held-only correlation has
   ever exceeded universe-wide (+0.509) — but full-history maxDD is -57.5%,
   worse than the loosened-gates genome's -52.6%, still hard-fails, fitness
   -inf. Both known routes to concentration (lose selectivity, or keep it
   and force fewer/larger positions) blow the drawdown gate. Item 3's
   evidence base is now 4 real champions + 2 independent adversarial
   constructions, all pointing the same way — if this item is ever revisited
   to actually act, this is enough to decide on, not another read. The one
   remaining gap: a concentration-forcing genome has never been run through
   real `evolve` search, only hand-built.

   **Resolved 2026-08-19 (3-hourly check): closed that one remaining gap —
   ran real unconstrained blind search against the real champion, and it
   never wanders into the concentration region either.** (see "Current
   state" above and
   `runs/2026-08-19-2218-correlation-real-search-concentration.md`) 10
   generations of the real `EvolutionRun` search (same code path a live
   `evolve` call takes) against v3, in an isolated scratch copy: 128 fresh
   proposals, no promotion, and every one of the ~30 candidates that touched
   `max_positions`/`max_position_pct`/`cash_floor_pct` scored well below
   champion — the best concentration-touching candidate anywhere in the run
   was actually the de-concentrating direction (`max_positions: 10`). Item
   3's evidence base is now complete on all three axes: real champions (4),
   hand-built adversarial constructions (2), and real unconstrained search
   (this run). Not attempted this run, and flagged as its own future task:
   the removal itself (genome defaults, mutation gene ranges, the
   Researcher's structural proposal grid, `RiskJudge._correlation_scale`,
   `Briefing.rets_by_symbol`, several tests, and the diagnostic CLI code
   built to measure this question) is a multi-file surgery that deserves a
   dedicated session, not a tail-end addition to a diagnostic one.

   **Done 2026-08-20 (3-hourly check): the removal itself.** (see "Current
   state" above and `runs/2026-08-20-0055-correlation-penalty-removal.md`)
   `correlation_penalty`, `correlation_lookback`, `RiskJudge._correlation_scale`,
   its `_pairwise_corr` helper, the structural proposal grid, both
   `GENE_SPACE` mutation entries, and `Briefing.rets_by_symbol` (plus the
   Analyst computation feeding it) are all gone. The `correlation-universe`
   diagnostic (`loop.engine.pairwise_correlation_stats`/`holding_mask`)
   stays — it never depended on the removed plumbing, computes correlation
   directly from raw closes, and is still useful for future
   concentration/diversification questions. Verified a true no-op: full
   suite 104 passed, constitution checksum unchanged (nothing removed was
   checksummed), `live_state.json` byte-identical, and a fresh full-history
   backtest of live champion v3 reproduces its previously-recorded -34.1%
   maxDD to 5 significant figures. **Item 3 is now closed** — nothing left
   to measure or remove on this question unless a future structural
   cross-universe factor-model version is proposed from scratch, which
   would be new work, not a continuation of this one.

3a. **Resolved 2026-08-16 (weekend all-hands): the live champion caught up
   on its own.** This item used to flag that v2 was measurably behind a
   shadow-found improvement (v4, fitness 2.461) that was deliberately never
   applied live. The weekend all-hands ran real `evolve` against the actual
   account instead of importing that shadow result — `evolve 8` found
   nothing, `evolve 15` continuing from there found a real promotion to
   **v3** (fitness 0.682 → 1.389, sealed holdout passed, beat buy-and-hold
   in that window) at generation 6. Different specific gene combination than
   any shadow run found, same overall story. Full numbers in "Current
   state" above and `runs/2026-08-16-0600-weekend-all-hands.md`. The shadow
   v4 candidates (from this run and an earlier one) were deliberately still
   not hand-applied — using them would mean merging a holdout-draw count
   from an isolated copy into the live account's `researcher_memory`,
   which is more surgery than was justified once honest search found its
   own promotion anyway. v3 is not confirmed to be at the same fitness
   level as any shadow v4 — more generations against v3 may find further
   improvement, unprompted, the normal way.

4. **LLM-backed consults.** Plan changed 2026-08-15: no longer waiting on an
   Anthropic API key. Since every trading/evolution cycle already runs inside a
   live scheduled Claude session, that session itself serves as the LLM
   consultant — read a flagged hard-call case, reason about it inline, write the
   verdict back into state — instead of the executed code making its own separate
   API call.

   **"Flag hard calls" half shipped 2026-08-17** (see "Current state" above
   and `runs/2026-08-17-*-hard-call-flagging.md`): `agents.judges.flag_hard_call`
   + wiring in `loop.engine.Council.tick`, additive-only, tested. What's left is
   the harder half — "apply consult verdict & execute". That still needs a
   real design, not just code: a scheduled tick runs unattended and can't
   pause mid-function waiting on a human/LLM turn, so "consult inline" likely
   means either (a) `tick` stops *before* execution when it sees a hard call,
   writes the flagged case to state, and a second scheduled step later reads
   it, reasons, and calls a resume-and-execute path — or (b) hard calls get
   downgraded automatically (e.g. sized down or skipped) and a session
   reviews the log after the fact rather than gating execution in real time.
   (a) is truer to the original plan but reintroduces the fills-happen-later
   problem the codebase deliberately avoided elsewhere (see `core.live`'s
   "fill at the live price at the moment of execution" convention); (b) is
   weaker but fits the existing single-pass `tick`. Worth a decision before
   more code goes into this, not just more architecture.

   **Frequency measured 2026-08-17** (see "Current state" above and
   `evotrader_bundle.py hard-calls`): as shipped, 38.6% of logged bars flag
   as hard calls on the full-history replay, almost entirely driven by the
   low-agreement-buy trigger, which is mechanically just "exactly one
   consult proposed this buy" (discretized 3-consult agreement) rather than
   a genuinely unusual disagreement — a pattern the system already prices
   in via `lone_voice_scale`, not a rare event worth escalating. That rate
   is too high for either design in (a)/(b) above to be practical — a
   review-after-the-fact session in (b) can't meaningfully look at over a
   third of all trading bars, and (a) pausing mid-tick that often would
   turn "occasional slow path" into "the normal path." **Sharper next step
   before picking (a) vs (b): narrow the trigger set first** (drop
   low-agreement-buy entirely, or replace it with something that isn't a
   simple share-of-3 threshold — e.g. only fire when a lone-voice buy is
   *also* the highest-conviction/largest order that bar) and re-run
   `hard-calls` to see what rate that leaves; the (a)-vs-(b) architecture
   choice is much easier to reason about once the flagged set is actually
   small.

   **Tried 2026-08-17 (3-hourly check): the highest-conviction narrowing,
   and it backfired** (see "Current state" above and
   `runs/2026-08-17-1553-hard-call-trigger-narrowing.md`) — rate rose
   38.6% → 52.0%, because lone-voice and highest-conviction-that-bar turn
   out to be strongly correlated in this system, not independent. Ruled out:
   "which order is the biggest bet" as a discriminating axis by itself.

   **Tried 2026-08-17 (3-hourly check): candidate (ii), "solo bar" —
   requiring zero corroborating signal anywhere that bar — and it worked**
   (see "Current state" above and
   `runs/2026-08-17-1850-hard-call-solo-bar-narrowing.md`): rate fell
   38.6% → **24.4%**, the first narrowing attempt to actually reduce it.

   **Tried 2026-08-17 (3-hourly check): candidate (i), size relative to
   portfolio equity, composed on top of the solo-bar requirement — and it
   also worked** (see "Current state" above and
   `runs/2026-08-17-2146-hard-call-size-gate.md`): rate fell further,
   24.4% → **9.6%** (133/1386 bars: 4 circuit_breaker + 85
   superior_override + 48 low_agreement_buy, `min_size_pct=0.10`). This is
   close enough to the ≈6.1% circuit_breaker+superior_override-only floor
   that the remaining gap is small — **the (a)-vs-(b) architecture decision
   from the top of this item is now the actual next step**, not further
   narrowing. (iii) dropping `low_agreement_buy` outright remains available
   as a fallback if 9.6% still proves too high once (a)/(b) is designed in
   more detail, but hasn't been needed yet.

   **(a)-vs-(b) decided and (b)'s first piece shipped 2026-08-18 (3-hourly
   check)** (see "Current state" above): design (b), review-after-the-fact,
   chosen over (a)'s stop-before-execution split — the 9.6% flag rate is low
   enough (at most one candidate a day off the live daily tick) that a
   scheduled session can plausibly look at every one. `LiveAccount` now has
   a durable `hard_call_reviews` field and `add_hard_call_review(...)`; new
   CLI `review-hard-calls` lists what's pending and records a verdict with
   `--tick`/`--verdict`/`--notes`. No live bar has ever actually flagged
   yet, so this is infrastructure ahead of its first real case. **Next: the
   first time a real live tick flags `is_hard_call: true`, a scheduled
   session should actually use it** — read the flagged case from
   `review-hard-calls`, reason about it inline (this is the "session serves
   as the LLM consultant" idea from the top of this item, now with somewhere
   concrete to write the verdict), and record the verdict. That first real
   review is the point of this infrastructure, not more code around it.

   **First real review recorded 2026-08-30 (3-hourly check, ~00:46 UTC):
   tick 16's lone-voice LINKUSDT buy, verdict `approve`.** See "Current
   state" above (2026-08-30 entry) and
   `runs/2026-08-30-0046-hard-call-review-tick16.md`. Hand-reconstructed
   `RiskJudge.rule`'s scoring against the real evolved genes and matched
   the order to the cent — the evolved genome's own risk logic operating
   exactly as designed, nothing to correct.

   **Second real review recorded 2026-09-15 (3-hourly check, ~03:46-03:51
   UTC): tick 32's lone-voice DOTUSDT buy, verdict `approve`.** See
   "Current state" above and
   `runs/2026-09-15-0351-hard-call-review-tick32.md`. Same
   hand-reconstruction method, again matched to the cent — this time the
   bar's top-scored candidate (UNIUSDT) was excluded by its own
   already-near-cap position size before DOTUSDT was reached, and DOTUSDT
   then consumed 100% of deployable cash, crowding out several
   higher-scored-than-it candidates purely on cash. Two reviews in, both
   `approve`, both explained fully by the evolved genome's mechanics
   (`lone_voice_scale` > `two_agree_bonus`, cash floor) rather than any
   bug — this infrastructure is now doing exactly the job item 4 wanted it
   for.

5. **Short selling** with modelled borrow cost — currently long-only, which is why
   a bear market can only be survived, not traded.

   **Design pass done 2026-08-30 (3-hourly check, ~09:51 UTC), no code
   shipped — see "Current state" above and
   `runs/2026-08-30-0951-short-selling-design-pass.md`.** Traced long-only
   to five independent places needing real work (`core.portfolio.PaperBroker`,
   `core.types.Intent`/`Order`'s side vocabulary, all three
   `agents.consults` modules, `agents.judges.RiskJudge.rule`, and the
   circuit breaker's bounded-downside assumption), worked out the
   borrow-cost approximation is the same *kind* as existing `fee_bps`/
   `slippage_bps` constants, and flagged two constitution questions a real
   proposal would need to resolve (a short-exposure cap; whether
   `MAX_DD_HARD_FAIL` needs a short-specific instrument given the unbounded
   downside). **Next, concretely scoped now**: Phase 1 —
   `PaperBroker.short()`/`.cover()` + per-bar borrow accrual in `.mark()`,
   tested in isolation (short→mark→cover round trips, borrow accrual,
   a circuit-breaker trip mid-short), zero behavior change for every
   existing caller since nothing calls the new methods yet. Phase 2
   (genome/agent wiring + the constitution questions, each needing its own
   `AMENDMENTS.md` row) and Phase 3 (shadow evolution) come after Phase 1,
   not before.

   **Corrected 2026-08-30 (3-hourly check, ~13:01 UTC): Phase 1 above is not a
   no-sign-off engineering slice — see "Current state" above.**
   `core/portfolio.py` is one of exactly two files `constitution.checksum()`
   literally hashes (`_PROTECTED` in the `constitution` module), sealed by
   `evotrader.manifest`; editing it and running `tools/edit_bundle_module.py
   sync` breaks that seal (`CONSTITUTION MODIFIED`), and this file's own Run
   protocol rule says a scheduled session must stop there and not re-seal it,
   not ship and move on. Actually implementing Phase 1 this session
   (signed-`qty` `Position`, `short()`/`cover()` mirroring `buy()`/`sell()`,
   `borrow_bps_per_bar` accrued in `mark()`, 16 passing unit tests exactly
   matching the isolation tests named above) hit exactly this wall; reverted
   in full (`git checkout -- core/portfolio.py evotrader_bundle.py`, deleted
   the new test file) rather than leave the seal broken for the next scheduled
   run. **Do not attempt to ship Phase 1 code again without a human review and
   `evotrader.manifest` re-seal in hand first** — that sign-off was supposed to
   wait for Phase 2's constitution questions, not gate Phase 1's broker
   mechanics too. The design itself held up under real implementation and is
   worth keeping as the starting point once that sign-off exists.

   **Shipped 2026-09-08 (owner decision, see "Owner decisions pending"
   above): Phase 1 re-applied for real.** `core/portfolio.py`'s
   `short()`/`cover()` + `borrow_bps_per_bar` accrual now exist live
   (`tests/test_short_selling.py`, 18 tests, full suite 384/384),
   `evotrader.manifest` re-sealed `8b74865634b1db07` → `726dfa4bac85891a`,
   `AMENDMENTS.md` row added same commit. Broker mechanics only — nothing
   in the live trading/evolution path calls `.short()` yet, and
   `live_state.json` was untouched. "Whether/how the Researcher should be
   allowed to propose short positions" (Phase 2) was explicitly left
   un-scoped by this shipment.

   **Found 2026-09-13 (weekend all-hands): a concrete landmine Phase 2 must
   clear first, sharper than the original "five files" framing — see
   `runs/2026-09-13-0600-weekend-all-hands.md` and
   `tests/test_short_position_sign_landmine.py` (5 new tests, full suite
   396/396).** `PaperBroker.position_weight()` already returns a *negative*
   weight for an open short (verified directly:
   `qty * price / equity` with `qty < 0`), and that weight flows unmodified
   into `Briefing.open_positions` via `loop/engine.py`'s
   `weights = {s: b.position_weight(s, prices) ...}` →
   `agents/analyst.py`'s `brief()`. Every current reader of
   `open_positions` — all three consults' `held = ... > 0` exit checks, and
   five separate spots across `RiskJudge.rule`/`SuperiorJudge.review`
   (slot-counting, `held_w`-based buy-sizing headroom, and the hard-cap
   `room = (hard_cap - held) * equity` line) — assumes a non-positive
   weight means "flat," true today only because nothing has ever called
   `.short()` in the live path. Confirmed by direct test, not just code
   reading: a shorted symbol (a) is invisible to `max_positions`/
   `hard_max_positions` slot limits, (b) gets a *larger* buy-sizing
   allowance than the same symbol flat (the negative `held_w` raises the
   `max_position_pct - held_w` cap instead of leaving it alone), and (c)
   most importantly, `SuperiorJudge`'s hard concentration cap — the one
   gate documented as a hard limit, not a tunable — actually *loosens*
   beyond `hard_max_position_pct * equity` for a symbol that already
   carries directional risk, exactly backwards from what a hard-limit gate
   is for. **Concretely scoped next step for whoever attempts Phase 2
   wiring**: fix these read sites to be sign-aware (e.g. `abs(weight)` for
   exposure/slot accounting, explicit `is_long`/`is_short` helpers for the
   consults' exit checks) *before* routing any "short"/"cover" intent
   through `RiskJudge`/`SuperiorJudge` — wiring the routing first would
   ship a live safety-cap regression the moment a short is ever open. None
   of the five affected call sites live in a `_PROTECTED` file
   (`agents/judges.py`, `agents/consults.py` are both ordinary strategy-layer
   files), so fixing them needs no constitution re-seal — only the eventual
   `MAX_DD_HARD_FAIL`/short-exposure-cap constitution questions the original
   2026-08-30 design pass flagged still need owner sign-off. No behavior
   changed by this finding: it is test-only, `live_state.json` untouched,
   constitution checksum unchanged, `.short()` still has zero live callers.

   **Fixed 2026-09-13 (3-hourly check, ~09:47-10:20 UTC): the four
   `agents/judges.py` accounting bugs above are closed — see "Current
   state" above.** `RiskJudge.rule`'s slot-count and `held_w`-based sizing
   headroom, and `SuperiorJudge.review`'s slot-count and hard-cap `room`
   line, all now treat a short's nonzero weight as an occupied slot and use
   `abs(weight)` for exposure accounting, so a short can no longer
   under-count slots or loosen the hard concentration cap. **Still open,
   deliberately not touched by this fix**: the three consults'
   `held = is_long(...)` exit checks (renamed for clarity, behavior
   unchanged) still can't propose closing a short — that needs a "cover"
   intent shape distinct from "sell" that doesn't exist yet. **Concretely
   scoped next step for whoever attempts the remainder of Phase 2 wiring**:
   design and add that cover-intent shape (likely a new `Intent.side` value,
   or an explicit `is_short(...)` branch per consult that emits a
   differently-typed exit intent), thread it through `RiskJudge.rule`'s
   exits-first loop (currently only handles `side == "sell"`), and only then
   consider routing real "short"/"cover" orders through to `PaperBroker`.
   Until that exists, `.short()` still has zero live callers and none of
   this is reachable from the live trading path.

   **Found and fixed 2026-09-13 (3-hourly check, ~21:47-21:58 UTC): a second
   sign landmine, in a different file pair than the one above** — see
   "Current state" and
   `runs/2026-09-13-2158-short-forced-exit-sign-landmine-fix.md`.
   `Guardian.forced_exits` (`agents/trader.py`) computed `pnl`/`from_peak`
   with long-only formulas, so every stop-loss/trailing-stop/take-profit/
   time-stop check would be backwards for an open short, and it always
   emitted `side="sell"`, which `PaperBroker.sell()` rejects outright for a
   short. `Trader.execute`'s sell-or-buy ternary had the mirror bug (a
   `"cover"` order falling into `buy()`), and `loop/engine.py`'s
   circuit-breaker flatten-the-book path had the same always-`"sell"`
   problem. All three fixed and sign-aware now (`Guardian.forced_exits`
   branches on `pos.is_short`; `Trader.execute` dispatches all four
   `Fill.side` values explicitly; the flatten logic is a new pure
   `_flatten_orders(broker, held)` helper). 10 new tests
   (`tests/test_short_forced_exit_landmine.py`), full suite 406/406. No
   behavior change for any existing caller (`.short()` still has zero live
   callers). **Still open, unchanged by this fix**: the discretionary
   consult-level "cover" intent described in the paragraph above this one —
   this session fixed the *mandatory* Guardian-level safety net (stops/
   trailing-stop/take-profit/circuit-breaker), not the consults' own exit
   proposals, which is still the concretely-scoped next step for whoever
   continues Phase 2 wiring.

   **Shipped 2026-09-14 (3-hourly check, ~12:48-13:05 UTC): the discretionary
   consult-level "cover" intent above now exists and routes correctly** —
   see "Current state" above and
   `runs/2026-09-14-1305-cover-intent-wiring.md`. Each consult's long-only
   exit check now has a mirrored branch for an open short (reusing the same
   genes symmetrically, no new genes added), emitting `side="cover"`;
   `RiskJudge.rule`'s exits-first loop buckets and gates "cover" separately
   from "sell" (`is_short` vs. `is_long`). Also found and fixed a third
   landmine in the same family, in `SuperiorJudge.review` this time: "exits
   are never blocked, ever" only ever collected `side == "sell"` orders, so
   a "cover" order would have been silently dropped (not vetoed, just gone)
   the moment a short was ever open. 9 new tests
   (`tests/test_cover_intent_wiring.py`), full suite 415/415. No behavior
   change for any existing caller: `.short()` still has zero live callers,
   so every new branch is unreachable in production today. **Still open**:
   whether/how a consult should be allowed to *open* a short at all remains
   the explicitly unscoped owner decision below — until that exists,
   `.short()` has no live caller to ever produce a short for this session's
   "cover" intent to close.

   **Measured 2026-09-26 (weekend all-hands): before designing that
   open-a-short signal, checked whether there's real theoretical upside to
   capture at all — see "Current state" above and
   `runs/2026-09-26-0600-weekend-all-hands.md`.** New `short-headroom`
   diagnostic (`loop.engine.benchmark_sell_short`, real broker mechanics,
   read-only) found the champion's real fold/holdout windows are bull
   markets 3 times out of 4 — a naked, static, always-on equal-weight short
   would have lost -85% to -158% in those three, and only helped in the one
   real bear window (fold 3: captured +69% of the theoretical -39.1% edge
   after realistic costs). **This rules out "just add a permanent short
   overlay"** — the real design question (still unscoped, still needs owner
   sign-off on the short-exposure cap and drawdown-gate questions the
   2026-08-30 design pass raised) is specifically a *regime-conditional*
   entry signal, not a standing position. Not attempted here: designing or
   building that signal, or scoping the RiskJudge sizing/SuperiorJudge
   cap-check symmetric-with-buy path a real short-open would need (per the
   2026-09-13 sign-landmine audit above, no such path exists yet at all).

   **Measured 2026-09-27 (weekend all-hands): tested the simplest possible
   regime-conditional short — gating on the regime classifier that already
   exists live — and it doesn't work, sharpening rather than answering the
   question the 2026-09-26 result raised.** See "Current state" above and
   `runs/2026-09-27-0600-weekend-all-hands.md`. New
   `loop.engine.benchmark_regime_conditional_short` (8 new tests,
   `tests/test_regime_conditional_short.py`, full suite 434 → 441) is a
   sibling to `benchmark_sell_short`: same equal-weight basket, same real
   `PaperBroker` mechanics, but the short is opened/closed bar-by-bar
   instead of held statically, gated on `agents.analyst.Analyst._regime` —
   the exact, causal, per-bar classifier `RiskJudge.rule`'s own
   `regime_scale` gene already uses to gate *long* entries, called the same
   way `Council.tick` calls it (never a hindsight fold label). New CLI flag
   `short-headroom --regime-conditional [--short-regimes bear,crisis|crisis|bear]`
   reports it next to the existing table, split into a zero-cost column
   (isolates whether the signal is even directionally right) and a
   real-cost column (adds the flip/re-entry transaction drag).

   Result, gating on `bear,crisis` (the default, mirroring `regime_scale`'s
   own gate): **worse than the permanent short in all four windows,
   including the one real bear window.** Zero-cost returns: fold 1 −5.0%,
   fold 2 −30.2%, fold 3 (the bear window, buy&hold −42.3%) **−5.6%**, holdout
   +2.5% — real costs (14/12/17/6 flips) push all four further negative
   except holdout, to −11.4%/−34.7%/−13.9%/−0.9%. The fold-3 number is the
   one that matters: even before any transaction cost, conditioning on this
   classifier's `bear` leg loses money *during the window it's actually
   trying to time* — worse than the always-on short's zero-cost +38.5% in
   the same window. Root cause, checked directly: `_regime`'s `bear` branch
   fires on `anchor_score < -0.03 OR breadth < 0.30`, an easily-tripped OR
   that reads as "bear" during ordinary pullbacks inside a still-intact
   trend (tuned for gating long entries defensively, not for timing
   shorts), so it flips on/off often (12-17 times a window) and a
   meaningful share of "bear" bars are actually dip-buying opportunities in
   disguise, not the start of a real decline.

   Narrowing to `--short-regimes crisis` (the classifier's much stricter
   AND-gated branch: `anchor_dd < -0.22 AND anchor_volr > 1.35`) fixes the
   false-positive problem — zero bars short in either bull fold, and fold
   3's zero-cost return flips positive (+4.2%, real-cost +3.2%, capturing
   +8% of the theoretical edge) — but only by being short 13 of fold 3's
   414 bars. Safe, but captures a small fraction of what the always-on
   short captured (+68%) in the same window. **Reading: this repo's
   existing regime signal, built and tuned for gating long entries, is not
   a usable short-timing signal as-is at either of its two thresholds** —
   the noisy leg (`bear`) loses money on the exact window it's meant to
   catch, and the strict leg (`crisis`) is safe but too rare to be worth
   building around. A real regime-conditional short would need a
   purpose-built, short-specific regime/timing signal, not a reuse of the
   existing long-entry gate at either of its two settings — which is
   materially more design and validation work than "gate on regime" implied
   before this was measured. Nothing here changes any live behavior:
   read-only, genome-unmutated, no `RiskJudge`/`SuperiorJudge` code path
   touched, `live_state.json` untouched throughout.

   **Measured 2026-10-03 (weekend all-hands): tried the purpose-built
   signal the 2026-09-27 result called for — per-symbol price-only trend
   breakdown instead of the basket-wide regime switch — and it's a real
   improvement in shape but still net-losing overall.** New
   `loop.engine.benchmark_trend_break_short` (9 new tests,
   `tests/test_trend_break_short.py`, full suite 441 → 450) opens/covers
   each symbol independently off its own `SMA(fast)/SMA(slow) - 1` trend
   (enter below -5%, cover above -2%, hysteresis so a partial recovery
   doesn't immediately re-trigger), fixed thresholds, no genome/Analyst/
   RiskJudge involvement — wired into `short-headroom --trend-break` next
   to the existing permanent-short and regime-conditional tables. Real
   4-year data result: fold 1 (bull, buy&hold +92.0%) real-cost return
   **-37.1%** (avg 10.65/27 symbols short at once) — a real loss, but far
   milder than the permanent short's -110.7% in the same window; fold 2
   (bull, +140.3%) **-46.5%** (avg 8.44 short) vs permanent's -181.0%;
   holdout (bull, +54.2%) **-19.3%** (avg 9.76 short) vs permanent's
   -57.2%. Fold 3 (the one real bear window, buy&hold -31.8%) is the
   standout: **+31.6%** real-cost return, capturing essentially all
   (+99%) of the zero-cost theoretical edge despite 245 flips — far beyond
   the regime-conditional signal's best showing (+8% at the strict
   `crisis`-only setting, or a loss at the noisier `bear` setting).
   **Reading: per-symbol price-only trend timing is a sharp improvement in
   RISK SHAPE over both a permanent short (catastrophic bull-market
   losses) and the existing regime switch (either loses on the window it's
   meant to catch, or is too rare to matter) — it survives bull markets far
   better and captures the bear window almost completely — but it is still
   net-negative in 3 of the champion's 4 real windows**, because any
   individual symbol can have a sharp enough pullback inside a broader
   bull run to trigger a false short that then eats losses when the
   uptrend resumes (this is exactly the false-positive mechanism bull
   markets create for a trend-following entry, mirrored to the short
   side). This does not settle the open "whether/how to let the
   Researcher propose shorts" question either way: it shows a
   purpose-built per-symbol signal clearly beats the alternatives tried so
   far, but "beats the alternatives" and "profitable enough to deploy" are
   different bars, and this one still fails the second in the dataset's
   dominant (bullish) regime.

   **Measured the same session, 2026-10-03: tried combining both signals
   (require BOTH trend-break AND regime bear/crisis to open, cover the
   moment EITHER disagrees) — and it backfires on the one window that
   actually matters.** New `loop.engine.benchmark_combined_short` (7 new
   tests, `tests/test_combined_short.py`, full suite 450 → 457), wired into
   `short-headroom --combined`. The hypothesis going in (recorded above,
   now corrected) was that combining the two signals would keep
   trend-break's bear-window capture while adding the regime filter's
   bull-market quiet periods. Real result: bull-window losses DID shrink
   (fold 1 -37.1% → -17.1%, holdout -19.3% → -10.6%; fold 2 was a tie,
   -46.5% → -49.1%) — but fold 3, the one real bear window, went from
   trend-break's +31.6% (99% of the zero-cost edge captured) to
   **+0.3% (1% captured)** — the combination very nearly erased the only
   real payoff either signal has ever produced in a genuine bear market.
   Root cause, checked directly: flips rose 245 → 293 and avg concurrent
   short fell 14.02 → 12.46 in that window — covering the instant EITHER
   signal disagrees means the regime classifier's already-documented
   whipsaw (the same "easily-tripped OR... reads as bear during ordinary
   pullbacks inside a still-intact trend" from the 2026-09-27 result) now
   also forces premature covers out of a position trend-break alone would
   have correctly held through. **Reading: "AND to open, OR-sensitive to
   cover" does not cleanly combine the two signals' strengths — it
   inherits the regime signal's exit-timing weakness on the cover side
   while only partially gaining its bull-market quiet periods on the entry
   side.** A real design would need an asymmetric rule (e.g. gate opening
   on both signals but let trend-break alone govern covering) — untested,
   this session deliberately stopped at reporting the counterintuitive
   result rather than immediately trying a third variant to fix it, same
   "measure and report honestly, don't chase the fix in the same sitting"
   discipline the rest of this item has used. Read-only throughout, no
   `live_state.json` touch.

   **Measured 2026-10-04 (weekend all-hands): built and ran the asymmetric
   variant the 2026-10-03 result flagged — it does fix the bear-window
   collapse, but at a real bull-market cost that wasn't predicted.** New
   `loop.engine.benchmark_asymmetric_short` (8 new tests,
   `tests/test_asymmetric_short.py`, full suite 457 → 465) opens exactly
   like `benchmark_combined_short` (both trend-break AND regime must agree)
   but covers on trend-break ALONE — the regime leaving `short_regimes` no
   longer forces a cover. Wired into `short-headroom --asymmetric`. Real
   4-year result against the live champion's current windows (fee+slippage
   +3bps/bar borrow), trend-break / combined / asymmetric side by side:

   | window | trend-break | combined | asymmetric |
   |---|---|---|---|
   | fold 1 (bull) | -34.9% | **-14.7%** | -38.6% |
   | fold 2 (bull) | -45.2% | -48.2% | -48.1% |
   | fold 3 (bear) | **+32.8% (95% capt.)** | +0.1% (0% capt.) | +23.2% (67% capt.) |
   | holdout (bull) | -22.8% | -14.6% | **-13.7%** |

   It does recover most of combined's lost bear-window capture (0% → 67%,
   vs. trend-break alone's 95%) — the fix worked as intended on the
   problem it targeted. But the predicted bull-market benefit did not
   follow: in fold 1, asymmetric's loss (-38.6%) is *worse* than both
   combined (-14.7%) **and** trend-break alone (-34.9%), and fold 2 is a
   three-way tie. Root cause, checked directly: avg concurrent short
   (10.20) and flip count (216) in fold 1 are close to trend-break alone's
   own numbers (10.59 / 216), not combined's lower ones (8.59 / 260) —
   the AND-gated entry barely filters anything here, because (per the
   2026-09-27 finding this item already has on record) the regime's `bear`
   leg is an easily-tripped OR that fires almost as often as individual
   symbols' own trend-break during real pullbacks, even inside an
   overall-bull fold. So the entry gate contributes little, and once a
   position opens, asymmetric holds it exactly as long as trend-break alone
   would (same cover rule) — inheriting nearly all of trend-break's
   bull-market duration risk, none of combined's early-exit protection.
   **Reading: this item has now tried three combination shapes — AND/OR
   (combined), AND/trend-alone (asymmetric), and the two signals
   separately — and none dominates: each trades bear-window capture
   against bull-market loss in a different place, but none is better than
   trend-break alone in the bear window AND better than combined in the
   bull windows at the same time.** The asymmetric rule's own holdout result
   (-13.7%, best of the three) came from the regime gate blocking a few bad
   entries, not from any cover-side benefit — too thin a result on one
   window to read as a general win. No further combination shape is queued
   here; the honest conclusion so far is that the *regime* half of every
   combination tried is the weak link (its bear leg is noisy, its only real
   value is the rare entries it blocks), not the combination logic itself —
   a genuinely new signal to pair with trend-break, not another way of
   wiring the existing regime classifier to it, is what the next session on
   this item should consider, if it's picked up again. Read-only throughout,
   no `RiskJudge`/`SuperiorJudge` code path, no `live_state.json` touch.

   **Measured 2026-10-11 (weekend all-hands): built and ran the genuinely
   new (non-regime) signal the 2026-10-04 result called for — a real
   improvement in 3 of 4 real windows at a longer confirmation length, but
   with a new tradeoff of its own, not a clean win.** New
   `loop.engine.benchmark_dual_trend_short` (9 new tests,
   `tests/test_dual_trend_short.py`, full suite 465 → 474) adds a second,
   purely price-only confirmation dimension to `benchmark_trend_break_short`'s
   entry: TIMEFRAME agreement instead of basket-wide regime agreement. A
   short only opens when (a) the symbol's own fast/slow SMA ratio drops
   below `short_enter` (trend-break's existing trigger) AND (b) the slow
   SMA's own value is no higher than it was `slope_lookback` bars ago — the
   medium-term trend itself has to be turning down, not just dip briefly
   while a longer uptrend is still climbing. Covering is governed by
   trend-break alone (same ablation discipline `benchmark_asymmetric_short`
   used), isolating the new entry filter's own effect. Wired into
   `short-headroom --dual-trend` next to the existing tables.

   At the shipped default (`slope_lookback=20`), the first real-data result
   was actually a wash, not an improvement — fold 1 -34.2% (trend-break:
   -33.1%, slightly worse), fold 2 -33.9% (vs -49.9%, better), fold 3 (bear)
   +32.4%/75% captured (vs +44.1%/101%, worse), holdout -20.5% (vs -23.6%,
   better). Rather than stop at that mixed first point, swept
   `slope_lookback` ∈ {10, 20, 30, 40, 50, 60, 80} directly against the live
   champion's real four windows (fast/slow/short_enter/short_exit left at
   their defaults, borrow=3bps/bar, genome's own fee/slippage) to check
   whether the confirmation length itself mattered:

   | slope_lookback | fold 1 (bull) | fold 2 (bull) | fold 3 (bear, % capt.) | holdout (bull) |
   |---|---|---|---|---|
   | 10 | -32.7% | -43.6% | +40.5% (93%) | -20.7% |
   | 20 (shipped default) | -34.2% | -33.9% | +32.4% (75%) | -20.5% |
   | 30 | -29.3% | -38.5% | +34.9% (80%) | -19.8% |
   | **40** | **-11.3%** | **-30.5%** | +35.5% (82%) | **-21.5%** |
   | **50** | **-8.9%** | **-29.1%** | +37.2% (86%) | -22.3% |
   | 60 | -5.6% | -29.6% | +30.5% (70%) | -23.7% |
   | 80 | -7.2% | -26.2% | +12.2% (28%, degrading) | -18.5% |
   | plain trend-break (no filter) | -33.1% | -49.9% | +44.1% (101%) | -23.6% |

   Reading: there is a real, non-monotonic sweet spot around
   `slope_lookback` 40-50, not a uniform tradeoff curve. At 40-50, fold 1's
   loss shrinks dramatically (-33%/-34% → -9% to -11%, a ~24-point
   improvement) and fold 2's loss shrinks substantially (-50%/-34% → -29%
   to -31%), while fold 3's bear-window capture barely moves (75-101% at
   lookback ≤30, 82-86% at 40-50 — not a monotonic decline) and holdout is
   roughly flat to slightly worse. Only past 60 does fold 3's capture start
   collapsing (70% at 60, 28% at 80) as the filter becomes strict enough to
   also block genuine late-stage entries into the real decline. **This is
   the first result in this item's whole combination/confirmation history
   (regime-conditional, combined, asymmetric, now dual-trend) where a
   single parameter choice improves 2 of 3 bull windows by a wide margin
   while giving up less than 20 points of the one real bear window's
   capture** — a meaningfully better frontier point than anything the
   regime-based combinations found, though still not profitable overall
   (fold 1/2/holdout all still net losses, just smaller ones) and still only
   one genome's one real set of windows, not a cross-validated or
   out-of-sample choice of `slope_lookback` itself (the sweep was read
   directly off the same four windows it's being judged against — picking
   40-50 as "the" value from this table would be exactly the kind of
   in-sample parameter mining this whole repo's fold/holdout discipline
   exists to catch, not a free pass around it). The shipped function default
   (20) was deliberately left unchanged rather than quietly reset to the
   best-looking value from a sweep run against the same data it's scored
   on — a real proposal would need to either tune `slope_lookback` through
   the actual `evolve`/fold-aggregate-plus-sealed-holdout gate (once this
   signal is ever wired into something `evolve` can mutate) or justify a
   fixed value some other way, not adopt whichever number this one table
   happens to favor. Does not change the still-open, still owner-gated
   question of whether/how to let the Researcher open a short at all. Still
   read-only throughout: no `RiskJudge`/`SuperiorJudge` code path, no
   genome/Analyst involvement, no `live_state.json` touch.

   **Measured 2026-10-17 (weekend all-hands): ran the out-of-sample check
   the 2026-10-11 writeup called for, and it's a clean negative result —
   the 40-50 "sweet spot" does not generalize.** New CLI command
   `dual-trend-oos` (see "Current state" below; `evotrader_bundle.py`, no
   new `loop.engine` function — reuses `benchmark_trend_break_short`/
   `benchmark_dual_trend_short` as-is) re-runs the identical
   `slope_lookback` sweep (10/20/30/40/50/60/80) against
   `history-perturb --independent`'s own tiling: fixed-width,
   non-overlapping windows walking backward from "now" over the full
   ~2017-2026 history, genuinely different calendar stretches than the
   champion's own 4 fold/holdout windows the original sweep was read off.
   Two widths tested: at the default 2.0y tiling, all 5 independent windows
   turned out to be bull markets (buy&hold +18% to +250% in every one) —
   this crypto universe simply has no 2-year stretch in its real history
   that nets out bearish, so the captured-edge metric was undefined in
   every window (`no bear window in this sweep`) and the only readable
   signal was mean return across windows: `lb=20` did best (-3.1% mean
   vs. plain trend-break's -11.5%), not `lb=40-50` (-5.9%/-5.6%). Narrowed
   to 1.1333y (the champion's own actual per-fold width, `4.0 *
   (1-HOLDOUT_FRAC) / N_FOLDS`) to get real bear windows to test against:
   9 windows, 2 genuinely bearish (window 3, 2018-11 to 2019-12, buy&hold
   -30.2%; window 6, 2022-04 to 2023-05, buy&hold -53.3%). Captured-edge by
   `slope_lookback`: `10` → **+11.9%** (the only positive value, driven
   entirely by window 3's +58.6% capture — window 6 was a net **loss**,
   -34.9% captured, i.e. the signal lost money during the deeper of the
   two real bear markets), `20` → -20.6%, `30` → -26.6%, **`40` → -6.8%,
   `50` → -8.3%** (negative — the shipped "sweet spot" loses money, after
   real costs, during the bear windows it exists to profit from), `60` →
   -19.8%, `80` → -38.5%. Mean return across all 8 valid windows
   (bull+bear combined) tells the same story: `lb=10` is the actual best
   performer out-of-sample (-4.1%, vs. plain trend-break's -8.3%), not
   `lb=40-50` (-9.6%/-7.7%). **Both independent runs agree the true
   out-of-sample-best region is short lookbacks (10-20), roughly the
   opposite end of the sweep from where the in-sample table pointed, and
   neither width finds any `slope_lookback` value with a reliably positive
   captured-edge across more than one bear window at a time** — confirms
   the 2026-10-11 writeup's own stated concern exactly: reading a
   parameter choice off the same windows it's scored against was in-sample
   mining, not validation, and the number it produced does not survive
   contact with data it was never tuned on. Does not change the shipped
   function's unchanged default (`slope_lookback=20`, never reset to
   either sweep's favorite) or the still-open, still owner-gated question
   of whether to let the Researcher open a short at all — if anything,
   this *raises* the bar for that question, since the one concrete tuning
   choice this item's whole combination-search history had produced turns
   out not to hold up. Read-only throughout: no genome mutation
   (trend-break/dual-trend take no genome at all), no `RiskJudge`/
   `SuperiorJudge` code path, no `live_state.json` touch.

   **Measured 2026-10-24 (weekend all-hands): ran the same out-of-sample
   check against COMBINED/ASYMMETRIC instead of the slope_lookback sweep —
   mixed result, not the clean reversal `dual-trend-oos` found.** New CLI
   `regime-combo-oos` (see "Current state" above; `evotrader_bundle.py`, no
   new `loop.engine` function — reuses `benchmark_combined_short`/
   `benchmark_asymmetric_short`/`benchmark_trend_break_short` exactly as
   `short-headroom --combined/--asymmetric` call them) re-runs the
   2026-10-03/04 combined/asymmetric comparison against the identical
   `--independent` tiling. At 2.0y (all 5 windows bull, same finding
   `dual-trend-oos` made about this universe's history), mean return
   trend-break −7.4% / combined −6.7% / asymmetric +1.2%. At 1.1333y (9
   windows, 3 genuinely bearish this time — the tiling's boundaries shifted
   slightly from `dual-trend-oos`'s own 1.1333y run a week earlier since
   both walk backward from "now", so window counts/dates don't line up
   exactly, nothing wrong): mean trend-break −11.1% / combined −7.9% /
   asymmetric −7.3% — unlike the slope_lookback sweep, both filtered
   signals beat the unfiltered baseline on average here. But per-window
   "least-bad" is a genuine three-way split (trend-break best in 3 of 8
   valid windows, combined best in 3, asymmetric best in 2), and combined's
   mean edge concentrates in one outlier window (2020-01 to 2021-02,
   buy&hold +1032.7%, where combined alone was profitable at +5.4% against
   trend-break's −32.6%) — drop that one window and combined's mean flips
   to the *worst* of the three (−9.8% vs. trend-break's −8.1%), while
   asymmetric barely moves (−7.2%), making asymmetric the more robust of
   the two. In the one real severe bear window measured (2022-04 to
   2023-05, the LUNA/FTX era, buy&hold −46.9%), combined did best (−17.0%
   vs. trend-break's −25.6% and asymmetric's −29.5%) — the opposite of the
   whipsaw problem that same signal showed in-sample, because exiting on a
   regime-leaves-bear signal that hurts amid an ordinary pullback can help
   amid a real crash by covering before a post-crash bounce gives back
   gains. Also found and flagged a measurement-reliability problem with
   this item's own captured-edge metric: two of the three bear windows have
   tiny headroom (buy&hold only −6.2%/−5.0%), so dividing by it amplifies
   ordinary variance into swings past ±400% (trend-break "captured" 497% in
   one window) — not a real edge number; raw mean return, not mean
   captured-edge, is the reliable summary statistic when headroom is this
   small. **Reading: the directional claim (AND-gating with the regime
   signal reduces average losses) survives this check better than the
   slope_lookback sweet spot did, but "better on average across 8 windows"
   and "a reliable signal" are different claims — no single variant wins
   consistently, and the strongest-looking one (combined) owes most of its
   edge to a single extreme bull window.** Does not change the still-open,
   still owner-gated question of whether to let the Researcher open a
   short at all. If this item is picked up again, the next step is the
   same kind `dual-trend-oos` raised for its own result: whether a
   genuinely different combination can be found whose advantage doesn't
   concentrate in one window, not re-reading this same output. Read-only
   throughout: no genome mutation beyond what `Analyst._regime` already
   reads from the live genome, no `RiskJudge`/`SuperiorJudge` code path, no
   `live_state.json` touch.

   **Measured 2026-10-31 (weekend all-hands): tried the genuinely new
   (non-regime) signal the 2026-10-24 writeup called for — a cross-sectional
   confirmation instead of a temporal one — and it is NOT an improvement
   over plain trend-break in the champion's bull windows, the opposite of
   what dual-trend found; it is a real improvement only in the one real
   bear window and in holdout.** New `loop.engine.benchmark_breadth_trend_short`
   (10 new tests, `tests/test_breadth_trend_short.py`, full suite 474 → 484)
   adds a BREADTH confirmation to `benchmark_trend_break_short`'s entry: a
   symbol opens a short only when its own trend-break fires AND at least
   `breadth_threshold` (default 0.4) of the universe's own symbols are also
   reading a breakdown that same bar — a purely price-only, cross-sectional
   measure of whether a pullback is broad-based or idiosyncratic, never
   touching `agents.analyst.Analyst._regime` or any genome. Covering is
   trend-break alone, same ablation discipline `dual-trend`/`asymmetric`
   used. Wired into `short-headroom --breadth-trend [--breadth-threshold X]`.

   Real 4-year result against the live champion's current four windows
   (fee+slippage+3bps/bar borrow), trend-break / dual-trend / breadth-trend
   (default 0.4) side by side:

   | window | trend-break | dual-trend | breadth-trend |
   |---|---|---|---|
   | fold 1 (bull, b&h +219.0%) | -45.7% | **-11.7%** | -49.5% (worst) |
   | fold 2 (bull, b&h +60.6%) | -36.1% | **-20.7%** | -41.0% (worst) |
   | fold 3 (bear, b&h -14.0%) | +12.9% (92% capt.) | +8.9% (63% capt.) | **+18.2% (130% capt.)** |
   | holdout (bull, b&h +37.3%) | -15.3% | -12.5% | **-7.2%** |

   Breadth-trend is the WORST of the three in both bull folds — even worse
   than plain trend-break with no confirmation at all — while dual-trend
   (temporal confirmation) clearly helps there. Checked directly: avg
   concurrent short and flip count are both slightly LOWER for breadth-trend
   than plain trend-break in folds 1/2 (8.47/8.75 vs 9.07/9.49, fewer flips
   too) — the filter is being more selective, not less, yet the trades it
   lets through lose more. Reading: requiring many symbols to break down
   together during an overall bull market is more likely to catch a sharp,
   broad, synchronized pullback than an isolated one — and a broad
   synchronized selloff inside an intact bull run is exactly the "buy the
   dip" shape that tends to resolve in a sharp, broad, synchronized rally.
   The cross-sectional filter ends up selecting for the *more* dangerous
   setups to be short, not the safer ones — the opposite of what it was
   built to do, and the opposite of dual-trend's own temporal-confirmation
   result. It is a real improvement only where the champion's one actual
   bear window and the (also bullish, but less extreme) holdout are
   concerned.

   Swept `breadth_threshold` ∈ {0.2, 0.3, 0.4, 0.5, 0.6, 0.7} directly
   against the same four windows to check whether this is a stable
   relationship or an artifact of the one default value: fold 1's loss
   worsens monotonically as the threshold rises (-45.4% → -51.6%); fold 2's
   loss actually improves at higher thresholds (-35.6% → -24.6%, the
   opposite direction from fold 1); fold 3 — the one window where breadth
   helps at all — holds up through 0.5 (+91% to +130% captured) and then
   **flips sign sharply at 0.6** (-145% captured, a real loss where every
   lower threshold showed a real gain); holdout's loss is smallest at 0.5
   (-0.9%) but surrounded by worse values on both sides (-7.2% at 0.4,
   -12.6% at 0.6) — not a clean curve in any window, and the one window
   that matters most (fold 3) shows a sharp instability rather than a
   gentle slope. Same caution `dual-trend`'s own writeup flagged before
   `dual-trend-oos` checked it out-of-sample: nothing here should be read
   as "threshold 0.4-0.5 is the right setting" — this is an in-sample sweep
   against the same four windows the signal is being judged on, and
   `dual-trend-oos` already showed once that this repo's apparent in-sample
   sweet spots do not reliably survive contact with calendar windows they
   were never read off. No out-of-sample check attempted this session
   (would need a `breadth-trend-oos` sibling to `dual-trend-oos`, not built
   here) — that is the concretely scoped next step if this signal is picked
   up again, before any threshold choice is trusted. **Reading for item 5
   overall: two genuinely different non-regime confirmation dimensions have
   now been tried (temporal: dual-trend; cross-sectional: breadth-trend) and
   they help in opposite places** — dual-trend protects bull markets but
   gives up some bear capture (63% vs plain trend-break's 92%); breadth-trend
   gives up bull-market protection entirely (worse than no filter) but
   sharpens the one real bear window (130% capture, the best of any variant
   measured in this item's whole history) and improves holdout. Neither
   dominates, same non-dominance pattern `regime-combo-oos` already found
   between combined/asymmetric/trend-break. Does not change the still-open,
   still owner-gated question of whether to let the Researcher open a short
   at all. Read-only throughout: no genome mutation, no `RiskJudge`/
   `SuperiorJudge` code path, no `live_state.json` touch, `evotrader.manifest`
   unchanged (`loop/engine.py` is not `_PROTECTED`).

   **Measured 2026-11-01 (weekend all-hands): ran the out-of-sample check
   the 2026-10-31 writeup called for — unlike `dual-trend-oos`'s complete
   reversal, breadth-trend's apparent in-sample sweet spot partially
   survives, but the metric used to judge it does not.** New CLI
   `breadth-trend-oos` (`evotrader_bundle.py`, no new `loop.engine`
   function — reuses `benchmark_buy_hold`/`benchmark_trend_break_short`/
   `benchmark_breadth_trend_short` exactly as `short-headroom
   --trend-break/--breadth-trend` already call them) re-runs the
   2026-10-31 `breadth_threshold` sweep (0.2/0.3/0.4/0.5/0.6/0.7) against
   `history-perturb --independent`'s own tiling, same discipline
   `dual-trend-oos`/`regime-combo-oos` used. Two widths: 2.0y (5 windows,
   all bull — same finding every prior `-oos` check on this universe has
   made, there is no 2-year stretch in this history that nets bearish) and
   1.1333y (the champion's own per-fold width, 9 windows, 2 genuinely
   bearish — window 2, 2017-10 to 2018-11, buy&hold −38.8%; window 6,
   2022-04 to 2023-06, buy&hold −50.9%, the LUNA/FTX era already named in
   `regime-combo-oos`'s own 2026-10-24 result).

   Mean return across all valid windows, by threshold, both tilings agree
   on the ranking: 2.0y — trend-break −5.4%, th=0.2 −6.5%, 0.3 −3.1%,
   0.4 −4.5%, **0.5 +0.6%**, 0.6 −8.1%, **0.7 +5.9%**; 1.1333y —
   trend-break −6.5%, 0.2 −6.9%, 0.3 −7.2%, 0.4 −8.3%, **0.5 −1.8%**,
   0.6 −8.6%, **0.7 −1.9%**. On both independent tilings, th=0.5 and
   th=0.7 clearly and consistently beat both the unfiltered trend-break
   baseline and every lower threshold — this is the first parameter choice
   in item 5's whole `-oos` history (slope_lookback, short_regimes) that
   **holds up** rather than reversing out of sample. The 2026-10-31
   writeup's own pick (0.4-0.5 "defensible") was half right: 0.5
   generalizes, but 0.4 (and everything below it) does not — both
   tilings show 0.2-0.4 are no better than, or worse than, plain
   trend-break.

   The bear-window captured-edge metric tells a different story that
   turned out to be mostly noise, checked directly rather than assumed:
   per-window capture ratios for window 2 vs. window 6 are
   [+219.8%, −102.0%] at th=0.2 down to [+130.9%, −103.7%] at th=0.7 — **window
   6, the one genuinely severe crash in this sweep, is a real LOSS (not
   just "less captured") at every single threshold tested, including the
   unfiltered trend-break baseline itself** (−51.9% vs. buy&hold's
   −50.9%, essentially total headroom loss). The entire "130% captured"
   headline number this item's 2026-10-31 writeup and the live 4-fold
   sweep built on is coming from window 2's own outsized, amplified ratio
   (headroom only 38.8%, same thin-headroom amplification effect
   `regime-combo-oos`'s own writeup already flagged and warned against
   trusting), not from the mechanism working in a real crash. **Reading:
   mean return, not mean captured-edge, is the reliable statistic here too
   — same correction `regime-combo-oos` made for the same reason — and by
   that statistic, th=0.5/0.7 are a real, out-of-sample-replicated
   improvement over no filter, but "improvement" here still means smaller
   average losses across mostly-bull real crypto history, not a signal
   that would have made money in the one severe crash this sweep actually
   contains.** This sharpens rather than resolves the still-open,
   still owner-gated question of whether to let the Researcher open a
   short at all — item 5 now has its first threshold choice with genuine
   out-of-sample support, but no variant of any signal tried in this
   item's whole history (regime, trend-break, dual-trend, breadth-trend,
   or any combination) has ever actually profited in a real severe crash,
   only reduced losses in the bull markets that dominate this universe's
   history. Read-only throughout: no genome mutation, no `RiskJudge`/
   `SuperiorJudge` code path, no `live_state.json` touch,
   `evotrader.manifest` unchanged.

   **Measured 2026-11-07 (weekend all-hands): combined the two
   previously-separate non-regime confirmation dimensions — the
   2026-10-31/11-01 writeup's own named next step — and, tested
   honestly on each ingredient's OWN already-oos-validated parameter
   values rather than a fresh in-sample grid, it is a real but
   partial, non-dominant improvement, not a clean win.** New
   `loop.engine.benchmark_dual_breadth_trend_short` (9 new tests,
   `tests/test_dual_breadth_trend_short.py`, full suite 484 → 493)
   requires BOTH `benchmark_dual_trend_short`'s temporal filter (slow
   SMA flat-or-declining over `slope_lookback` bars) AND
   `benchmark_breadth_trend_short`'s cross-sectional filter (at least
   `breadth_threshold` of the universe also breaking down the same
   bar) before opening a short; covering is trend-break alone, same
   ablation discipline every sibling in this module uses. Wired into
   `short-headroom --dual-breadth [--slope-lookback N --breadth-threshold X]`
   and a new OOS command, `dual-breadth-trend-oos`. Learning directly
   from both ingredients' own history — dual-trend's in-sample
   `slope_lookback` sweet spot (40-50) did **not** survive its own
   `-oos` check (which found 10-20 to be the real out-of-sample-best
   region instead), and breadth-trend's 0.2-0.4 thresholds likewise
   failed to generalize while 0.5/0.7 held up — this deliberately
   tested only the combinations of already-validated values
   (`slope_lookback` ∈ {10, 20} × `breadth_threshold` ∈ {0.5, 0.7}, 4
   cells) against `history-perturb --independent`'s tiling, not a
   fresh grid mined against this sweep's own output.

   Result at 1.1333y tiling (9 windows, 2 genuinely bearish — window 2,
   2017-10 to 2018-12, buy&hold −47.9%; window 6, 2022-04 to 2023-06,
   buy&hold −51.6%, the LUNA/FTX era): mean return across all 8 valid
   windows — trend-break −10.3%, breadth-alone 0.5 −9.5%, breadth-alone
   0.7 −9.8%, **`slope_lookback=20, breadth_threshold=0.5` (db20/0.5)
   +2.1%** — the first positive mean-return result anywhere in this
   whole item's `-oos` history (every prior best, across regime-combo,
   dual-trend, and breadth-trend alone, was negative). db10/0.5 was
   also better than its breadth-alone baseline (−3.1% vs −9.5%); both
   0.7-threshold combinations (db10/0.7 −11.0%, db20/0.7 −5.5%) were
   flat-to-worse than breadth-alone 0.7. At the 2.0y tiling (5 windows,
   all bull, the same "no 2-year stretch in this history nets bearish"
   finding every prior `-oos` check has made), the ranking flips:
   breadth-alone 0.7 is best outright (+4.9%), db10/0.5 second (+2.4%),
   and db20/0.5 — the 1.1333y tiling's best cell — is only middling
   (+0.9%, still better than trend-break's −4.8% but well behind
   breadth-alone 0.7). **No single (slope_lookback, breadth_threshold)
   cell dominates both tilings** — the same non-dominance pattern
   `regime-combo-oos`/breadth-trend's own history has repeatedly found,
   now confirmed for this combination too.

   One sub-finding is consistent across BOTH tilings, though, and reads
   as more trustworthy than picking a single best cell: adding the
   slope filter on top of `breadth_threshold=0.5` helped or was
   roughly neutral in every case checked (1.1333y: −9.5%→−3.1%/+2.1%;
   2.0y: +0.4%→+2.4%/+0.9%), while adding it on top of
   `breadth_threshold=0.7` hurt badly in every case checked (1.1333y:
   −9.8%→−11.0%/−5.5%; 2.0y: +4.9%→−8.5%/−10.7%). The direction of that
   interaction, not any one cell's headline number, is the part of
   this result worth trusting. And the crash window still doesn't pay:
   even db20/0.5, the best cell found, still LOSES money in window 6
   (−23.9%) — the smallest loss of any variant tested in this specific
   session's table for that window, but still a loss, not a profit —
   extending rather than breaking the standing finding that no signal
   tried anywhere in item 5's history has ever actually profited in a
   real severe crash, only reduced losses elsewhere. Does not change
   the still-open, still owner-gated question of whether to let the
   Researcher open a short at all. Read-only throughout: no genome
   mutation, no `RiskJudge`/`SuperiorJudge` code path, no
   `live_state.json` touch, `evotrader.manifest` unchanged
   (`loop/engine.py` is not `_PROTECTED`).

   **Measured 2026-11-08 (weekend all-hands): built and OOS-checked a
   third genuinely new confirmation dimension — realized VOLATILITY
   EXPANSION, distinct from dual-trend's TEMPORAL and breadth-trend's
   CROSS-SECTIONAL dimensions — and it hits the exact same wall both of
   those did: a real-looking in-sample sweet spot that does not survive
   contact with windows it was never tuned on.** New
   `loop.engine.benchmark_vol_expansion_short` (12 new tests,
   `tests/test_vol_expansion_short.py`, full suite 493 → 505) gates
   trend-break's own entry on the ratio of short-term to long-term
   realized return volatility (`vol_short`/`vol_long`, computed directly
   from the same per-symbol closes every sibling here reads, never
   `agents.analyst.Analyst`'s own `vol_ratio` feature or any genome)
   being at or above `vol_ratio_threshold` — the idea being that a real
   breakdown is usually also a volatility event (the LUNA/FTX crash this
   item's own history keeps citing was not just a decline, it traded in
   ranges several times normal), while an ordinary pullback inside an
   intact bull market is comparatively quiet. Covering is trend-break
   alone, same ablation discipline every sibling uses. Wired into
   `short-headroom --vol-expansion [--vol-ratio-threshold/--vol-short/
   --vol-long]` and a new OOS command, `vol-expansion-oos`, mirroring
   `dual-trend-oos`/`breadth-trend-oos` exactly.

   First in-sample read against the live champion's own 4 fold/holdout
   windows (same session, same data snapshot, so directly comparable to
   trend-break/dual-trend/breadth-trend run alongside it): at the shipped
   default `vol_ratio_threshold=1.3`, it is the MOST selective of the
   four signals (avg concurrent short 3.84–8.79, vs. 6.78–13.90 for the
   other three) — it cuts bull-market losses more than plain trend-break
   or breadth-trend (fold 1 −19.6% / fold 2 −28.8%, vs. trend-break's
   −31.7%/−39.2% and breadth-trend's −36.6%/−43.8%) but less than
   dual-trend (−11.9%/−24.6%) — and it captures far less of the one real
   bear window's edge than any of the other three (fold 3: +12% captured,
   vs. dual-trend's 58%, trend-break's 78%, breadth-trend's 105%) and is
   worst of the four on holdout (−10.5%). A `vol_ratio_threshold` sweep
   (1.0/1.1/1.2/1.3/1.5/2.0) against those same 4 windows found bear-window
   capture rising roughly monotonically with the threshold (−41% at 1.0
   up to +22% at 1.5, then **zero trades at all** at 2.0 — too strict for
   this universe at this `vol_short`/`vol_long` setting) and mean return
   across all 4 windows best at 1.5 (−7.2%, vs. the shipped default 1.3's
   −14.0%) — an in-sample sweet spot shaped exactly like dual-trend's own
   40–50 `slope_lookback` finding before `dual-trend-oos` checked it.

   `vol-expansion-oos` ran the identical sweep against
   `history-perturb --independent`'s tiling, both widths, same discipline
   `dual-trend-oos`/`breadth-trend-oos` used. At 2.0y (5 windows, all
   bull — same "no 2-year stretch in this history nets bearish" finding
   every prior `-oos` check has made): mean return — trend-break −3.4%,
   **th=1.0 +4.1%, th=1.1 +1.2%** (both beat trend-break), th=1.2 −15.6%,
   th=1.3 −16.6%, th=1.5 −13.0%, th=2.0 +0.0% (no trades). The in-sample
   "best" value (1.5) is one of the *worst* here, and the two values that
   actually win (1.0/1.1) are the loosest ones tried, the opposite
   direction from what the in-sample sweep suggested. At 1.1333y (9
   windows, 2 genuinely bearish — window 2, 2017-10 to 2018-12, buy&hold
   −45.9%; window 6, 2022-04 to 2023-06, buy&hold −50.8%, the LUNA/FTX
   era): mean return — trend-break −9.2%, th=1.0 −11.6%, th=1.1 −12.1%,
   th=1.2 −16.5%, th=1.3 −16.4%, **th=1.5 −5.4%** (the only threshold here
   that beats trend-break), th=2.0 +0.0%. On this tiling 1.5 *does* win —
   but the bear-window captured-edge ranking inverts relative to the
   in-sample read: th=1.0/1.1 capture the most of the two real bear
   windows' edge here (+22.0%/+22.5%) while th=1.2/1.3 are net losses
   (−22.6%/−23.6%) and th=1.5 captures only +5.0% — the lower thresholds
   that lost on mean return are the ones that actually caught the bear
   windows, and the higher threshold that won on mean return barely
   caught them at all. **No single `vol_ratio_threshold` wins on both
   tilings, and no threshold's bear-window behavior is consistent between
   the in-sample read and either out-of-sample tiling** — the same
   non-dominance pattern `regime-combo-oos`/`dual-breadth-trend-oos` both
   already found, now confirmed for a third, structurally different
   confirmation dimension.

   **Reading for item 5 overall**: three genuinely different price-only
   confirmation dimensions have now been tried against trend-break's
   entry (temporal: dual-trend; cross-sectional: breadth-trend;
   volatility-character: vol-expansion) plus two regime-based
   combinations (combined; asymmetric) and one dimension-combination
   (dual-breadth-trend) — and every single one of these six variants
   has shown the identical shape: an apparent in-sample improvement at
   some parameter value that either fails an out-of-sample check outright
   (dual-trend, vol-expansion) or survives only partially and
   non-dominantly across tilings (breadth-trend, dual-breadth-trend), and
   not one has ever been shown, out of sample, to reliably profit in a
   real severe crash — the thing a short-selling capability would
   actually be for. This is now a consistent pattern across three
   independently-constructed signal types, not a property of one
   unlucky dimension. Recommendation, not a decision (this item's
   whole history of real design work still needs the owner's sign-off
   per "Owner decisions pending" before any of it could be wired into a
   real short-opening path): further search inside this same family —
   another confirmation dimension computed from the same daily OHLCV
   data, swept and OOS-checked the same way — looks to be running into
   a real ceiling, not a string of bad luck, and is unlikely to be the
   highest-value use of a future session's time on this item. A
   different kind of input (e.g. a genuinely measured crypto borrow
   rate instead of the modelled constant every result in this item has
   used, on-chain or order-book data, or just accepting that daily
   OHLCV alone may not contain a reliably-OOS short-timing signal for
   this universe) would be needed before this item is likely to move
   further — not another sweep of another scalar threshold on the same
   data. Read-only throughout: no genome mutation, no `RiskJudge`/
   `SuperiorJudge` code path, no `live_state.json` touch,
   `evotrader.manifest` unchanged (`loop/engine.py` is not `_PROTECTED`).

   **Checked 2026-12-05 (weekend all-hands): the "measured crypto borrow
   rate" alternative-input this writeup named is not reachable from this
   environment — closed, not just untried.** `fapi.binance.com` (where
   Binance's real funding-rate history lives) returned HTTP 451 with
   Binance's own "restricted location" message on a direct `curl` — this is
   Binance's own geo-restriction, not a proxy/allowlist block (`data-api.
   binance.vision`, the spot-kline mirror this repo already uses for
   everything else, is unaffected). Five minutes spent, no code written.
   Narrows the "different kind of input" options this item's own 2026-11-08
   conclusion named down to on-chain/order-book data (not attempted, bigger
   scope) or accepting that daily OHLCV alone may not contain a reliably-OOS
   short-timing signal for this universe. Does not change the still-open,
   still owner-gated question of whether to let the Researcher open a short
   at all.

6. **Equities/FX** behind the same `MarketData` interface.

   **Design pass done 2026-09-02 (3-hourly check, ~15:46-16:05 UTC), no code
   shipped — see "Current state" above and
   `runs/2026-09-02-1550-equities-fx-design-pass.md`.** Correction to this
   item's own wording: no `MarketData` class/ABC/Protocol exists today —
   `core/market.py`'s free-function surface (`fetch_klines`/`load`/
   `load_universe`/`Replay`) is imported ad hoc in ~20+ places (`core/live.py`,
   `loop/engine.py`, `agents/analyst.py`, `run_from_files.py`, `tools/*.py`,
   plus 30+ per-function imports inside `evotrader_bundle.py`'s flattened
   mirror), not injected through one class the way item 5's `PaperBroker` is
   — so there is no single method surface to extend the way item 5's
   `.short()`/`.cover()` slice could. Traced the crypto-specific assumptions
   living outside any `_PROTECTED` file: `core/live.py`'s tick cadence has no
   market-hours/session/holiday gate (crypto never closes, so nothing has
   ever needed one); `core/market.py:114-130`'s `find_gaps` assumes a fixed
   calendar-step grid (would false-positive on every equity weekend/holiday);
   `"BTCUSDT"`-style symbol concatenation is load-bearing in
   `core/genome.py`'s default `universe`, `agents/analyst.py`'s
   `regime_anchor`, and `top_symbols_by_volume()`'s USDT-only filtering; and
   the genome schema has no asset-class/quote-currency/session-calendar
   field at all. **Also flags an orphaned finding**: `.env.example` already
   stages Alpaca paper-trading credentials
   (`APCA_API_BASE_URL`/`APCA_API_KEY_ID`/`APCA_API_SECRET_KEY`) with zero
   other references anywhere in the repo — looks like a forgotten or
   anticipatory placeholder, not partial implementation; worth a human
   confirming intent before picking a real data source. **No code shipped
   deliberately**: the honest small-and-isolated slice available today (a
   new fetcher, a session-aware `find_gaps` variant) would have zero real
   consumer until a data source is actually chosen — scaffolding with no
   caller is dead weight, not progress. **Concretely scoped next step**:
   (1) a human picks a real data source (Alpaca vs. a free historical
   mirror analogous to `data-api.binance.vision`); (2) then an isolated
   additive fetcher in `core/market.py` + a session-aware `find_gaps`
   variant (additive optional param, default preserves today's behavior
   byte-for-byte), each tested against synthetic fixtures in isolation; (3)
   stop there — wiring a real trading-hours gate into `core/live.py`'s tick
   cadence, a genome `asset_class` field, and `top_symbols_by_volume()`'s
   quote-currency filtering are separate, bigger, riskier follow-on
   sessions, same discipline item 5 and item 7 both used.

7. **Unflatten `evotrader_bundle.py` into real files.** The `_SRC` dict keys map
   directly onto a normal multi-file layout (`_SRC['core.types']` →
   `core/types.py`, etc.). This is the real fix for the transcription-risk
   pattern that caused problems during the 2026-08-15 migration (nbsp characters
   silently corrupting whitespace when the bundle was extracted from a rendered
   view — caught by the constitution checksum and `py_compile`, not by luck).
   Do it as its own isolated commit, keep the bundle working as a fallback until
   the unflattened version is proven equivalent (same checksum, same
   tick/summary output against the same `live_state.json`), and don't switch the
   live trading path until confident. Explicitly optional and explicitly last.

   **Tool shipped 2026-08-20 (3-hourly check), not the unflatten itself:**
   `tools/edit_bundle_module.py` extracts any one `_SRC` module to a real
   `.py` file and reinserts it, with a `verify` round-trip check — see
   "Current state" above and `runs/2026-08-20-0348-bundle-edit-tool.md`. This
   doesn't do the unflatten (still a bigger, separate, isolated-commit task
   as described above), but it's the safer way to touch bundle internals for
   any smaller edit in the meantime, including a future attempt at this item.

   **Done 2026-08-23 (weekend all-hands): the safe half of the unflatten
   itself — see "Current state" above and
   `runs/2026-08-23-0600-weekend-all-hands.md`.** Real `core/`/`agents/`/
   `loop/`/`constitution/` packages now exist on disk, byte-identical to the
   bundle's own `_SRC` entries, verified by re-running the full test suite
   against them directly (192/192, matching baseline) plus a new permanent
   drift guard (`tests/test_unflattened_files_match_bundle.py`, 17 tests).
   The live path is untouched — `evotrader_bundle.py` is still what every
   scheduled command runs, byte-identical before/after. Still open, and
   explicitly the riskier remainder: no bundler exists to regenerate the
   bundle from the real files (so hand-editing a real file today would drift
   silently past the new test's byte-for-byte check unless
   `tools/edit_bundle_module.py reinsert` is also run), and no CLI entrypoint
   runs the live commands against the real files — both needed before this
   item can be called fully closed, both bigger and separate from this
   session's scope.

   **Done 2026-08-23 (3-hourly check): the bundler now exists — see "Current
   state" above and `runs/2026-08-23-0648-bundle-sync-tool.md`.**
   `tools/edit_bundle_module.py sync [--check]` regenerates every `_SRC`
   entry from the real files (or reports drift without writing), verified
   both synthetically (10 new tests) and against the real repo (a true
   no-op today, and correctly flags a deliberately-induced one-line edit as
   drift). Hand-editing a real file directly and running `sync` now keeps
   the bundle honest without needing `tools/edit_bundle_module.py reinsert`
   as a separate manual step. **Item 7's one remaining piece**: no CLI
   entrypoint runs the live commands (`tick`/`summary`/`evolve`/...) against
   the real files instead of the bundle — that's the actual cutover, still a
   bigger, riskier, separate session, not attempted here.

   **Done 2026-08-23 (3-hourly check): a safe first slice of that remaining
   piece — see "Current state" above and
   `runs/2026-08-23-0946-run-from-files-entrypoint.md`.** New
   `run_from_files.py` runs `summary`/`signals` (the two commands that never
   write to `live_state.json`) against the real files, verified
   byte-for-byte identical to the bundle's output for the same commands.
   Still open, and still the riskier remainder: `tick`/`evolve` (the
   state-mutating commands) are not wired up against the real files, and no
   scheduled run has been pointed at this file instead of the bundle — that
   decision, and the work to get there safely, is still a separate, bigger
   session.

   **Grown 2026-08-23 (3-hourly check): `run_from_files.py`'s read-only
   surface widened to `holdout-pressure` and `regime` — see "Current state"
   above and `runs/2026-08-23-1254-run-from-files-diagnostics.md`.** Both
   transcribed verbatim from the bundle, verified byte-identical output.
   Still open, and still the actual point of this item: `tick`/`evolve`
   against the real files, and the decision to ever point a scheduled run
   here instead of at the bundle — a separate, bigger, riskier session, not
   moved forward by this or any prior read-only-surface addition.

   **Grown further 2026-08-23 (3-hourly check, 15:46 UTC): a third
   diagnostic, `fold-dd-blindspot` — see "Current state" above and
   `runs/2026-08-23-1548-run-from-files-fold-dd-blindspot.md`.** Same
   verbatim-transcription discipline, verified byte-identical output with
   and without `--also-version`. Still open, and still the actual point of
   this item: `tick`/`evolve` against the real files, and the decision to
   ever point a scheduled run here instead of the bundle. This makes four
   sessions today growing this read-only surface (entrypoint, then two more
   diagnostics, now this one) without touching that actual cutover — the
   next session picking up item 7 should weigh whether continuing to widen
   the read-only surface is still the highest-value use of a slot, versus
   either attempting a scoped piece of the real cutover (e.g. a `signals`-
   style dry-run of `tick`'s decision logic that stops short of `acct.save()`)
   or picking up a different open item entirely.

   **Done 2026-08-23 (3-hourly check, 18:45 UTC): took the scoped piece the
   entry above floated — see "Current state" above.** New `tick-dry-run`
   command runs the real `LiveAccount.tick()` end-to-end (market data,
   Council, both judges) against the real files but never calls
   `acct.save()`, verified against the live state (matches
   `evotrader_bundle.py tick`'s own bar/tick number on the skip path,
   `live_state.json` md5 unchanged). This is the first command in
   `run_from_files.py` to touch the state-mutating method at all — a
   meaningfully different, narrower kind of safety guarantee than the five
   purely-read-only commands before it. **Still open, and now the sharper
   remaining piece**: `tick-dry-run` has only been exercised on an
   already-traded bar (the skip path) — its non-skip branch (a genuine new
   decision, built from a real would-be order list) is untested against
   live data because no bar has been open-and-untraded at the moment a
   session ran it yet; and the actual cutover — a *saving* `tick` (and
   `evolve`) against the real files, plus the decision to ever point a
   scheduled run at `run_from_files.py` instead of the bundle — remains
   separate, bigger, and riskier, not attempted here.

   **Done 2026-08-24 (3-hourly check): the non-skip branch now has automated
   coverage — see "Current state" above and
   `tests/test_run_from_files_matches_bundle.py`'s two new
   `test_tick_dry_run_*` tests.** Sidesteps the live-timing blocker entirely
   with a fully synthetic scratch universe instead of waiting for a session
   to land in the narrow post-close-pre-00:20-UTC window. This closes the
   "untested against a real decision" gap the entry above flagged, but it is
   deliberately not the same thing as verifying against real live data with
   a real would-be order list — that specific check (real files, real
   universe, a genuinely untraded bar) is still open and still requires that
   narrow window; whoever next lands in it should still run `tick-dry-run`
   first, same as the 2026-08-23 18:45 UTC entry originally suggested. The
   actual cutover — `tick`/`evolve` saving against the real files, and the
   decision to ever point a scheduled run at `run_from_files.py` instead of
   the bundle — remains separate, bigger, and riskier, not attempted here.

   **Done 2026-08-24 (3-hourly check, ~06:56 UTC): `evolve-dry-run` ships —
   see "Current state" above and `runs/2026-08-24-0656-evolve-dry-run.md`.**
   The second and last state-mutating command (`evolve`, alongside `tick`)
   now has a tested dry-run twin: runs the real `loop.evolve.EvolutionRun`
   against the real files but never calls `acct.save()`, verified with a
   new ~4.1-year synthetic universe fixture (`evolve`'s own `load_universe`
   window is 4y, wider than `tick-dry-run`'s 1.5y one) and two new tests
   covering both the never-saves guarantee and the researcher-memory resume
   wiring. Both of `run_from_files.py`'s missing commands relative to the
   bundle are now at least dry-run-safe. **Still the actual remaining
   piece, unchanged by this**: a genuinely *saving* `tick`/`evolve` against
   the real files, and the decision to ever schedule a run against
   `run_from_files.py` instead of the bundle at all — both explicitly
   bigger and riskier, not attempted here. With both dry-run commands done,
   that decision — not another dry-run or read-only addition — is the
   natural next checkpoint for whoever next picks up this item.

   **Done 2026-08-24 (3-hourly check, ~09:46 UTC): the actual cutover
   shipped — see "Current state" above.** `run_from_files.py tick`/`evolve`
   now genuinely call `acct.save()`, transcribed verbatim from the bundle's
   own command bodies. The 09:00 UTC daily discussion the same day checked
   explicitly whether this needed owner sign-off before proceeding and
   concluded it didn't (an engineering/testing milestone the existing
   byte-identical-verification discipline already covers, not a
   real-money or risk-appetite call). Item 7 is now feature-complete
   relative to the bundle: every state-mutating command exists in both
   dry-run and real form against the real files, proven equivalent to the
   bundle's own behavior by direct subprocess comparison (`tick`) or by
   comparison against its own dry-run twin (`evolve`, since the bundle's
   `evolve` has no `--seed` flag to pin a subprocess comparison down with).
   **What's left is deliberately not engineering**: no scheduled run has
   been pointed at `run_from_files.py` instead of the bundle, and
   `evotrader_bundle.py` remains what every scheduled command actually
   runs. Whether to ever make that switch — and if so, whether to cut over
   all at once or command-by-command, and what if anything should keep the
   bundle as a fallback — is a migration-policy question, not a
   correctness one; nothing currently forces it, since the bundle and the
   real files are now proven to behave identically and either can be
   maintained going forward (`tools/edit_bundle_module.py sync` keeps them
   that way). Not attempted here, and not obviously worth attempting
   without a reason to prefer one entrypoint over the other beyond "it's
   more files" — flagging this explicitly so the next session doesn't
   default to treating it as unfinished engineering work.

8. **`consult_conservative`'s entry-vs-exit role asymmetry** — the 2026-08-16
   "Measured" section below found it -$8,159 as an entry signal (38% win) but
   +$25,706 as an exit signal (89% win), and nothing acted on it until now.

   **Tested 2026-08-23 (3-hourly check): genome-dependent, not a fixed law —
   see "Current state" above and
   `runs/2026-08-23-0352-consult-role-test-diagnostic.md`.** New read-only
   `consult-role-test [--also-version N]` (monkeypatches
   `ConservativeConsult.consider` to strip its buy intents for one extra
   `run_backtest` call, restores immediately after, nothing persisted) tested
   all three real champions: v1 gets worse with entries suppressed (-11.8% →
   -34.4% return), v2 improves sharply (fitness 0.183 → 0.584, maxDD -38.1% →
   -29.9%), v3 (live) is essentially flat (4 fewer trades out of 1069,
   everything else unchanged to the precision reported) — reading:
   13+ generations of unrelated tuning already pushed v3's own entry gate
   (`rsi_buy_below`/`z_buy_below`/`max_dd_from_high`) tight enough that it
   rarely fires as an entry any more, so the bad-buyer problem looks
   search-corrected for the current champion specifically, not a general
   property worth building a real gene for right now. Closed for v3 unless a
   future promotion re-widens that gate — if one does, re-running
   `consult-role-test` at that point is a one-line check for whether the
   problem has come back.

9. **Don't wrap a backgrounded `evolve`/long-running command in `nohup ... &`
   inside a single tool call.** Flagged in
   `runs/2026-08-28-0020-daily-trading.md`: doing that detaches the real
   process from the tool call's own lifecycle — the wrapper script returns
   (and the tool reports "completed") almost immediately, while the actual
   `python3 evotrader_bundle.py evolve N` keeps running orphaned under
   `nohup`. Harmless once you know to poll the real PID with `kill -0`
   instead of trusting the tool's completion signal, but it wastes a run's
   attention rediscovering that. Just background the `python3
   evotrader_bundle.py evolve N` command directly — no `nohup`/`&` combo —
   so the tool's own completion notification lines up with the process
   actually exiting.

   **Pointer (2026-09-08, 20:30 UTC daily evaluation):** this had recurred
   5 times in a single week per the `Current state` log (09-06, 09-07 x2,
   09-08 x2), each caught with no harm but each re-spending attention on
   the same rediscovery. Since this roadmap position (far down the file)
   was evidently not visible enough at the moment the command gets typed,
   an inline warning was added directly next to `evolve N` in the ###
   Commands listing near the top of the file instead. If it keeps
   recurring after that, doc placement isn't the fix and something more
   mechanical (a wrapper script, a pre-flight check) is probably
   warranted.

   **New trigger shape (2026-09-09, 00:46 UTC 3-hourly check):** recurred a
   sixth time, but via a different mechanism than any prior instance — not a
   `nohup ... &` string, but a tool-level `run_in_background: true` combined
   with a trailing shell `&` inside the same command. The two-line wrapper
   (launch python in background, echo its PID) finished almost instantly and
   the tool reported the whole call "completed", while the real `evolve`
   process kept running detached for ~29 more minutes. Caught immediately
   (`updated` timestamp unchanged, `kill -0 <pid>` still alive), no harm — see
   `runs/2026-09-09-0119-evolve-batch-v3.md`. The inline `### Commands`
   warning added 2026-09-08 doesn't cover this shape since it warns against
   `nohup`, not against pairing the tool's own backgrounding with a shell
   `&`. **Rule of thumb for future sessions: never put a trailing `&` in a
   command string that is also run with the tool's `run_in_background`
   option — pick exactly one backgrounding mechanism, not both.**

   **Related mistake, different shape (2026-09-09, ~13:00 UTC 3-hourly
   check):** backgrounding `evolve` correctly (single mechanism) but piping
   its stdout through `tail -60` before it ever reached the log file lost
   3 of 15 generations' output permanently, since the file is the only
   record of a backgrounded command — don't truncate before capture; pipe to
   `tee`, or don't pipe at all, and `tail` only when later *displaying* an
   already-complete file.

   **Mechanical fix shipped 2026-09-09 (3-hourly check, ~21:47-22:00 UTC):**
   per this item's own 2026-09-08 note ("if it keeps recurring after
   [the doc fix], something more mechanical ... is probably warranted") — it
   did keep recurring (twice more on 2026-09-09) after that doc fix, so this
   is that wrapper. New `tools/background_runner.py`
   (`tests/test_background_runner.py`, 6 tests against real subprocesses, no
   mocking; full suite 384 → 390) exposes `start`/`wait` as two separate CLI
   calls: `start` launches the target command detached (`start_new_session`,
   no `nohup`/`&` needed, so there is nothing to accidentally pair with a
   tool's own `run_in_background`) with all output captured to a log file
   from the first byte (no pipe, nothing to truncate) and returns almost
   instantly with the real child PID; `wait` blocks (safe to combine with the
   calling tool's own backgrounding, since `wait` itself spawns nothing) until
   the child's real exit code — written by the child itself on completion —
   appears in a status file, which works even though `wait` runs in a
   separate process from `start` and is not the child's parent. Genome/state
   untouched at ship time — that was tooling only, verified via direct
   `live_state.json`/constitution checks, not the usual evolve-batch diff.

   **First real `evolve` batch confirmed 2026-09-10 (3-hourly check,
   ~00:46-01:13 UTC): worked exactly as designed, no issues.** `start`
   returned in well under a second with the real child PID; `wait` blocked
   the full ~22-minute run and returned the real exit code from the child's
   own status-file write; the log file captured all 15 generations' output
   from the first byte, nothing truncated. See "Current state" and
   `runs/2026-09-10-0113-evolve-batch-v3-background-runner-first-use.md`.
   Recommended as the default way to run `evolve N` from here on — no
   nohup/`&`, nothing to accidentally pair with a tool's own
   `run_in_background`.

   **Third recurrence, 2026-11-28 (3-hourly check, ~01:18 UTC), this time on
   a verification `pytest` run rather than `evolve` itself** (the second
   was 2026-11-27 ~22:17 UTC): a trailing shell `&` was combined with the
   calling tool's own `run_in_background: true` to launch the post-batch
   pytest check, and the tool reported the wrapper "completed" in seconds
   (it had only run the `echo` of the child PID) while the real `pytest`
   process kept running detached for its full ~145s. Caught immediately by
   noticing the captured log was truncated mid-run and confirming the real
   PID was still alive via `ps`/`kill -0`, then waited correctly by polling
   that PID. No state touched either way. Same root cause as both prior
   recurrences (pairing the tool's own backgrounding with a shell-level
   `&`), now on a third different command — the fix is the same each time:
   never type a trailing `&` at all when also passing `run_in_background:
   true`, regardless of what's being backgrounded.

10. **Dashboard's "genome" stat tile can show a stale/wrong version when
    `state/genomes/champion.json` disagrees with `live_state.json`.**
    Confirmed on today's tick 28 commit (`8379290`, 2026-09-11 00:26 UTC,
    caught by the 20:30 UTC daily evaluation): the published `index.html`
    showed "genome v1 / 5 generation(s) run" while `live_state.json`'s
    `genome.version` was correctly 3 the whole time (confirmed by
    `runs/2026-09-11-0020-daily-trading.md` and by `evotrader_bundle.py
    tick`'s own logged `genome_version: 3`). The next commit 9 minutes
    later (`5a21d96`, 00:35 UTC, the day's first evolve batch) silently
    corrected the same tile back to "v3". Root cause:
    `evotrader_dashboard.py`'s `build()` does `champ = _read(P_CHAMP, {})
    or live.get("genome", {}) or {}` (`P_CHAMP` =
    `state/genomes/champion.json`) and prefers that on-disk cache over
    `live_state.json`, the documented source of truth — the same class of
    staleness already tracked above (`_reconstruct_champion_genome`'s
    `Genome.champion()` read, ~line 1573) reading a `champion.json` left
    over from an earlier point in the container's lifetime. Since
    `state/` is gitignored and only gets freshly overwritten with the
    live champion when `evolve` itself runs, a dashboard rebuild that
    happens before that container's first `evolve` call — exactly what
    the daily-trading tick's own rebuild step does — can render a version
    number that's behind reality, published live until the next commit
    happens to overwrite it. Fix direction: have the genome stat tile
    trust `live_state.json`'s `genome.version` unconditionally (only fall
    back to `champion.json` for fields not present in `live_state`), or
    at minimum assert `champ.get("version") == live.get("genome",
    {}).get("version")` before using the disk copy. Not fixed here —
    flagging for a future session, since it's a mechanism/display
    correctness bug, not a trading-strategy call.

    **Fixed 2026-09-11 (3-hourly check, ~21:47 UTC): `build()` now prefers
    `live.get("genome")` over the disk cache** (`evotrader_dashboard.py`,
    `champ = live.get("genome") or _read(P_CHAMP, {}) or {}` — was the
    other way around). `champ` is only ever used for its `version` field
    (the stat tile and `_genome_sub`'s champion-memory match), so no other
    field needed a fallback rule. New regression test
    `tests/test_dashboard_champion_stat.py::test_build_prefers_live_state_genome_over_stale_champion_cache`
    builds against a scratch `live_state.json` (version 3) and a
    deliberately stale scratch `champion.json` (version 1) and asserts the
    rendered page shows v3. Rebuilding `index.html` in this container with
    the fix applied actually flipped the previously-committed page from a
    stale "v1 / 5 generation(s) run" back to the correct "v3 / ... 11048
    challenger idea(s) tried" — the exact staleness this item described was
    live on the public dashboard again at the start of this cycle, not just
    a historical 9-minute blip. `python3 -m pytest -q` 391/391 (390 baseline
    + 1 new test). No trading, no genome, no constitution change.

11. **Flagged 2026-09-14 (3-hourly check, ~21:47-22:34 UTC): this file has
    regrown past its 256KB single-read limit again — measured 282KB just
    now, up from the ~189KB it was cut to on 2026-09-10 (see the "Archived
    2026-09-10" entry above) and the ~242KB the 2026-09-04 archival pass
    predicted it would keep hitting "if this file keeps growing at a
    similar rate."** The "Current state" log currently runs unbroken from
    2026-09-02 ~21:47 UTC (the last chronological archival's cutoff) through
    today — about 12 days of 3-hourly entries never rotated out. Not
    attempted this cycle: a chronological archival pass (moving the oldest
    slice to a new `AGENTS_ARCHIVE_...` file, verbatim, matching the
    2026-09-04/2026-09-10 pattern) needs a careful read of the exact section
    boundaries first — the tail of "Current state" turns out to interleave
    with older reference material (e.g. the researcher-memory/boldness
    discussion and a 2026-08-18 entry both sit *after* the 2026-09-02 cutoff
    marker in file order, not before it), so a rushed cut risked archiving
    or duplicating the wrong span. Concretely scoped next step: a session
    with room to spend most of its slot on this should re-derive the exact
    boundary (probably keeping roughly the last 5-7 days of dated entries,
    archiving the rest into a new dated file) the same careful way the two
    prior archival sessions did, verify nothing is reworded or lost, and
    confirm `python3 -m pytest -q` stays green throughout (no code changes
    expected, text-only).

    **Resolved 2026-09-15 (3-hourly check, ~00:48-01:xx UTC): archived.**
    Cut the chronological "Current state" log at the clean bullet boundary
    between the last 2026-09-07 entry and the first 2026-09-08 entry (line
    2125 of the pre-cut file) — keeps roughly the last 7 days (2026-09-08
    ~00:47 UTC onward), moves 2026-09-02 ~21:47 through 2026-09-08 ~00:47
    UTC (plus the old "Archived 2026-09-04" pointer entry, which had ended
    up positioned after the chronological log's oldest real entry) verbatim
    into new `AGENTS_ARCHIVE_2026-09-02_to_2026-09-08.md`. The "interleaving"
    this entry flagged turned out to be the static promotion-history/"Two
    flaws"/this Next-steps list sitting *after* the chronological log in
    file order (not interleaved within it) — the cut simply stops exactly
    before the `### The first promotion` heading, so none of that reference
    material was ever at risk. Verified: `diff` of the removed slice against
    the archive file's body byte-for-byte identical; reconstructing
    (kept-top + kept-bottom) from the original file byte-for-byte matches
    the new file minus the new pointer entry; `AGENTS.md` now ~220KB/3300
    lines, back under the 256KB limit. `python3 -m pytest -q` 415/415 both
    before and after (text-only change, no code touched). No protected file
    touched, `live_state.json` untouched.

12. **RESOLVED 2026-09-16 (3-hourly check, ~00:48-01:04 UTC): hash-based
    `researcher_memory["tested"]` identity shipped and applied to the real
    account.** `agents/researcher.py`'s `Researcher.key()` now returns a
    16-hex-char sha256 hash of the sorted patch instead of the patch itself;
    `Researcher.migrate_tested_entry()` normalizes a mixed old/new `tested`
    list to that identity on read. Updated every reconstruction site
    (`evotrader_bundle.py`'s `evolve`/`disagreement-sweep`,
    `run_from_files.py`'s `_cmd_evolve`/`_cmd_evolve_dry_run`) — the
    count-only sites needed no change. New `tests/test_researcher_memory_hash.py`
    (7 tests, full suite 422/422). Ran the new `tools/migrate_tested_memory.py`
    against the real `live_state.json`: `researcher_memory["tested"]`
    17,710 entries before and after (membership unchanged, byte-for-byte
    diff confirmed only `researcher_memory`/`updated` changed), file
    **57.2MB → 7.2MB**. See `runs/2026-09-16-0104-item12-tested-memory-hash-fix.md`
    for the full trail. Future growth is now bounded by candidate *count*,
    not patch size — no longer on a collision course with GitHub's push
    limit. Original flag (2026-09-15, kept below for the root-cause trail):
    `live_state.json`
    is on a growth trajectory that hits GitHub's hard 100MB per-file push
    limit around 2026-09-24/25 — about 9 days out at the time of writing.**
    See `runs/2026-09-15-2220-evolve-batch-v3.md`'s "New finding" section for
    the full trail. This cycle's `git push` printed GitHub's large-file
    warning (`GH001`, currently 57.2MB, past the 50MB recommended-max
    threshold) for the first time logged anywhere in this file. Sampled the
    file's size at 6 points across recent history via `git cat-file -s
    <commit>:live_state.json` (plain `git log --stat` on this file is too
    slow to use interactively — the diffs are enormous): 38.0MB
    (2026-09-11) → 44.0MB (09-12) → 49.4MB (09-13) → 53.6MB (09-15 00:23) →
    56.0MB (09-15 16:18) → 57.2MB (09-15 22:20), ~4.8MB/day average over the
    last 4 days.

    **Root cause, precisely identified**: `researcher_memory` is 29.1MB of
    the current 57.2MB file (`lineage` is a comparatively small 5.7MB — it's
    already capped at 200 entries by `core.live._trim_lineage`, working as
    designed and not part of this problem). Inside `researcher_memory`, the
    `tested` field is a list of 17,710 entries — one per candidate mutation
    ever tried against the live (unbeaten since promotion) v3 champion — and
    each entry is the candidate's *full* genome patch, not a hash:
    `agents/researcher.py`'s `Researcher.key(m)` returns `tuple((k, str(v))
    for k, v in sorted(m.patch.items()))`, every gene key/value pair in the
    mutation (some blind perturbations touch ~38 genes at once). This list
    has **no cap or trim anywhere** — confirmed by grep, nothing bounds it —
    and only resets when the champion is beaten, which hasn't happened since
    the v2→v3 promotion; every batch this week has held `aggregate_fitness`
    flat at 1.537, so the list has grown every single generation with
    nothing to stop it, exactly matching the observed growth rate.

    **Not fixed this cycle, deliberately** — this is real design work, not a
    quick edit, and this session judged it too large a blast radius to rush:
    the obvious fix direction (store a stable hash of the sorted patch
    instead of the patch itself, both in `Researcher.key()`'s in-memory
    identity and in the persisted `researcher_memory["tested"]` list) is a
    cross-cutting identity read/written in at least 7 places across
    `evotrader_bundle.py` (multiple CLI command sites serialize/deserialize
    it) plus `agents/researcher.py:307` and `loop/evolve.py`'s
    `EvolutionRun`, and needs an explicit decision on backward compatibility
    with the 17,710 full-patch entries already committed live today —
    migrate them to hashes once (rewriting recent history's dedup identity),
    or let old- and new-format entries co-exist during some transition.
    Getting this wrong risks silently breaking the deduplication memory the
    2026-08-15 fix (see "Two flaws found by watching it run" above) was
    built to protect — re-testing the same near-miss candidates over and
    over — which would be a quiet regression, not a loud one. Many other
    scheduled sessions read and write this same file continuously; this one
    chose to document precisely rather than risk a rushed cross-cutting
    change.

    **Concretely scoped next step for whoever picks this up**: design the
    hash-based `tested` identity (a stable hash of `Researcher.key()`'s
    existing sorted-tuple representation is the obvious candidate — e.g.
    `hashlib.sha256(repr(...).encode()).hexdigest()[:16]`, short enough to
    shrink `tested` by roughly two orders of magnitude), decide the
    migration story for the already-persisted full-patch entries (simplest:
    a one-time one-way conversion of the existing list to hashes on next
    load, since the full patches were never used for anything but
    membership testing), update every read/write site listed above plus the
    bundle (`tools/edit_bundle_module.py sync`), and add a regression test
    asserting `researcher_memory["tested"]` shrinks by roughly the expected
    factor on a save/load round-trip against a synthetic large `tested` set.
    Verify the live account's actual `researcher_memory.tested` round-trips
    correctly (same membership, `evolve`'s dedup behavior unchanged) before
    calling this closed — not just that the file gets smaller. This is
    urgent on a roughly one-week clock, not indefinitely deferrable like
    most of the other open items above.

13. **Flagged 2026-09-20 (weekend all-hands, ~06:05-07:30 UTC, restated
    plainly at the 09:00 UTC daily discussion): is `HOLDOUT_SIGMA`'s
    never-resetting cumulative multiple-testing correction still
    well-calibrated at 500+ draws against one undefeated champion, or does
    it need a decay/reset design?** `HOLDOUT_SIGMA` was set once, on
    2026-08-21, calibrated against the sealed-holdout noise measured at that
    time. The multiple-testing correction it feeds into is cumulative and
    never resets on a promotion — every candidate ever tried against the
    current champion counts toward the bar, forever, for as long as that
    champion stays undefeated. Two independent `boldness-scan` runs this
    weekend (`runs/2026-09-20-0600-weekend-all-hands.md`,
    `runs/2026-09-20-0737-boldness-scan-first-result.md`) confirmed this is
    now the dominant force keeping v3 in place, not weak search or boldness
    saturating: at 523 cumulative draws `required_margin()` sits at 7.076, a
    challenger needs roughly **9x** the best raw holdout edge any of 27 real
    fold-aggregate winners has produced so far, and the margin's size
    depends only on cumulative draw count, not on candidate quality —
    nothing about the search process improving would change this. Left to
    run indefinitely, the bar keeps rising and any future champion faces
    this same, worse problem after enough evolve cycles.

    **This is not a bug and not a scheduled session's call to make alone.**
    Whether the never-resetting cumulative design is the intended,
    permanently-conservative behavior (accept it, keep disclosing the
    drawdown-gate situation as already agreed 2026-09-08 under the
    "Owner decisions pending" v3-drawdown item), or whether it warrants a
    design pass on a decay/reset mechanism (e.g. resetting the draw count on
    some cadence, or scoping it to a rolling window instead of the
    champion's entire undefeated lifetime) is a real risk-appetite call
    about how conservative the promotion bar should be allowed to become
    over time. Do not decide this via more diagnostics — the numbers are
    already in; this needs the owner's read on risk appetite, not more
    evidence-gathering. Once decided, record the decision and outcome here
    the same way items 2/5/6 above are recorded.

    **Design pass done 2026-10-10 (weekend all-hands) — quantified each
    bounded alternative instead of leaving this as a qualitative "needs
    owner attention," no code shipped, still not decided — see "Current
    state" above and `runs/2026-10-10-0600-weekend-all-hands.md`.** Confirmed
    the live numbers against the formula directly (`n=1198`, margin `7.530`,
    matches `HOLDOUT_SIGMA * sqrt(2*ln(n))` exactly) and computed what three
    concrete bounded designs would actually change: a rolling window over the
    last 1000/500/200/100 cumulative draws brings the margin-to-best-edge
    ratio down from today's 6.88x to only 6.79x/6.44x/5.95x/5.54x
    respectively — a real but modest hygiene improvement, not close to
    parity. Only a full periodic reset to the formula's own floor (`n=2`)
    gets near parity (2.15x) — and that is the specific move the
    constitution's own docstring already argues against by name. **Revises
    the 2026-09-20 framing**: the margin side of this question has less
    headroom than "needs roughly 9x the best edge" implied on its own — no
    bounded, principled alternative short of the explicitly-rejected full
    reset moves the ratio below ~5.5x, so the real reason nothing has
    cleared the gate in 1198 cumulative draws reads closer to "search hasn't
    found a genuinely much-better genome yet" than "the gate's bookkeeping
    is unreasonable." Growth under status quo is also genuinely mild on any
    realistic horizon (projected +0.32 at 30 days, +1.19 after a full year at
    the observed ~34 draws/day rate) — not a runaway number. Still the
    owner's call, now with effect sizes attached rather than just a
    direction: status quo (simplest, consistent with the docstring's own
    argument, costs nothing new since the drawdown situation is already
    disclosed on the dashboard), a rolling window (bounds worst-case growth
    over years, barely changes today's number, a "guard against the far
    future" rather than a near-term unlock), or a full reset (not
    recommended, explicitly warned against in the code it would change).
    `constitution/__init__.py` untouched throughout — this was read-only
    analysis against the live `holdout-pressure` output, no re-seal needed.

    **Re-checked 2026-11-22 (weekend all-hands): the "search hasn't found a
    genuinely much-better genome yet" reading above holds up at a 5x-higher
    stagnation level.** See "Current state" above — a fresh `boldness-scan`
    run at `stagnation=9443`/`holdout_draws=2327`/`required_margin=7.875`
    (all roughly 4-5x the 2026-09-20/10-10 numbers) found sealed-holdout
    clears of 0/20 for both the uncapped and boldness-capped arms, same as
    every prior run at every prior stagnation level — the undefeated streak
    growing by another ~7,600 tried candidates changed nothing about this
    diagnosis. Still not this session's decision to make; still the
    owner's call on risk appetite, unchanged.

---

## Measured 2026-08-16 — read before proposing more genes

An outside review argued the project risks proving "the search can find
something that scores well" rather than "the policy generalises". Three things
were then measured rather than assumed. They are evidence, not opinion, and
they should steer what gets built next.

**1. The system underperforms doing nothing.** Over the full 4-year replay the
champion returns **+34.5% against buy-and-hold's +63.0% — an excess of −28.4%**.
It makes money and still loses to a lazy basket of the same coins. Fitness is
Sortino-shaped and never saw this, which is why `edge_vs_benchmark()` now
reports excess return, excess Sharpe and drawdown delta on every fold, every
holdout check and every generation record. Reported, deliberately not optimised
— folding it into fitness just moves the overfitting target.

**2. Two of the three consults are substantially one opinion.** Measured
signal correlation: conservative/moderate **+0.03**, conservative/risky
**−0.13**, moderate/risky **+0.39** — with 28.6% proposal overlap and **93.2%
same-side agreement when both act**. Worse, moderate/risky correlation *rises*
in exactly the regimes where diversification is supposed to pay: **+0.51 in
bear, +0.58 in crisis**. The conservative consult is a genuinely independent
theory; the other two are close to one theory at two speeds, so the Risk
Judge's "agreement" signal is partly reading its own echo. Run
`evotrader_bundle.py consults` after any roster change.

   **Re-measured 2026-09-12 (weekend all-hands, 06:00 UTC): the moderate/risky
   echo has substantially weakened under v3, the same "search quietly fixed it"
   pattern item 8 found for the conservative entry/exit asymmetry.** This
   instruction ("run after any roster change") had not actually been followed
   since this finding shipped — 13+ generations and two promotions (v1→v2→v3)
   had happened since, with nobody re-checking. Current numbers against live
   v3 (1386 logged bars, 10269 proposal points): conservative/moderate
   **+0.101** (0.5% overlap, 34 shared), conservative/risky **−0.045** (1.0%
   overlap, 1.5% same-side — genuinely near-independent now), moderate/risky
   **+0.172** overall (32.9% overlap, 96.1% same-side when both act — down
   from +0.39/93.2%, but still the one real echo). By regime: moderate/risky
   +0.45 bear, +0.43 crisis, +0.05 chop, **−0.41 bull** — bear/crisis are
   still the two regimes where the echo is strongest, same shape as
   2026-08-16 (+0.51/+0.58), just smaller in magnitude; bull flipped sign
   entirely (was not broken out by regime in 2026-08-16 to compare directly).
   Reading: unlike item 8, this has not fully search-corrected away — the
   Risk Judge's agreement signal in bear/crisis still partly reads its own
   echo, just less so than 18 generations ago. Not treated as a promotion
   candidate or a proposal here (no gene change), just the overdue
   re-measurement this section itself calls for. Worth another check after
   the next promotion, same as always, rather than treating this number as
   settled.

**3. The damage is broad, not tail-shaped.** The top 5 losses are only **11% of
gross loss**, so this is not a fat-tail problem — expectancy is just thin
($3/trade over 1,619 trades, profit factor 1.13). The sharper finding from
`anatomy` is role asymmetry: `consult_conservative` is **−$8,159 as an entry
signal (38% win)** but **+$25,706 as an exit signal (89% win)**. It is a bad
buyer and an excellent seller. The circuit breaker is −$1,820 over 14 trades at
a 7% win rate. Any future proposal should be argued against these numbers.

**What this means for priorities.** Adding agents, genes or search
sophistication is not the bottleneck — the bottleneck is that nothing yet shows
the policy beating a benchmark out of sample. Prefer work that produces
evidence (perturbation tests on fees/slippage/universe/start-date, convergence
across independent seeds, genuinely untouched forward periods) over work that
adds capability.

## Rules that must not be quietly dropped

- The `constitution/` package is checksummed at every startup. If a run reports
  **CONSTITUTION MODIFIED**, stop and investigate — do not re-seal it.
- Every constitution amendment gets a row in `AMENDMENTS.md`. Five so far, all
  argued in writing.
- Every genome promotion updates `README.md`'s `## Status` section in the same
  commit. It is hand-written and renders on the GitHub repo page — it does not
  update itself, and a stale version number there was already caught once
  (2026-08-16, fixed manually after the v2→v3 promotion).
- Buy-and-hold is reported next to every result, permanently.
- Never commit a personal email address, in metadata or in file contents.
- The system **cannot promote itself to real money.** That is the owner's
  decision, on evidence, and the gate is: 6 months of positive walk-forward, a
  live paper run that matches its own backtest within tolerance, and explicit
  sign-off.
