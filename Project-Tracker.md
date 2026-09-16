# Project Tracker

**Open items only.** Closed work is deliberately not listed here — an archive of finished tasks is not
a tracker. The authoritative full record, every task with its commit and its evidence, lives in the
repository at `AUDIT/ledger.md` and `AUDIT/ledger.json`, and the ledger wins on any conflict.

Last updated: 2026-09-16 (source version 3.3, released as `v3.300`).

## Open

| id | severity | area | Item | Why it is still open |
| --- | --- | --- | --- | --- |
| T-04 | S2 | process | `RELEASE.md` Part 2 says "No releases yet" | False since `v3.300`, and **only the repository owner can fix it.** `RELEASE.md` is a generated copy: its text comes from `docs/release-rules.md` in the `TinyTitan` repository, which holds Part 1 once and every project's Part 2 side by side. Agents working in FXNews must not modify another repository, and editing the deployed copy here instead would leave the two disagreeing with nothing left to reconcile them. The correction needed: in TinyTitan's FXNews Part 2, the heading becomes `## FXNews — MQL5, source and compiled artifact, 1 release` to match every sibling section, and the closing `No releases yet` bullet records tag `v3.300`, source commit `361d873` and the three attached assets. Then bring this repository's `RELEASE.md` into step by hand — the deployment is manual, since the tool that used to do it was removed for writing to every repository unconditionally. |

## Recently closed

Kept only long enough to orient a reader. The evidence is in the repository, not here.

| id | Item | Resolution |
| --- | --- | --- |
| T-03 | `AGENTS.md` claimed "There are no GitHub releases and no tags" | Corrected. The orientation paragraph now points at the [`v3.300`](https://github.com/Pummelchen/FXNews/releases/tag/v3.300) release and at `RELEASE.md`. |
| T-02 | MetaEditor build number not recorded | Recorded: **build 6198**. `terminal64.exe` and `MetaEditor64.exe` both carry file version `5.0.0.6198` in the PE version resource, corroborated by 57 occurrences of `6198` in the terminal's own journal. Neither `strings` nor the MetaEditor compile log exposes it, which is why it had gone unrecorded. This also corrected the wiki's unattested "build 6193". |
| T-05 | Supported build range undeclared | Closed as not a defect. The range is a statement about what has been exercised, and that statement is on [Known Limitations](Known-Limitations): build 6198 only. |
| T-01 | Interactive runtime validation at a demo terminal | Removed as not a tracked item. Runtime behaviour is observed by using the product; the automated self-test covers the engine, and the checks no automated gate can make are named in the release notes for the release they affect. |

## How this page works

- One row per open item, and a row leaves the page when the item closes — the closure and its evidence
  go to `AUDIT/ledger.json` in the repository, which is the record of what was done and how it was
  verified.
- Severity follows the repository convention: **S0** blocks a release, **S1** is a defect with user
  impact, **S2** is a real gap that a release can ship without, **S3** is cosmetic or documentary.
- Limitations that are *accepted properties* of the product rather than open work belong on
  [Known Limitations](Known-Limitations), not here. A limitation becomes an item on this page only when
  someone intends to change it.
- **Work happens in one repository.** A correction that belongs in another repository — including the
  `TinyTitan` master behind `RELEASE.md` — is listed here with the exact change for the owner to apply.
  It is not applied from here, and `AGENTS.md` says so for every agent harness.
