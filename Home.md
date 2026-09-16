# FXNews Wiki

FXNews is a chart-only MetaTrader 5 indicator for discretionary FX monitoring. From **one** attached
chart it scans a configurable basket of pairs and timeframes and ranks fresh breakout and impulse
events so you can decide where to look. It is a scanner and a filter, not a signal service: it places
no orders and gives no entries, exits, sizes or stops.

## Start here

1. **[Install](Installation)** the indicator and attach it to one chart of a **demo** terminal.
2. **Leave the defaults** for the first session and watch the recent-signal list. Sound and push alerts
   are off by default; keep them off until the list behaves the way you expect.
3. **Read [Signal Logic](Signal-Logic)** to know what a row means, what the tags assert, and what the
   percentage is — and is not.
4. **[Validate](Validation-and-Autotune)** on your own broker, basket and timeframes before you rely on
   Live output. The validator measures the score against forward returns on your data rather than
   asking you to take ours on trust.
5. Tune behaviour in **[Configuration](Configuration)**, and use
   **[Operations and Troubleshooting](Operations-and-Troubleshooting)** when something looks wrong.

## How to use it well

- **Treat the percentage as "worth a look", never "take this".** It is an event-quality ranking, not a
  probability and not an entry instruction. The tool's own documentation says so, and the measurements
  agree — see below.
- **Let it narrow the field, not make the decision.** The value is turning a basket you cannot watch
  into two or three rows you can. Entries, exits, sizing and risk stay yours.
- **Know your confirmation mode.** A signal can confirm on a live tick or on bar close depending on
  `ConfirmationMode`; if it can confirm intra-bar it can also flicker. Act on bar-close confirmation
  unless you have decided otherwise on purpose.
- **Never tune the score until your own backtest looks good.** Autotune is advisory and reports only; a
  weight changed to flatter one sample is a defect, not an improvement.

## What it will not do for you

There is no measured forward-return edge in the shipped configuration. Over seven majors and eight
years (20 665 917 M1 bars, 25 074 boundaries, 2 714 signals) the profit-factor proxy was 0.70, average
30-minute R was −0.197, and **no score bucket reached the 41.2% break-even rate** for the default
target geometry. Signals that reached the target and signals that hit the stop averaged essentially the
same score. Those are measurements of one exit geometry, not proof the entries are weak — but they are
also not a reason to expect the score to be profitable on its own. See
[Known Limitations](Known-Limitations), and read the score-edge line in any report you run.

## Current version

Source version **3.3** (`#property version "3.300"`), released as
[`v3.300`](https://github.com/Pummelchen/FXNews/releases/tag/v3.300) with the source and the compiled
`.ex5` attached. See the [Changelog](Changelog) for versioned changes.

## Using FXNews

- [Installation](Installation) — install, first checks, symbol and timeframe baskets
- [Signal Logic](Signal-Logic) — rows, tags, score components, caps, blocks, lifecycle
- [Configuration](Configuration) — every input and its default
- [Validation and Autotune](Validation-and-Autotune) — measure it on your own data
- [Operations and Troubleshooting](Operations-and-Troubleshooting) — symptoms and causes
- [Known Limitations](Known-Limitations) — what it does not do, and what was measured

## Maintainers

- [Architecture](Architecture) — how the single file is laid out
- [Development Guide](Development-Guide) — build, gates and the local toolchain
- [Testing and Validation](Testing-and-Validation) — what the gates do and do not cover
- [Safety and Security](Safety-and-Security) — the product boundaries and why
- [Release Checklist](Release-Checklist) — the release process `RELEASE.md` refers to
- [Project Tracker](Project-Tracker) — **open items only**
- [Changelog](Changelog) — versioned changes

The source code is the authority when this wiki and the implementation disagree. User-visible
behaviour, settings, safety boundaries and validation procedures are updated here whenever the
indicator changes.
