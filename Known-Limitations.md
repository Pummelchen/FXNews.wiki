# Known Limitations

The following constraints are part of the current project state and should be considered during development and release work.

- The exact supported MetaTrader 5 and MetaEditor build range is not declared; the audit ran on build 6193.
- The `gates` CI workflow enforces the Linux-runnable checks on every push and pull request: `tools/census.py`, `tools/contracts.py`, `ruff`, `mypy --strict`, `bandit`, `shellcheck`, `shfmt` and a full-history secret scan. It does **not** cover the two MetaTrader gates: `tools/build-macos.sh` and `tools/selftest-macos.sh` need Wine, Rosetta 2 on Apple Silicon, and a terminal with broker history, none of which a hosted runner provides. A green workflow is therefore not a release gate on its own; the compile and self-test gates remain manual and macOS-only, and there are no Windows or Linux wrappers for the MetaEditor compile.
- The self-test covers the pure helpers, the shared composer, the historical engine on synthetic bars, the recent-signal list and the live signal lifecycle. Correlation grouping, alert dispatch and dashboard rendering are still verified only by manual runtime observation. `tools/contracts.py` covers the string contracts between the indicator, the harness and the gate scripts, which no compiler sees.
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
