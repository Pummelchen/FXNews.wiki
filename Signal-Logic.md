# Signal Logic

By default (`ShowActiveSignalRows=false`) the dashboard shows only the timestamped
recent-signal list described below, and the detailed active rows are not drawn. The rest of
this section describes those active rows, which appear when `ShowActiveSignalRows=true`.

FXNews displays current active candidates as ranked dashboard rows. A row includes the symbol, scan timeframe, direction, rounded raw score, session, event age, spread-to-ATR cost, calendar state, correlation-group role, and compact reason tags. Full explanatory text is available in the row tooltip.

When no current candidate qualifies for display, the dashboard falls back to as many as five recent signals in this compact format:

```text
YYYY-MM-DD HH:MM:SS - SYMBOL  TF  DIR   NN%
```

The first line is reserved for activity status, for example:

```text
FXNews - LIVE | 15:35:45
```

No empty placeholders are displayed. Row 0 remains empty, row 1 contains activity status, row 2 is reserved for optional diagnostics, and signal rows begin at row 3.

The status line uses the current chart line color, and signal messages are white. Dashboard labels use a fixed-width font and signal rows are padded into stable columns for symbol, timeframe, direction, and score. Long chart rows are fitted to the available chart width with `...`; full row text is kept in the object tooltip.

Current active rows use `MinDisplayConfidence`, are ranked by score, group leadership, execution quality, freshness, and spread cost, and are limited by `MaxDashboardRows`. `ShowOnlyGroupLeaders` can hide correlated members, and `ShowBlockedSignalsDebug` can expose blocked candidates for troubleshooting. The recent-signal list keeps at most ten entries at `75%` or higher, holds each row for at least 30 seconds from its timestamp, refreshes at most every 10 seconds, sorts by displayed percentage, and suppresses repeated `symbol + timeframe + direction` entries.

The percentage is an alert-ranking score, not a guaranteed win probability and not an automatic entry instruction. Disk-based calibration and CSV logging are intentionally disabled.

## Composite Score

FXNews decomposes each directional candidate into explicit components:

- Execution quality: spread, median spread, spread z-score, quote age, tick gap, and spread cost versus ATR.
- Breakout structure: range compression, distance past the boundary, candle close location, hold time outside the range, body quality, wick rejection, and snapback risk.
- Impulse quality: robust 5/10/30 second speed z-scores, acceleration, scan-timeframe candle expansion, tick rate, tick-volume z-score, continuation, and exhaustion risk.
- Currency flow: base and quote strength, directional edge, weighted basket agreement, and conflict penalty.
- Regime context: session quality, M5/M15 alignment, and volatility regime.
- Calendar context: optional built-in MT5 economic-calendar proximity and high-impact context when enabled.
- Tick quality: CopyTicks sample count, freshness, and coverage when available.

The raw component blend is mapped into a 0-100 score, then capped by hard practical rules. One strong feature cannot create an 80+ score by itself. Scores above 80 need good execution, real breakout or impulse quality, and no major context conflict. Scores above 90 require strong hold, strong flow, good regime context, and no serious uncertainty.

## Score Basis

Every displayed percentage is a chart-only raw composite score. Before 1.4 each row and every push notification carried a literal `RAW` label to say so; the label was a constant with no data behind it and has been removed. The score has always been raw and still is — the wording now lives here rather than being repeated as a fixed token on every row.

Historical validation and autotune reports can help judge whether higher score buckets are outperforming lower buckets for the current broker/feed. FXNews does not read calibration files and does not write score logs.

## Component Availability

A component that could not be evaluated is excluded from the score rather than imputed with
a neutral value: its weight drops to zero and it leaves the normaliser, so the remaining
components are re-weighted over what was actually measured. This applies to currency flow,
basket agreement, tick rate, continuation and calendar context. Imputing a neutral constant
instead would drag every score toward that constant, penalising strong candidates and
flattering weak ones precisely when the least information is available.

A component that could not be evaluated is also never reported as confirmation. Currency flow carries an explicit availability flag: when `UseCurrencyStrength` is disabled, when the pair's currencies are unknown, or when the basket has no samples for them, the row shows `FLOW?` and the tooltip reads "currency basket not evaluated". The `FLOW+` tag and the "currency basket confirms" wording appear only when a basket reading actually exists. The same rule applies to calendar context.

## Hard Gates

Signals are blocked before scoring when execution quality is not tradable:

- stale or invalid quote;
- missing M1/M5/M15 context data;
- missing ATR or range data;
- spread above `MaxSpreadPips`;
- spread too high versus recent median spread;
- excessive spread cost versus ATR when `UseStrictExecutionGate=true`;
- excessive tick gap or spread z-score when strict gating is enabled;
- rollover window when `IgnoreRolloverTime=true`.

Severe execution problems are blocks, not small confidence reductions. Mediocre-but-allowed execution caps the final score at 69.

## Breakout And Impulse Engines

The technical breakout engine scores whether price is cleanly escaping a recent scan-timeframe range. It rewards compressed but active ranges, meaningful distance beyond the boundary, a strong close, a useful candle body, and a hold outside the range.

The impulse engine detects tradable repricing from chart behavior only. It rewards abnormal directional speed, acceleration, ATR expansion, tick-rate/tick-volume support, and continuation after the first push. Overextended moves and unsupported speed spikes are capped.

## Currency And Context

Currency flow is calculated from the configured symbol basket with inverse-volatility and spread-aware weighting, normalized by a per-symbol M1 ATR. Before 1.4 it used the ATR of whichever timeframe appeared first in `TimeframesToScan`, so a non-M1 first entry silently collapsed basket strength toward zero. UP means the base currency is strengthening against the quote currency. DOWN means the base currency is weakening against the quote currency.

M5 and M15 context are used even when higher timeframes are scanned. Strong short-term rejection caps the score. Missing basket confirmation can still allow signals, but it caps high confidence; active basket conflict caps or blocks depending on settings.

## Optional Calendar Context

`UseEconomicCalendarContext=false` by default. When enabled, FXNews uses only the built-in MT5 economic calendar. It does not use external feeds, `WebRequest`, or DLLs.

Calendar context can cap signals immediately before high-impact releases when configured and apply proximity/uncertainty caps when qualifying events are nearby. It does not derive economic surprises or a directional post-release interpretation from calendar values.

Dashboard calendar tags:

- `NEWS_PRE_BLOCK` — a qualifying high-impact event is inside the pre-news block window.
- `NEWS_JUST_RELEASED` — a qualifying event was released within the lookback window.
- `NEWS_HIGH_IMPACT_NEAR` — a qualifying high-impact event is nearby.
- `NEWS_NONE` — the calendar was read and nothing qualifying is nearby.
- `NEWS_UNAVAILABLE` — calendar context is enabled but the terminal returned no data.
- `NEWS_OFF` — `UseEconomicCalendarContext` is disabled, so no calendar was consulted.

`NEWS_OFF` is distinct from `NEWS_NONE` on purpose. Before 1.4 the disabled case reported `NEWS_NONE`, and because the calendar is disabled by default every signal's reason text asserted "no high-impact news nearby" without a calendar ever having been read.

## Alert Grouping

Correlated alerts are grouped by dominant currency flow, such as `USD-` for broad USD weakness. Rows show the group role and, where the group has more than one member, its size — for example `LEAD:USD-(4)`. FXNews dispatches at most the group leader, selected using execution quality, score, freshness, flow confirmation, and spread-to-ATR. `ShowOnlyGroupLeaders=true` additionally hides correlated member rows on the dashboard.

## Historical Validation Mode

`FXNEWS_MODE_VALIDATION` is a built-in historical simulation. It pulls closed M1 bars from MT5's local history database for every configured symbol, samples evenly distributed scan-timeframe boundaries over the last `HistoricalLookbackDays`, simulates symbol/timeframe alert candidates, evaluates 5/15/30 minute forward target/stop and normalized R outcomes only across continuous M1 data, writes the detailed summary to the MT5 Journal, and shows only a completion message on the chart.

This mode does not write CSV logs or report files. The report includes signal count, average score, profit-factor proxy, average R, target-first and stop-first rates, score edge, and bucket quality.

Preferred score buckets are `60-64`, `65-69`, `70-74`, `75-79`, `80-84`, and `85+`.

### Historical-model limitations

Historical scoring is an M1-bar approximation, not an exact replay of the Live scanner. It uses reconstructed timeframe bars, historical spread values, tick volume, and local directional movement. It does not reproduce live tick-history quality, cross-symbol basket currency strength, economic-calendar state, quote age, tick gaps, or session-aware rolling baselines. Its bar-derived breakout, impulse, and execution rules also do not mirror every Live engine or strict-gate toggle. Use its results to compare score buckets and fixed parameter candidates, then confirm behavior through forward observation in a demo or non-production terminal.

## Autotune Mode

`FXNEWS_MODE_AUTOTUNE` runs the same M1-history simulation over the current historical parameter baseline and eight fixed candidates. The report shows the best candidate, the current baseline, and differences in 30-minute R, target-first rate, profit-factor proxy, and score edge.

Autotune reports the best candidate only when its sample count reaches `AutotuneMinSignals` and its objective exceeds the current baseline. A candidate below that floor is not ranked, and if no candidate clears it the report states that no recommendation was produced and names the observed and required counts. It does not apply settings, learn continuously, fit an unrestricted model, or rewrite MT5 inputs. Validate the recommendation on an external holdout period before entering any settings manually.
