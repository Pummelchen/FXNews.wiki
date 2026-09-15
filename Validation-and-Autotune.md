# Validation and Autotune

Use this workflow before relying on FXNews for Live market monitoring. Validation reports how the composer behaves on locally available broker M1 data. Autotune compares the current parameter baseline with eight fixed candidates and reports the best qualifying recommendation; it does not change the current indicator session.

Neither mode places trades or writes files. Detailed results are written to the MT5 Journal and drawn on the chart (long lines wrap onto several labels), and the instance stays parked in its mode with the report visible until it is re-attached or its inputs change.

## What the Historical Model Measures

Since 3.0 the historical modes score bar history through the **same** composer, breakout structure, impulse blend and regime blend as the live scanner. Only the feature extraction differs:

- Scan-timeframe bars, the ATR and the range box are aggregated from M1 bars by time; a bar with fewer than half its minutes present is rejected and counted, and higher timeframes such as H4 and D1 are scored like any other.
- Execution uses the bar's spread column, else the median of the previous two hours' bars that carry one, else the symbol's current spread; the report prints the mix per boundary. Quote age and tick gap do not exist in bar data and leave the blend.
- The impulse speed windows are 5, 10 and 30 **minutes**, not seconds, each against a baseline of same-length windows, with their own proxy threshold (`minute_impulse_z`, printed as such). They are not comparable with `MinImpulseZForSignal`.
- Hold is one minute of resolution: a bar that closed outside the range counts as held. No re-entry is tracked. Consequently `hold_score` saturates at its maximum and `fakeout_penalty` is always zero in a historical run, so the `weak_hold_cap` (74) and `range_snapback_cap` (64) composite caps **cannot bind** here although both are active on a live scan. Historical scores are therefore penalised less than live scores at the same quality, and every report states this limitation on its own lines.
- The currency basket and the calendar are unavailable, so every historical score carries the same `flow_absent_cap` (84) and `no_calendar_cap` (94) a live instance without those readings gets. Bucket comparisons therefore run over the scores that exist; the 85+ bucket stays empty by construction.
- Outcomes pay the spread: a long enters at the ask and is measured against bid highs and lows, a short enters at the bid and is measured against the ask. A window missing more than half its minutes is counted as unevaluable, not scored as zero.

Treat historical results as comparative evidence about the ranking, not as a replay of live signals and not as a forecast. Follow them with forward observation in a demo or other non-production terminal.

## 1. Prepare History

1. Compile and attach `FXNews` from `MQL5/Indicators/FXNews`.
2. Add the configured symbols to Market Watch and open a chart of each so the terminal downloads its M1 history; a symbol without history in the window is named in the Journal with the error code and skipped.
3. Start with a practical subset of symbols and timeframes before expanding the workload.

Suggested baseline inputs:

```text
HistoricalLookbackDays = 90
HistoricalStepMinutes = 1
HistoricalWarmupBars = 500
HistoricalMaxBoundariesPerProfile = 2000
OutcomeTargetAtr = 0.50
OutcomeStopAtr = 0.35
```

## 2. Run Baseline Validation

Set:

```text
OperatingMode = FXNEWS_MODE_VALIDATION
```

The Journal announces the start; the run is synchronous and the chart updates when it completes. Read the complete report. Review, in order:

- the span actually loaded per symbol (a warning names symbols covering less than half the requested days);
- boundaries evaluated versus available, the sub-sampling stride, boundaries rejected for gaps, and the spread source mix;
- signal count, average score, profit-factor proxy, average R at 5, 15 and 30 minutes;
- target-first and stop-first rates and the score edge between them;
- count and average 30-minute R per score bucket (`<65`, `65-69`, `70-74`, `75-79`, `80-84`).

Do not rely on a configuration when the sample is small or higher buckets fail to show more favourable behaviour than lower ones. A first run on the development broker over two profiles (EURUSD and GBPUSD on M5 and H1, 89 days) produced 224 signals with a stop-first rate near 76% and negative average R at every horizon; that is the kind of answer the validator exists to give, and it is not evidence about any other broker, basket or window.

## 3. Run Autotune

Set:

```text
OperatingMode = FXNEWS_MODE_AUTOTUNE
AutotuneMinSignals = 100
```

Autotune evaluates eight fixed candidate profiles against the current baseline. A candidate varies the range lookback, the breakout buffer, the minimum score, the spread-to-ATR limit, the overextension level and the minute-scale impulse threshold. Every candidate is judged on the same outcome definition (`OutcomeTargetAtr` and `OutcomeStopAtr`), so a candidate can only win on better signals, never on a more forgiving target geometry. Boundary features are computed once and shared by all candidates, so a sweep costs little more than a validation.

It reports a candidate only when it has enough samples and improves the built-in objective (average 30-minute R, target-first rate, stop-first rate, profit-factor proxy, and score edge). Review the Journal rather than the candidate name alone; prefer broad improvement across several metrics.

## 4. Record Effective Settings

When a candidate qualifies, the Journal lists the settings whose meaning is identical in the live scanner:

- `RangeLookbackM1`
- `BreakoutBufferATR`
- `MinBreakoutBufferPips`
- `MinDisplayConfidence`
- `MaxSpreadToAtrRatio`
- `MaxOverextensionAtr`

The candidate's minute-scale impulse threshold is printed separately as a historical-only proxy; `MinImpulseZForSignal` is measured on second-scale windows and must be derived from forward observation.

Autotune cannot change the read-only values in the MT5 input dialog, active runtime settings, or files. Record the recommendation from the Journal, validate it on a separate holdout period, then enter approved values manually in the input dialog or save them through MetaTrader's normal input-set workflow. The instance stays in Autotune mode with its report until you change its inputs.

## 5. Perform Robustness Checks

Changing an input reinitializes the indicator, so first enter the recorded candidate values manually. Then rerun Validation with deliberately varied conditions, such as:

- a shorter recent lookback;
- a different symbol subset;
- fewer or different scan timeframes;
- a different broker or account type when available.

A shorter lookback that ends at the same latest bar is a recent-window robustness check, not a true out-of-sample test. The indicator has no historical end-date or train/test split input; a genuine out-of-sample workflow requires external period control.

## 6. Observe Live Behavior

For a fresh Live attachment, set:

```text
OperatingMode = FXNEWS_MODE_LIVE
```

Use a demo or other non-production terminal and compare Live behavior with the historical expectations:

- confirm execution conditions are normal;
- inspect row reasons and tooltips;
- watch correlation groups and leader selection;
- verify that high score buckets are selective rather than frequent;
- check behavior across sessions and changing volatility;
- keep alerts disabled until duplicate suppression and signal frequency are understood.

Re-run the comparison after changing broker, account type, symbol basket, scan timeframes, or materially important scoring inputs.

## Headless runs on macOS

`./tools/selftest-macos.sh --validation` and `--autotune` run a short pass over EURUSD and GBPUSD on M5 and H1 through the terminal and fail unless the report completes. They exercise the engine end to end; they are not a substitute for a run over your own basket.
