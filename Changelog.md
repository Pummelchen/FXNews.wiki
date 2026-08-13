# Changelog

This page records versioned source revisions. A changelog entry is not, by itself, evidence of a production release; use the [Release Checklist](Release-Checklist) for the required validation and publication evidence.

## 2.3 — 2026-08-13

- Bumped the source and MQL5 module metadata to version 2.3 (`#property version "2.300"`).
- No indicator behavior, scoring, default value or enforced bound changed in this revision.
  The ten-row recent-signal list and its thirty-second minimum dwell are carried by 2.2.

## 2.2 — 2026-08-13

- Bumped the source and MQL5 module metadata to version 2.2 (`#property version "2.200"`).
- The recent-signal list holds **10 entries**, up from 5. It fits the existing row budget, so
  no other setting needs changing.
- **Each row now stays on the chart for at least 30 seconds.** A row survives its score
  decaying back below the `75%` list threshold until that minimum has elapsed.

Rows were disappearing within seconds of appearing. An active signal is re-scored every scan,
and the history entry was removed the moment its score dipped under the threshold — so an
89% breakout that faded to 70% vanished immediately, before it could be read. While a row is
being held its stored score stays at the last displayable value, so the list never shows a
sub-threshold number.

Eviction respects the minimum too. When the buffer is full the oldest slot that has already
met its dwell is dropped, rather than always dropping the tail, so a burst of new signals
cannot sweep a fresh row off the chart. If every slot is still inside its dwell the tail goes
anyway — capacity is a hard bound, and a burst of ten or more distinct signals inside 30
seconds will still displace the earliest of them.

## 2.1 — 2026-08-13

- Bumped the source and MQL5 module metadata to version 2.1 (`#property version "2.100"`).
- **New input `ShowActiveSignalRows`, default `false`.** The dashboard now shows only the
  timestamped recent-signal list. Set it `true` to restore the detailed live rows.

```text
FXNews - LIVE | 13:16:57
2026-08-13 13:16:43 - GBPCAD  M5   UP    89%
2026-08-13 13:16:45 - GBPCAD  M15  UP    79%
```

This was implemented as an input rather than by removing the active-row path, so
`ShowOnlyGroupLeaders`, `ShowBlockedSignalsDebug` and the functions behind them remain
reachable and documented instead of becoming dead code.

**The effective display threshold changes with this default.** Active rows used
`MinDisplayConfidence` (60 by default). The recent-signal list only accepts entries scoring
**75 or more**, so a signal between the two no longer appears anywhere on the chart. The
list also refreshes at most every 10 seconds, holds at most five entries, and is not filtered
by correlation group — one event across three timeframes occupies three of the five slots.

## 2.0 — 2026-08-13

- Bumped the source and MQL5 module metadata to version 2.0 (`#property version "2.000"`).
- Added `CLAUDE.md` recording the build gate, what a clean MQL5 compile does and does not
  prove, the locations a version bump touches, the product boundaries, and the
  exclude-don't-impute rule for unmeasured scoring components.
- No indicator behavior, scoring, default value or enforced bound changed since 1.8.

2.0 marks the end of the production-readiness audit that ran from 1.4 to 1.8. What it
covers, in one place:

| Area | Was | Now |
| --- | --- | --- |
| Interface honesty | `FLOW+` and "currency basket confirms" shown when no basket was read; "no high-impact news nearby" asserted with the calendar disabled by default; five hardcoded `RAW` placeholders including one in every push notification | Every claim gated on an explicit availability flag; no placeholder literals |
| Degenerate input | `RobustZ` returned ±4.0 on zero dispersion, saturating the ramps that read a high z as evidence | Returns 0.0; the component contributes nothing |
| Alerts | Rate-limited alerts discarded, and `strong_alert_handled` set on deliveries that never happened | Pending state cleared only on an actual send |
| Basket strength | Normalised by whichever timeframe was listed first in `TimeframesToScan` | Normalised by a genuine per-symbol M1 ATR |
| Input ramps | `SmoothStep` silently inverted when its edges were reversed | Edges oriented; the three inputs that could reach that state are range-checked |
| Unmeasured components | Imputed with neutral constants that dragged every score toward them | Excluded from the blend and its normaliser |
| Scan cost | O(n²) symbol matching, statistics recomputed 8× per profile, dashboard rows formatted twice | Interned keys, cached per-scan statistics, partial sort over visible rows only |
| Autotune | Reloaded all M1 history nine times; could recommend settings on an insufficient sample | One load for all nine candidates; refuses to recommend below `AutotuneMinSignals` |
| Dead code | `speed_60s_z`, `status_message`, `group_member_count`, `BLOCK_FAKEOUT`, `speed60` — all written and never read | Removed or surfaced |
| Regression checks | None | `FXNEWS_MODE_SELFTEST`, 74 assertions, plus a documented dead-code census |

Two limitations are recorded rather than resolved, and both predate the audit:

- Validation and Autotune run a bar-based scorer that does not reproduce the Live pipeline,
  so they cannot verify the Live scorer directly. See
  [Validation and Autotune](Validation-and-Autotune).
- `MinImpulseZForSignal` was rescaled from simulated data, not broker history. Deriving it
  properly still needs a VALIDATION run.

Nothing in this release establishes that the score is predictive. It is an event-quality
ranking; whether higher buckets outperform lower ones on a given broker's data is an open
empirical question that VALIDATION is the tool for.

## 1.8 — 2026-08-13

- Bumped the source and MQL5 module metadata to version 1.8 (`#property version "1.800"`).
- **Added a self-test operating mode.** `OperatingMode = FXNEWS_MODE_SELFTEST` runs 74
  assertions over the pure helpers and prints a pass/fail report to the Journal. It needs no
  market data, no symbols and no history, so it runs with the market closed.
- **`MinImpulseZForSignal` default 1.25 → 1.40.** Scale correction, not a retune.
- **`BaselineLookbackSamples` default 500 → 1800.** The horizon is set in samples but
  experienced as a duration; 500 was only ~17 minutes at the default 2s scan.
- The diagnostics line now reports the effective baseline horizon in minutes.

### Why the self-test exists

The MQL5 compiler warns only about variables that are never touched at all. An
initialised-but-unread local, a dead struct copy, a reversed score ramp, a z-score that
saturates on degenerate input and an imputed neutral constant all compile with zero warnings.
Three defects of exactly that kind shipped before 1.4. Each is now asserted directly:
`SmoothStep` must stay monotone when its edges are reversed, `RobustZ` must return zero on
zero dispersion, and `median(-x)` must equal `-median(x)` — the identity the cached speed
baseline depends on.

### Why the two defaults moved

1.4 recentred the speed baseline on a signed distribution. That changed the scale
`MinImpulseZForSignal` is measured on, which silently loosened it: simulation across quiet,
normal, trending and volatile regimes puts the equivalent of the old `1.25` at about `1.40`
on the current scale. The new default restores the previous selectivity. It is a scale
correction and still wants deriving from a VALIDATION run on real broker history.

The baseline horizon is `BaselineLookbackSamples * ScanIntervalSeconds` in seconds, because
at most one sample accrues per scan. At the old default that was ~17 minutes, which is a
recent-activity baseline rather than a session one. Raising it to 1800 gives about an hour at
a 2s scan. There is still no persistence, by design, so baselines restart with the terminal.

## 1.7 — 2026-08-13

- Bumped the source and MQL5 module metadata to version 1.7 (`#property version "1.700"`).
- Components that could not be measured are now excluded from the score instead of being
  imputed with a neutral constant. The composite already did this correctly for the
  calendar; currency flow, basket agreement, tick rate and continuation did not.

Specifically: the flow weight drops to zero when `UseCurrencyStrength` is off or the basket
produced no reading; the basket-agreement term leaves the flow blend when no peer pairs were
available; the tick-rate term leaves the impulse blend when `UseTickRateScoring` is off; and
the continuation term leaves it when snapshot history is insufficient. Each blend is
renormalised over whatever was actually measured. An unmeasurable basket disagreement no
longer contributes to the conflict penalty.

Three consumers still treated the neutral placeholder as a measurement and were corrected in
the same revision: the reason summary could print `positive=flow=0.62` for a basket that was
never read, the row tooltip printed `FLOW 0.62` in the same situation and now prints
`FLOW n/a`, and the neutral constants themselves were removed once no reader remained.

The practical effect is small, because the existing cap ladder was already absorbing most of
the distortion. With the basket unavailable, mid-quality candidates score 0 to 3 points
higher, weak candidates up to 5 points lower, and strong candidates are unchanged because
`flow_absent_cap` at 84 binds either way. Scores are identical whenever the basket is
available. This is a model-consistency fix, not a retune.

## 1.6 — 2026-08-13

- Bumped the source and MQL5 module metadata to version 1.6 (`#property version "1.600"`).
- The activity status line no longer shows the scan counters permanently. It now shows the
  operating mode and a clock, and adds `| N unavailable` only when profiles failed to refresh
  in the latest scan.
- No scoring, signal-lifecycle, default value or enforced bound changed in this revision.

The counters were not removed, only taken off a line the user cannot dismiss. The full
diagnostics string still reaches the operator through the status-row tooltip, the optional
diagnostics row (`ShowDiagnosticsPanel`), and the Journal (`PrintDiagnosticsEveryMinute`).
The failure count remains on the line itself so that an unresolved symbol cannot go
unnoticed, which would have undone the profile-status reporting added in 1.4.

## 1.5 — 2026-08-13

- Bumped the source and MQL5 module metadata to version 1.5 (`#property version "1.500"`).
- No indicator behavior, scoring, default value or enforced bound changed in this revision.
- Tooling only: `tools/build-macos.sh` now fails with a clear message when the source
  path contains a space. MetaEditor's `/compile:` switch silently does nothing in that
  case, which rules out compiling in place under `MQL5/Indicators/`. Compile from a
  space-free checkout and copy the `.ex5` across, or use the MetaEditor GUI.

## 1.4 — 2026-08-13

Correctness and performance hardening from a full production-readiness audit. Every
finding below was reproduced by source review and the result compiles at 0 errors,
0 warnings.

### Fixed — incorrect statements in the interface

- The dashboard tag `FLOW+` and the reason text "currency basket confirms" were
  driven by a `>= 0.62` test against a `0.62` sentinel that means *no basket
  reading*. With `UseCurrencyStrength=false`, or whenever the basket had no samples
  for a pair's currencies, every signal claimed confirmation that was never
  computed. `CurrencyFlowQuality` now carries an explicit `available` flag and both
  the tag and the reason text are gated on it. A new `FLOW?` tag marks the
  not-evaluated case.
- The reason text asserted "no high-impact news nearby" whenever the calendar state
  was `NEWS_NONE` — including when `UseEconomicCalendarContext` was `false`, which
  is the default. The disabled state is now a distinct `NEWS_OFF` tag and the claim
  is gated on the calendar actually having been read.
- Removed five hardcoded `"RAW"` placeholder literals: an unconditional tag on
  every dashboard row, a fixed slot in both dashboard row formatters, the trailing
  token in every push notification, and the "raw chart-only score" filler in every
  reason string. Push notifications now end with the real tag list. The unused
  `CompositeSignalScore` copy built to populate the alert slot was removed with it.
- Degenerate dispersion produced maximum confidence. `RobustZ()` returned ±4.0 when
  the median absolute deviation collapsed, which saturates the tick-rate and
  tick-volume ramps at 1.00 — so thin, stalled or illiquid data scored highest. It
  now returns 0.0 and the component contributes nothing.
- Rate-limited alerts were discarded rather than deferred. `DispatchPendingAlerts()`
  cleared pending state unconditionally, so an alert blocked by the per-profile
  interval, the global cap, or group leadership was lost permanently, and
  `strong_alert_handled` was set on a delivery that never happened — preventing that
  signal from ever raising a strong alert again. Pending state is now cleared only
  on an actual send or when the signal ends.
- Basket currency strength normalised wall-clock moves by the ATR of whichever
  timeframe happened to be listed first in `TimeframesToScan`. With a non-M1 first
  entry every pair strength collapsed toward zero and flow scoring silently fell
  back to neutral. Strength now uses a genuine per-symbol M1 ATR, and the
  misleading `*_m1` profile fields were renamed to `*_trigger`.
- `SmoothStep()` silently inverted when `edge0 > edge1`, scoring 1.00 for adverse
  moves and 0.00 for favourable ones. It now orients its edges, and the three
  inputs that could reach that state are range-checked (see Enforced Input Bounds).
- Merged calendar proximity treated any non-positive value as absent, discarding
  every already-released event and selecting the furthest past event when both
  currencies had one. It now compares absolute distance and uses the per-currency
  relevance flags.
- Session baseline readiness was written twice from pre- and post-update sample
  counts, so on the crossing sample the flag went true while the z-scores still
  held the previous scan's values; a new session bucket also inherited the previous
  bucket's scores. Readiness is now assigned once and the z-scores are zeroed when
  the baseline is not ready.
- Blocked-signal debug rows could only ever show the UP direction, because both
  composites carry `raw_score` 0 while blocked and the selection compared them.
  Selection is now by which direction was actually rejected.
- Speed z-scores compared a signed measurement against an unsigned baseline in both
  the live and historical scorers, so the score was never centred. Both baselines
  are now signed.

### Fixed — dead code

- `ImpulseQuality.speed_60s_z` was assigned from a full robust-Z computation twice
  per profile per scan and never read; `speed60` in the historical scorer was the
  same computation, per bar per direction per profile per candidate. Both removed;
  both models now use the 5/10/30 second triple that was always the live behaviour.
- `SymbolProfile.status_message` carried seven distinct failure descriptions —
  `SymbolSelect` errors, fallback resolution failures, duplicate profiles, invalid
  point/digits, `SymbolInfoTick` errors, invalid quotes — and was never read, so a
  broker symbol mismatch or a dead feed only moved the aggregate `bad=` counter.
  Each distinct message is now printed once per change and the first unresolved
  profile appears in the status-row tooltip.
- `SymbolProfile.group_member_count` was computed by a dedicated pass over all
  profiles and discarded. It is now shown on the row as `LEAD:EUR+(4)`.
- `BLOCK_FAKEOUT` was declared with a display string but never assigned by any code
  path. Removed.
- The diagnostics line reported `objects=40`, the compile-time ceiling, rather than
  the live object count. It now reports `objects=<live>/<max>`.

### Changed — performance

- Symbol identity is interned once and first-profile-per-symbol is precomputed,
  removing roughly 30 million string-uppercase allocations per scan at the default
  252-profile basket. The cache rebuilds only when a broker symbol is substituted.
- Snapshot rate statistics are computed once per profile per scan instead of eight
  times, using the exact identity that `median(d·r) = d·median(r)` with MAD
  invariant under the sign flip.
- Median spread and robust spread z now share one sort instead of each allocating
  and sorting their own copy of the same ring.
- All hot-path statistics use preallocated scratch buffers.
- Dashboard rows are ranked with a partial selection sort limited to the rows that
  will actually be drawn, and formatted once instead of twice.
- `CompositeSignalScore` copies were removed from the alert-grouping and dashboard
  loops in favour of const references.
- Autotune evaluates the baseline and all eight candidates against a single load of
  each symbol's M1 history instead of reloading it nine times, and prints per-symbol
  progress so a long run is observably alive.
- Historical outcome evaluation stops scanning once the horizon result is decided.

### Changed — configuration

- `MAX_PROFILES` raised from `256` to `288`, so the largest configuration the inputs
  can express (32 symbols × 9 timeframes) can no longer be rejected at startup. The
  default basket is 252 profiles.
- New inputs `TickRateBaselinePerSec` (`0.18`) and `TickVolumeRatioScale` (`0.35`)
  expose calibration constants that were previously hardcoded, with a source comment
  conceding that FX tick feeds differ by broker.
- `CopyTicks` requests are bounded by an explicit cap rather than asking for every
  tick in the window.
- Session, rollover and calendar context now share one clock. Calendar refresh
  previously used `TimeTradeServer()` while session classification used
  `TimeCurrent()`, so a signal could be scored in one session and its calendar
  context resolved against another.

### Added

- `tools/build-macos.sh`: a gated MetaEditor compile wrapper for the MetaQuotes
  Wine bundle on macOS. Exits non-zero on any error **or** warning.

### Migration notes

- **A customised preset may now fail to load.** `MinBasketAgreementForHighScore`
  must be above `0.45`, `MinDirectionalEdgeForHighScore` above `0`, `M5RejectAtr`
  below `0.35` and `M15RejectAtr` below `0.30`. Values outside these ranges were
  previously accepted and silently inverted the corresponding score ramp. All stock
  defaults pass.
- **`MinImpulseZForSignal` should be re-validated.** The speed baseline is now
  centred, so z-scores read higher for the same market and the `1.25` default was
  derived against the previous uncentred distribution. Run Validation before and
  after on the same history and compare signal counts and score buckets.
- **Expect fewer high scores on thin data.** This is the degenerate-dispersion fix
  landing, not a regression.
- **Dashboard row format changed.** The `RAW` column is gone and group tags carry a
  member count. Check column fit at your usual chart width.

## 1.3 — 2026-08-13

- Changed the default `ScanIntervalSeconds` from `1` to `2` to reduce recurrent live-scan load for the default 28-symbol, 9-timeframe configuration.
- Bumped the source and MQL5 module metadata to version 1.3 (`#property version "1.300"`).

## 1.2 — 2026-08-13

- Bumped the source and MQL5 module metadata to version 1.2 (`#property version "1.200"`).
- No indicator behavior or default values changed in this revision.

## 1.1 — 2026-08-13

- Added explicit source and MQL5 module version metadata: `// FXNews version 1.1` and `#property version "1.100"`.
- Hardened confirmation, alert grouping and rate limiting, calendar pre-news handling, historical outcome accounting, and input/resource bounds.
- Made Autotune advisory-only, removed obsolete state and unused fields, and synchronized the README and Wiki with the current behavior.
