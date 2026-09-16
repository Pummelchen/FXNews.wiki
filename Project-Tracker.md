# Project Tracker

**Open items only.** Closed work is deliberately not listed here — an archive of finished tasks is not
a tracker. The authoritative full record, every task with its commit and its evidence, lives in the
repository at `AUDIT/ledger.md` and `AUDIT/ledger.json`, and the ledger wins on any conflict.

Last updated: 2026-09-16 (source version 3.3, released as `v3.300`).

## Open

| id | severity | area | Item | Why it is still open |
| --- | --- | --- | --- | --- |
| T-01 | S2 | verification | Interactive runtime validation at a demo terminal | The audit verified the engine headlessly and never attached the indicator to a live chart for observation. Symbol selection, activity status, the diagnostics panel, the recent-signal list, detailed rows, tooltips, row limits, cleanup on removal, alert delivery and calendar-disabled/enabled behaviour are all unverified in the running product. Correlation grouping, alert dispatch and dashboard rendering have no automated coverage either. Needs a human at a terminal with default inputs. |
| T-02 | S3 | environment | MetaEditor build number is not recorded | The release checklist requires recording the MetaTrader 5 and MetaEditor builds. The MT5 application is `5.0.4501`, but MetaEditor's build cannot be read from this host — it carries no version resource that `strings` finds and the MQL5 logs record none. Needs a host where MetaEditor reports its build, or a documented reason to treat the bundle version as sufficient. |
| T-03 | S3 | docs | `AGENTS.md` says "There are no GitHub releases and no tags" | False since 3.3 was released as `v3.300` on 2026-09-16. The sentence is in the orientation paragraph and now contradicts the repository's own state. |
| T-04 | S2 | process | `RELEASE.md` Part 2 says "No releases yet" | False since `v3.300`. `RELEASE.md` is a **generated copy** — Part 1 and each repository's Part 2 are deployed from `docs/release-rules.md` in the `TinyTitan` repository, and hand-editing the copy here is explicitly forbidden because the next sync overwrites it. The correction belongs in the master. |
| T-05 | S3 | verification | Supported MetaTrader 5 / MetaEditor build range is undeclared | Only one terminal build has ever been exercised (`5.0.4501`). Users on other builds have no statement of what is known to work. |

## Recently closed, for context

Kept only long enough to orient a reader — the evidence is in the repository ledger, not here.

- **3.3** — the chart symbol was silently dropped from every historical run (F-054): MetaTrader builds
  the M1 series for the chart symbol only when the chart itself is on M1. Fixed with an M1 chart in
  the gate, `FXNEWS_CHART_SYMBOL`, a pre-run warning and an accurate skip message.
- **3.3** — per-bucket hit and stop rates and a break-even comparison in the historical report.
- **3.3** — the terminal `MaxBars` setting was silently truncating every historical window to 48.8
  days whatever was requested (F-058). A setting, not code: Options → Charts → *max bars in chart*.

## How this page works

- One row per open item, and a row leaves the page when the item closes — the closure and its evidence
  go to `AUDIT/ledger.json` in the repository, which is the record of what was done and how it was
  verified.
- Severity follows the repository convention: **S0** blocks a release, **S1** is a defect with user
  impact, **S2** is a real gap that a release can ship without, **S3** is cosmetic or documentary.
- Limitations that are *accepted properties* of the product rather than open work are listed on
  [Known Limitations](Known-Limitations), not here. A limitation becomes an item on this page only
  when someone intends to change it.
