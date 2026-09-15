# FXNews Wiki

FXNews is a chart-only MetaTrader 5 custom indicator for discretionary FX market monitoring. From one attached chart, it scans a configurable basket of currency pairs and timeframes and ranks fresh breakout and impulse events for manual review.

## Product Boundaries

- No order placement, position management, or trade execution.
- No file logging, CSV output, calibration files, or settings persistence.
- No external feeds, `WebRequest`, sockets, databases, or DLL imports.
- Optional sound and terminal push notifications are disabled by default.
- Scores are event-quality rankings, not probabilities, recommendations, or guarantees.

FXNews writes chart labels during Live operation. Validation and Autotune write detailed reports to the MT5 Journal. Optional live diagnostics and score-debug settings can also write Journal entries.

## Current Version

The current source version is **3.1** (`#property version "3.100"`). See [Changelog](Changelog) for versioned changes.

## Main Pages

- [Installation](Installation)
- [Validation and Autotune](Validation-and-Autotune)
- [Configuration](Configuration)
- [Signal Logic](Signal-Logic)
- [Operations and Troubleshooting](Operations-and-Troubleshooting)
- [Architecture](Architecture)
- [Development Guide](Development-Guide)
- [Testing and Validation](Testing-and-Validation)
- [Safety and Security](Safety-and-Security)
- [Release Checklist](Release-Checklist)
- [Known Limitations](Known-Limitations)
- [Changelog](Changelog)
- [Project Tracker](Project-Tracker) - open tasks and known bugs

## Project Structure

The product is intentionally compact. `FXNews.mq5` contains the complete indicator implementation; `tools/` holds the shared Wine/MetaTrader environment, the macOS build script, the dead-code census, the cross-file contract check and the headless test harness; `.gitignore` prevents MetaTrader build and runtime artifacts from entering source control. There is no package manager, database or container setup. A `gates` CI workflow enforces the Linux-runnable checks — the census, the contract check, the linters and a full-history secret scan — while the two MetaTrader gates stay manual because they need Wine and a terminal with broker history.

The source code is the authority when this wiki and the implementation disagree. User-visible behavior, settings, safety boundaries, and validation procedures should be updated here whenever the indicator changes.
