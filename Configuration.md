# Configuration

This page documents every input currently declared by `FXNews.mq5`. Defaults shown here match the source at version 3.3, and all 87 declared inputs are listed. Autotune only reports a recommendation; it never changes the active runtime settings or input dialog.

## Operating Mode and Scan Scope

| Input | Default | Purpose |
| --- | --- | --- |
| `OperatingMode` | `FXNEWS_MODE_LIVE` | Selects Live scanning, historical Validation, fixed-candidate Autotune, or the Self Test. Validation and Autotune stay parked with their report on the chart after the run; nothing switches back to Live. |
| `InstanceId` | empty | Optional stable chart-object namespace, at most 32 characters. Set a distinct value for each indicator instance on the same chart; an empty value receives a per-attachment namespace. |
| `SymbolsToScan` | 28-pair basket shown below | Symbols used to build scan profiles. Accepts comma, semicolon, newline, or tab separators. Names are resolved against the broker's catalogue at initialisation, so `EURUSD` and `EURUSD.m` cannot both claim the same broker symbol; duplicates are dropped after resolution. Symbols that are not FX pairs of the eight basket currencies are reported and skipped. |
| `TimeframesToScan` | `M1,M5,M15,M30,H1,H4,H8,H12,D1` | Scan timeframes. Accepts the same separators plus numeric or `PERIOD_` forms (up to 108 characters). An unsupported token such as `H2` rejects initialisation rather than silently shrinking the scan; duplicates are dropped. |
| `ScanIntervalSeconds` | `2` | Timer interval for market refresh, scoring, state updates, grouping, and alerts. |
| `DisplayUpdateSeconds` | `5` | Minimum interval between full dashboard rebuilds. A new recent-signal entry and a chart resize force a rebuild on the next scan regardless. |
| `MinDisplayConfidence` | `60.0` | Minimum score for an active signal, for the detailed live rows and for alerts; the baseline threshold of the historical modes. Compared after rounding, so a `69.6` that prints as `70%` meets a threshold of `70`. |
| `StrongAlertConfidence` | `70.0` | Strong-signal threshold used by hybrid confirmation, reversals, and strong-alert upgrades. Must be at least `MinDisplayConfidence`. |

Default symbol basket:

```text
EURUSD,GBPUSD,USDJPY,USDCHF,AUDUSD,NZDUSD,USDCAD,
EURJPY,GBPJPY,EURGBP,EURAUD,EURNZD,EURCAD,EURCHF,
GBPAUD,GBPNZD,GBPCAD,GBPCHF,AUDJPY,NZDJPY,CADJPY,
CHFJPY,AUDNZD,AUDCAD,AUDCHF,NZDCAD,NZDCHF,CADCHF
```

Selecting a symbol adds it to Market Watch; FXNews never removes it again.

## Breakout Structure

| Input | Default | Purpose |
| --- | --- | --- |
| `RangeLookbackM1` | `30` | Completed **scan-timeframe** bars used to construct the breakout range. The name is historical and is kept so existing presets keep loading; the unit is bars of the profile's own timeframe, not minutes. While a candidate or confirmed event is live the box stays anchored on the bars that preceded it. |
| `ATRPeriod` | `14` | ATR lookback used for normalization and execution-cost checks. |
| `BreakoutBufferATR` | `0.10` | ATR fraction used as one component of the breakout buffer. |
| `MinBreakoutBufferPips` | `1.0` | Absolute minimum breakout buffer in pips. |
| `UseTechnicalBreakoutEngine` | `true` | Enables range-breakout structure scoring. |
| `MinHoldSecondsForHighScore` | `3` | Minimum outside-range hold time before higher breakout scores are available. Must be at least `1`: a zero would let hybrid confirmation pass on the first scan. |
| `FullHoldScoreSeconds` | `12` | Outside-range hold time required for full hold credit. |
| `MaxOverextensionAtr` | `1.8` | ATR extension at which breakout overextension penalties begin. |

The effective breakout buffer is the greatest of spread multiplied by `1.20`, ATR multiplied by `BreakoutBufferATR`, and `MinBreakoutBufferPips`.

## Execution and Rollover Controls

| Input | Default | Purpose |
| --- | --- | --- |
| `MaxSpreadPips` | `5.0` | Absolute spread rejection threshold. |
| `MaxSpreadMedianMultiplier` | `2.5` | Maximum spread relative to the recent median spread. Applied only once the spread ring holds five samples. |
| `MaxQuoteAgeSeconds` | `15` | Maximum quote age before the quote is treated as stale. Age is measured against the trade-server clock and the terminal's connection state, so a stalled feed reads as stale. |
| `UseStrictExecutionGate` | `true` | Enables the spread-to-ATR, tick-gap, spread-z and currency-conflict hard gates. |
| `MaxSpreadToAtrRatio` | `0.45` | Maximum spread cost as a fraction of ATR under strict gating. |
| `MaxTickGapSeconds` | `8.0` | Maximum accepted tick gap under strict gating. The gap is the larger of the last real tick interval and the current quote age. |
| `MaxSpreadZScore` | `3.0` | Maximum robust spread z-score under strict gating, applied only when a spread baseline exists. |
| `IgnoreRolloverTime` | `true` | Blocks signals during the configured broker-server rollover window. |
| `RolloverStartHourServer` | `23` | Rollover window start hour in broker server time. |
| `RolloverEndHourServer` | `1` | Rollover window end hour in broker server time. A start later than the end creates an overnight window. The two hours must differ while `IgnoreRolloverTime` is on. |

Severe execution failures block a signal. Mediocre but permitted execution caps the displayed score at 69.

## Impulse and Tick Quality

| Input | Default | Purpose |
| --- | --- | --- |
| `UseImpulseBreakoutEngine` | `true` | Enables impulse scoring. |
| `MinImpulseZForSignal` | `1.40` | Minimum robust directional speed z-score for an impulse candidate. Each of the 5, 10 and 30 second windows is scored against its own baseline of same-length window rates. The default was rescaled in 1.8 from simulated data; derive your own from forward observation, not from the historical modes, whose minute-scale windows are a different measurement. |
| `MaxExhaustionAtr` | `2.2` | Five-minute extension in ATR at which the exhaustion cap begins. |
| `UseTickRateScoring` | `true` | Includes tick-rate support in impulse scoring when a tick rate was measured. |
| `UseCopyTicksForImpulse` | `true` | Uses MT5 tick history for the true tick rate and the sample-quality reading. |
| `CopyTicksLookbackSeconds` | `60` | Tick-history lookback window, `5` through `300`. |
| `MinCopyTicksForGoodQuality` | `12` | Minimum valid ticks required for `TICK_OK` quality, at most `4096`. |
| `TickRateBaselinePerSec` | `0.18` | Tick rate treated as a quiet market when no session baseline exists yet. Tick delivery differs by broker; calibrate against an observed quiet session. |
| `TickVolumeRatioScale` | `0.35` | Tick-volume ratio spread treated as one unit of deviation when no session baseline exists yet. |

## Currency Flow and Multi-Timeframe Context

| Input | Default | Purpose |
| --- | --- | --- |
| `UseCurrencyStrength` | `true` | Enables configured-basket currency-flow confirmation. A pair is scored against the basket **without its own move**, so a lone mover cannot confirm itself. |
| `UseRobustCurrencyStrength` | `true` | Uses spread-aware inverse-volatility weighting for basket strength. |
| `MinBasketAgreementForHighScore` | `0.60` | Minimum weighted basket agreement required for unrestricted high scores. Must be above `0.45`, the fixed lower edge of the agreement ramp. Other timeframes of the same symbol never count as peers. |
| `MinDirectionalEdgeForHighScore` | `0.20` | Minimum base-versus-quote directional strength edge for unrestricted high scores. Must be above `0`. |
| `UseMultiTimeframeContextCaps` | `true` | Enables the M5 and M15 rejection caps. |
| `M5RejectAtr` | `-0.35` | The cap fires when the last **closed** M5 bar moved against the signal by at least this many M5 ATRs. Must be below `0.35`, the upper edge of the M5 context ramp. |
| `M15RejectAtr` | `-0.25` | The same for the last closed M15 bar. Must be below `0.30`, the upper edge of the M15 context ramp. |

Each reject level is also the lower edge of a rising context ramp. A value at or above the corresponding upper edge would invert the ramp, so those values are rejected at initialization.

## Economic Calendar

| Input | Default | Purpose |
| --- | --- | --- |
| `UseEconomicCalendarContext` | `false` | Enables context from MT5's built-in economic calendar. |
| `CalendarLookbackMinutes` | `10` | Past-event window used to detect recently released events. |
| `CalendarLookaheadMinutes` | `30` | Future-event window used to detect nearby scheduled events. |
| `CalendarHighImpactOnly` | `true` | Ignores lower-impact events when calendar context is enabled. |
| `BlockImmediatelyBeforeHighImpactNews` | `false` | Enables a hard block immediately before qualifying high-impact events. |
| `CalendarPreNewsBlockMinutes` | `3` | Duration of the optional pre-event hard-block window. |

Calendar data comes only from MetaTrader 5. A successful read with nothing scheduled is a quiet calendar (`NEWS_NONE`); only a failed read is `NEWS_UNAVAILABLE`. Events without an exact release time (date-only or tentative entries) are ignored. The calendar evaluates event proximity and impact only; it does not infer an economic surprise or directional outcome.

## Signal Lifecycle and Alerts

| Input | Default | Purpose |
| --- | --- | --- |
| `FailedSignalCooldownSeconds` | `120` | Cooldown after a candidate fails, after a candidate is abandoned for the other direction, and after a confirmed signal collapses within 30 seconds. |
| `ValidSignalCooldownSeconds` | `180` | Cooldown after a signal ends normally, expires, or reverses. Historical modes use it as a time-based cooldown per direction. |
| `SignalTTLSeconds` | `180` | Age at which an active signal expires and a candidate's score is zeroed (`30` through `3600`). In `CONFIRM_BAR_CLOSE` a candidate is allowed at least one full scan-timeframe bar. |
| `ExpireOldSignals` | `true` | `false` removes the age limit entirely; a signal then lives as long as its score stays above `MinDisplayConfidence`. |
| `SignalConfirmationMode` | `CONFIRM_HYBRID` | Live-tick, closed-bar, or hybrid confirmation. Closed-bar confirmation waits for the next scan-timeframe bar to open. Hybrid confirms on hold, on a strong score, or after `MinHoldSecondsForHighScore`. |
| `EnableSoundAlert` | `false` | Plays `alert.wav` when an alert is sent; a failed playback is logged. |
| `EnablePushNotification` | `false` | Sends an MT5 terminal push notification when an alert is sent. |

Alerts go to at most the leader of a correlation group. Dispatch keeps at least 30 seconds between alerts of one profile, at most ten alerts in any sliding minute and two per scan, which stays inside the terminal's own push limits. A failed delivery is retried up to three times after the per-profile interval, then dropped with a Journal line. The alert text carries the score at delivery time.

## Session Baselines

| Input | Default | Purpose |
| --- | --- | --- |
| `UseSessionAwareBaselines` | `true` | Maintains separate rolling baselines for Asia, London, New York, overlap, rollover, and other periods. |
| `BaselineLookbackSamples` | `1800` | Exponential decay horizon in **samples** (about an hour at a two-second scan). Old samples decay in influence; they never drop out. |
| `MinBaselineSamples` | `50` | Samples required before session-specific z-scores are trusted. |
| `ShowSessionOnDashboard` | `true` | Adds a three-letter session column (`ASI`, `LON`, `NY`, `OVL`, `ROL`, `OTH`) to the detailed rows; the full name is in the tooltip. |
| `AsiaStartHourServer` | `0` | Asia session start hour in broker server time. |
| `AsiaEndHourServer` | `7` | Asia session end hour in broker server time. |
| `LondonStartHourServer` | `7` | London session start hour in broker server time. |
| `LondonEndHourServer` | `16` | London session end hour in broker server time. |
| `NewYorkStartHourServer` | `13` | New York session start hour in broker server time. |
| `NewYorkEndHourServer` | `22` | New York session end hour in broker server time. |
| `LondonNYOverlapStartHourServer` | `13` | London/New York overlap start hour in broker server time. |
| `LondonNYOverlapEndHourServer` | `16` | London/New York overlap end hour in broker server time. |

Session hours use the broker's server clock, `0` through `23`. A session whose start and end hours are equal is disabled.

## Dashboard and Diagnostics

| Input | Default | Purpose |
| --- | --- | --- |
| `ShowActiveSignalRows` | `false` | `false` shows only the timestamped recent-signal list. `true` shows the detailed live rows: rank with a leader mark, symbol, timeframe, direction, score, event age, session and reason tags; cost, calendar state, session name and correlation group are in the tooltip. |
| `MaxDashboardRows` | `12` | Maximum signal rows below the reserved rows, `1` through `36`. In the default mode the list itself holds at most ten entries. |
| `RecentListMinScore` | `75.0` | Minimum score for the recent-signal list, between `MinDisplayConfidence` and `100`. Alerts and detailed rows still use `MinDisplayConfidence`, so with the defaults a signal between `60` and `75` can alert without appearing in the list. |
| `ShowOnlyGroupLeaders` | `false` | Hides correlated group members from the detailed rows. Alert dispatch always selects a correlation-group leader. |
| `ShowBlockedSignalsDebug` | `false` | Adds blocked candidates to the detailed rows for troubleshooting. |
| `DebugScoreBreakdown` | `false` | Enables detailed score-breakdown logging for qualifying signals when `DebugPrintToJournal` is also enabled. |
| `DebugPrintToJournal` | `false` | Writes score breakdowns to the Journal when `DebugScoreBreakdown` is also enabled. |
| `ShowDiagnosticsPanel` | `false` | Pins the diagnostics string to rows 2 and 3; signal rows then start at row 4 instead of row 2. |
| `PrintDiagnosticsEveryMinute` | `false` | Writes the diagnostics string to the Journal once per minute. |

The terminal keeps only the first 63 characters of a chart label (verified on build 6198), so every row is composed to that budget and longer report lines wrap onto extra labels. Rows are also fitted to the chart width with `...`; the tooltip always carries the full text.

The recent-signal list is a record of the best events: at most ten unique symbol/timeframe/direction entries that reached `RecentListMinScore`. A new entry is rendered on the scan it appears; scores refresh at most every ten seconds. An entry is updated while its signal stays above the threshold and keeps its last displayable score when the signal fades; it leaves the list only when a newer entry needs its slot, and the slot that goes is the oldest one that has been on the chart for at least 30 seconds (the tail if none has). The list is sorted by displayed score. Both the list size and the dwell are compile-time constants (`SIGNAL_HISTORY_SIZE`, `SIGNAL_MESSAGE_MIN_VISIBLE_SECONDS`).

## Historical Outcomes and Autotune

| Input | Default | Purpose |
| --- | --- | --- |
| `OutcomeHorizonMinutes1` | `5` | First forward outcome horizon. |
| `OutcomeHorizonMinutes2` | `15` | Second forward outcome horizon. Must not be shorter than the first. |
| `OutcomeHorizonMinutes3` | `30` | Third forward outcome horizon. Must not be shorter than the second, and at most `240`. |
| `OutcomeTargetAtr` | `0.50` | Favorable target distance in ATR. Shared by every Autotune candidate. |
| `OutcomeStopAtr` | `0.35` | Adverse stop distance in ATR. Shared by every Autotune candidate. |
| `HistoricalLookbackDays` | `90` | Calendar days loaded backward from the latest closed M1 bar, weekends included; the report prints the span actually loaded, which is the number to trust. The ceiling is 3650 days. **A low terminal *max bars in chart* setting truncates this silently** — with `MaxBars=50000` a 90-day request returned 48.8 days — so raise it (Options → Charts) before a long run. |
| `HistoricalStepMinutes` | `1` | Minimum minutes between evaluated boundaries. |
| `HistoricalWarmupBars` | `500` | Minimum M1 warmup before historical evaluation starts. |
| `HistoricalMaxBoundariesPerProfile` | `2000` | Boundaries (scan-timeframe bar closes) evaluated per profile at most, `10` through `20000`. Denser history is sub-sampled uniformly and the report prints the coverage. Renamed from `HistoricalMaxSignalsPerProfile` in 3.0, whose name described something the input never did. |
| `AutotuneMinSignals` | `100` | Minimum candidate sample count required before Autotune reports a recommendation. Candidates below this floor are not ranked at all. |
| `HistoricalHistoryWaitSeconds` | `60` | How long a historical mode polls for on-demand M1 history before declaring a symbol unavailable, `0` through `600`. MT5 downloads M1 history when `CopyRates` first asks for an uncached window and returns nothing until it arrives; treating the first empty read as final made the validator produce an empty report on a terminal that had simply not opened the symbol yet. `0` restores that single-attempt behaviour. A symbol needing longer than this budget still reports as unavailable, and the report's `Symbols loaded/requested` line shows it. |

The historical modes score bar history through the same composer as the live scanner; see [Validation and Autotune](Validation-and-Autotune) for what bar data cannot provide.

## Enforced Input Bounds

`ValidateInputs()` rejects initialization when any of these conditions fail:

- scan interval, display interval, and quote age must be positive and at most `3600`;
- `MinDisplayConfidence` must be `1` through `99`, `StrongAlertConfidence` between it and `100`, and `RecentListMinScore` between `MinDisplayConfidence` and `100`;
- `SymbolsToScan` at most 1056 characters, `TimeframesToScan` at most 108, `InstanceId` at most 32; no more than 32 symbols (288 profiles);
- range lookback `10` through `500`, ATR period `2` through `200`, breakout buffers non-negative;
- absolute spread limit positive and median multiplier greater than `1`;
- both cooldowns positive;
- spread-to-ATR, tick-gap, and spread-z limits positive;
- minimum hold at least `1`, full hold not shorter than it, overextension positive;
- impulse threshold non-negative, exhaustion positive, basket agreement above `0.45` and at most `1`, directional edge above `0`;
- `M5RejectAtr` below `0.35` and `M15RejectAtr` below `0.30`, both at or above `-5`;
- `TickRateBaselinePerSec` in `(0, 100]` and `TickVolumeRatioScale` in `(0, 10]`;
- calendar windows `0` through `1440` minutes, pre-news block not exceeding the lookahead window;
- session and rollover hours `0` through `23`, rollover hours different while `IgnoreRolloverTime` is on;
- outcome horizons positive, ordered and at most `240`; target and stop distances positive;
- baseline lookback `50` through `5000`, minimum samples between `10` and the lookback;
- dashboard rows `1` through `36`, signal TTL `30` through `3600`, tick lookback `5` through `300`, minimum good ticks `1` through `4096`;
- historical lookback `1` through `365` days, step `1` through `60` minutes, warmup `100` through `10000`, boundaries per profile `10` through `20000`, Autotune minimum signals at least `10`;
- at least one of `UseTechnicalBreakoutEngine` and `UseImpulseBreakoutEngine` enabled.

## Practical Tuning

Start with the defaults and change one category at a time. Lower `MinDisplayConfidence` only when investigating a quiet scanner; raising it reduces displayed candidates. Wider spread limits increase exposure to rollover and thin-liquidity conditions, so review execution cost and false-breakout behavior before relaxing gates.

Work scales primarily with the number of symbol/timeframe profiles. The default 28 symbols and nine timeframes create 252 profiles, within the 288-profile maximum, which is sized to the largest configuration the inputs can express. Context data and tick quality are computed once per symbol and shared by its timeframes; the diagnostics string reports the scan duration. Reduce the symbol basket or timeframes if scan duration becomes excessive.
