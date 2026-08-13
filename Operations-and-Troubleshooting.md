# Operations and Troubleshooting

## Expected Live Dashboard

The chart reserves row 0 as spacing, displays activity status on row 1, optionally displays diagnostics on row 2, and starts signal rows at row 3. Labels use a fixed-width font. Text that exceeds the available chart width is shortened with `...`, while the complete text remains in the object tooltip.

### Default: recent-signal list

With `ShowActiveSignalRows=false`, the default, the chart shows the timestamped recent-signal list only:

```text
FXNews - LIVE | 13:16:57
2026-08-13 13:16:43 - GBPCAD  M5   UP    89%
2026-08-13 13:16:45 - GBPCAD  M15  UP    79%
2026-08-13 13:16:45 - NZDUSD  M1   UP    77%
```

Columns are the local timestamp when the signal activated, symbol, scan timeframe, direction and score. The list holds at most ten entries, accepts only signals scoring `75%` or higher, refreshes at most every 10 seconds, and is **not** filtered by correlation group — one event across three timeframes occupies three of the ten slots. Entries are deduplicated by symbol, timeframe and direction.

Each row stays visible for at least 30 seconds from its timestamp. A signal whose score fades below `75%` keeps its row, showing the last score at or above the threshold, until that minimum has passed.

Because the list threshold is `75%`, a signal between `MinDisplayConfidence` and `75%` does not appear anywhere on the chart in this mode.

### Optional: detailed active rows

With `ShowActiveSignalRows=true`, current candidates are drawn instead, and the recent-signal list appears only when no candidate qualifies:

```text
FXNews - LIVE | 15:35:45
01 EURUSD     M15  UP    82% LONDON       8s 0.12 NEWS_OFF           LEAD:USD-(4)             BRK+ FLOW+ EXEC+ TICK_OK
02 GBPJPY     H1   DOWN  71% LONDON      24s 0.19 NEWS_NONE          MEM:JPY+(3)              IMP+ FLOW? EXEC+ TICK_THIN
```

Columns are rank, symbol, scan timeframe, direction, score, session, event age, spread-to-ATR cost, calendar state, correlation group, and reason tags. A group tag carries its member count when the group has more than one member. `FLOW?` means the currency basket produced no reading for that pair, and `NEWS_OFF` means calendar context is switched off — neither is a confirmation.

Active rows must meet `MinDisplayConfidence` and are limited by `MaxDashboardRows`. They are ranked by displayed score, group leadership, execution quality, freshness, and spread cost.

The activity line stays deliberately quiet: operating mode and a clock that confirms the timer is running. It gains one extra field only when something is wrong — `| N unavailable` when profiles failed to refresh in the latest scan.

The scan counters are still available on demand rather than permanently on screen:

- hover the activity line for the full diagnostics string, which adds valid/invalid profile counts, active profiles, tick-history coverage, calendar availability, average and maximum scan duration, and the live chart-object count;
- set `ShowDiagnosticsPanel=true` to pin that same string to its own row;
- set `PrintDiagnosticsEveryMinute=true` to write it to the Journal.

The tooltip also carries the first unresolved profile's status message when one exists.

## Initialization Fails

Open the Experts or Journal tab and locate the `FXNews:` message. Common causes include:

- no valid symbols or scan timeframes;
- confidence thresholds that are out of order;
- non-positive scan, spread, execution, cooldown, or historical settings;
- insufficient baseline, lifecycle, or historical bounds;
- failure to start the indicator timer.

Compare the values with [Configuration](Configuration), correct the input dialog, and reattach the indicator.

## Invalid Symbols or `bad` Count

Confirm that each symbol is available in the broker's symbol catalogue and can be added to Market Watch. FXNews attempts prefix/suffix matching when an exact name fails, but that matching is heuristic. Review the Journal for `SymbolSelect` failures or duplicate resolved profiles. Use explicit broker symbol names when automatic matching is ambiguous.

## No Signals

Check these conditions in order:

1. The activity line continues updating and scan duration remains reasonable.
2. The configured symbols are valid and selected.
3. M1, M5, M15, and scan-timeframe history is available.
4. Quotes are current and spreads remain within both absolute and relative limits.
5. The broker-server time is outside the configured rollover block.
6. `MinDisplayConfidence` is not filtering every active candidate.

Enable `ShowBlockedSignalsDebug` temporarily to expose blocked candidates. Typical reasons include stale quotes, bad spreads, rollover, missing ATR, missing range data, fakeout behavior, or multi-timeframe context conflict.

## Tick Quality Remains Thin or Stale

`UseCopyTicksForImpulse=true` requires recent valid bid/ask ticks. Confirm that the symbol is active in Market Watch and receiving quotes. Increase `CopyTicksLookbackSeconds` cautiously when the feed is sparse. Reducing `MinCopyTicksForGoodQuality` weakens the quality requirement and should be validated before Live use.

## Calendar Is Unavailable

Calendar context is disabled by default. When enabled, it depends on MT5's built-in economic calendar and the terminal/broker environment. `NEWS_UNAVAILABLE` means the calendar result could not be used; FXNews does not fall back to an external feed. Disable calendar context if the target environment cannot provide consistent data.

## Dashboard Is Too Busy

- Raise `MinDisplayConfidence`.
- Reduce `MaxDashboardRows`.
- Enable `ShowOnlyGroupLeaders` to hide correlated members.
- Keep `ShowBlockedSignalsDebug` disabled outside troubleshooting.
- Leave `ShowDiagnosticsPanel` disabled when its tooltip information is sufficient.

## Scan Performance Is Slow

The number of profiles equals the number of unique symbols multiplied by the number of unique timeframes. Reduce `SymbolsToScan` or `TimeframesToScan` first. Keep `ScanIntervalSeconds` realistic for the workload and compare the average and maximum scan duration in diagnostics. Historical Validation and Autotune can be slow because they repeatedly process locally available M1 history.

## Alerts Do Not Arrive

Sound and push alerts are independently disabled by default.

- For sound, enable `EnableSoundAlert` and confirm that `alert.wav` is available to MetaTrader.
- For push, configure and test MetaTrader notifications at the terminal level before enabling `EnablePushNotification`.
- Confirm that a signal crossed the alert threshold and was not suppressed by cooldown or previous-alert state.

Test alerts only in a controlled terminal. Push messages leave the local chart context.

## Validation or Autotune Has Too Few Signals

Confirm M1 history depth, loaded symbol count, tested profile count, warmup size, simulation step, confidence threshold, and per-profile evaluation cap in the Journal report. A low sample count prevents Autotune from recommending a candidate. Do not lower `AutotuneMinSignals` merely to force a result.

Historical scoring is an approximation of Live behavior. See [Validation and Autotune](Validation-and-Autotune) for its limitations and the correct runtime-settings workflow.

## Journal and Disk Output

Validation and Autotune write detailed reports to the MT5 Journal. Live mode can also write score breakdowns or periodic diagnostics when their debug inputs are enabled. FXNews does not create CSV logs, calibration files, report files, or persistent settings files.

## Indicator Removal

Removing the indicator should stop its timer and delete its chart labels. If labels remain, confirm that they belong to the removed instance before deleting chart objects manually.
