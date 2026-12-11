# Issue #78 — unconfirmed standards and external references

[Issue #78](https://github.com/kerryhatcher/rusty-dev/issues/78) is the second verification pass over references in the safety-critical, enterprise-readiness and embedded guides. Items checked in that pass were added in `bc7e312` (#79), `bfb0579` (#80) and `4b86d34` (#81).

Status: open. Six comments (2026-12-04) hold the evidence; the guides hold the checked text.

The free documents behind these references are archived byte-identical in the repository at `docs/sources/`, with sha256 and licence basis per file (merged in #154): NIAP SKPP and OSPP, FAA AC 20-193, NIST SP 800-218, SP 800-193 and FIPS 140-3. Two are not there. FHS 3.0 answered with an Anubis bot check on both its PDF and HTML. CAST-32A is a Certification Authorities Software Team paper that says authorities from several regions coordinated it and that it is not official policy, so it has no US Government work basis.

## Unverified items → source text in this repo

| #78 item | Where the repo already speaks | Gap |
|---|---|---|
| DO-326B / ED-202B approval date | `enterprise-readiness.md:204-209` | Text says ED-202B "October 2024" supersedes ED-202A (June 2014) and that RTCA publishes DO-326B. No approval date is stated, and none should be added until read. |
| ARINC 653 revisions (Parts 0, 2, 3A, 3B, 4, 5) | `embedded.md:376-382` | Only 653P1-6 is covered; every other part is explicitly marked "not checked here". |
| IEEE 1003.13-2003 status | `embedded.md:353-355` | Existence and PSE51–PSE54 profiles are stated, plus Open Group PSE52/PSE54 certification. The research note's "inactive-reserved since 2021-03-25" is not asserted. |
| IEEE Std 1003.1-2024 | `embedded.md:347-352` | Dual identity with The Open Group Base Specifications Issue 8, and ISO/IEC/IEEE 9945:2026 (2026-03-18); 9945:2009 (Issue 7) recorded as withdrawn. |
| VSX-PCTS licence versions and contact | `embedded.md:356-362` | Free for certifying organizations and a twelve-month open-source licence are stated; agreement versions 1.1 / 1.4.OSS are not. The page also records the 2016-vs-2017 product-standard discrepancy. |
| OMG POSIX Profiles v1.0 | none | No OMG reference in the repo; the issue's OMG URLs returned 404. |
| EASA AMC 20-42, FAA PS-AIR-21.16-02 | none | Named by research only; not looked up. |
| AC 20-193 vs AMC 20-193, line by line | `safety-critical.md:134-141` | Nine active objectives, not ten: `MCP_Resource_Usage_2` is reserved in both and covered by COTS-8 of AC/AMC 20-152A. CAST-32A (Nov 2016, Rev 0) recorded as not official guidance. No line-by-line comparison. |
| SAE JA1020 content | `safety-critical.md:121-125`, gap `safety-critical.md:149` | Catalog identity only; needs a copy. |
| ISO/SAE 21434 | `enterprise-readiness.md:204-206` | Issued 2021-08-31, SAE lists it as current (DOI 10.4271/ISO/SAE21434). Identity only. |
| ISO/PAS 8926:2024 | `safety-critical.md:126-127` | Title and 2024-01-29 date only. |
| IEC 62443-4-2:2019 | `enterprise-readiness.md:189-191` | Technical security requirements for IACS components, with Corrigendum 1 (2022). Identity only. |
| musl `libc-test` | none for the test suite; `packaging.md:50-58` covers musl libc itself | `libc-test` is not cited anywhere. The issue records the old URL 404 and `libc-testsuite` as the live repo, last commit about 14 years old. The guide must decide whether to cite it at all. |

## Resolved: ARINC 653P1-6 date

Checked on 2026-12-11 on the SAE Mobilus catalog page for product code `ARINC653P1-6`: "Publisher SAE Industry Technologies Consortia IA, Published 12/16/2024, Status Current", revision list `ARINC653P1-6 2024-12-16` above `Historical ... ARINC653P1-5 2019-12-23`.

So the guide's date was right and the second-pass comment on this issue (2026-12-04T22:57:49Z, "DEC 15, 2024 (not Dec 16)") was wrong. `embedded.md:376-382` keeps December 16, 2024 and now also records the "Current" status and the Mobilus URL.

`https://www.sae.org/standards/content/653p1_6` still serves a script-only shell with no product data; the Mobilus page is the readable catalog source.

## Recorded but unconfirmed (do not publish as fact)

From the comment that cites a separate research pass: DO-326B/ED-202B approved September 2024; ARINC 653 revisions P0-4, P1-6, P2-5, P3A-3, P3B, P4, P5-1; IEEE 1003.13-2003 inactive-reserved since 2021-03-25; IEEE 1003.1-2024 as ISO/IEC/IEEE 9945:2026; VSX-PCTS2016 as the latest edition. Each needs the publisher's catalog first.

## Constraints

- `iso.org` and SourceForge serve bot-verification pages; the issue says do not bypass them.
- Paid documents need a library or subscription: DO-326A/B, ARINC 653, IEEE 1003.13, IEEE 1003.1-2024, JA1020, ISO/SAE 21434.
- The guide convention is the same as #74: read first, then write; otherwise the item stays in "Not covered yet" (`safety-critical.md:143-155`) or out of the text.
