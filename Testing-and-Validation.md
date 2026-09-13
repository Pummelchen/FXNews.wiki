# Testing and Validation

FXNews currently has no repository-local automated test framework or CI workflow. Source changes require manual MetaEditor and MetaTrader 5 validation. Record what was actually run; do not treat static review as a successful compile or runtime test.

## Minimum Validation

| Change type | Required checks |
| --- | --- |
| Wiki or README only | Check links, spelling, source consistency, input coverage, terminology, and staged files |
| Any `FXNews.mq5` change | Compile (`./tools/build-macos.sh` on macOS) and record errors and warnings, then run the dead-code census below |
| Startup or input handling | Attach with valid defaults and verify intended invalid-input rejection |
| Scoring or state | Run a Live scan in a demo terminal and inspect reasons, caps, state transitions, and cooldowns |
| Dashboard | Verify status, optional diagnostics, active rows, history fallback, tooltips, resizing, and cleanup |
| Alerts | Test only the changed opt-in channel; verify correlation-leader dispatch, the per-profile cooldown, and the global rate limit |
| Calendar | Test with calendar context disabled and enabled when MT5 data is available |
| Historical logic | Run Validation and/or Autotune and inspect the complete Journal report |

## Self Test

Set `OperatingMode = FXNEWS_MODE_SELFTEST` and attach the indicator. It runs 74 assertions
over the pure helpers, prints a report to the Journal and shows a pass/fail summary on the
chart. It needs no market data, no symbols and no history, so it can be run with the market
closed and should be run after any change to the scoring or helper functions.

Coverage: score ramps (`SmoothStep`, `ScoreFromZ`, `LinearScore`, `Clamp`), robust statistics
(`RobustZ`, `MedianOfArray`, `MedianAbsDeviation`, `SafeDiv`), time and session arithmetic
(`NormalizeHour`, `HourInSession`), symbol and timeframe parsing (`PipSize`,
`TimeframeMinutes`, `ParseTimeframeToken`, `FindBaseQuoteCurrencies`, `ObjectNamespaceToken`)
and the scoring helpers (`ApplyScoreCap`, `ScoreBucketFloor`, `BlockStageRank`).

It asserts the specific regressions that shipped before 1.4: `SmoothStep` staying monotone
with reversed edges, `RobustZ` returning zero on zero dispersion, and `median(-x) == -median(x)`.

It does **not** cover stateful behaviour. The signal lifecycle, correlation grouping, alert
dispatch and the dashboard still need the manual scenarios below.

### Headless run on macOS

```bash
./tools/selftest-macos.sh
```

The script compiles the indicator and the harness script `tools/mql5/FXNewsSelfTest.mq5`,
installs the build under `MQL5/Indicators/FXNews-selftest/` (never the live `FXNews/`
folder), starts the terminal with a one-shot startup configuration that runs the harness
on an EURUSD M5 chart, waits for the verdict label, reads the Experts journal and exits 0
only on `SELFTEST PASSED` with zero failed assertions. The harness files are removed again
on exit. The terminal must not be running when it starts, and it takes about 20 seconds.

## Dead-Code Census

The compiler cannot do this, so it is a required step after any `FXNews.mq5` change. A clean build says nothing about whether a value is ever consumed.

```bash
tools/census.py
```

`tools/census.py` (Python 3.14) runs the five checks below deterministically and exits
non-zero on any open finding: uncalled functions, unreferenced inputs / `#define`s /
globals / enum members, struct fields written but never read, locals assigned and never
read, parameters never used, placeholder tokens in string literals and string literals
passed into `StringFormat` slots. Deliberate exceptions go into `tools/census-allow.txt`,
one identifier per line, and are reported as allowed. The manual description is kept
here so the checks can be reproduced without the tool.

1. **Uncalled functions.** Every declared function should have at least one call site. Only `OnInit`, `OnDeinit`, `OnTimer`, and `OnCalculate` are legitimately uncalled.
2. **Unused inputs, `#define`s, and globals.** Each should have at least one reference beyond its declaration.
3. **Struct fields written but never read.** For every field, count occurrences of `.field` and classify each as a write (`.field =`, excluding `==`, `!=`, `>=`, `<=`) or a read. A field with writes and zero reads is dead — this check found `speed_60s_z`, `status_message`, and `group_member_count` in 1.4, two of which had been in the source for several releases.
4. **Locals assigned and never read.** A local referenced exactly once in its function body is assigned and dropped; this found `speed60` in the historical scorer.
5. **Placeholder literals.** Grep the user-facing formatters for constant strings sitting in format slots. Any token that appears on every row unconditionally is a placeholder, not a label.

## Manual Scenarios

### Compile and Startup

On macOS run `./tools/build-macos.sh` and confirm it exits zero; elsewhere open `FXNews.mq5` in MetaEditor and compile it. Attach the compiled indicator to a chart in a demo or non-production terminal with default settings. Confirm the status line appears, no trade operation occurs, and no unexpected file is created.

### Symbol and Timeframe Parsing

Test comma, semicolon, newline, and tab-separated symbol lists, duplicate entries, unavailable symbols, and broker suffix/prefix variants. Test every supported timeframe token: `M1`, `M5`, `M15`, `M30`, `H1`, `H4`, `H8`, `H12`, and `D1`, including numeric and `PERIOD_` forms. Unsupported tokens should be skipped and valid symbol/timeframe profiles should initialize once.

### Component Availability

Run with `UseCurrencyStrength=false` and confirm no row shows `FLOW+` and no tooltip reads "currency basket confirms"; rows should show `FLOW?` and "currency basket not evaluated". With `UseEconomicCalendarContext=false`, confirm the calendar tag reads `NEWS_OFF` and no tooltip claims "no high-impact news nearby". Then enable each and confirm the affirmative wording returns only when a reading actually exists.

### Alert Delivery

With one channel enabled, force a burst that exceeds the per-profile interval and the global cap, and confirm that a suppressed alert is retried on a later scan rather than lost. Confirm that a strong upgrade blocked by the rate limiter can still be delivered afterwards. Read one push notification end to end and confirm every token in it means something.

### Scoring and State

In a safe terminal, enable `DebugScoreBreakdown` and `DebugPrintToJournal` when detailed inspection is needed. Confirm block and cap reasons match the observed data, active signals expire according to configuration, failed and valid cooldowns are respected, and the score is never presented as a guaranteed probability.

### Dashboard

Confirm row 1 shows activity status, row 2 follows `ShowDiagnosticsPanel`, and active rows begin at row 3. Verify `MaxDashboardRows`, `ShowSessionOnDashboard`, `ShowOnlyGroupLeaders`, and `ShowBlockedSignalsDebug`. With no displayable active row, confirm recent signals appear as the fallback. Resize the chart to test truncation and tooltips, then remove the indicator and confirm its chart objects are deleted.

### Confirmation, Alerts, and Historical Modes

Exercise all three confirmation modes. For `CONFIRM_BAR_CLOSE`, verify that a candidate is not activated until the preceding scan-timeframe bar has closed. For `CONFIRM_HYBRID`, verify that only strong live candidates can activate before that close. Test alert grouping with `ShowOnlyGroupLeaders` both enabled and disabled: it must only affect dashboard rows, while alert dispatch remains limited to the group leader. Then deliberately create a burst to verify the global alert limit.

With sufficient broker M1 history, run `FXNEWS_MODE_VALIDATION` and inspect signal count, bucket quality, average R, target-first and stop-first rates, profit-factor proxy, score edge, and gap handling. Run `FXNEWS_MODE_AUTOTUNE` when candidate-selection logic changes; verify that it leaves runtime settings unchanged, reports its recommendation, and then returns the current session to Live mode.

Historical mode is a bar-based approximation, not an exact Live replay. Confirm that test conclusions do not assume live tick quality, basket currency strength, calendar context, quote age, tick gaps, session-aware rolling baselines, or every Live engine/strict-gate toggle were reproduced. A shorter lookback ending at the latest closed bar is a recent-window robustness check, not a true out-of-sample test.

### Documentation Validation

For README or wiki changes:

1. Compare every behavior claim and input default with current `FXNews.mq5`.
2. Verify that every source input appears in the Configuration reference.
3. Check internal wiki links and public README links.
4. Scan for obsolete page names and unsupported claims.
5. Confirm that `FXNews.mq5` is unchanged for a documentation-only task.

## Environment-Sensitive Areas

- Broker symbol naming and Market Watch availability.
- Gaps or limited depth in M1 and tick history.
- `CopyRates` and `CopyTicks` performance.
- MT5 economic-calendar availability.
- Chart font and object rendering across terminal builds and display settings.

The exact supported MetaTrader 5 and MetaEditor build range is not declared, so record the tested terminal build when validating a release.

Use the [Release Checklist](Release-Checklist) for the final production gate.
