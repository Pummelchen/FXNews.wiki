# Known Limitations

The following constraints are part of the current project state and should be considered during development and release work.

- The exact supported MetaTrader 5 and MetaEditor build range is not declared.
- There is no repository-local automated test harness, compiler wrapper, lint command, formatter, or CI workflow.
- Release validation and distribution are manual; no automated packaging or deployment workflow exists.
- Broker suffix and prefix handling is implemented heuristically and needs validation against each target broker's symbol catalogue.
- Historical Validation and Autotune depend on the quality and depth of locally available broker M1 history.
- Tick-quality scoring depends on `CopyTicks` availability and coverage.
- Economic-calendar behavior depends on MT5 calendar availability.
- Dashboard appearance can vary with terminal build, chart width, font rendering, and display settings.
- Autotune is advisory only: it cannot apply settings, rewrite read-only MQL5 input values, or provide a built-in holdout period.
- Historical scoring is an M1-bar approximation and does not reproduce the complete Live scoring pipeline.
- The current historical interface always ends at the latest closed M1 bar; it has no end-date or built-in train/test split for true out-of-sample testing.

Before production release, complete the [Release Checklist](Release-Checklist). Consider adding a repeatable compile and test workflow when a suitable MetaEditor runner is available.
