# CVE Selection Evidence

## CVE

- **ID:** CVE-2026-25514
- **Title:** FacturaScripts has SQL Injection vulnerability in Autocomplete Actions
- **Affected product:** FacturaScripts (open-source ERP/accounting), versions before 2025.81
- **Fixed in:** 2025.81
- **Weakness:** CWE-89 (SQL Injection), CWE-20, CWE-943

## AGOGE VX CVE page header

<!-- TODO: save your screenshot in this folder (e.g. agoge-header.png) and keep the line below -->
![AGOGE VX CVE page header showing severity, KEV and exploit pills, and EPSS](agoge-header.png)

Values shown in the header (fill in from your screenshot):

| Field | Value |
|---|---|
| Severity | TODO |
| KEV pill | TODO (present / absent) |
| Exploit pill | TODO |
| EPSS | TODO |

## Published vectors (Scores & Vectors)

| Version | Vector | Base score | Source |
|---|---|---|---|
| CVSS 3.1 | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` | 8.8 High | GitHub, Inc. (CNA / vendor advisory) |
| CVSS 4.0 | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N` | 8.7 High | GitHub, Inc. (CNA) |

NVD had not provided its own assessment when I checked, so the vectors above come from the CNA. <!-- TODO: confirm against the Scores & Vectors section in AGOGE VX and correct the source labels if it differs. -->

## Why this is a good Capstone choice

<!-- TODO: confirm each claim against AGOGE VX, then replace the bracketed items with what you see. -->
CVE-2026-25514 has a published CVSS vector from the CNA, plus a public proof-of-concept exploit [AGOGE exploit pill: confirm], which gives real threat evidence for the Threat metrics, even though it is not a KEV-listed, high-EPSS CVE [confirm KEV/EPSS in AGOGE]. The vendor advisory, patch commit, and fix version (2025.81) give concrete remediation entries to reason about environmental controls. FacturaScripts is easy to place in a realistic deployment (an internal PHP ERP web app serving finance staff), and the PR:L requirement makes the environmental discussion of who can authenticate and how the app is exposed more meaningful.

## References

- NVD: https://nvd.nist.gov/vuln/detail/CVE-2026-25514
- GitHub advisory: GHSA-pqqg-5f4f-8952 (NeoRazorX/facturascripts)
