# Release Checklist

FXNews has no automated packaging or deployment pipeline. Use this checklist for every production revision and record the evidence with the release or commit notes.

## Source and Documentation

- Confirm the intended commit and review the complete diff.
- Confirm the first-line source version comment and `#property version` agree with the current [Changelog](Changelog) entry.
- Confirm `#property strict`, chart-window indicator behavior, and zero-plot behavior remain intentional.
- Confirm no trade, account, file-persistence, `WebRequest`, socket, database, external-feed, or DLL capability was introduced without explicit approval.
- Confirm every input, default, and enforced bound is current in [Configuration](Configuration).
- Confirm no user-facing string contains a placeholder or filler token, and that no tag or reason wording can assert a component that was not evaluated.
- Confirm README and wiki links resolve and terminology is consistent.
- Confirm generated `*.ex5`, logs, tester data, profiles, caches, and temporary files are not staged.

## Compile

- Place `FXNews.mq5` in `MQL5/Indicators/FXNews/`.
- Compile in MetaEditor, or run `./tools/build-macos.sh` and confirm it exits zero.
- Record the MetaTrader 5 and MetaEditor build numbers.
- Record the compiler result and review every warning.
- Do not release when compilation has errors or unexplained warnings.
- Run `OperatingMode = FXNEWS_MODE_SELFTEST` and confirm it reports zero failures.
- Run the dead-code census in [Testing and Validation](Testing-and-Validation). A clean compile does not cover it: the MQL5 compiler warns only about variables that are never touched at all.

## Controlled Runtime Validation

- Attach the indicator in a demo or other non-production terminal with default inputs.
- Record the broker, account type, server timezone, and symbol naming convention.
- Confirm symbol selection, required history, activity status, diagnostics, dashboard rows, tooltips, row limits, and cleanup on removal.
- Confirm no trade operation or unexpected file output occurs.
- Validate sound and push channels only when alert behavior changed.
- Test calendar-disabled behavior and, when applicable, calendar-enabled behavior.
- Observe scan duration with the intended production symbol/timeframe basket.

## Historical Checks

- Run Validation with adequate M1 history and record loaded symbols, profiles, signals, bars, score buckets, average R, target-first/stop-first rates, profit-factor proxy, and score edge.
- Run Autotune when scoring or candidate-selection behavior changed.
- Record any recommended effective settings and manually enter them before a reinitialized validation run.
- Treat shorter nested lookbacks as robustness checks, not true out-of-sample tests.
- Confirm conclusions account for the historical model's documented differences from Live scoring.

## GitHub Publication

- Confirm the source repository and wiki working trees contain only intended changes.
- Commit the source repository and wiki separately with clear messages.
- Push both repositories.
- Fetch both remotes and verify zero ahead/behind divergence.
- Confirm public README and wiki pages show the intended revision.
- Record the source commit, wiki commit, validation environment, and unresolved limitations.
