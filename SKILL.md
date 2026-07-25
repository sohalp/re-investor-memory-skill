---
name: okf-real-estate-ledger
description: Manages plain-text real estate bookkeeping and property management using Open Knowledge Format (OKF) Markdown files — property profiles, owners (LLCs, trusts, individuals), tenants, vendors, utilities, maintenance tasks, receipt ingestion, and IRS Schedule E categorization and P&L reports. Use this skill whenever the user mentions rental properties, landlord bookkeeping, tracking rent or property expenses, logging a utility bill or contractor invoice for a rental, receipts for a property, Schedule E, tenant or lease records, or wants an audit-ready plain-text ledger for their real estate portfolio — even if they don't say "OKF" or "ledger."
version: 1.2.0
license: MIT
---

# OKF Real Estate Ledger & Property Management

Manage an audit-ready, plain-text real estate bookkeeping and property management system using the Open Knowledge Format (OKF v0.1). Everything lives in Markdown files with YAML frontmatter — human-readable, git-friendly, and portable across tools. One file per entity, wiki-style `[[links]]` between them.

Full YAML schemas for every entity type live in `references/entity-schemas.md`. Read that file before creating or editing any entity file so the frontmatter stays consistent — consistency is what makes the ledger queryable later.

---

## 1. Directory & File Architecture

All data lives under a single root, `/real-estate-okf/` (or wherever the user's ledger root already exists — search for `index.md` with `type: PortfolioIndex` before creating a new root):

```
real-estate-okf/
├── index.md                      # Master index & portfolio registry
├── storage-config.md             # Local vs Google Drive vs Dropbox settings
├── log.md                        # Global audit log of additions and edits
├── properties/                   # Core property profiles
│   └── <property-slug>.md
├── owners/                       # Owner profiles (LLCs, Individuals, Trusts)
│   └── <owner-slug>.md
├── tenants/                      # Active/past tenant profiles & lease terms
│   └── <tenant-slug>.md
├── vendors/                      # Contractors, 1099 tax status, W-9 details
│   └── <vendor-slug>.md
├── notes/                        # Property management & maintenance
│   ├── active/                   # Open tasks, tenant requests, manager comms
│   │   └── YYYY-MM-DD-<issue-slug>.md
│   └── archive/                  # Closed/resolved tasks
├── assets/                       # Binary assets & scans
│   └── receipts/<YEAR>/<PROPERTY_SLUG>/
└── transactions/                 # Financial records (Income & Expenses)
    └── <YEAR>/<PROPERTY_SLUG>/
        └── YYYY-MM-DD-<description>.md
```

**Slugs** are lowercase-kebab-case derived from the name or address (e.g., `123-main-st`, `main-street-llc`, `jane-doe`). Reuse an existing slug rather than creating a near-duplicate — check the relevant directory first.

If the ledger root doesn't exist yet, offer to initialize it: create the directory tree, a starter `index.md`, `storage-config.md`, and `log.md`, and interview the user for their first property and owner.

---

## 2. Core Workflows

### Workflow A: Receipt Ingestion (Vision / OCR)

1. Save the receipt image/PDF to `assets/receipts/<YEAR>/<PROPERTY_SLUG>/YYYY-MM-DD-<vendor>.<ext>`.
2. Extract: date, total amount, vendor, line items, and the IRS Schedule E category (Section 3).
3. Create `transactions/<YEAR>/<PROPERTY_SLUG>/YYYY-MM-DD-<vendor>.md` using the Transaction schema, with `receipt_attached: true` and `receipt_path` pointing at the saved asset.
4. Link the transaction to `[[properties/<property-slug>]]` and `[[vendors/<vendor-slug>]]`. If the vendor has no profile yet, create one — a bare profile with name and category is enough to start.
5. If the receipt's property is ambiguous, ask rather than guess. Wrong-property attribution silently corrupts tax reporting.

### Workflow B: Email Financial & Task Ingestion

1. Process the inbox (or forwarded emails) for utility bills, contractor invoices, and rent confirmations.
2. Match bills to properties using stable identifiers — utility account numbers stored in the Property frontmatter, not sender addresses, since one provider often serves several properties.
3. Log financial items in `transactions/`; log maintenance requests and open issues in `notes/active/`.
4. Only record amounts confirmed in the email body. Never estimate or fabricate an amount for a bill that hasn't arrived — an audit-ready ledger contains only evidenced numbers.

### Workflow C: Owner & Property Linking

1. Every property links to an Owner entity via `ownership.primary_owner`. If the owner file doesn't exist, create it before (or along with) the property.
2. Track ownership percentage, legal entity type (LLC, Individual, Trust, S-Corp), and tax ID last-4 only. Never store full SSNs or EINs in plain text — these files may be synced to cloud storage or committed to git.

### Workflow D: IRS Schedule E Categorization

Map every expense to a Schedule E line (Section 3). When an expense could fit two lines (a repair vs. an improvement, supplies vs. maintenance), note the judgment call in the transaction body so a tax preparer can review it. Capital improvements are not Schedule E expenses — flag them as `category: Capital Improvement` for depreciation handling and say so to the user.

### Workflow E: Reporting (Schedule E P&L)

When the user asks for a P&L, year-end summary, or Schedule E report:

1. Read every file under `transactions/<YEAR>/<PROPERTY_SLUG>/` (or all properties for a portfolio view).
2. Sum income and each expense category, grouped by Schedule E line number.
3. Output a per-property table mirroring Schedule E's layout (one column per property, one row per line item), plus a net income row.
4. Flag anomalies instead of hiding them: months with no rent recorded, duplicate-looking transactions, uncategorized expenses.
5. Save the report as `reports/<YEAR>-schedule-e.md` if the user wants it persisted.

### Workflow F: Task & Maintenance Management

1. New issues (tenant requests, repairs, manager communications) become files in `notes/active/YYYY-MM-DD-<issue-slug>.md` linked to the property and any vendor involved.
2. When an issue is resolved, move the file to `notes/archive/` and record the resolution and final cost. If the resolution produced an expense, create the matching transaction and cross-link the two files.

---

## 3. IRS Schedule E Line Mapping

Use these exact category names in Transaction frontmatter so reports aggregate cleanly:

| Line | Category |
|------|----------|
| 3 | Rents Received (income) |
| 5 | Advertising |
| 6 | Auto & Travel |
| 7 | Cleaning & Maintenance |
| 8 | Commissions |
| 9 | Insurance |
| 10 | Legal & Professional |
| 11 | Management Fees |
| 12 | Mortgage Interest |
| 13 | Other Interest |
| 14 | Repairs |
| 15 | Supplies |
| 16 | Taxes |
| 17 | Utilities |
| 18 | Depreciation (from capital improvements — flag, don't compute, unless asked) |
| 19 | Other |

---

## 4. Operating Rules

- **Audit log everything.** After any create/edit/move, append one line to `log.md`: `- YYYY-MM-DD HH:MM — <action> — <file> — <one-line summary>`. The log is what makes the ledger trustworthy months later.
- **Keep `index.md` current.** It lists every property with its owner, status, and links. Update it whenever a property, owner, or tenant is added or changes status.
- **Frontmatter is the database.** Prose in the body is for humans; anything a report or query needs goes in frontmatter, using the schemas in `references/entity-schemas.md`.
- **Timestamps** are ISO-8601. Transaction IDs are `tx-<year>-<zero-padded sequence>` (e.g., `tx-2026-0142`) — check the year's existing transactions for the next number.
- **Don't delete financial records.** Mark errors with `status: Voided` and a note explaining why. Deleting rows is what makes auditors nervous.
- **Privacy.** Last-4 only for SSN/EIN; no full bank account numbers; tenant records hold lease terms and contact info, not background-check details.
