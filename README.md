# Maillon PO — B2B Purchase Orders to WooCommerce HPOS & PrestaShop 8/9

Convert B2B Purchase Orders (**PDF, Excel `.xlsx`, `.csv`/`.tsv`, Email, and cXML `OrderRequest`**) into verified WooCommerce HPOS orders — **100% local PHP parsing, zero external API keys required**.

- **Live interactive browser demo (FR / EN):** [po.maillonapp.fr](https://po.maillonapp.fr/en/)
- **Direct WooCommerce plugin `.zip` (GPLv2+):** [Download maillon-po.zip](https://po.maillonapp.fr/downloads/maillon-po.zip)
- **WordPress.org slug:** `maillon-po` (under review, WP 6.5+ / 7.1, WooCommerce 8.5+, PHP 8.0+)
- **Companion B2B PunchOut Gateway (cXML / SAP OCI / CIF 3.0):** [maillonapp.fr](https://maillonapp.fr/en/)

---

## Key Features

- **100% Local Server Parsing:** Native PHP parsers for `.xlsx` (`ZipArchive` + `SimpleXML`), `.csv`/`.tsv`, digital `.pdf` text streams, cXML `OrderRequest` (anti-XXE safe), and plain-text emailed POs. Zero third-party SaaS dependencies.
- **Per-Customer SKU Alias & Pack Multiplier Memory (`wp_maillon_po_mappings`):** Map a buyer's internal ERP code (e.g. `BYG-EPI-09` -> `EPI-GANT-09`, carton `x12`) once; every repeat PO matches automatically.
- **Pre-Order Financial & Stock Guardrails:** Duplicate PO check (HPOS `_maillon_po_number`), >1% price discrepancy alerts, header total verification, and live stock warnings.
- **Multi-Server Private Upload Vault:** Randomized 32-char hex filenames, magic-byte validation, Apache `.htaccess` + IIS `web.config` + `index.php` guards, optional `MAILLON_PO_VAULT_DIR` above-webroot storage, copy-paste Nginx rule in Settings, and optional automatic deletion after order creation.
- **Logged-in B2B Customer Portal (`[maillon_po_upload]`):** Role-restricted upload portal with WordPress nonces, daily rate limits, and admin queue notifications.
- **Optional WordPress 7.0 Core AI Client (`wp_ai_client_prompt()`):** Disabled by default. When enabled on WP 7.0+, image-only scanned PDFs delegate OCR to the site-level provider under **Settings -> Connectors** — Maillon PO stores zero AI keys and makes zero direct third-party AI HTTP calls.
- **Optional Email-to-Order Cloudflare Worker (`0 €/mois`):** Forward buyer emails via Cloudflare Email Routing directly into `POST /wp-json/maillon-po/v1/inbound-email` with Web Crypto **HMAC-SHA256** signatures, 5-minute replay protection, and SSRF filtering.

---

## Installation

1. Download [`maillon-po.zip`](https://po.maillonapp.fr/downloads/maillon-po.zip).
2. In WordPress Admin go to **Plugins -> Add New -> Upload Plugin**, upload `maillon-po.zip`, and click **Activate**.
3. Open **WooCommerce -> Maillon PO -> Import & Review** (or try the [Interactive Browser Workbench](https://po.maillonapp.fr/en/) in your browser).

## License

**GPLv2 or later** — see `LICENSE`.
