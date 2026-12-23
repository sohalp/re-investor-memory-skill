# OKF Real Estate Ledger — Claude Skill

An AI skill for audit-ready, plain-text real estate bookkeeping and property management using Open Knowledge Format (OKF) Markdown files. Tracks properties, owners (LLCs, trusts, individuals), tenants, vendors, utilities, maintenance tasks, receipts, and produces IRS Schedule E categorized P&L reports.

Everything lives in Markdown files with YAML frontmatter — human-readable, git-friendly, and portable. No database, no proprietary app.

My agents use it every day, and I no longer need to pay for QuickBooks.

## What it does

- **Receipt ingestion** — extract date, amount, vendor, and Schedule E category from receipt scans; file the transaction and link it to property and vendor
- **Email ingestion** — log utility bills, contractor invoices, and rent confirmations; match bills to properties by account number
- **Entity management** — properties, owners, tenants, vendors with consistent schemas and wiki-style cross-links
- **Schedule E reporting** — per-property P&L organized by IRS Schedule E line numbers, with anomaly flags (missing rent, duplicates, uncategorized expenses)
- **Task tracking** — tenant requests and maintenance issues with an active/archive lifecycle
- **Audit trail** — append-only log of every change; voided-not-deleted financial records

## Install

**Claude Code:** copy this repository's folder into `~/.claude/skills/okf-real-estate-ledger/`

```bash
git clone https://github.com/sohalp/re-investor-memory-skill.git ~/.claude/skills/okf-real-estate-ledger
```

**Claude Desktop / Cowork:** download the repo and add the skill folder via Settings → Skills (or present the packaged `.skill` file to Claude and click Save skill).

## Structure

```
SKILL.md                      # The skill: workflows, rules, Schedule E mapping
references/entity-schemas.md  # YAML frontmatter schemas for every entity type
```

## License

MIT
