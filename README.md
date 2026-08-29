# PF Tenders (EPFO Procurement & Contract Provenance Hub)

PF Tenders is an unofficial, community-maintained open portal and static JSON API tracking **tenders, RFPs, expressions of interest (EOI), and notices** published by the Employees' Provident Fund Organisation (EPFO).

It links procurement actions to issuing Head Office divisions (`ASD`, `PID`, `IS/NDC`) and field offices across India.

## Features
- Searchable archive of tenders by category (IT Services, Staffing, Facility Management, Civil Works, Financial Services).
- PDF document archive with downloadable tender documents.
- Connects tenders to issuing offices and divisions using `pf-contacts/api/v1`.
- Clean static JSON REST API published under `api/v1`.

## Data Source
Tender listings from `https://pmvbry.epfindia.gov.in/tender-notices/` (WordPress CMS flat list with PDF download links). Category and division are heuristically inferred from title keywords.
