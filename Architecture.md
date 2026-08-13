# Architecture

FXNews is a single-file MetaTrader 5 custom indicator. The implementation lives in `FXNews.mq5` and runs in the chart window without indicator plots. It does not contain an application server, database, package manager, container, or separate service process.

## Runtime Lifecycle

`OnInit()` copies input values into effective runtime settings, validates them, parses the symbol and timeframe lists, builds symbol/timeframe profiles, initializes calendar and history buffers, selects broker symbols, and starts the timer. Initialization fails cleanly when required inputs or profiles are invalid.

`OnTimer()` is the operational entrypoint. In Live mode it calls `ScanAll()`. In Validation or Autotune mode it runs the historical workflow once. `OnCalculate()` intentionally returns `rates_total`; market scanning does not run on chart-calculation events.

`OnDeinit()` stops the timer and removes chart objects created by this indicator instance.

## Live Data Flow

```text
MT5 timer
  -> refresh quotes, rates, ATR, ranges, snapshots, spreads, and tick quality
  -> calculate basket currency strength
  -> score both directions for every symbol/timeframe profile
  -> update signal lifecycle and cooldown state
  -> group correlated alerts and select group leaders
  -> send optional alerts
  -> update status, diagnostics, and signal rows on the chart
```

The work is bounded by the configured symbol/timeframe profile count and fixed in-memory history capacities. Scanning remains on the timer path so chart recalculation does not multiply the workload.

## Main Components

| Component | Main responsibilities | Important functions |
| --- | --- | --- |
| Startup and profiles | Validate settings, parse symbols/timeframes, resolve broker symbols, allocate state | `OnInit`, `ValidateInputs`, `ParseSymbols`, `ParseTimeframes`, `EnsureSymbolReady` |
| Market data | Read quotes and rates, calculate ATR/ranges, maintain snapshots and spread baselines, assess tick quality | `UpdateMarketData`, `UpdateBasketAtr`, `UpdateSnapshotRateStats`, `UpdateSpreadStatistics`, `CopyRates`, `CopyTicks` |
| Scoring | Combine execution, breakout, impulse, flow, regime, calendar, and practical caps | `BuildCompositeSignalScore`, evaluator functions |
| Signal lifecycle | Track candidates, confirmation, active signals, expiry, failures, and cooldowns | `CalculateScoresAndUpdateState` and state helpers |
| Correlation groups | Group common currency-flow events and choose a leader | `UpdateAlertGroups` and group helpers |
| Dashboard | Render status, optional diagnostics, active rows, and recent-history fallback | `UpdateDashboard`, `CollectDashboardSignals`, `SetDashboardRow` |
| Alerts | Dispatch opt-in sound and terminal push notifications after correlation grouping, subject to per-profile and global rate limits | `DispatchPendingAlerts`, `SendOptionalAlert` |
| Historical modes | Simulate closed, continuous M1 history and report validation or advisory Autotune results | `RunHistoricalOperatingMode`, `RunHistoricalBacktest`, report builders |
| Calendar context | Cache relevant events from MT5's built-in economic calendar | `RefreshCalendarCache` and calendar helpers |

## State and Output

Per-scan statistics that do not vary by direction or lookback — snapshot rate median/MAD, spread median and robust z, the per-symbol M1 ATR used by the basket, and the interned symbol key with its first-profile-per-symbol flag — are computed once per profile per scan and cached on the profile. The identity cache is rebuilt only when a broker symbol is substituted.

Each symbol/timeframe combination is represented by a `SymbolProfile`. Profiles hold current market data, component scores, signal state, cooldowns, baseline references, and dashboard metadata. Snapshot, spread, session-baseline, calendar, and recent-signal data remain in memory for the current indicator session.

Output is limited to chart label objects, optional sound alerts, optional MT5 push notifications, and Journal lines for diagnostics or historical reports. Each attachment uses a distinct object namespace, and `InstanceId` can provide a stable namespace. Autotune changes no runtime setting; it reports an advisory recommendation to the Journal.

## Historical Model Boundary

Validation and Autotune use a separate bar-based scorer in `BuildHistoricalSignalScore()`. It reconstructs timeframe bars from M1 history and approximates breakout, impulse, execution, local directional flow, regime, and outcome behavior. It does not replay the full Live pipeline: historical scoring does not reproduce live `CopyTicks` quality, cross-symbol basket currency strength, economic-calendar context, quote age, tick gaps, or session-aware rolling baselines. It also evaluates its bar-derived breakout and impulse candidates through a dedicated historical execution model instead of reproducing every Live engine and strict-gate toggle exactly.

Historical reports are therefore robustness and parameter-comparison tools, not exact replays of Live signals. Differences between historical and Live output are expected and must be evaluated with manual forward observation.

## External Dependencies

- MetaTrader 5 and MetaEditor.
- Broker-provided symbols, quotes, tick history, and M1, M5, M15, and scan-timeframe history.
- MT5's built-in economic calendar when calendar context is enabled.
- Terminal notification configuration when push alerts are enabled.

The code does not use `WebRequest`, DLL imports, external feeds, file persistence, or trading APIs.
