# Signal Logic

By default (`ShowActiveSignalRows=false`) the dashboard shows only the timestamped
recent-signal list. The detailed active rows appear with `ShowActiveSignalRows=true`.

The terminal keeps only the first 63 characters of a chart label, so every row is composed to that budget. A detailed row carries the rank (with `*` for a correlation-group leader), symbol, scan timeframe, direction, rounded score, event age, a three-letter session code and the compact reason tags:

```text
01*GBPCAD  M5  UP   89%  12s LON BRK+ IMP+ FLOW+ EXEC+ REG+
02 EURUSD  M15 DOWN 71%  40s LON IMP+ FLOW? EXEC+ TICK_THIN
```

The tooltip holds the human-readable reason, the component scores, the spread cost in ATR, the calendar state, the full session name, the correlation group with its size, and the tags.

The recent-signal list uses this compact format:

```text
YYYY-MM-DD HH:MM:SS - SYMBOL     TF  DIR   NN%
```

Its tooltip holds the reason and tags recorded at the entry's last update. The first line is reserved for activity status, for example:

```text
FXNews - LIVE | 15:35:45
```

Row 0 remains empty, row 1 holds the activity status, rows 2 and 3 hold the optional diagnostics, and signal rows begin at row 4 (or at row 2 when the diagnostics panel is off). The status line uses the chart line color; signal rows are white. Labels use a fixed-width font. Text wider than the chart is fitted with `...`; full text is kept in the tooltip.

Detailed rows use `MinDisplayConfidence`, are ranked by score, group leadership, execution quality, freshness, and spread cost (ties on profile order), and are limited by `MaxDashboardRows`. The recent-signal list keeps at most ten entries at `RecentListMinScore` or higher, renders a new entry on the scan it appears, refreshes scores at most every ten seconds, sorts by displayed percentage, and holds one entry per `symbol + timeframe + direction`. See [Configuration](Configuration) for its retention rule.

The percentage is an event-quality ranking, not a win probability and not an entry instruction. Disk-based calibration and CSV logging are intentionally disabled.

## Composite Score

Each direction of each profile is decomposed into explicit components, and each component reports whether it was measured:

- Execution quality: absolute spread, spread cost versus ATR, quote age and tick gap, plus the spread-to-median ratio and the robust spread z once the spread ring holds five samples.
- Breakout structure: range compression, distance past the buffered boundary, hold time outside the range, and, once the trigger bar has moved at least 5% of an ATR, its close location, body quality and rejection wick. Measured only when range and ATR data exist.
- Impulse quality: robust speed z-scores over 5, 10 and 30 second windows, each against its own baseline of same-length window rates; ATR-normalised acceleration once 30 seconds of snapshots exist; scan-timeframe candle expansion; tick-volume deviation; tick-rate deviation when a tick rate was measured; continuation; and the exhaustion reading. Measured once at least one speed window has a baseline. The CopyTicks sample quality scales the impulse score only when it was measured.
- Currency flow: base and quote strength with the pair's own move removed (leave-one-out), directional edge, weighted basket agreement over other symbols only, and the conflict reading. Available only when both currencies have peer samples.
- Regime context: session quality, the last closed M5 and M15 bars' moves against their own ATR where available, and the volatility regime.
- Calendar context: optional MT5 economic-calendar proximity and impact when enabled and read successfully.

The blend weights are breakout 0.22, impulse 0.22, execution 0.18, flow 0.16, regime 0.14 and calendar 0.08, normalised over the components that were measured. A component that could not be evaluated leaves the blend and its normaliser; nothing is imputed at a neutral constant, and no tag or wording asserts a component that was not evaluated. Inside each component the same rule applies to its terms. The blend is mapped into a 0-100 score and then capped.

### Caps

Caps only lower a score. In order:

| Cap | Level | Condition |
| --- | --- | --- |
| `no_calendar_cap` | 94 | calendar disabled or unavailable (every default install) |
| `flow_disabled_cap` / `flow_absent_cap` | 84 | currency strength disabled / no basket reading |
| `flow_conflict_cap` | 69 | measured basket conflict at or above 0.35 |
| `execution_mediocre_cap` | 69 | execution below 0.68, cost above 70% of `MaxSpreadToAtrRatio`, or a measured spread ratio above the lesser of 1.30 and 65% of the median multiplier |
| `weak_hold_cap` | 74 | breakout passed with hold below 0.35 |
| `weak_body_cap` | 79 | breakout passed with a measured body below 0.35 |
| `range_snapback_cap` | 64 | price re-entered the range within the last 30 seconds |
| `mtf_reject_cap` | 69 | last closed M5 or M15 bar moved against the signal by at least `M5RejectAtr` / `M15RejectAtr` (when measured and `UseMultiTimeframeContextCaps`) |
| `unsupported_impulse_cap` | 72 | impulse at or above 0.60 with measured negative tick-rate and tick-volume deviations |
| `overextended_cap` | 75 | five-minute extension past `MaxExhaustionAtr` |
| `expired_event_cap` | 0 | the event is older than its age limit (block reason `event_expired`) |
| `late_event_cap` / `aging_event_cap` | 70 / 84 | event older than 180 / 60 seconds |
| `calendar_uncertainty_cap` | 88 | measured calendar uncertainty at or above 0.35 |
| `single_feature_cap` | 79 | above 80 with execution below 0.78 or no engine at or above 0.60 |
| `elite_score_cap` | 89 | above 90 with execution below 0.88, a measured hold below 0.75, a measured flow below 0.70, regime below 0.65 or calendar uncertainty above 0.20 |
| ceiling | 95 | always |

Penalties act once: exhaustion, snapback and basket conflict are caps, not also subtractions inside the component blends. The score before the age caps is kept separately so a reversal is judged against it. The age limit is `SignalTTLSeconds` (none when `ExpireOldSignals` is off); a `CONFIRM_BAR_CLOSE` candidate is allowed at least one full scan-timeframe bar.

The same blend and cap ladder are one function, used unchanged by the historical modes.

## Blocks

A direction is blocked, and shows a reason instead of a score, when:

- `stale_quote`: the quote is older than `MaxQuoteAgeSeconds`, the terminal is disconnected, or the tick gap exceeds `MaxTickGapSeconds` under strict gating;
- `no_atr` / `no_range`: scan-timeframe, M5 or M15 history, ATR or range data is missing;
- `rollover`: the server time is inside the rollover window with `IgnoreRolloverTime`;
- `bad_spread`: spread above `MaxSpreadPips`, above the median multiplier (when a median exists), above `MaxSpreadToAtrRatio` or above `MaxSpreadZScore` (when a baseline exists) under strict gating;
- `context_conflict`: a qualifying high-impact event is inside the pre-news block window, or the measured basket conflict is at or above 0.80 under strict gating;
- `no_movement_data`: neither engine could measure yet (snapshot ring or range still filling);
- `no_breakout_or_impulse`: both engines measured and neither passed;
- `spread_only_breakout`: the excursion beyond the range is smaller than the spread;
- `event_expired`: the event outlived its age limit.

Blocked rows appear only with `ShowBlockedSignalsDebug`.

## Tags

`BRK+` and `IMP+` assert an engine that passed and reached 0.60. `FLOW+` needs a basket reading at or above 0.62; `FLOW?` means currency strength is enabled but the basket had no reading for the pair; `FLOW_OFF` means it is disabled. `EXEC+` is execution at or above 0.75, `REG+` regime at or above 0.62, `MTF-` a measured multi-timeframe alignment below 0.35, `NEWS!` a high-impact or just-released event, `SPREAD!` a wide spread, `STALE!` a stale quote or tick feed, `TICK_OK` / `TICK_THIN` the tick sample state, and `WATCH` no tag at all. The human-readable lead ("Clean directional breakout" / "News-like impulse") uses the same 0.60 level as the tags.

## Signal Lifecycle

A direction whose score meets `MinDisplayConfidence` becomes a candidate. `CONFIRM_LIVE_TICK` activates it at once; `CONFIRM_BAR_CLOSE` waits for the next scan-timeframe bar to open; `CONFIRM_HYBRID` activates on a hold at or above 0.35, on a score at or above `StrongAlertConfidence`, or after `MinHoldSecondsForHighScore`. A candidate that falls below the threshold, or whose age limit passes, fails and takes `FailedSignalCooldownSeconds`; a candidate abandoned for the other direction takes the same cooldown. The range box stays anchored on the bars before the candidate while it is live.

An active signal is refreshed every scan. It ends with `ValidSignalCooldownSeconds` when it reaches `SignalTTLSeconds`, and after a five-second grace period when its score stays below `MinDisplayConfidence` or its context fails (spread above the limit, tick gap above 150% of the limit, price back inside the range by a quarter of the buffer). A signal that collapses within 30 seconds of confirming takes the failed cooldown instead. A reversal happens when the opposite direction scores at or above `StrongAlertConfidence` and beats the running direction's age-free score by 8 points; the running signal ends and the opposite direction enters the normal candidate path, so every confirmation mode applies its own rule.

## Currency And Context

Currency flow is calculated from the configured symbol basket with inverse-volatility and spread-aware weighting, normalized by a per-symbol M1 ATR, over the last minute of snapshots. A symbol enters the basket once it has a full minute of snapshots and, when robust weighting is on, five spread samples. UP means the base currency is strengthening against the quote currency; DOWN means it is weakening. Each pair is judged against the basket without its own contribution, and basket agreement never counts the same symbol's other timeframes.

M5 and M15 context read the last closed bar of each timeframe against that timeframe's ATR, so they are stable within a bar and change only at a bar open. They are used even when higher timeframes are scanned.

## Optional Calendar Context

`UseEconomicCalendarContext=false` by default. When enabled, FXNews uses only the built-in MT5 economic calendar. It does not use external feeds, `WebRequest`, or DLLs.

Dashboard calendar tags:

- `NEWS_PRE_BLOCK`: a qualifying high-impact event is inside the pre-news block window.
- `NEWS_JUST_RELEASED`: a qualifying event was released within the lookback window.
- `NEWS_HIGH_IMPACT_NEAR`: a qualifying high-impact event is nearby.
- `NEWS_NONE`: the calendar was read and nothing qualifying is nearby.
- `NEWS_UNAVAILABLE`: calendar context is enabled but the terminal's calendar call failed.
- `NEWS_OFF`: `UseEconomicCalendarContext` is disabled, so no calendar was consulted.

Events without an exact release time are ignored.

## Alert Grouping

When a signal activates it is bound to a correlation group named after the currency whose basket flow carries the move, such as `USD-` for broad USD weakness; a signal without a basket reading, or whose currencies do not support the move, forms its own group. The group is kept until the signal ends, so membership does not change with every scan. Each scan elects one leader per group by execution quality, score, freshness, flow and spread cost, and only the leader's alerts are dispatched. `ShowOnlyGroupLeaders=true` additionally hides member rows.

## Historical Modes

`FXNEWS_MODE_VALIDATION` and `FXNEWS_MODE_AUTOTUNE` score closed M1 history through the same composer, breakout structure, impulse blend and regime blend as the live scanner. Only the feature extraction differs, and everything bar data cannot provide is left unmeasured: no currency basket, no calendar, no tick rate, sample quality, quote age or tick gap. Historical scores therefore carry the same 84 and 94 caps a live instance without those readings gets. The speed windows are minute-scale and carry their own proxy threshold, never `MinImpulseZForSignal`. See [Validation and Autotune](Validation-and-Autotune).
