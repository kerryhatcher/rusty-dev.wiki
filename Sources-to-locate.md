# Sources to locate

These sources block work on [#40](https://github.com/kerryhatcher/rusty-dev/issues/40), [#74](https://github.com/kerryhatcher/rusty-dev/issues/74) and [#78](https://github.com/kerryhatcher/rusty-dev/issues/78). Either the text costs money, or the publisher's site refuses automated fetches. The guides get a statement only after someone reads it in the primary source (see [Issue-74](Issue-74)).

Per-issue context is on [Issue-40](Issue-40), [Issue-74](Issue-74) and [Issue-78](Issue-78). Free documents that were already read are archived in `docs/sources/` in the repository, so they are not listed here.

## How to hand a source over

- A copy or excerpt of the clause, table or page named in the last column. Include the edition and date.
- Check the licence first. Do not commit a paid standard to the repository. Quote the short facts into the issue instead (identity, date, class names, clause numbers).
- For a source behind a bot check, save the page or PDF by hand in a browser. Do not bypass the check.

## A. Paywalled texts

| # | Source | Needed for | What to hand over | Issues |
|---|--------|-----------|-------------------|--------|
| 1 | SAE JA1020_202603 (DOI 10.4271/JA1020_202603, 44 pages) | Scope, and how it relates to ISO 26262 and DO-178C. Only catalog data is confirmed. | Abstract, scope, and the sections that map to ISO 26262 and DO-178C | #74, #78, #40 |
| 2 | ISO/PAS 8926:2024 | Content. Only the title and date (2024-01-29) are confirmed. | Scope and the main requirements headings | #74, #78, #40 |
| 3 | ISO/IEC 24772-1:2024 | The published text. The guide was written from the WG23 FDIS draft. | Scope, and any mention of Rust or memory-safe languages | #74, #40 |
| 4 | ISO/SAE 21434 (DOI 10.4271/ISO/SAE21434) | Content. Only identity and the issue date (2021-08-31) are confirmed. | Scope and clause structure | #78 |
| 5 | IEC 62443-4-2:2019 with Corrigendum 1 (2022) | Content. Only identity is confirmed. | Scope and the component requirement categories | #78 |
| 6 | ISO 26262:2018, especially Part 10 (SEooC) | Sector mapping, and the SEooC wording for `SAFETY_MANUAL.md` Assumptions of Use | Part 10 SEooC clause, ASIL and TCL definitions | #74, #40 |
| 7 | IEC 61508:2010 | Sector mapping, SIL and "class T3" wording | SIL definitions and the tool class (T1, T2, T3) text | #74, #40 |
| 8 | IEC 62304:2006 + AMD1:2015 | Safety class definitions (A, B, C) | The class definitions clause | #74, #40 |
| 9 | ISO 21448 (SOTIF) | Sector mapping | Scope and clause structure | #74, #40 |
| 10 | RTCA DO-330 | **Highest priority.** `safety-critical.md:18` tells readers to plan tool qualification, but no DO-330 text is in the repo. | Title, date, scope, tool qualification levels (TQL) | #74, #40 |
| 11 | RTCA DO-178C | Sector mapping | Title, date, DAL definitions | #74, #40 |
| 12 | RTCA DO-332 (object-oriented) and DO-333 (formal methods) | Sector mapping, and the formal methods supplement for the verification guide | Title, date, scope | #74, #40 |
| 13 | RTCA DO-326A and DO-326B (EUROCAE ED-202A and ED-202B) | The DO-326B approval date. EUROCAE confirms ED-202B (October 2024). The RTCA page was not readable. | The title page with the approval date | #78 |
| 14 | EN 50716:2023 | The railway "class T3" wording | Scope and the tool class text | #40 |
| 15 | ARINC 653 Parts 0, 2, 3A, 3B, 4 and 5 | Current revision of each part. Only 653P1-6 (2024-12-16, Current) is confirmed. | The SAE Mobilus catalog page of each part, or its title page | #78 |
| 16 | IEEE 1003.13-2003 | Its status. Research says "inactive-reserved since 2021-03-25". The IEEE listing shows only that it exists. | The IEEE SA status line | #78 |
| 17 | IEEE Std 1003.1-2024 | IEEE's own listing, to confirm the dual identity with ISO/IEC/IEEE 9945:2026 | The IEEE SA listing page | #78 |

## B. Free, but automated fetches are blocked or refused

| # | Source | Needed for | What to hand over | Issues |
|---|--------|-----------|-------------------|--------|
| 18 | FHS 3.0 (PDF and HTML) | Archive copy. Both answered with an Anubis bot check on 2026-12-11. The PDF date (2015-03-19) and the index page date (2015-06-03) differ. | The PDF saved from a browser | #78 |
| 19 | EASA AMC 20-193 (26 January 2022) | A line-by-line comparison with FAA AC 20-193, which is already archived | The EASA PDF | #78 |
| 20 | EASA AMC 20-42 | Named by research only. Not looked up. | The EASA page or PDF | #78 |
| 21 | FAA PS-AIR-21.16-02 | Named by research only. Not looked up. | The FAA page or PDF | #78 |
| 22 | FAA AC 20-148 (faa.gov returned 403) | Re-read for an archive copy. The facts (2004-12-07, "Reusable Software Components") are already read. | The PDF saved from a browser | #74 |
| 23 | iso.org catalog pages for ISO/PAS 8926 and ISO/IEC 24772-1 | The official edition, date and abstract. iso.org serves bot verification. | The catalog page saved from a browser | #74, #78 |
| 24 | sae.org pages for JA1020 and ARINC 653 | Official catalog data. The pages are a script-only shell. The SAE Mobilus catalog is readable instead. | Nothing, unless Mobilus lacks a field | #74, #78 |
| 25 | VSX-PCTS licence agreement (The Open Group, SourceForge download) | The agreement versions (research says 1.1 and 1.4.OSS), and the correct contact address. SourceForge serves a bot check. | The licence text and the contact line | #78 |
| 26 | MISRA C:2025 Addendum 6 | The long title and the publication date. The publisher page lists it only as "MISRA C:2025 ADD6". The PDF was not read. | The title page of the PDF | #74, #40 |
| 27 | OMG POSIX Profiles v1.0 | The OMG URLs in the research returned 404. It may not exist under that name. | The correct URL, or confirmation that it does not exist | #78 |

## C. Access not decided

| # | Source | Question | Issues |
|---|--------|----------|--------|
| 28 | ASPICE 4.0 (VDA QMC) | Is a copy of the process assessment model available? Access was not tried. | #74, #40 |
| 29 | Ferrocene qualification documents | Marketing pages say IEC 61508 SIL 3 and IEC 62304 Class C. The technical documents say "class T3" and give no IEC 62304 class. Provide the qualification report, or decide that the guide cites only the technical documents (the current state). | #74, #40 |

## Not on this page

Items that need a decision or normal research, not a located source: the musl `libc-test` citation (#78), the SCRC guideline text, NASA NPR 7150.2, ECSS-E-ST-40C and the ESA libCSP case study (#74, #40). Resolved: NIAP SKPP (read from the NIAP catalog, archived) and the ARINC 653P1-6 date.
