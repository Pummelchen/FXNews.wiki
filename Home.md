# FXNews Wiki

FXNews is a chart-only MetaTrader 5 custom indicator that scans a basket of FX symbols/timeframes and displays fresh breakout signals on the chart. It is designed for manual traders who want fast awareness across many pairs without opening 50 charts.

## Core Guarantees

- No auto-trading.
- No order placement, position management, or trade execution logic.
- No file logging, CSV writing, or calibration-file reading.
- No external news feed.
- No `WebRequest`.
- No DLLs.
- Chart messages plus MT5 Journal reports for Validation and Autotune only.

## Main Pages

- [QuickStart: Autolearning Before Live Use](QuickStart-Autolearning)
- [Installation](Installation)
- [Configuration](Configuration)
- [Signal Logic](Signal-Logic)
- [Operations and Troubleshooting](Operations-and-Troubleshooting)
- [Architecture](Architecture)
- [Development Guide](Development-Guide)
- [Testing and Validation](Testing-and-Validation)
- [Safety and Security](Safety-and-Security)
- [Known Limitations](Known-Limitations)

## Project Structure

The product is intentionally compact. `FXNews.mq5` contains the complete indicator implementation, while `.gitignore` prevents MetaTrader build and runtime artifacts from entering source control. There is no package manager, database, container setup, automated test harness, or CI workflow in the repository.

The source code is the authority when this wiki and the implementation disagree. User-visible behavior, settings, safety boundaries, and validation procedures should be updated here whenever the indicator changes.
