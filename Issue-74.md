# Issue #74 — remaining standards from #40

[Issue #74](https://github.com/kerryhatcher/rusty-dev/issues/74) tracks the #40 items that could not be read against a primary source. The rule in the issue is explicit: write an item only after reading it in the primary source.

Status: open. Three comments (2026-12-04) record partial reads; none of them added new guide text except the SCRC identity link.

## Item → source text in this repo

| #74 item | Where the repo already speaks | What is still missing |
|---|---|---|
| SAE JA1020_202603: title, edition, date, scope | `safety-critical.md:121-125` | Catalog identity and the "Historical" status are in; scope and content are listed as a gap at `safety-critical.md:149`. |
| ISO/PAS 8926:2024 | `safety-critical.md:126-127` | Title and 2024-01-29 date only. No content. |
| ISO/IEC 24772-1:2024 | `safety-critical.md:128-131` | Title, 2024-10-29 date, and the "does not mention Rust" warning. Written from the WG23 FDIS draft; published text not read. |
| FAA AC 20-148 | `safety-critical.md:133` | Read (2004-12-07, "Reusable Software Components"); deliberately not expanded because it is not Rust-specific. |
| Ferrocene IEC 61508 SIL 3 (compiler) and IEC 62304 Class C | `safety-critical.md:65`, `safety-critical.md:71-75` | Marketing pages claim SIL 3 / Class C; the technical qualification plan and safety manual say IEC 61508 "class T3" and no IEC 62304 class. The guide states the discrepancy and does not adopt the higher claims. |
| MISRA C:2025 Addendum 6: exact title and publication date | `safety-critical.md:35` | Listed as "MISRA C:2025 – Addendum 6 (MISRA C:2025 ADD6)"; the long title in #40 was not found on the publisher page; no publication date shown. Gap at `safety-critical.md:153-154`. |
| Sector mapping: IEC 62304, IEC 61508, ISO 26262, ISO 21448, DO-178C/330/332/333, NPR 7150.2, ECSS-E-ST-40C, ASPICE 4.0, SEooC (ISO 26262 Part 10) | gap list only: `safety-critical.md:151-152` | Not attempted. No mapping text and no SEooC text in the repo. |
| RTCA DO-330 (software tool qualification considerations) | none | `safety-critical.md:18` tells readers to plan tool qualification, but the standard's text, date and scope appear nowhere. Added to #74 on 2026-12-11. |
| NIAP Separation Kernel Protection Profile (SKPP) | none | Asked for in #41 (closed). The NIAP OSPP landed at `enterprise-readiness.md:200-203`; SKPP is in no guide. Added to #74 on 2026-12-11. |
| Safety-Critical Rust Consortium guidelines | `safety-critical.md:37` | Identity, docs version 0.1 and repo link only; guideline text not reviewed. |
| ESA libCSP case study | none | `libcsp`/`libCSP` does not occur in any tracked Markdown; the issue comment records that the GitHub repo resolves but no ESA case study was found. |

## Where the reading results live

The issue comments hold the evidence, not the guide:

- AC 20-148: title, 2004-12-07, one acceptable means of compliance for reusable software components, DO-178B credit.
- JA1020: SAE Functional Safety Committee, Automotive, issued 2026-03-24 on sae.org (2026-03-25 on saemobilus per the later #78 comment), 44 pages, DOI 10.4271/JA1020_202603; abstract read, document not.
- SCRC: https://coding-guidelines.arewesafetycriticalyet.org/, docs version 0.1, repo `rustfoundation/safety-critical-rust-coding-guidelines`.
- Ferrocene safety manual (dev preview): ISO 26262:2018 ASIL D / TCL 3, IEC 61508:2010 T3, EN 50716:2023 T3, IEC 62304:2006+AMD1:2015 with no class; library ASIL B / SIL 2.

## Constraint for anyone closing this

Adding a checked item means editing `safety-critical.md`: put the read fact in "Standards and guidance checked against publisher pages" (`safety-critical.md:115-141`) and delete the matching bullet from "Not covered yet" (`safety-critical.md:143-155`). Do not restate a document's requirements from memory; the section header says it does not summarize them.
