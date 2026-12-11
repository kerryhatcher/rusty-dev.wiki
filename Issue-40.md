# Issue #40 — Rust safety-critical standards guide

[Issue #40](https://github.com/kerryhatcher/rusty-dev/issues/40) is the epic for the safety-critical guide. The guide exists; the items that could not be verified against a primary source were moved to [Issue-74](Issue-74) and [Issue-78](Issue-78).

Status: open, guide shipped. Commits: `410c2cc` (#71, new guide), `bc7e312` (#79, checked references), `bfb0579` (#80, SCRC reference), `4b86d34` (#81, ARINC 653 / FHS / XDG).

The open question in the issue ("one new `safety-critical.md` guide, or edits to `embedded.md`?") was resolved as a new guide: `safety-critical.md` is 162 lines and `embedded.md` keeps only a pointer.

## Proposed additions → source text in this repo

| Proposal in #40 | Where the text is | State |
|---|---|---|
| SAE JA1020 scope, relation to ISO 26262 / DO-178C | `safety-critical.md:121-125` | Catalog identity only (issuer, 2026-03-25, 44 pages, DOI, SAE status "Historical"). Content listed as a gap at `safety-critical.md:149`. |
| MISRA C:2025 Addendum 6, safe vs `unsafe` split | `safety-critical.md:35` | Listing only; no publication date; PDF not read. Gap at `safety-critical.md:153-154`. |
| MISRust (arXiv:2605.23490) | `safety-critical.md:36`, counts at `safety-critical.md:40-53` | Present with the corrected basis: 47.75% of the 111 as-is applicable rules (not of 179), 69 still relevant, 36 of those again inside `unsafe`. |
| SCRC coding guidelines and FLS | `safety-critical.md:37-38`, link list `safety-critical.md:159-160` | Identity and URL only; guideline text not reviewed. |
| Qualified toolchains, MC/DC, tool qualification | `safety-critical.md:56-85` | Rows at `safety-critical.md:65-67`; vendor-claim checks at `safety-critical.md:71-85`. No DO-330 text anywhere in the repo. |
| Kani, Verus, traceability tools | `safety-critical.md:87-98` (Kani/Verus/StrictDoc/sphinx-needs/Doorstop); deeper text in `formal-verification.md:29` (Kani) and `formal-verification.md:474-607` (Verus) | Present. |
| ISO/PAS 8926:2024, ISO/IEC 24772-1:2024, FAA AC 20-148 | `safety-critical.md:126-133` | Identity/date lines; 24772-1 explicitly marked as non-Rust (`safety-critical.md:130-131`). |
| SEooC (ISO 26262 Part 10) | none | Not in the repo. |
| Sector mapping: IEC 61508, ISO 26262, ISO 21448, DO-178C/330/332/333, IEC 62304, NPR 7150.2, ECSS-E-ST-40C, ASPICE 4.0 | gap list only: `safety-critical.md:151-152` | Not written. Ferrocene levels appear at `safety-critical.md:65`, but no standard-by-standard mapping. |
| ESA libCSP case study | none | `libcsp` / `libCSP` has no occurrence in any tracked Markdown. |
| Practical references `highassurance.rs`, `microsoft/rust-guidelines` | none | Not in the repo. |
| Update `index.md`, `embedded.md`, skills | `index.md:44`, `embedded.md:335-338`, `skills/rust-embedded/SKILL.md:144` | Done. `skills/rust-dev/SKILL.md` has no safety-critical section. |

## Remaining work, as the repo itself records it

`safety-critical.md:143-155` ("Not covered yet") is the holding pen and links back to this issue. Four gaps are named there:

- JA1020 content and its relation to ISO 26262 / DO-178C (`safety-critical.md:149`).
- Content of individual SCRC guidelines and their standards matrices (`safety-critical.md:150`).
- Sector standards and their supplements (`safety-critical.md:151-152`).
- MISRA C:2025 Addendum 6 content and the safe/`unsafe` split (`safety-critical.md:153-154`).

## Evidence log

The verification passes are in the issue comments (2026-12-04), not in the repo: per-identifier results, wording corrections (MISRust percentage basis, Ferrocene marketing vs. safety manual, GNAT Pro "26"/DAL A not stated), and the "could not read" list that became #74. Any edit to `safety-critical.md` should keep the guide's rule: a claim enters the guide only after the primary source was read.
