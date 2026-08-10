# Installation

## Prerequisites

- MetaTrader 5 with MetaEditor.
- Access to the broker symbols configured in `SymbolsToScan`.
- Sufficient local history for M1, M5, M15, and the configured scan timeframes.
- A demo or other non-production terminal for initial validation.

The exact supported MetaTrader 5 build range is not declared. Record the terminal and MetaEditor build used for release validation.

## Install the Indicator

1. Copy `FXNews.mq5` into the terminal data folder:

```text
MQL5/Indicators/FXNews/FXNews.mq5
```

2. Open that file in MetaEditor and select **Compile**.
3. Confirm that compilation finishes without errors. Review every warning before continuing.
4. Return to MetaTrader 5 and refresh the Navigator if `FXNews` is not listed under Indicators.
5. Attach `FXNews` to one chart in a demo or other non-production environment.

The chart symbol does not limit the scan basket. FXNews uses `SymbolsToScan` and `TimeframesToScan` to create its scan profiles.

## Initial Verification

With default inputs:

1. Confirm that the activity line appears on the chart.
2. Confirm that `bad=0`, or investigate unavailable broker symbols and missing history.
3. Leave sound and push alerts disabled until the dashboard behaves as expected.
4. Verify that attaching the indicator does not create or modify trades.
5. Remove the indicator and confirm that its dashboard labels disappear.

## Broker Symbols

FXNews accepts comma, semicolon, newline, or tab-separated symbol entries. Configure `SymbolsToScan` with canonical or broker-specific names. If an exact symbol cannot be selected, FXNews attempts to match common broker prefixes and suffixes by detecting these currency codes:

```text
EUR, USD, GBP, JPY, CHF, AUD, NZD, CAD
```

Configure `TimeframesToScan` with the scan timeframes to evaluate:

```text
M1,M5,M15,M30,H1,H4,H8,H12,D1
```

Numeric equivalents such as `1`, `5`, `15`, `30`, `60`, `240`, `480`, `720`, and `1440`, as well as `PERIOD_`-prefixed forms, are also accepted. Unsupported timeframe tokens are skipped and reported in the MT5 Journal.

Continue with [Validation and Autotune](Validation-and-Autotune) before relying on Live-mode output.
