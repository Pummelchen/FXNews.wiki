# Configuration

This page documents every input currently declared by `FXNews.mq5`. Defaults shown here match the source. Autotune only reports a recommendation; it never changes the active runtime settings or input dialog.

## Operating Mode and Scan Scope

| Input | Default | Purpose |
| --- | --- | --- |
| `OperatingMode` | `FXNEWS_MODE_LIVE` | Selects Live scanning, historical Validation, fixed-candidate Autotune, or the pure-function Self Test. |
| `InstanceId` | empty | Optional stable chart-object namespace. Set a distinct value for each indicator instance on the same chart; an empty value receives a per-attachment namespace. |
| `SymbolsToScan` | 28-pair basket shown below | Symbols used to build scan profiles. Accepts comma, semicolon, newline, or tab separators. Entries are deduplicated case-insensitively. |
| `TimeframesToScan` | `M1,M5,M15,M30,H1,H4,H8,H12,D1` | Scan timeframes. Accepts the same separators plus numeric or `PERIOD_` forms. Unsupported and duplicate timeframes are skipped. |
| `ScanIntervalSeconds` | `2` | Timer interval for market refresh, scoring, state updates, grouping, and alerts. This safer default reduces recurrent scan load for the 252-profile default basket. |
| `DisplayUpdateSeconds` | `5` | Minimum interval between full dashboard rebuilds. The activity line may update between full rebuilds. |
| `MinDisplayConfidence` | `60.0` | Minimum active-signal score shown on the dashboard and baseline threshold used by historical mode. |
| `StrongAlertConfidence` | `70.0` | Strong-signal threshold used by confirmation, directional selection, reversal handling, and strong-alert upgrades. Must be at least `MinDisplayConfidence`. |

Default symbol basket:

```text
EURUSD,GBPUSD,USDJPY,USDCHF,AUDUSD,NZDUSD,USDCAD,
EURJPY,GBPJPY,EURGBP,EURAUD,EURNZD,EURCAD,EURCHF,
GBPAUD,GBPNZD,GBPCAD,GBPCHF,AUDJPY,NZDJPY,CADJPY,
CHFJPY,AUDNZD,AUDCAD,AUDCHF,NZDCAD,NZDCHF,CADCHF
```

## Breakout Structure

| Input | Default | Purpose |
| --- | --- | --- |
| `RangeLookbackM1` | `30` | Completed **scan-timeframe** bars used to construct the breakout range. The name is historical and is kept so existing presets keep loading; the unit is bars of the profile's own timeframe, not minutes. |
| `ATRPeriod` | `14` | ATR lookback used for normalization and execution-cost checks. |
| `BreakoutBufferATR` | `0.10` | ATR fraction used as one component of the breakout buffer. |
| `MinBreakoutBufferPips` | `1.0` | Absolute minimum breakout buffer in pips. |
| `UseTechnicalBreakoutEngine` | `true` | Enables range-breakout structure scoring. |
| `MinHoldSecondsForHighScore` | `3` | Minimum outside-range hold time before higher breakout scores are available. |
| `FullHoldScoreSeconds` | `12` | Outside-range hold time required for full hold credit. |
| `MaxOverextensionAtr` | `1.8` | ATR extension at which breakout overextension penalties and caps begin. |

The effective breakout buffer is the greatest of spread multiplied by `1.20`, ATR multiplied by `BreakoutBufferATR`, and `MinBreakoutBufferPips`.

## Execution and Rollover Controls

| Input | Default | Purpose |
| --- | --- | --- |
| `MaxSpreadPips` | `5.0` | Absolute spread rejection threshold. |
| `MaxSpreadMedianMultiplier` | `2.5` | Maximum spread relative to the recent median spread. |
| `MaxQuoteAgeSeconds` | `15` | Maximum quote age before the quote is treated as stale. |
| `UseStrictExecutionGate` | `true` | Enables spread-to-ATR, tick-gap, and spread-z hard gates. |
| `MaxSpreadToAtrRatio` | `0.45` | Maximum spread cost as a fraction of ATR under strict gating. |
| `MaxTickGapSeconds` | `8.0` | Maximum accepted tick gap under strict gating. |
| `MaxSpreadZScore` | `3.0` | Maximum robust spread z-score under strict gating. |
| `IgnoreRolloverTime` | `true` | Blocks signals during the configured broker-server rollover window. |
| `RolloverStartHourServer` | `23` | Rollover window start hour in broker server time. |
| `RolloverEndHourServer` | `1` | Rollover window end hour in broker server time. A start later than the end creates an overnight window. |

Severe execution failures block a signal. Mediocre but permitted execution can cap the displayed score.

## Impulse and Tick Quality

| Input | Default | Purpose |
| --- | --- | --- |
| `UseImpulseBreakoutEngine` | `true` | Enables impulse scoring. |
| `MinImpulseZForSignal` | `1.25` | Minimum robust directional speed z-score for an impulse candidate. Since 1.4 the speed baseline is centred on a signed distribution, so z-scores read higher than they did for the same market. Re-validate this threshold against your own history rather than assuming the default still corresponds to the same strictness. |
| `MaxExhaustionAtr` | `2.2` | ATR extension at which impulse exhaustion penalties begin. |
| `UseTickRateScoring` | `true` | Includes snapshot-derived tick-rate support in impulse scoring. |
| `UseCopyTicksForImpulse` | `true` | Uses MT5 tick history to assess sample quality. |
| `CopyTicksLookbackSeconds` | `60` | Tick-history lookback window. |
| `MinCopyTicksForGoodQuality` | `12` | Minimum valid ticks required for `TICK_OK` quality. |
| `TickRateBaselinePerSec` | `0.18` | Snapshot tick rate treated as a quiet market. Tick delivery differs by broker, so calibrate this against an observed quiet session rather than leaving it at the default. |
| `TickVolumeRatioScale` | `0.35` | Tick-volume ratio spread treated as one z unit. |

Both calibration inputs were hardcoded constants before 1.4.

## Currency Flow and Multi-Timeframe Context

| Input | Default | Purpose |
| --- | --- | --- |
| `UseCurrencyStrength` | `true` | Enables configured-basket currency-flow confirmation. |
| `UseRobustCurrencyStrength` | `true` | Uses spread-aware inverse-volatility weighting for basket strength. |
| `MinBasketAgreementForHighScore` | `0.60` | Minimum weighted basket agreement required for unrestricted high scores. Must be above `0.45`, which is the fixed lower edge of the agreement ramp. |
| `MinDirectionalEdgeForHighScore` | `0.20` | Minimum base-versus-quote directional strength edge for unrestricted high scores. Must be above `0`. |
| `UseMultiTimeframeContextCaps` | `true` | Enables M5 and M15 directional-rejection score caps. |
| `M5RejectAtr` | `-0.35` | M5 ATR-normalized directional threshold used for strong rejection. Must be below `0.35`, the upper edge of the M5 context ramp. |
| `M15RejectAtr` | `-0.25` | M15 ATR-normalized directional threshold used for strong rejection. Must be below `0.30`, the upper edge of the M15 context ramp. |

Each reject level is the *lower* edge of a rising score ramp. A value at or above the corresponding upper edge would invert the ramp and score moves against the signal as confirmation, so 1.4 rejects those values at initialization instead of accepting them.

## Economic Calendar

| Input | Default | Purpose |
| --- | --- | --- |
| `UseEconomicCalendarContext` | `false` | Enables context from MT5's built-in economic calendar. |
| `CalendarLookbackMinutes` | `10` | Past-event window used to detect recently released events. |
| `CalendarLookaheadMinutes` | `30` | Future-event window used to detect nearby scheduled events. |
| `CalendarHighImpactOnly` | `true` | Ignores lower-impact events when calendar context is enabled. |
| `BlockImmediatelyBeforeHighImpactNews` | `false` | Enables a hard block immediately before qualifying high-impact events. |
| `CalendarPreNewsBlockMinutes` | `3` | Duration of the optional pre-event hard-block window. |

Calendar data comes only from MetaTrader 5. Availability depends on the terminal and broker environment. It evaluates event proximity and impact only; it does not infer an economic surprise or directional outcome.

## Signal Lifecycle and Alerts

| Input | Default | Purpose |
| --- | --- | --- |
| `FailedSignalCooldownSeconds` | `120` | Cooldown after a fast failure. |
| `ValidSignalCooldownSeconds` | `180` | Cooldown after a valid signal. Historical mode converts this value to whole M1 bars. |
| `SignalTTLSeconds` | `180` | Active-signal time to live. |
| `ExpireOldSignals` | `true` | Enables expiry of stale active signals. |
| `SignalConfirmationMode` | `CONFIRM_HYBRID` | Selects live-tick, closed-bar, or hybrid confirmation. Closed-bar confirmation requires a qualifying signal from the preceding completed scan-timeframe bar. |
| `EnableSoundAlert` | `false` | Plays `alert.wav` when an alert is sent. |
| `EnablePushNotification` | `false` | Sends an MT5 terminal push notification when an alert is sent. |

Push notifications require terminal-level notification configuration. Alert dispatch is limited per profile and globally; keep both alert channels disabled until signal frequency and grouping behavior have been validated.

## Session Baselines

| Input | Default | Purpose |
| --- | --- | --- |
| `UseSessionAwareBaselines` | `true` | Maintains separate rolling baselines for Asia, London, New York, overlap, rollover, and other periods. |
| `BaselineLookbackSamples` | `500` | Exponential decay horizon for session baselines. Despite the name this is not a hard rolling window: old samples decay in influence, they never drop out of the average. |
| `MinBaselineSamples` | `50` | Samples required before session-specific z-scores are trusted. |
| `ShowSessionOnDashboard` | `true` | Includes the current session name in active dashboard rows. |
| `AsiaStartHourServer` | `0` | Asia session start hour in broker server time. |
| `AsiaEndHourServer` | `7` | Asia session end hour in broker server time. |
| `LondonStartHourServer` | `7` | London session start hour in broker server time. |
| `LondonEndHourServer` | `16` | London session end hour in broker server time. |
| `NewYorkStartHourServer` | `13` | New York session start hour in broker server time. |
| `NewYorkEndHourServer` | `22` | New York session end hour in broker server time. |
| `LondonNYOverlapStartHourServer` | `13` | London/New York overlap start hour in broker server time. |
| `LondonNYOverlapEndHourServer` | `16` | London/New York overlap end hour in broker server time. |

Session hours should use the broker's server clock. Each hour must be in the `0` through `23` range.

## Dashboard and Diagnostics

| Input | Default | Purpose |
| --- | --- | --- |
| `ShowActiveSignalRows` | `false` | `false` shows only the timestamped recent-signal list. `true` shows the detailed live rows: rank, session, event age, spread-to-ATR cost, calendar state, correlation group and reason tags. With `false`, the effective display threshold is the recent-list minimum of `75`, not `MinDisplayConfidence`. |
| `MaxDashboardRows` | `12` | Maximum signal rows rendered below the reserved dashboard rows. Valid range: `1` through `37`. |
| `ShowOnlyGroupLeaders` | `false` | Hides correlated group members from active rows. Alert dispatch always selects a correlation-group leader. |
| `ShowBlockedSignalsDebug` | `false` | Adds blocked candidates to dashboard rows for troubleshooting. |
| `DebugScoreBreakdown` | `false` | Enables detailed score-breakdown logging for qualifying signals when `DebugPrintToJournal` is also enabled. |
| `DebugPrintToJournal` | `false` | Writes score breakdowns to the Journal when `DebugScoreBreakdown` is also enabled. |
| `ShowDiagnosticsPanel` | `false` | Shows a dedicated diagnostics row below the activity line. |
| `PrintDiagnosticsEveryMinute` | `false` | Writes a diagnostics summary to the Journal once per minute. |

The recent-signal list retains at most ten unique symbol/timeframe/direction entries scoring at least `75%`. Rendering still stops at `MaxDashboardRows`, whose default of `12` accommodates all ten.

Each row is held on the chart for at least 30 seconds from its activation timestamp, even if the signal's score decays back below `75%` in the meantime. Both the list size and the minimum dwell are compile-time constants (`SIGNAL_HISTORY_SIZE`, `SIGNAL_MESSAGE_MIN_VISIBLE_SECONDS`) rather than inputs.

## Historical Outcomes and Autotune

| Input | Default | Purpose |
| --- | --- | --- |
| `OutcomeHorizonMinutes1` | `5` | First forward outcome horizon. |
| `OutcomeHorizonMinutes2` | `15` | Second forward outcome horizon. Must not be shorter than the first. |
| `OutcomeHorizonMinutes3` | `30` | Third forward outcome horizon. Must not be shorter than the second. |
| `OutcomeTargetAtr` | `0.50` | Favorable target distance in ATR for historical outcome evaluation. |
| `OutcomeStopAtr` | `0.35` | Adverse stop distance in ATR for historical outcome evaluation. |
| `HistoricalLookbackDays` | `90` | Calendar days loaded backward from the latest closed M1 bar, weekends included. The default therefore covers roughly 64 trading days. |
| `HistoricalStepMinutes` | `1` | M1 simulation step size. |
| `HistoricalWarmupBars` | `500` | Minimum M1 warmup before historical evaluation starts. |
| `HistoricalMaxSignalsPerProfile` | `250` | Maximum evenly distributed historical evaluation points per symbol/timeframe profile. |
| `AutotuneMinSignals` | `100` | Minimum candidate sample count required before Autotune reports a recommendation. Candidates below this floor are not ranked at all; if the best candidate is below it, the report states that no recommendation was produced instead of printing settings. |

Historical scoring is a bar-based approximation and does not exactly reproduce the Live scanner. See [Validation and Autotune](Validation-and-Autotune) and [Signal Logic](Signal-Logic).

## Enforced Input Bounds

`ValidateInputs()` rejects initialization when any of these conditions fail:

- scan interval, display interval, and quote age must be positive;
- `MinDisplayConfidence` must be `1` through `99`, and `StrongAlertConfidence` must be between it and `100`;
- symbol text, timeframe text, and instance identifiers are length-bounded; no more than 32 symbols or 288 profiles may be configured;
- range lookback must be `10` through `500`, ATR period `2` through `200`, and breakout buffers non-negative;
- absolute spread limit must be positive and median multiplier greater than `1`;
- both cooldowns must be positive;
- spread-to-ATR, tick-gap, and spread-z limits must be positive;
- minimum hold must be non-negative, full hold at least `1` and not shorter than minimum hold, and overextension positive;
- impulse threshold must be non-negative, exhaustion positive, basket agreement above `0.45` and at most `1`, and directional edge above `0`;
- `M5RejectAtr` must be below `0.35` and `M15RejectAtr` below `0.30`, both at or above `-5`;
- `TickRateBaselinePerSec` must be in `(0, 100]` and `TickVolumeRatioScale` in `(0, 10]`;
- calendar windows must be `0` through `1440` minutes, and the pre-news block may not exceed the lookahead window;
- session and rollover hours must be `0` through `23`;
- outcome horizons must be positive and ordered, and target/stop ATR distances positive;
- baseline lookback must be `50` through `5000`, with minimum samples between `10` and the lookback;
- dashboard rows must be `1` through `37`, signal TTL `30` through `3600`, scan and display intervals at most `3600`, tick lookback `5` through `300`, and minimum good ticks at least `1`;
- historical lookback must be `1` through `365` days, step `1` through `60` minutes, warmup `100` through `10000`, per-profile evaluation cap `10` through `1000`, and Autotune minimum signals at least `10`.

## Practical Tuning

Start with the defaults and change one category at a time. Lower `MinDisplayConfidence` only when investigating a quiet scanner; raising it reduces displayed candidates. Wider spread limits increase exposure to rollover and thin-liquidity conditions, so review execution cost and false-breakout behavior before relaxing gates.

Work scales primarily with the number of symbol/timeframe profiles. The default 28 symbols and nine timeframes create 252 profiles, within the 288-profile maximum — which is sized to the largest configuration the inputs can express, so a legal symbol/timeframe list can never be rejected at startup. Tick-quality samples are reused across profiles sharing a symbol and quote timestamp, but rate, ATR, state, and scoring work still increase with profile count. Reduce the symbol basket or timeframes if scan duration becomes excessive.
