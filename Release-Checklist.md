# Release Checklist

FXNews has no automated packaging or deployment pipeline. Use this checklist for every production revision and record the evidence with the release or commit notes.

## Source and Documentation

- Confirm the intended commit and review the complete diff.
- Confirm the first-line source version comment and `#property version` agree with the current [Changelog](Changelog) entry, `README.md` and the wiki `Home` page.
- Confirm `#property strict`, chart-window indicator behavior, and zero-plot behavior remain intentional.
- Confirm no trade, account, file-persistence, `WebRequest`, socket, database, external-feed, or DLL capability was introduced without explicit approval.
- Confirm every input, default, and enforced bound is current in [Configuration](Configuration).
- Confirm no user-facing string contains a placeholder or filler token (the census checks the source), and that no tag or reason wording can assert a component that was not evaluated.
- Confirm README and wiki links resolve and terminology is consistent.
- Confirm generated `*.ex5`, logs, tester data, profiles, caches, and temporary files are not staged.
- Update the [Project Tracker](Project-Tracker): close the tasks the revision completes and log anything found but deferred.

## Gates

- Run `./tools/build-macos.sh` from the repository path (MetaEditor cannot compile a path containing a space, so never from `MQL5/Indicators/`) and confirm it exits zero. Record the MetaTrader 5 and MetaEditor build numbers.
- Run `tools/census.py` and confirm zero open findings.
- Run `./tools/selftest-macos.sh` and confirm every assertion passes.
- Run `./tools/selftest-macos.sh --validation` and `--autotune` and confirm both reports complete.
- Install with `./tools/build-macos.sh --install` (or copy `FXNews.ex5` into `MQL5/Indicators/FXNews/`) and confirm the deployment clone under that folder is at the released commit. A stale `.ex5` next to a current `.mq5` is a trap: MT5 loads the binary.

## Controlled Runtime Validation

- Attach the indicator in a demo or other non-production terminal with default inputs.
- Record the broker, account type, server timezone, and symbol naming convention.
- Confirm symbol selection, required history, activity status, diagnostics, the recent-signal list, detailed rows, tooltips, row limits, and cleanup on removal.
- Confirm no trade operation or unexpected file output occurs.
- Validate sound and push channels only when alert behavior changed.
- Test calendar-disabled behavior and, when applicable, calendar-enabled behavior.
- Observe scan duration with the intended production symbol/timeframe basket.

## Historical Checks

- Run Validation over the intended basket with adequate M1 history and record loaded span, coverage, spread source mix, signals, score buckets, average R, target-first/stop-first rates, profit-factor proxy, and score edge.
- Run Autotune when scoring or candidate-selection behavior changed.
- Record any recommended settings and manually enter them before a reinitialized validation run.
- Treat shorter nested lookbacks as robustness checks, not true out-of-sample tests.
- State conclusions in terms of what the historical model measures (see [Validation and Autotune](Validation-and-Autotune)).

## GitHub Publication

- Confirm the source repository and wiki working trees contain only intended changes.
- Commit the source repository and wiki separately with clear messages.
- Push both repositories.
- Fetch both remotes and verify zero ahead/behind divergence.
- Confirm public README and wiki pages show the intended revision.
- Record the source commit, wiki commit, validation environment, and unresolved limitations.
