# Operations and Troubleshooting

## Expected Live Dashboard

The chart reserves row 0 as spacing, displays activity status on row 1, optionally displays diagnostics on rows 2 and 3, and starts signal rows at row 4 (row 2 when the diagnostics panel is off). Labels use a fixed-width font. The terminal keeps only the first 63 characters of a label, so rows are composed to fit; text wider than the chart is shortened with `...`, and the complete text is in the tooltip.

### Default: recent-signal list

With `ShowActiveSignalRows=false`, the default, the chart shows the timestamped recent-signal list only:

```text
FXNews - LIVE | 13:16:57
2026-08-13 13:16:43 - GBPCAD     M5  UP    89%
2026-08-13 13:16:45 - GBPCAD     M15 UP    79%
2026-08-13 13:16:45 - NZDUSD     M1  UP    77%
```

Columns are the local timestamp when the signal activated, symbol, scan timeframe, direction and score. Hover a row for the reason and tags recorded at its last update. The list holds at most ten entries, accepts only signals scoring `RecentListMinScore` (default `75`) or higher, renders a new entry on the scan it appears, refreshes scores at most every 10 seconds, and is **not** filtered by correlation group: one event across three timeframes occupies three of the ten slots. Entries are deduplicated by symbol, timeframe and direction.

An entry keeps its last displayable score when its signal fades and stays on the chart until a newer entry needs its slot; the slot that goes is the oldest one that has been visible for at least 30 seconds (the tail when none has). With the default thresholds a signal between `MinDisplayConfidence` and `RecentListMinScore` can alert without appearing in the list; align the two inputs if that matters.

### Optional: detailed active rows

With `ShowActiveSignalRows=true`, current candidates are drawn instead, and the recent-signal list appears only when no candidate qualifies:

```text
FXNews - LIVE | 15:35:45
01*EURUSD  M15 UP   82%   8s LON BRK+ FLOW+ EXEC+ TICK_OK
02 GBPJPY  H1  DOWN 71%  24s LON IMP+ FLOW? EXEC+ TICK_THIN
```

Columns are rank (`*` marks a correlation-group leader), symbol, scan timeframe, direction, score, event age, session code and reason tags. The tooltip adds the human-readable reason, the component scores, the spread cost in ATR, the calendar state, the full session name and the group with its member count. `FLOW?` means the currency basket produced no reading for that pair and `FLOW_OFF` that it is disabled; neither is a confirmation.

Active rows must meet `MinDisplayConfidence` and are limited by `MaxDashboardRows`. They are ranked by displayed score, group leadership, execution quality, freshness, and spread cost.

The activity line stays deliberately quiet: operating mode and a clock that confirms the timer is running. It gains one extra field only when something is wrong: `| N unavailable` when profiles failed to refresh in the latest scan.

The scan counters are available on demand rather than permanently on screen:

- hover the activity line for the diagnostics string: valid and invalid profile counts, active signals, tick-history coverage (`off` when CopyTicks is disabled), calendar state (`off`, `yes` or `no`), the exponentially weighted and maximum scan duration, the baseline horizon and the chart-object count;
- set `ShowDiagnosticsPanel=true` to pin that string to rows 2 and 3;
- set `PrintDiagnosticsEveryMinute=true` to write it to the Journal.

The tooltip also carries the first unresolved profile's status message when one exists.

## Initialization Fails

Open the Experts or Journal tab and locate the `FXNews:` message. Common causes include:

- no valid symbols, or an unsupported timeframe token (a typo such as `H2` rejects initialisation);
- thresholds out of order (`MinDisplayConfidence`, `StrongAlertConfidence`, `RecentListMinScore`);
- non-positive scan, spread, execution, cooldown, or historical settings;
- `MinHoldSecondsForHighScore` below `1`, or equal rollover hours while the rollover block is on;
- failure to start the indicator timer.

Compare the values with [Configuration](Configuration), correct the input dialog, and reattach the indicator. A message about labels from another FXNews instance is informational: a second instance on the same chart is fine, and leftovers from a terminal crash can be removed from the chart's object list.

## Invalid Symbols or `unavailable` Count

Symbol names are resolved against the broker's catalogue at initialisation, and a substitution is logged (`symbol EURUSD is listed by the broker as EURUSD.m`). Symbols that are not FX pairs of the eight basket currencies are skipped with a status message; they would run with pips equal to points. A symbol removed from Market Watch is re-selected on the next scan. Review the Journal for `SymbolSelect` failures or duplicate resolved profiles, and use explicit broker names when matching is ambiguous.

## No Signals

Check these conditions in order:

1. The activity line continues updating and the scan duration in the diagnostics is reasonable.
2. The configured symbols are valid and selected, and the terminal is connected.
3. M1, M5, M15, and scan-timeframe history is available.
4. Quotes are current and spreads remain within both absolute and relative limits.
5. The broker-server time is outside the configured rollover block.
6. `MinDisplayConfidence` (and, for the list, `RecentListMinScore`) is not filtering every candidate.

Enable `ShowBlockedSignalsDebug` temporarily to expose blocked candidates with their reason: `stale_quote`, `bad_spread`, `rollover`, `no_atr`, `no_range`, `no_movement_data` (the snapshot ring or range is still filling), `no_breakout_or_impulse`, `spread_only_breakout`, `context_conflict` or `event_expired`. Right after attaching, expect `no_movement_data` and unmeasured components for the first minute: the spread ring needs five samples, the speed baselines need their windows, and the basket needs a full minute of snapshots.

## Tick Quality Remains Thin or Stale

`UseCopyTicksForImpulse=true` requires recent valid bid/ask ticks. Confirm that the symbol is active in Market Watch and receiving quotes. Increase `CopyTicksLookbackSeconds` cautiously when the feed is sparse. Reducing `MinCopyTicksForGoodQuality` weakens the quality requirement and should be validated before Live use. When no tick sample could be measured the impulse score is simply not scaled by sample quality.

## Calendar Is Unavailable

Calendar context is disabled by default. When enabled, it depends on MT5's built-in economic calendar. `NEWS_UNAVAILABLE` means the calendar call failed; a successful read with nothing scheduled shows `NEWS_NONE`. FXNews does not fall back to an external feed. Disable calendar context if the target environment cannot provide consistent data.

## Dashboard Is Too Busy

- Raise `MinDisplayConfidence` or `RecentListMinScore`.
- Reduce `MaxDashboardRows`.
- Enable `ShowOnlyGroupLeaders` to hide correlated members.
- Keep `ShowBlockedSignalsDebug` disabled outside troubleshooting.
- Leave `ShowDiagnosticsPanel` disabled when its tooltip information is sufficient.

## Scan Performance Is Slow

The number of profiles equals the number of unique symbols multiplied by the number of unique timeframes. Reduce `SymbolsToScan` or `TimeframesToScan` first. Context data and tick quality are computed once per symbol and shared by its timeframes, and statistics are only recomputed when a new tick arrived, but scoring still scales with the profile count. Keep `ScanIntervalSeconds` realistic and compare the weighted and maximum scan duration in the diagnostics. Historical Validation and Autotune process every loaded symbol's M1 history and print progress per symbol in the Journal.

## Alerts Do Not Arrive

Sound and push alerts are independently disabled by default.

- For sound, enable `EnableSoundAlert` and confirm that `alert.wav` is available to MetaTrader; a failed playback is logged.
- For push, configure and test MetaTrader notifications at the terminal level before enabling `EnablePushNotification`; a failed delivery is retried up to three times, 30 seconds apart, then dropped with a Journal line.
- Confirm that a signal met `MinDisplayConfidence`, that it is its correlation group's leader, and that it was not held by the per-profile spacing (30 seconds) or the global limit (ten per minute, two per scan).

Test alerts only in a controlled terminal. Push messages leave the local chart context.

## Validation or Autotune Has Too Few Signals

Read the report's coverage lines: the span actually loaded per symbol, the boundaries evaluated and the sub-sampling stride, the boundaries rejected for gaps, the spread source mix, and the signals whose outcome window was too gapped.

Three causes are worth ruling out in this order, because each produces a plausible-looking report rather than an error:

1. **The chart is not on M1.** MetaTrader builds the M1 series for the chart symbol only when the chart timeframe is M1; on any other timeframe that one symbol returns `4401` and is skipped while the rest load normally. The indicator warns before the run and the skip message names it.
2. **The terminal's *max bars in chart* setting is low** (Options → Charts). It silently truncates every window regardless of `HistoricalLookbackDays` — `50000` yielded 48.8 days on a 90-day request. Read the report's `Window:` line and compare it with the requested span.
3. **A symbol genuinely has no history for the window**, or is not selected in Market Watch. It is named in the Journal with the error code; let the terminal download it and re-run.

Raise `HistoricalMaxBoundariesPerProfile` or `HistoricalLookbackDays` before lowering `AutotuneMinSignals`.

See [Validation and Autotune](Validation-and-Autotune) for what the historical model can and cannot measure.

## Journal and Disk Output

Validation and Autotune write detailed reports to the MT5 Journal and draw them on the chart. Live mode can also write score breakdowns or periodic diagnostics when their debug inputs are enabled. FXNews does not create CSV logs, calibration files, report files, or persistent settings files.

## Indicator Removal

Removing the indicator stops its timer, deletes its chart labels and redraws the chart. If labels remain, confirm that they belong to the removed instance (their names start with `COBR_`) before deleting chart objects manually.
