# Hi, I'm Iver 👋

## Hire Me / Ready-to-Use Packs

Fixed-price packs on Payhip — instant checkout, PayPal accepted:

| Pack | What you get | Price |
|---|---|---|
| **[E-Commerce Price & Stockout Automation Pack](https://payhip.com/b/s83GR)** | ecommerce-sku-intel + price-alert-engine + n8n workflow + quick-start guide | **$49 USD** |
| **[Excel/CSV Deterministic QA & Executive KPI Suite](https://payhip.com/b/qjfTL)** | sheet-doctor-mcp + sheets-kpi-dashboard + csv-diff-auditor | **$29 USD** |
| **[Custom Python / Playwright / n8n Automation Setup](https://payhip.com/b/IFOkS)** | One focused task built for you: async delivery in 48 h, 100% by chat or email | **$99 USD** |

**Free vs. packs:** every repository below is MIT-licensed and free on GitHub. The paid packs add a preconfigured bundle with ready-to-run examples, import-ready n8n workflows and quick-start deployment guides — you skip setup and go straight to results.

Store: [payhip.com/IverSantiagoRinconPrada](https://payhip.com/IverSantiagoRinconPrada) · Questions: [iversantiagorinconprada@gmail.com](mailto:iversantiagorinconprada@gmail.com)

---

**Python · SQL · Excel automation.** I build deterministic data tools for teams
that live in spreadsheets, e-commerce catalogs and n8n workflows — without
asking an LLM to read every row.

I'm a freelance automation developer based in Bogotá, Colombia (UTC-5), working
remotely with clients worldwide.

## Open-source toolkit · v0.1.0

[![CI](https://github.com/IverSantigoRinconPrada/ecommerce-sku-intel/actions/workflows/ci.yml/badge.svg)](https://github.com/IverSantigoRinconPrada/ecommerce-sku-intel/actions/workflows/ci.yml)
[![CI](https://github.com/IverSantigoRinconPrada/sheet-doctor-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/IverSantigoRinconPrada/sheet-doctor-mcp/actions/workflows/ci.yml)
[![CI](https://github.com/IverSantigoRinconPrada/playwright-n8n-bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/IverSantigoRinconPrada/playwright-n8n-bridge/actions/workflows/ci.yml)

> ✅ `sheet-doctor-mcp` is listed in the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.IverSantigoRinconPrada%2Fsheet-doctor-mcp) (verified namespace `io.github.IverSantigoRinconPrada/sheet-doctor-mcp`, active v0.1.0), on [Glama](https://glama.ai/mcp/servers/IverSantigoRinconPrada/sheet-doctor-mcp) (TDQS **A** · 3.7/5, tools graded A/B) and on [LobeHub](https://lobehub.com/mcp/iversantigorinconprada-sheet-doctor-mcp).

### Spreadsheets, QA and reporting
- **[sheet-doctor-mcp](https://github.com/IverSantigoRinconPrada/sheet-doctor-mcp)** — deterministic Excel/CSV cleaner, validator and consolidator with a FastMCP server, agent skill and auditable QA reports.
- **[data-quality-observatory](https://github.com/IverSantigoRinconPrada/data-quality-observatory)** — profiling, JSON expectation suites, drift detection (PSI/total-variation) and lineage tracking with SQLite history, FastMCP tools and Excel reports.
- **[csv-diff-auditor](https://github.com/IverSantigoRinconPrada/csv-diff-auditor)** — row- and cell-level CSV/XLSX diff on a key column, exported as a formatted audit workbook.
- **[sheets-kpi-dashboard](https://github.com/IverSantigoRinconPrada/sheets-kpi-dashboard)** — raw sales data to an Excel KPI dashboard (native charts and live formulas) plus Google Sheets-ready CSVs and an Apps Script template.

### E-commerce intelligence
- **[ecommerce-sku-intel](https://github.com/IverSantigoRinconPrada/ecommerce-sku-intel)** — matches EAN/MPN/SKU across Shopify, WooCommerce and VTEX public catalogs; SQLite snapshots, price gaps, stockouts and executive Excel reports.
- **[price-alert-engine](https://github.com/IverSantigoRinconPrada/price-alert-engine)** — price and stock alert rules over periodic snapshots with cooldown de-duplication, SQLite history and an importable n8n workflow.

### n8n and browser automation
- **[playwright-n8n-bridge](https://github.com/IverSantigoRinconPrada/playwright-n8n-bridge)** — a Playwright/Python worker behind a SQLite webhook bridge for n8n: idempotent jobs, deterministic extraction, two n8n templates, FastMCP tools and Excel/JSON reports.

### Data warehousing
- **[sql-warehouse-lite](https://github.com/IverSantigoRinconPrada/sql-warehouse-lite)** — single-file SQLite warehouse: raw → staging → star schema, hash-idempotent incremental loads, SQL KPIs, data-quality checks and an Excel report.

Every repository ships an **offline demo**, an **MIT license** and a pytest
suite. Together they have **399 passing tests** (verified December 2026), and
three of them include **FastMCP servers** ready for Claude, Cursor and other
MCP clients.

### Output previews
Real demo output, straight from the generated workbooks:

![sheets-kpi-dashboard — KPI by Month](assets/previews/sheets-kpi-dashboard.png)

![ecommerce-sku-intel — Price Comparison](assets/previews/ecommerce-sku-intel.png)

![csv-diff-auditor — Diff Summary](assets/previews/csv-diff-auditor.png)

## Need a custom version?

I take on freelance projects around:

- public catalog extraction (Shopify, WooCommerce, VTEX) and cross-store SKU/price matching;
- spreadsheet cleanup, validation and Excel reporting automation;
- n8n workflows that need real browser automation or deterministic Python behind them;
- small SQLite/SQL data warehouses and repeatable ETL.

**Hire me:** [Fiverr](https://www.fiverr.com/iverrincon) · **Email:** [iversantiagorinconprada@gmail.com](mailto:iversantiagorinconprada@gmail.com)

For bugs and questions, open an issue in the relevant repository.