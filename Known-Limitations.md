# Known Limitations

The following constraints are part of the current product state. They are accepted properties of FXNews
rather than open work — planned work is tracked on the [Project Tracker](Project-Tracker).

## What the measurements say about the score

- **The score has not been shown to rank forward returns.** Measured over seven majors and eight years
  (2018–2026), 20 665 917 M1 bars, 25 074 boundaries, 2 714 signals: profit-factor proxy 0.70, average
  30-minute R −0.197, and **no populated bucket reached the 41.2% break-even rate** for the default
  0.50/0.35 target geometry. The ranking verdict flipped between windows across that work, so it is
  sample-dependent. Treat the score as an event-quality ranking, which is what it is documented to be —
  not as a probability, an edge, or a trade instruction.
- **The score edge is the number to watch.** On the largest run, signals that reached the target
  averaged 75.0% and signals that hit the stop averaged 75.1% — a difference of −0.1 points. When that
  is near zero, the score is not separating winners from losers on that sample.
- **Historical results are not a replay of live behaviour.** The live lifecycle (candidates, confirmation
  modes, cooldowns, correlation grouping, alerts) is not modelled by the historical engine, and the
  tested outcome is one arbitrary exit geometry. Neither says the entries are weak under a different
  exit, and neither says they are strong.
- **No scoring weight was ever tuned against these results.** Doing so would fit the sample that exposed
  the weakness. Autotune reports; it never applies anything.

## Environment and coverage

- The supported MetaTrader 5 and MetaEditor build range is not declared: everything to date has been
  exercised on **build 6198** only. Both binaries report file version `5.0.0.6198` and the terminal's
  own journal agrees. The macOS app bundle carries a separate packaging version, `5.0.4501` — that is
  not the build.
- **The terminal's *max bars in chart* setting silently truncates historical windows.** With `MaxBars`
  at `50000`, every Validation and Autotune run reported 48.8 days whatever was requested, and the only
  visible trace is the report's `Window:` line. Raise it (Options → Charts) before a long run.
- **The chart symbol needs an M1 chart.** MetaTrader builds the M1 series for the symbol the chart is on
  only when the chart timeframe is M1; on any other timeframe that symbol returns `4401` and is skipped
  while every other symbol loads. For windows longer than the chart's own load, the chart must be on a
  symbol outside the evaluated basket.
- The `gates` CI workflow enforces the Linux-runnable checks on every push and pull request: `tools/census.py`, `tools/contracts.py`, `ruff`, `mypy --strict`, `bandit`, `shellcheck`, `shfmt` and a full-history secret scan. It does **not** cover the two MetaTrader gates: `tools/build-macos.sh` and `tools/selftest-macos.sh` need Wine, Rosetta 2 on Apple Silicon, and a terminal with broker history, none of which a hosted runner provides. A green workflow is therefore not a release gate on its own; the compile and self-test gates remain manual and macOS-only.
- The self-test covers the pure helpers, the shared composer, the historical engine on synthetic bars, the recent-signal list and the live signal lifecycle. Correlation grouping, alert dispatch and dashboard rendering are still verified only by manual runtime observation, and that observation has not been performed — see the [Project Tracker](Project-Tracker). `tools/contracts.py` covers the string contracts between the indicator, the harness and the gate scripts, which no compiler sees.
- Release validation and distribution are manual; no automated packaging or deployment workflow exists.
- Broker symbol aliases are resolved heuristically from the eight basket currency codes; symbols outside those pairs are skipped. Selecting a symbol adds it to Market Watch and it is never removed.
- The terminal keeps only the first 63 characters of a chart label, so rows are composed to that budget and long report lines are split; the tooltip always holds the full text.
- Historical Validation and Autotune depend on the depth of locally available M1 history and on the spread column. Many brokers store no spread on most M1 bars; the validator then uses the window median or the symbol's current spread and prints the mix.
- The historical modes score through the live composer but cannot measure the currency basket, the calendar or any tick-level quantity; historical scores are capped at 84 by construction and the impulse windows are minute-scale proxies with their own threshold.
- The historical interface always ends at the latest closed M1 bar; it has no end-date or built-in train/test split for true out-of-sample testing.
- `MinImpulseZForSignal` (rescaled in 1.8 after the 1.4 baseline recentring, from simulated rather than broker data) has not been derived from broker history; the historical modes cannot derive it because their windows are minutes, not seconds.
- Tick-quality scoring depends on `CopyTicks` availability; economic-calendar behaviour depends on MT5 calendar availability.
- Dashboard appearance can vary with terminal build, chart width, font rendering and display settings.
- Autotune is advisory only: it cannot apply settings or rewrite read-only MQL5 input values.

Before production release, complete the [Release Checklist](Release-Checklist). Open tasks and known bugs are tracked on the [Project Tracker](Project-Tracker).
