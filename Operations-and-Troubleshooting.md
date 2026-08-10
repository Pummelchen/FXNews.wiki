# Operations and Troubleshooting

## Expected Dashboard

The chart reserves row 0 as an empty spacer, displays activity status on row 1, optionally displays diagnostics on row 2, and starts signal rows at row 3. Empty placeholders are not shown. Dashboard labels use a fixed-width font so columns align. The status line uses the chart's line color, while signal rows are white. Long rows are fitted to the chart width with `...`; the full text remains available in the object tooltip.

```text
FXNews - LIVE | scan=252 ok=28 bad=0 act=1 8.4ms 15:35:45
01 EURUSD     M15  UP    82% RAW    LONDON     8s 0.12 NEWS_NONE LEAD:USD- BRK|FLOW|RAW
```

Active rows are shown when their score meets `MinDisplayConfidence` and are limited by `MaxDashboardRows`. If no active row qualifies, FXNews displays up to five recent signals at `75%` or higher using local timestamps. If there are no active or recent signals, only the activity/status line and optional diagnostics row are displayed.

The active rows are ranked by score, group leadership, execution quality, freshness, and spread cost. Recent fallback rows refresh at most every 10 seconds, sort by displayed percentage, and suppress duplicate symbol/timeframe/direction entries.

## No Signals

Check that the broker symbols exist, Market Watch can select them, the configured timeframe history is loaded, M1/M5/M15 context history is available, and spreads are below the configured filters. If needed, lower `MinDisplayConfidence` temporarily to inspect signal flow.

Enable `ShowBlockedSignalsDebug` to inspect blocked candidates. Enable `ShowDiagnosticsPanel` or `PrintDiagnosticsEveryMinute` to inspect symbol validity, active profile counts, tick-history quality, calendar availability, scan timing, and dashboard-object capacity.

## Too Many Signals

Raise `MinDisplayConfidence`, increase cooldowns, hide correlated group members with `ShowOnlyGroupLeaders=true`, or tighten spread limits. During rollover, keep `IgnoreRolloverTime` enabled.

## Disk Writes

FXNews is not allowed to write files. It does not create CSV logs, calibration files, validation reports, or settings files. Validation and Autotune write detailed results to the MT5 Journal and show only a completion message on the chart.
