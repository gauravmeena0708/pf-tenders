# Implementation Plan: pf-tenders

## 1. Objective
Build an automated procurement tracker and static JSON API (`/api/v1`) capturing all public tenders, RFPs, expressions of interest, and notices published across EPFO Head Office divisions and field offices.

## 2. Target Divisions & Domains
- **ASD:** Administrative Services Division (`EPFO-HO-ASD`) — Office stationery, vehicles, general services
- **PID:** Physical Infrastructure Division (`EPFO-HO-PID`) — Estate maintenance, civil/electrical works, HVAC, DG sets
- **IS/NDC:** Information Services / NDC (`EPFO-HO-IS`) — Servers, cloud/network infrastructure, software licenses, VAPT services
- **Finance:** Finance and Accounts Division (`EPFO-HO-FIN`) — Sanctions and expenditure reconciliation

## 3. Upstream Data Sources

| Source | URL | Format | Update Cadence |
| :--- | :--- | :--- | :--- |
| **Primary:** EPFO Tender Notices Page | `https://pmvbry.epfindia.gov.in/tender-notices/` | WordPress CMS page with flat list of tender titles + PDF download links | Irregular (event-driven) |
| **Secondary:** Central Public Procurement Portal | `https://eprocure.gov.in` | HTML (for high-value tenders above threshold) | Event-driven |
| **Secondary:** Government e-Marketplace | `https://gem.gov.in` | HTML (for GeM marketplace bids) | Event-driven |
| Office Master | `https://gauravmeena0708.github.io/pf-contacts/api/v1/offices.json` | JSON | Stable |
| Divisions Master | `https://gauravmeena0708.github.io/pf-contacts/api/v1/divisions.json` | JSON | Stable |

> [!IMPORTANT]
> The old URL `https://www.epfindia.gov.in/site_en/Tenders.php` returns **HTTP 404**. The correct live URL is `https://pmvbry.epfindia.gov.in/tender-notices/`.

> [!WARNING]
> The tender notices page is a **flat WordPress CMS list** — each entry is a tender title/description followed by a PDF download link. There is **no structured HTML table** with separate columns for reference number, dates, categories, or status. The page structure is:
> ```
> <tender description text> – <office suffix>
> [📄 (size KB)](cdn-url/filename.pdf)
> ```

## 4. Data Extraction Strategy

### 4.1 HTML Parsing (Listing Page)
- Parse WordPress content area for `<p>` or `<div>` blocks containing tender descriptions.
- Extract: tender description text, issuing office suffix (e.g., `– RO, Rajkot`, `– HO, Head Office`), and linked PDF URL.
- Parser: `BeautifulSoup` / `lxml` on the WordPress page HTML.

### 4.2 Heuristic Field Inference
The listing page does not tag tenders with structured metadata. The following fields must be **inferred**:

| Field | Inference Method |
| :--- | :--- |
| `issuing_office` | Parse the `– RO, {name}` / `– HO, Head Office` suffix from the tender title |
| `division_code` | Regex on reference strings or title keywords: `IS/NDC` → `EPFO-HO-IS`, `ASD` → `EPFO-HO-ASD`, etc. |
| `category` | Keyword classification on title: "VAPT" / "server" → `it_services`, "DEO" / "hiring" → `staffing`, "photocopier" → `facility_management`, etc. |
| `closing_date` | Extracted from RFP PDF text if available (nullable) |

### 4.3 PDF Document Archiving
- Download each linked RFP/tender PDF to `docs/{filename}`.
- Compute `sha256` hash for integrity tracking.
- Optionally extract key fields from PDF text (`pdfplumber`): closing date, estimated value, reference number.

## 5. Static API Contract (`/api/v1`)

| Endpoint | Purpose |
| :--- | :--- |
| `manifest.json` | API version, active/archived counts, hashes, endpoint discovery |
| `tenders.json` | Master collection of all normalized tenders |
| `tenders/{id}.json` | Detailed tender record with documents and inferred metadata |
| `categories.json` | Tenders grouped by inferred procurement category |
| `schema.json` | JSON Schema for a tender resource |

### Schema Properties (`tenders/{id}.json`)
- `id`: Unique tender identifier (e.g., `tender-ho-is-2026-0012`)
- `title`: Full tender description text as published
- `title_clean`: Cleaned English title (bilingual entries normalized)
- `category`: **Inferred** — `it_services`, `staffing`, `facility_management`, `civil_works`, `financial_services`, `general`
- `issuing_office_id`: Office ID from `pf-contacts` (e.g., `head-office`, `ro-rajkot`), **parsed from title suffix**
- `division_code`: Division code from `pf-contacts` (e.g., `EPFO-HO-IS`), **inferred from title/ref keywords** (nullable)
- `publish_date`: ISO 8601 date, estimated from page update timestamp or PDF metadata
- `closing_date`: ISO 8601 date, **extracted from RFP PDF if available** (nullable)
- `estimated_value_in_lakhs`: **Extracted from RFP PDF if published** (nullable — most tenders omit this)
- `status`: `active` (if `closing_date` is null or future), `closed` (if `closing_date` is past), `unknown`
- `documents`: Array of `{ title, url, file_type, size_kb, sha256 }`
- `award`: **Nullable** object `{ awarded_vendor, contract_value, award_date }` — rarely published on this page
- `source_url`: Direct URL to the page where this tender was listed

> [!NOTE]
> Fields marked **inferred** or **nullable** are derived heuristically or extracted from PDF content. They are not present as structured data on the listing page.

## 6. Repository Layout
```text
.
├── index.html                 Searchable tender and contracts dashboard
├── tenders.js                 Search, category filtering, and status indicators
├── tenders.css                Modern responsive styling
├── fetch.py                   Scrapes tender listing page and downloads PDFs
├── extract_pdf.py             Extracts closing dates and values from RFP PDFs
├── tenders-data.json          Raw scraped tender snapshot
├── docs/                      Archived PDF documents
├── api/v1/                    Generated versioned static JSON API
│   ├── manifest.json
│   ├── tenders.json
│   ├── tenders/{id}.json
│   ├── categories.json
│   └── schema.json
├── scripts/build_api.py       Normalization, heuristic classification, and API builder
├── tests/test_static_api.py   Contract tests and JSON Schema validation
└── .github/workflows/         Scheduled periodic tender update job
```

## 7. Dependencies
- Python: `requests`, `beautifulsoup4`, `pdfplumber`, `jsonschema`
- Runtime: Python 3.10+
- Consumed APIs: `pf-contacts/api/v1/offices.json`, `pf-contacts/api/v1/divisions.json`
