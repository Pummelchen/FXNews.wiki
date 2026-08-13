# Validation and Autotune

Use this workflow before relying on FXNews for Live market monitoring. Validation summarizes how the historical approximation behaves on locally available broker M1 data. Autotune compares the current historical parameter baseline with eight fixed candidates and reports the best qualifying recommendation; it does not change the current indicator session.

Neither mode places trades or writes files. Detailed results are written to the MT5 Journal, and the chart shows a completion message.

## Understand the Limits

Historical mode is not an exact replay of Live scoring. It reconstructs timeframe bars from M1 data and approximates breakout, impulse, execution, local directional flow, and regime behavior. It does not reproduce live tick-history quality, cross-symbol basket strength, economic-calendar context, quote age, tick gaps, or session-aware rolling baselines. Its bar-derived breakout, impulse, and execution logic does not reproduce every Live engine-enable or strict-execution toggle exactly.

Treat historical results as comparative evidence. They do not establish future performance and must be followed by forward observation in a demo or other non-production terminal.

## 1. Prepare History

1. Compile and attach `FXNews` from `MQL5/Indicators/FXNews`.
2. Add the configured symbols to Market Watch.
3. Load sufficient M1 history for every symbol in the test basket.
4. Start with a practical subset of symbols and timeframes before expanding the workload.

Suggested baseline inputs:

```text
HistoricalLookbackDays = 90
HistoricalStepMinutes = 1
HistoricalWarmupBars = 500
HistoricalMaxSignalsPerProfile = 250
OutcomeTargetAtr = 0.50
OutcomeStopAtr = 0.35
```

Missing or thin M1 history can reduce sample counts and make comparisons unreliable.

## 2. Run Baseline Validation

Set:

```text
OperatingMode = FXNEWS_MODE_VALIDATION
```

Read the complete Journal report. Review:

- loaded symbols and tested profiles;
- signal count and bars scanned;
- average R at 5, 15, and 30 minutes;
- target-first and stop-first rates;
- profit-factor proxy;
- score edge between target-first and stop-first samples;
- count and average 30-minute R for each score bucket.

Do not rely on a configuration when the sample is too small or higher score buckets fail to show more favorable behavior than lower buckets.

## 3. Run Autotune

Set:

```text
OperatingMode = FXNEWS_MODE_AUTOTUNE
AutotuneMinSignals = 100
```

Autotune evaluates eight fixed candidate profiles against the current historical parameter baseline. The candidates vary the nine settings listed below; this is not an unrestricted search over every indicator input. It reports a candidate only when it has enough samples and improves the built-in objective. The objective combines average 30-minute R, target-first rate, stop-first rate, profit-factor proxy, and score edge.

Review the Journal instead of relying only on the selected candidate name. Prefer broad improvement across several metrics and adequate sample size; a single improved metric is not sufficient evidence.

## 4. Record Effective Settings

When a candidate qualifies, the Journal reports these recommended settings:

- `RangeLookbackM1`
- `BreakoutBufferATR`
- `MinBreakoutBufferPips`
- `MinDisplayConfidence`
- `MaxSpreadToAtrRatio`
- `MaxOverextensionAtr`
- `MinImpulseZForSignal`
- `OutcomeTargetAtr`
- `OutcomeStopAtr`

Autotune cannot change the read-only values in the MT5 input dialog, active runtime settings, or files. Record the recommendation from the Journal, validate it on a separate holdout period, then enter approved values manually in the input dialog or save them through MetaTrader's normal input-set workflow.

After Autotune completes, the current session switches to Live mode with its unchanged runtime settings.

## 5. Perform Robustness Checks

Changing an input reinitializes the indicator, so first enter the recorded candidate values manually. Then rerun Validation with deliberately varied conditions, such as:

- a shorter recent lookback;
- a different symbol subset;
- fewer or different scan timeframes;
- a different broker or account type when available.

A shorter lookback that ends at the same latest bar is a recent-window robustness check, not a true out-of-sample test. The current indicator has no historical end-date or train/test split input. A genuine out-of-sample workflow therefore requires external period control or a future source enhancement.

## 6. Observe Live Behavior

For a fresh Live attachment, set:

```text
OperatingMode = FXNEWS_MODE_LIVE
```

Use a demo or other non-production terminal and compare Live behavior with the historical expectations:

- confirm execution conditions are normal;
- inspect active-row reasons and tooltips;
- watch correlation groups and leader selection;
- verify that high score buckets are selective rather than frequent;
- check behavior across sessions and changing volatility;
- keep alerts disabled until duplicate suppression and signal frequency are understood.

Re-run the comparison after changing broker, account type, symbol basket, scan timeframes, or materially important scoring inputs.
