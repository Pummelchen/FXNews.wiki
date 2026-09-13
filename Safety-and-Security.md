# Safety and Security

FXNews is a chart-only indicator for manual market monitoring. It has no application authentication layer because it is not a web or server application; access is controlled by the local MetaTrader terminal and account environment.

## Product Boundaries

- No order placement, trade execution, position management, or account operations.
- No file, CSV, calibration, or settings persistence.
- No `WebRequest`, external feed, socket, or database access.
- No DLL imports.
- No credentials, account identifiers, broker passwords, tokens, or API keys in source or documentation.
- Scores are scanner rankings, not probabilities, recommendations, or guarantees.

These boundaries require explicit product and human review before they are changed.

## Sensitive Capabilities

Sound alerts and terminal push notifications are optional and disabled by default. Push text leaves the chart context through MetaTrader's notification service, so it should remain concise and contain no sensitive account data.

Economic-calendar context uses MT5's built-in calendar APIs when enabled. Availability depends on the terminal and broker environment; no external news service is contacted.

Validation, Autotune, and optional diagnostics write to the MT5 Journal. They do not create report or settings files.

Selecting a configured symbol adds it to the terminal's Market Watch; FXNews never removes symbols from it.

## Review Triggers

Require deliberate human review for changes that:

- add trading, account, network, DLL, file, or persistence capabilities;
- enable notifications by default or materially increase alert frequency;
- alter score language toward financial advice or promised outcomes;
- materially change historical objective selection or Autotune recommendation behavior;
- move scanning away from the timer path;
- introduce credentials or external services.

## Safe Validation

Compile before runtime testing. Use a demo or non-production account, leave alerts disabled unless they are under test, inspect the Journal for unexpected output, and verify that generated MetaTrader artifacts and sensitive values are not staged in Git.
