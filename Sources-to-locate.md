# Sources to locate

Last checked **2026-12-11**. These sources block work on [#40](https://github.com/kerryhatcher/rusty-dev/issues/40), [#74](https://github.com/kerryhatcher/rusty-dev/issues/74) and [#78](https://github.com/kerryhatcher/rusty-dev/issues/78). The page now records where each source is published, not only that it is missing.

A publisher catalog page or preview is **not** the standard. It can confirm identity, date, scope and clause numbers. It cannot support a clause-level statement. The guides get a statement only after someone reads the primary text.

Most rows are **located**: a public publisher/catalog/preview URL was found. The "Still needed" column names the part that remains. One row is **not found** (`PS-AIR-21.16-02`). A preview can close an identity/date/scope gap; it cannot close a clause-text gap.

## How to hand a source over

- A copy or excerpt of the clause, table or page named in the last column. Include the edition and date.
- Check the licence first. Do not commit a paid standard to the repository. Quote the short facts into the issue instead (identity, date, class names, clause numbers).
- For a source behind a bot check, save the page or PDF by hand in a browser. Do not bypass the check.
- A preview or abstract can close an identity/date/scope gap. It cannot close a clause-text gap.

## A. Paywalled texts

| # | Source | Located at | Confirmed on the public page | Still needed | Issues |
|---|--------|-----------|-----------------------------|--------------|--------|
| 1 | SAE JA1020_202603 (DOI 10.4271/JA1020_202603) | [SAE Mobilus](https://saemobilus.sae.org/standards/ja1020_202603-safety-cybersecurity-recommendations-use-rust-language-critical-systems) | Title, DOI, **2026-03-25**, **Status: Issued**, and the public scope: guidance for Rust in critical/safety software; argues safety per ISO 26262 or DO-178C + DO-332; Rust 2021/2024 editions. The "Historical" label belongs to a separate revision entry `JA1020 2026-07-29`, not this product. | The 44-page text and the sections that map to ISO 26262/DO-178C. | #74, #78, #40 |
| 2 | ISO/PAS 8926:2024 | [ISO](https://www.iso.org/standard/83346.html) | Title, **2024-01-29**, 19 pages, abstract (pre-existing software architectural elements). | Main requirements headings. | #74, #78, #40 |
| 3 | ISO/IEC 24772-1:2024 | [ISO](https://www.iso.org/standard/83629.html) | Title, **2024-10-29**, 153 pages, abstract. The abstract does not mention Rust. | The published text and any Rust/memory-safe-language mention. | #74, #40 |
| 4 | ISO/SAE 21434 | [SAE Mobilus](https://saemobilus.sae.org/standards/isosae21434-road-vehicles-cybersecurity-engineering) · [ISO](https://www.iso.org/standard/70918.html) | **2021-08-31**, 81 pages, scope. Clause structure from the preview: Clauses 4–15 (general, organizational, project, distributed, continual, concept, product development, validation, production, O&M, decommissioning, TARA methods). | Full clause text. Mobilus says **Issued**, not "Current". | #78 |
| 5 | IEC 62443-4-2:2019 + COR1:2022 | [IEC](https://webstore.iec.ch/en/publication/34421) · [COR1](https://webstore.iec.ch/en/publication/77193) | Scope, 192 pages, seven foundational requirement categories (IAC, UC, SI, DC, RDF, TRE, RA). COR1 is August 2022. | Component requirement text. | #78 |
| 6 | ISO 26262:2018, Part 10 (SEooC) | [ISO](https://www.iso.org/standard/68392.html) · [preview](https://cdn.standards.iteh.ai/samples/68392/a4d0368c4ded438697d65e219e7c3477/ISO-26262-10-2018.pdf) | 2018-12, 79 pages. **Clause 9 "Safety Element out of Context"**, 9.1 development, 9.2.4 software-component example. ASIL A–D definitions appear in the Part 10 text. TCL is **Part 8, 11.4.5.5**, not Part 10. | Full SEooC and TCL wording. | #74, #40 |
| 7 | IEC 61508:2010 | [Part 1](https://webstore.iec.ch/en/publication/5515) · [Part 3](https://webstore.iec.ch/en/publication/5517) · [Part 4](https://webstore.iec.ch/en/publication/5518) · [public T1/T2/T3 summary](https://61508.org/wp-content/uploads/2024/11/09B-IEC-61508-Why-tool-qualification_V2_cut.pdf) | Part 3 Cl. 7.4.4 defines **T1/T2/T3**; Part 4 Cl. 3.5.8 is the SIL entry. | Full SIL and tool-class text. | #74, #40 |
| 8 | IEC 62304:2006 + AMD1:2015 | [IEC](https://webstore.iec.ch/en/publication/22794) · [preview](https://cdn.standards.iteh.ai/samples/21252/f7905e39d6514a4da0bb6592596afd44/IEC-62304-2006-AMD1-2015.pdf) | **Clause 4.3** class A/B/C definitions are in the public preview (class A: no contribution or acceptable risk; B: non-serious injury; C: death or serious injury). | Full standard. | #74, #40 |
| 9 | ISO 21448:2022 (SOTIF) | [ISO](https://www.iso.org/standard/77490.html) | 2022-06, 181 pages, abstract. | Clause structure. | #74, #40 |
| 10 | RTCA DO-330 | [RTCA](https://my.rtca.org/productdetails?id=a1B36000001IcfkEAC) · [NASA TQL summary](https://ntrs.nasa.gov/api/citations/20120016835/downloads/20120016835.pdf) · [CEUR survey](https://ceur-ws.org/Vol-2814/paper-A4-4.pdf) | Title, **2011-12-13**, scope. Public summaries define **TQL-1 to TQL-5**; Annex A remains primary. | DO-330 text and Annex A. | #74, #40 |
| 11 | RTCA DO-178C | [RTCA](https://my.rtca.org/productdetails?id=a1B36000001IcmqEAC) · [FAA DAL slide](https://www.faa.gov/aircraft/air_cert/design_approvals/dah/software) | Title, **2011-12-13**, description. DAL A–E definitions (A catastrophic, B hazardous/severe-major, C major, D minor, E no effect) are on the FAA slide. | Full standard. | #74, #40 |
| 12 | RTCA DO-332 and DO-333 | [DO-332](https://my.rtca.org/productdetails?id=a1B36000001IcfgEAC) · [DO-333](https://my.rtca.org/productdetails?id=a1B36000001IcfeEAC) | Titles, **2011-12-13**, scope descriptions. | Full texts. | #74, #40 |
| 13 | RTCA DO-326A/B (ED-202A/B) | [DO-326A](https://my.rtca.org/productdetails?id=a1B36000001IcfvEAC) · [DO-326B](https://my.rtca.org/productdetails?id=a1BPP000008SED82AO) · [ED-202B](https://www.eurocae.net/product/ed-202b-airworthiness-security-process-specification) | DO-326A **2014-08-06**; DO-326B **2024-09-26**; ED-202B **October 2024**, publication news **2024-10-17**. | Title pages/full texts. | #78 |
| 14 | EN 50716:2023 | [NEK public PDF](https://www.nek.no/wp-content/uploads/2025/03/nek-en-50716_2023_en_001.pdf) · [BSI](https://knowledge.bsigroup.com/products/railway-applications-requirements-for-software-development) | Scope; **T1/T2/T3 definitions 3.1.37–3.1.39**; tool requirements at **6.7.4**. T3 generates outputs that can directly or indirectly contribute to the executable code (including data). | Full standard if a clause-level statement is needed. | #40 |
| 15 | ARINC 653 Parts 0, 1, 2, 3A, 3B, 4, 5 | [P0-4](https://saemobilus.sae.org/standards/arinc653p0-4-653p0-4-avionics-application-software-standard-interface-part-0-overview-arinc-653) · [P1-6](https://saemobilus.sae.org/standards/arinc653p1-6-653p1-6-avionics-application-software-standard-interface-part-1-required-services) · [P2-5](https://saemobilus.sae.org/standards/arinc653p2-5-653p2-5-avionics-application-software-standard-interface-part-2-extended-services) · [P3A-3](https://saemobilus.sae.org/standards/arinc653p3a-3-653p3a-3-avionics-application-software-standard-interface-part-3a-conformity-test-specifications-arinc-653-required-services) · [P5-1](https://saemobilus.sae.org/standards/arinc653p5-1-653p5-1-avionics-application-software-standard-interface-part-5-core-software-recommended-capabilities) | Current dates: P0-4 **2025-12-01**, P1-6 **2024-12-16**, P2-5 **2024-12-16**, P3A-3 **2025-12-01**, P5-1 **2019-08-07**. | P3B and P4. Their SAE ITC pages are client-rendered, so the current revisions are still unconfirmed. | #78 |
| 16 | IEEE 1003.13-2003 | [IEEE SA](https://standards.ieee.org/ieee/1003.13/3322) | **Inactive-Reserved Standard**; **Inactivated Date 2021-03-25**; board approval 2003-12-10; published 2004-09-10. | Status is closed. | #78 |
| 17 | IEEE Std 1003.1-2024 | [IEEE SA](https://standards.ieee.org/ieee/1003.1/7700) · [IEEE/ISO/IEC 9945](https://standards.ieee.org/ieee/9945/12489) · [ISO 9945](https://www.iso.org/standard/91911.html) | **Active**; board approval **2024-05-20**, published **2024-06-14**. ISO/IEC/IEEE 9945:2026: ISO publication 2026-03 with 2026-03-18; IEEE SA lists 2026-03-24. | Full standards (paid). | #78 |

## B. Free, but automated fetches are blocked or refused

| # | Source | Located at | Confirmed on the public page | Still needed | Issues |
|---|--------|-----------|-----------------------------|--------------|--------|
| 18 | FHS 3.0 | [official PDF](https://refspecs.linuxfoundation.org/FHS_3.0/fhs.pdf) (Anubis) · [mirror](https://raw.githubusercontent.com/GrandKai/Filesystem-Hierarchy-Standard/master/fhs-3.0.pdf) | Mirror is a 50-page PDF, **2015-03-19**, licence permits verbatim copying. sha256 `53d239e569a2d7b31a74fa09d585368c0f5a164e4624723fa2894660dd10fd23`. | Publisher's bytes if provenance matters; official URL still blocks automated fetches. | #78 |
| 19 | EASA AMC 20-193 | [EASA PDF](https://easa.europa.eu/sites/default/files/dfu/annex_i_to_ed_decision_2022-001-r_amc_20-193_use_of_multi-core_processors_mcps.pdf) | 14 pages; Annex I to **ED Decision 2022/001/R**; dated **2022-01-26** per the EASA decision page. | Line-by-line comparison with FAA AC 20-193. | #78 |
| 20 | EASA AMC 20-42 | [EASA page](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-acceptable-means-2?page=21) · [change information](https://www.easa.europa.eu/sites/default/files/dfu/change_information_-_amc-20_amendment_18.pdf) | "**AMC 20-42 Airworthiness information security risk assessment**", **ED Decision 2020/006/R**, AMC-20 Amendment 18, **24 June 2020**. | Full AMC text; the EASA page is client-rendered. | #78 |
| 21 | FAA PS-AIR-21.16-02 | **Not found** | No FAA document with this identifier was found in DRS or web search. Closest real items: **PS-AIR-21-02** and **PS-AIR-21.15-01**. | Verify the identifier or remove the citation. | #78 |
| 22 | FAA AC 20-148 | [FAA PDF](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC20-148.pdf) | Works now; 35 pages; **2004-12-07**; "Reusable Software Components". | Archive copy (US Government work). | #74 |
| 23 | iso.org catalog pages for ISO/PAS 8926 and ISO/IEC 24772-1 | [8926](https://www.iso.org/standard/83346.html) · [24772-1](https://www.iso.org/standard/83629.html) | Readable on 2026-12-11. Exact dates and abstracts confirmed. | None for identity/date/scope. | #74, #78 |
| 24 | sae.org pages for JA1020 and ARINC 653 | [JA1020 on Mobilus](https://saemobilus.sae.org/standards/ja1020_202603-safety-cybersecurity-recommendations-use-rust-language-critical-systems) · [ARINC 653 on Mobilus](https://saemobilus.sae.org/standards/arinc653p1-6-653p1-6-avionics-application-software-standard-interface-part-1-required-services) | sae.org is still a script shell; Mobilus is readable. | Nothing unless Mobilus lacks a field. | #74, #78 |
| 25 | VSX-PCTS licence agreement | [v1.1](https://posix.opengroup.org/docs/VSX-PCTS2016_TestSuite-Time-Limited_License_Agreement.pdf) · [v1.4.OSS](https://posix.opengroup.org/docs/VSX-PCTS2016-TestSuite-TimeLimited-License-Agreement-OSS-v1.4.pdf) | Both versions exist. Contact is **obconformance@opengroup.org**. | None. | #78 |
| 26 | MISRA C:2025 Addendum 6 | [MISRA PDF](https://misra.org.uk/app/uploads/2025/03/MISRA-C-2025-ADD6.pdf) | "**Applicability of MISRA C:2025 to the Rust Programming Language**", **March 2025**, 19 pages, ISBN 978-1-911700-22-7. | None. | #74, #40 |
| 27 | OMG POSIX Profiles v1.0 | [OMG SDRP v1.0, Vol 5](https://www.omg.org/spec/SDRP/1.0/Vol5/PDF) | Exists as **Volume 5 of the Software Radio Components specification**, OMG formal/**07-03-06**, March 2007. It is not a standalone "POSIX Profiles" specification. | Decide whether to cite it under that name. | #78 |

## C. Access not decided

| # | Source | Located at | Confirmed on the public page | Still needed | Issues |
|---|--------|-----------|-----------------------------|--------------|--------|
| 28 | ASPICE 4.0 (VDA QMC) | [4.0 PDF](https://vda-qmc.de/wp-content/uploads/2023/12/Automotive-SPICE-PAM-v40.pdf) · [4.1 PDF](https://vda-qmc.de/wp-content/uploads/2026/09/Automotive-SPICE-PAM-v41.pdf) | 4.0: **2023-11-29**, Released. 4.1: **2026-08-24**, Released, now current. | Decide whether to cite 4.0 or 4.1. | #74, #40 |
| 29 | Ferrocene qualification documents | [qualification report](https://public-docs.ferrocene.dev/main/qualification/report/index.html) · [safety manual](https://public-docs.ferrocene.dev/main/safety-manual/index.html) · [qualification plan](https://public-docs.ferrocene.dev/main/qualification/plan/index.html) | Public technical docs confirm ISO 26262 ASIL D/TCL 3, IEC 61508 **class T3**, EN 50716 **class T3**, IEC 62304:2006+AMD1:2015 **with no class**; library ASIL B/SIL 2. | Decide whether to cite the technical documents only (current state) or obtain a vendor statement on the marketing "SIL 3/Class C" claims. | #74, #40 |

## Corrections and notes

- **JA1020 status:** the `JA1020_202603` page says **Issued**. The "Historical" label is a separate revision entry (`JA1020 2026-07-29`) in the revision list. Do not tell readers SAE marks `JA1020_202603` Historical.
- **ISO/SAE 21434:** the Mobilus status field says **Issued**, not "Current".
- **DO-326B:** the RTCA issue date is **2024-09-26**. ED-202B is October 2024; EUROCAE announced it on 2024-10-17.
- **IEEE 1003.13:** the research note was right: Inactive-Reserved, inactivated **2021-03-25**.
- **ARINC 653:** P0-4 and P3A-3 are dated **2025-12-01**, newer than the earlier research note. P3B and P4 remain unconfirmed because their catalog pages are client-rendered.
- **PS-AIR-21.16-02:** this identifier does not resolve. The closest real documents are PS-AIR-21-02 and PS-AIR-21.15-01. Treat the original citation as a research-note error.
- **ASPICE:** 4.1 is current (2026-08-24). The 4.0 PDF is still public; cite the edition you actually read.
- **ECSS-E-ST-40C:** the 2009 edition is cancelled and replaced by **Rev.1 (2025-04-30)**.
- **ISO/IEC/IEEE 9945:2026:** ISO supports 2026-03-18; IEEE SA lists 2026-03-24. Keep both facts if the exact publication date matters.
- **FHS 3.0:** the official URL still answers with an Anubis check. The GitHub mirror is usable for facts, but it is not the publisher's bytes.

## Not on this page

Items that need a decision or normal research, not a located source. The free ones have now been located:

| Item | Located at | Confirmed |
|------|-----------|-----------|
| musl `libc-test` | [libc-testsuite](https://git.musl-libc.org/cgit/libc-testsuite/) · [libc-test continuation](http://nsz.repo.hu/git/?p=libc-test) · [musl wiki](https://wiki.musl-libc.org/libc-test) | `libc-testsuite` is the old cgit repo; `libc-test` is the maintained continuation. Decide which to cite. |
| SCRC guidelines | [rendered](https://coding-guidelines.arewesafetycriticalyet.org/) · [repo](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines) | Docs version 0.1, copyright 2025. The repo has moved from `rustfoundation` to the consortium org. |
| NASA NPR 7150.2 | [NPR 7150.2D PDF](https://nodis3.gsfc.nasa.gov/npg_img/N_PR_7150_002D_/N_PR_7150_002D_.pdf) | Effective 2022-03-08, expires 2027-03-08, 89 pages. |
| ECSS-E-ST-40C | [Rev.1 PDF](https://ecss.nl/wp-content/uploads/2025/05/ECSS-E-ST-40C-Rev.1%2830April2025%29.pdf) | Rev.1, 2025-04-30, 253 pages. The 2009 edition is cancelled. |
| ESA libCSP case study | [Seidel & Beier, 3S 2024](https://indico.esa.int/event/528/attachments/5988/10197/Bringing_Rust_to_Safety_Critical_Systems_in_Space.pdf) | "Bringing Rust to Safety-Critical Systems in Space", IEEE 3S 2024, 27–28 May 2024, Noordwijk. Contains the libCSP rewriting/fuzzing case study. |

Resolved earlier: NIAP SKPP (read from the NIAP catalog, archived) and the ARINC 653P1-6 date.
