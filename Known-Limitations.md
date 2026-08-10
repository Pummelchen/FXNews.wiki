# Known Limitations

The following constraints are part of the current project state and should be considered during development and release work.

- The exact supported MetaTrader 5 and MetaEditor build range is not declared.
- There is no repository-local automated test harness, compiler wrapper, lint command, formatter, or CI workflow.
- Release and distribution procedures are not documented.
- Broker suffix and prefix handling is implemented heuristically and needs validation against each target broker's symbol catalogue.
- Historical Validation and Autotune depend on the quality and depth of locally available broker M1 history.
- Tick-quality scoring depends on `CopyTicks` availability and coverage.
- Economic-calendar behavior depends on MT5 calendar availability.
- Dashboard appearance can vary with terminal build, chart width, font rendering, and display settings.
- Autotune applies settings only to the current indicator session; it cannot rewrite read-only MQL5 input values.

Before a production release, record the tested terminal build, target broker, symbol naming scheme, history coverage, compile result, and runtime validation outcome. Consider adding a repeatable compile and test workflow when a suitable MetaEditor runner is available.
