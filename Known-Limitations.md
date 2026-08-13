# Known Limitations

The following constraints are part of the current project state and should be considered during development and release work.

- The exact supported MetaTrader 5 and MetaEditor build range is not declared.
- There is no lint command, formatter, or CI workflow. `tools/build-macos.sh` provides a gated compile on macOS only; Windows and Linux have no equivalent wrapper.
- The self-test covers pure helpers only. Stateful behaviour — the signal lifecycle, correlation grouping, alert dispatch and the dashboard — is still verified only by manual runtime observation.
- Release validation and distribution are manual; no automated packaging or deployment workflow exists.
- Broker suffix and prefix handling is implemented heuristically and needs validation against each target broker's symbol catalogue.
- Historical Validation and Autotune depend on the quality and depth of locally available broker M1 history.
- Tick-quality scoring depends on `CopyTicks` availability and coverage.
- Economic-calendar behavior depends on MT5 calendar availability.
- Dashboard appearance can vary with terminal build, chart width, font rendering, and display settings.
- Autotune is advisory only: it cannot apply settings, rewrite read-only MQL5 input values, or provide a built-in holdout period.
- Historical scoring is an M1-bar approximation and does not reproduce the complete Live scoring pipeline.
- The MQL5 compiler warns only about variables that are never touched at all. An initialised-but-unread local, a dead struct copy, a struct field written but never read, a tautological comparison, and unreachable code all compile silently, so a clean build is not evidence that dead code is absent. See [Testing and Validation](Testing-and-Validation) for the field census that covers this gap.
- `MinImpulseZForSignal` was rescaled in 1.8 to restore the selectivity it had before the baseline was recentred, using simulated rather than broker data. It has still not been derived from a VALIDATION run on real history.
- The current historical interface always ends at the latest closed M1 bar; it has no end-date or built-in train/test split for true out-of-sample testing.

Before production release, complete the [Release Checklist](Release-Checklist). Consider adding a repeatable compile and test workflow when a suitable MetaEditor runner is available.
