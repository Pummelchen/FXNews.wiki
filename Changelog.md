# Changelog

This page records versioned source revisions. A changelog entry is not, by itself, evidence of a production release; use the [Release Checklist](Release-Checklist) for the required validation and publication evidence.

## 1.2 — 2026-08-13

- Bumped the source and MQL5 module metadata to version 1.2 (`#property version "1.200"`).
- No indicator behavior or default values changed in this revision.

## 1.1 — 2026-08-13

- Added explicit source and MQL5 module version metadata: `// FXNews version 1.1` and `#property version "1.100"`.
- Hardened confirmation, alert grouping and rate limiting, calendar pre-news handling, historical outcome accounting, and input/resource bounds.
- Made Autotune advisory-only, removed obsolete state and unused fields, and synchronized the README and Wiki with the current behavior.
