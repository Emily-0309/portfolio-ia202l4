# Capstone: CVE-2026-25514

**Title:** FacturaScripts has SQL Injection vulnerability in Autocomplete Actions

## Summary

CVE-2026-25514 is a SQL injection flaw in FacturaScripts, an open-source PHP ERP and accounting application. In versions before 2025.81, the `CodeModel::all()` method concatenates user-supplied autocomplete parameters directly into SQL queries, so an authenticated attacker can read data from the underlying database, including user credentials, configuration settings, and stored business data. The CNA (GitHub) scores it CVSS 3.1 8.8 High and CVSS 4.0 8.7 High. A public proof-of-concept was published with the advisory, and the vendor fixed the issue in version 2025.81. This capstone scores the CVE with CVSS-BTES, applying threat and environmental context to a realistic internal ERP deployment.

## Contents

| File | Purpose |
|---|---|
| [selection.md](selection.md) | CVE selection evidence |
| [report.md](report.md) | Full CVSS-BTES report (placeholder) |
| [memo.md](memo.md) | Executive memo (placeholder) |
| [site/index.md](site/index.md) | Pages site (placeholder) |
