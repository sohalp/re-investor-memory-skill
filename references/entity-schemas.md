# OKF Entity Schemas (v0.1)

YAML frontmatter schemas for every entity type in the OKF Real Estate Ledger. Copy the relevant block when creating a new file and fill in real values. Omit optional fields you have no data for rather than inserting placeholders — empty placeholder values pollute queries.

## Contents

1. [Owner](#owner-entity)
2. [Property](#property-entity)
3. [Tenant](#tenant-entity)
4. [Vendor](#vendor-entity)
5. [Transaction](#transaction-entity)
6. [Note / Task](#note--task-entity)
7. [Portfolio Index](#portfolio-index-indexmd)
8. [Storage Config](#storage-config-storage-configmd)
9. [Audit Log](#audit-log-logmd)

---

## Owner Entity (`owners/<owner-slug>.md`)

```yaml
---
type: PropertyOwner
id: owner-<slug>
legal_name: String                # e.g., "Main Street Real Estate LLC" or "John Doe"
owner_type: LLC | Individual | Trust | S-Corp
tax_id_type: EIN | SSN
tax_id_last4: String              # last 4 digits ONLY — never store full tax IDs
contact_name: String
email: String
phone: String
mailing_address: String
owned_properties:
  - "[[properties/123-main-st]]"
timestamp: ISO-8601
---
```

Body: formation date, registered agent, operating agreement location, anything a CPA would ask for.

---

## Property Entity (`properties/<property-slug>.md`)

```yaml
---
type: Property
id: prop-<slug>
title: String
address: String
property_type: Single Family Residential | Multi-Family | Condo | Commercial | Land
status: Active | Inactive | Sold

ownership:
  primary_owner: "[[owners/main-street-llc]]"
  ownership_percentage: 100.00
  vesting_title: "Main Street Real Estate LLC"

utilities:
  electric_gas: { provider: String, account_number: String, autopay: Boolean }
  water_sewer: { provider: String, account_number: String, autopay: Boolean }
  trash: { provider: String, account_number: String, autopay: Boolean }

insurance:
  policy_number: String
  provider: String
  annual_premium: Number
  expiration_date: YYYY-MM-DD

mortgage:
  lender: String
  account_number: String
  monthly_payment: Number

current_tenant: "[[tenants/<tenant-slug>]]"   # omit if vacant
monthly_rent: Number

timestamp: ISO-8601
---
```

Body: purchase date/price, notable history, HOA details, access notes. Utility `account_number` values are the stable identifiers used to match incoming bills to properties — keep them accurate.

---

## Tenant Entity (`tenants/<tenant-slug>.md`)

```yaml
---
type: Tenant
id: tenant-<slug>
name: String
email: String
phone: String
property: "[[properties/<property-slug>]]"
status: Active | Past | Applicant

lease:
  start_date: YYYY-MM-DD
  end_date: YYYY-MM-DD             # or "month-to-month"
  monthly_rent: Number
  security_deposit: Number
  deposit_held_at: String          # bank/account nickname, not account number

timestamp: ISO-8601
---
```

Body: lease-term notes, pets, parking, move-in condition summary. Do not store background-check or credit-report contents.

---

## Vendor Entity (`vendors/<vendor-slug>.md`)

```yaml
---
type: Vendor
id: vendor-<slug>
name: String
category: Plumbing | Electrical | HVAC | Landscaping | General Contractor | Property Management | Other
email: String
phone: String
w9_on_file: Boolean
tax_classification: Sole Proprietor | LLC | Corporation
form_1099_required: Boolean        # true for unincorporated vendors paid ≥ $600/year
timestamp: ISO-8601
---
```

Body: rates, quality notes, license numbers, insurance certificate expiry. `form_1099_required` plus the year's transaction totals is what makes January 1099 prep a query instead of a scramble.

---

## Transaction Entity (`transactions/<YEAR>/<PROPERTY_SLUG>/YYYY-MM-DD-<description>.md`)

```yaml
---
type: Transaction
id: tx-<year>-<number>             # zero-padded sequence within the year, e.g. tx-2026-0142
property: "[[properties/<property-slug>]]"
owner: "[[owners/<owner-slug>]]"
date: YYYY-MM-DD
transaction_type: Income | Expense
category: Rents Received | Advertising | Auto & Travel | Cleaning & Maintenance | Commissions | Insurance | Legal & Professional | Management Fees | Mortgage Interest | Other Interest | Repairs | Supplies | Taxes | Utilities | Depreciation | Capital Improvement | Other
amount: Number                     # positive; transaction_type carries the sign
vendor: "[[vendors/<vendor-slug>]]"   # omit for income
tenant: "[[tenants/<tenant-slug>]]"   # for rent income
receipt_attached: Boolean
receipt_path: String               # relative path under assets/receipts/
status: Recorded | Voided          # never delete — void with an explanation in the body
source: String                     # e.g. "email 2026-07-03 PG&E bill", "receipt scan"
timestamp: ISO-8601
---
```

Body: line items, judgment calls (repair vs. improvement), anything an auditor or tax preparer would want explained.

---

## Note / Task Entity (`notes/active/YYYY-MM-DD-<issue-slug>.md`)

```yaml
---
type: Note
id: note-<date>-<slug>
property: "[[properties/<property-slug>]]"
tenant: "[[tenants/<tenant-slug>]]"    # if tenant-reported
vendor: "[[vendors/<vendor-slug>]]"    # if assigned
priority: Low | Medium | High | Emergency
status: Open | In Progress | Resolved
opened: YYYY-MM-DD
resolved: YYYY-MM-DD                   # set when moving to archive/
related_transaction: "[[transactions/...]]"  # if resolution cost money
timestamp: ISO-8601
---
```

Body: the issue description, communications log (dated bullets), resolution summary.

---

## Portfolio Index (`index.md`)

```yaml
---
type: PortfolioIndex
updated: ISO-8601
---
```

Body: a table of every property — slug link, address, owner link, status, current tenant, monthly rent — plus links to the current year's transaction directories. This is the ledger's front door; keep it current.

---

## Storage Config (`storage-config.md`)

```yaml
---
type: StorageConfig
primary_location: Local | Google Drive | Dropbox
sync_notes: String
backup_cadence: String
---
```

---

## Audit Log (`log.md`)

No frontmatter required. Append-only bullets, newest last:

```
- 2026-07-25 14:02 — created — transactions/2026/123-main-st/2026-07-25-abc-plumbing.md — $340 water heater repair, linked receipt
- 2026-07-25 14:03 — updated — index.md — added 456-oak-ave to registry
```
