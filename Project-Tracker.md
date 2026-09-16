# Project Tracker

**Open items only.** Closed work is deliberately not listed here — an archive of finished tasks is not
a tracker. The authoritative full record, every task with its commit and its evidence, lives in the
repository at `AUDIT/ledger.md` and `AUDIT/ledger.json`, and the ledger wins on any conflict.

Last updated: 2026-09-16 (source version 3.3, released as `v3.300`).

## Open

_None._

## Recently closed

Kept only long enough to orient a reader. The evidence is in the repository, not here.

| id | Item | Resolution |
| --- | --- | --- |
| T-04 | `RELEASE.md` Part 2 said "No releases yet" | Fixed. The heading carries the release count and the closing bullet records tag `v3.300`, source commit `361d873` and the three attached assets. Corrected in the `TinyTitan` master and in the copy here while the two were still coupled; the coupling was then removed entirely and `RELEASE.md` became this repository's own file, governed from nowhere else. |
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
- **Work happens in one repository.** A correction that belongs in another repository is reported to
  the owner with the exact edit, not applied from here. `AGENTS.md` states this for every agent
  harness.
- **`RELEASE.md` is this repository's own file.** It is edited here and is not deployed from anywhere:
  there is no master in another repository and nothing outside can overwrite it. The coupling to a
  `TinyTitan` master was removed here first, and then from all thirteen active repositories along with
  the master document and the tool that synchronised it. Every active repository now carries its own
  release standard, and none depends on another for it.
