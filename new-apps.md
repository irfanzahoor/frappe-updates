# New Frappe / ERPNext Apps — Useful Ones Only

Every new app found during daily research, in one place. Only apps that can actually help an ERPNext user or developer are listed here — with what it does, why it helps, **and the GitHub link + install command, so you don’t waste time finding it**.

## 2026-12-31

### Automatio Web Research (automatio_web_research) — AI web research on ERPNext records, answer as a comment

- **What:** MIT app for Frappe Framework 15 and 16 (repo created 30 Dec 2026). Open a customer, supplier, lead, opportunity, prospect or contact, press **Ask Automatio**, ask a plain-words question; an AI agent researches it on the web and the sourced answer is added to the record as a comment, with a bell notification. **Automatio Task** lists questions/answers/usage; answers arrive via the site scheduler; a repeated start does not pay twice.
- **Why it helps:** Sales/procurement research stays on the ERPNext record with sources, instead of browser tabs and pasted notes — a small, demoable AI add-on for sales teams and CRM lead/deal work.
- **Note:** Brand-new, 0 stars. Needs an automatio.ai account/API key (1,000 free credits to start, paid plans from $18/month per README; every question uses credits). Record details (names, job title, website, industry, place) are sent only if ticked, with exact text shown first; email/phone/notes never sent. Scope and cap the key, limit who can create an Automatio Task, staging first.
- **GitHub:** https://github.com/automatio-co/automatio_web_research
- **Install:** `bench get-app https://github.com/automatio-co/automatio_web_research` then `bench --site <site> install-app automatio_web_research` (API key in **Automatio Settings**; scheduler enabled)
- **Source:** https://github.com/automatio-co/automatio_web_research

## 2026-12-30

### Deal Room (deal_room) — share an ERPNext Quotation as a private sales-room page instead of a PDF

- **What:** MIT app for Frappe 16 + ERPNext 16 (CRM not required), early release, repo created 29 Dec 2026. Create a room from a submitted Quotation; the customer gets a personal, passwordless, expiring/revocable link (only a hash stored) instead of a PDF. Amounts come from ERPNext, never recalculated; one link survives revisions (published by the seller); documents/videos beside the quotation; questions, change requests and acceptance tied to the exact version; seller-side visit tracking (first/return visit, device, estimated section time, opened documents). Customer page in English/Turkish, phone-friendly.
- **Why it helps:** Quotation follow-up with a signal — know when the client opened the quote and what they read, with acceptance attached to the right version. Pairs with a quotation-agent workflow: draft, approve, then track the response.
- **Note:** Early release, 0 stars. Acceptance is a recorded declaration, not a qualified e-signature, and does not create a Sales Order; replies are not emailed; visible time is an estimate. HTTPS required; keep link tokens out of Nginx access logs; choose tracking/privacy mode (Notice Only default, Ask First, Off) to fit local law.
- **GitHub:** https://github.com/logedosoft/deal-room
- **Install:** `bench get-app https://github.com/logedosoft/deal-room --branch version-16` then `bench --site <site> install-app deal_room`, `bench build --app deal_room`, restart bench
- **Source:** https://github.com/logedosoft/deal-room

### PunchCore (punchcore) — biometric attendance, exception approval and overtime payroll for Frappe HR v16

- **What:** MIT app for Frappe/ERPNext/Frappe HR v16, repo created 29 Dec 2026. Token-authenticated punch API queues biometric check-ins (Redis/RQ) into idempotent Employee Checkins, isolating bad records in Error Log. Daily exception job flags missing punch-out, weekday overtime (1.5x) and holiday overtime (2.0x) against Shift/Holiday List assignments as draft Attendance Exceptions; HR approval writes verified OUT punches back. Salary Slip hooks inject approved overtime (`base / 240`), lock paid exceptions on submit, unlock on cancel. Analytics report + 4 integration tests; core HRMS untouched.
- **Why it helps:** The standard biometric-attendance chain for manufacturing/trading clients — duplicate/missed punches, auditable HR corrections, overtime into payroll without spreadsheets — as a ready demo instead of per-site custom code.
- **Note:** Brand-new, 0 stars, single author. Overtime multipliers and the /240 divisor are built in — confirm against client policy/law. Needs Attendance Device IDs, Shift Type + Holiday List, `Overtime Pay` Salary Component and submitted Salary Structure/Assignment set up first. Test on staging with real punch samples.
- **GitHub:** https://github.com/yashkarpe27/punchcore
- **Install:** `bench get-app https://github.com/yashkarpe27/punchcore --branch version-16` then `bench --site <site> install-app punchcore`, `bench --site <site> migrate`, `bench --site <site> clear-cache`
- **Source:** https://github.com/yashkarpe27/punchcore


### Raven Desktop — native Mac/Windows chat client for Raven workspaces

- **What:** MIT Electron app (v0.8.0, repo created 30 Dec 2026) for Raven, Frappe's team chat: sign in to any Raven workspace by its address. Channels, DMs, threads, live updates, mentions, reactions, polls, files/images, voice notes, ERP document cards, desktop notifications with Do Not Disturb, search, saved/pinned/scheduled messages, private local notes, offline recent chats, 17 themes. Networking runs in the main process; the session cookie never reaches the UI and only a fixed list of Frappe/Raven methods can be called.
- **Why it helps:** Raven inside Desk only gets checked when Desk is open — a desktop client with notifications makes it usable as a team's main chat, the missing piece when pitching Raven instead of WhatsApp groups for internal coordination.
- **Note:** Brand-new, single author. Installers are not code-signed yet and come via Google Drive, not GitHub Releases — build from source or trial on a test site; never type production passwords into an unsigned third-party build. Some features need extra server DocTypes. Desktop client, not a bench app; the site only needs Raven.
- **GitHub:** https://github.com/syedhaseeb16/raven-desktop
- **Install:** No bench install — Mac/Windows download from the repo README, or `git clone https://github.com/syedhaseeb16/raven-desktop.git` and build with Node 22+
- **Source:** https://github.com/syedhaseeb16/raven-desktop

### foss_price_tags — markup repricing on goods receipt + price tags/barcode labels for ERPNext v16

- **What:** AGPL-3.0 Frappe/ERPNext v16 app (repo created 30 Dec 2026). Markup % per Item Group; on Purchase Receipt submit (or Purchase Invoice with Update Stock) the default price list selling price becomes valuation cost x (1 + markup). Price lists declare prices with/without VAT and tags follow that tax rule; where a sale could charge different tax, printing is refused and items are named. Price Tag 65x37 (21/A4) and Label 58x40 roll labels with EAN-13/Code 128 barcodes.
- **Why it helps:** Retail/trading clients reprice by hand after every purchase and margin leaks when shelf prices lag cost. Markup-on-receipt plus ready tags is the counter workflow they ask for, and it pairs with a POS demo.
- **Note:** Brand-new, 0 stars. Prices move down as well as up, last row wins, cancelling a receipt does not restore the old price. Customer prices/Pricing Rule discounts are not on the tag. Barcode PDFs need Chromium on the server. Staging first.
- **GitHub:** https://github.com/tasmail/foss_price_tags
- **Install:** `bench get-app https://github.com/tasmail/foss_price_tags` then `bench --site <site> install-app foss_price_tags`
- **Source:** https://github.com/tasmail/foss_price_tags

## 2026-12-29

### ProcureAwesome (procureawesome) — one fast purchasing screen for ERPNext v16, Pakistan retail tax columns

- **What:** GPL-3.0 Vue.js app announced on the Frappe Forum 28 Dec 2026 (repo created 28 Dec, branch `version-16`, tested on ERPNext 16.64): Purchase Order, Purchase Receipt and Purchase Invoice on one keyboard-driven screen over normal ERPNext documents. Barcode/Enter entry, Procurement Profile (users/companies/warehouses/item groups), Order → Receipt → Invoice or Order → Invoice with Update Stock, per-row trade discount/GST/advance tax/special discount, last purchase + vendor rates, stock and gross profit while entering, optional sale/MRP price-list update on submit, optional order-discount/GST/advance-tax account posting per company, switchable print formats.
- **Why it helps:** Tax columns follow retail practice in Pakistan — the long supplier bills super stores and trading clients enter daily, without the standard forms' click load. A ready buying-side demo to match POS Awesome on the selling side for NexTash retail/trading implementations.
- **Note:** Early release, brand-new repo (4 commits, 0 stars), not affiliated with POS Awesome. No purchase returns, batch/serial entry, rejected quantity or landed costs yet; does not use core item discount/Pricing Rule/Item Tax Template. Back up, test site first.
- **GitHub:** https://github.com/ggraza/procureawesome
- **Install:** `bench get-app https://github.com/ggraza/procureawesome --branch version-16` then `bench --site <site> install-app procureawesome`, `bench build --app procureawesome`, `bench restart`
- **Source:** https://discuss.frappe.io/t/introducing-procure-awesome-a-fast-purchasing-screen-for-erpnext-v16/166591

## 2026-12-28

### Frappe Watchtower (watchtower) — live intrusion alerts, daily security score and secret-rotation tracking

- **What:** Free MIT-licensed app by Yasir Shaikh, announced on the Frappe Forum 28 Dec 2026 (repo created 27 Dec, v0.1.0). Runs inside a Frappe v16 site (Frappe Cloud or self-hosted): live alerts in the desk and by email/Slack/Telegram for new admins/privileged roles, new API keys, Server/Client Scripts, 2FA turned off, weakened settings, webhooks/OAuth/LDAP changes, bulk deletions, risky public files, password guessing/spraying, new-IP admin logins and impersonation. Two or more different risky changes within 60 minutes raise one Critical "possible attack in progress" alert. Daily 17-check security score with fix links, dashboard at `/watchtower`, stored-secrets rotation tracking via salted fingerprints (values never stored/shown/sent), and a Frappe Cloud "Report to Frappe" ticket drafter.
- **Why it helps:** Built directly after the 23 Dec 2026 Frappe Cloud incident — turns Frappe's after-the-fact Activity Log checks into alerts within minutes, and proves when each stored secret was last rotated. A natural monitoring layer for a NexTash security-hardening offer on v16 client sites.
- **Note:** Brand-new v0.1.0, single author, not made/endorsed by Frappe Technologies. Frappe Framework v16 only (Python 3.14+, Node 24+); v15 sites cannot use it as released. It decrypts stored Password fields to fingerprint them — review the source, test on a staging/test site first, pin the `v0.1.0` tag. Not a replacement for Frappe's rotation checklist.
- **GitHub:** https://github.com/skyasir/watchtower
- **Install:** `bench get-app https://github.com/skyasir/watchtower --branch v0.1.0` then `bench --site <site> install-app watchtower`
- **Source:** https://discuss.frappe.io/t/frappe-watchtower-know-about-an-attack-on-your-site-in-minutes-not-hours/166581

## 2026-12-27

### DayBox Adapter (daybox_adapter) — native desktop POS till for ERPNext v16

- **What:** GPL-3.0 Frappe app created 27 Dec 2026 connecting the DayBox native desktop POS till (macOS today) to ERPNext v16: sells, takes payments and closes shifts live against the site, with sales landing as normal ERPNext Sales Invoices and POS Opening/Closing Entries. One-click demo shop in the Mac app; same demo server runs via Docker.
- **Why it helps:** Retail clients who find the browser POS heavy on counter hardware get a native till that still posts standard ERPNext documents — no parallel sales ledger to reconcile, and the demo makes it easy to show before committing.
- **Note:** Brand-new, 0 stars. Till is macOS-only today and a separate signed/notarised download from the repo Releases; Frappe Cloud custom apps need a private bench. Test with the demo/dev site first.
- **GitHub:** https://github.com/tridz-dev/daybox_adapter
- **Install:** `bench get-app https://github.com/tridz-dev/daybox_adapter` then `bench --site <site> install-app daybox_adapter`, `bench --site <site> migrate`, `bench restart`
- **Source:** https://github.com/tridz-dev/daybox_adapter

## 2026-12-24

### Workshop & Dealership ERP (workshop_dealership) — automotive workshop, service bays, parts store and vehicle dealership

- **What:** MIT ERPNext v16 app by A1ITS: live workshop control board + shop-floor TV wallboard (pricing hidden), 16-point vehicle check-in/outgoing QC with PDF gate passes, WhatsApp quote-approval links, post-service CSI survey with low-score alerts and technician leaderboard, serialized parts warranty tracking, trade-in/deal jackets, built-in staff training/SOP hub. Standalone or with fleet_roadcall.
- **Why it helps:** A ready automotive vertical demo for workshops/dealerships — job-card board, inspections and WhatsApp approvals without building from scratch.
- **Note:** Repo created 18 Dec 2026, announced 24 Dec, 0 stars. SA defaults (SA ID, FICA/NaTIS, SARS 15% VAT) need localisation. Test on a dev site first.
- **GitHub:** https://github.com/ravi854/workshop_dealership
- **Install:** `bench get-app https://github.com/ravi854/workshop_dealership --branch version-16` then `bench --site <site> install-app workshop_dealership`
- **Source:** https://discuss.frappe.io/t/automotive-workshop-dealership-erp-fleet-managed-maintenance-24-7-roadcall/166539

### Fleet & 24/7 Roadcall (fleet_roadcall) — fleet maintenance, spend control and breakdown dispatch

- **What:** MIT ERPNext v16 app by A1ITS: 24/7 roadcall command center (contract check, depot ETA, job-card/tow-PO dispatch), zero-login driver SOS with GPS, offline pre-trip DVIR inspections auto-raising defect tickets, managed-maintenance triggers from km/month/GPS/fuel logs, spend-control limits with VMRS benchmarks, merchant portal with e-sign, GPS tracker webhook (Teltonika/Traccar/Webfleet/Cartrack/MiX), cost-per-km and vehicle P&L.
- **Why it helps:** Transport/logistics clients get maintenance intervals, breakdown response and cost-per-km in one demo instead of custom development.
- **Note:** Repo created 19 Dec 2026, announced 24 Dec, 0 stars. Rand limits/VMRS are SA defaults; GPS features need compatible trackers. Test on a dev site first.
- **GitHub:** https://github.com/ravi854/fleet_roadcall
- **Install:** `bench get-app https://github.com/ravi854/fleet_roadcall --branch version-16` then `bench --site <site> install-app fleet_roadcall`
- **Source:** https://discuss.frappe.io/t/automotive-workshop-dealership-erp-fleet-managed-maintenance-24-7-roadcall/166539

### B2B/B2C Storefront (promo_theme) — retail + wholesale e-commerce on ERPNext Webshop

- **What:** MIT ERPNext v16 app by A1ITS extending Webshop: B2C checkout plus B2B request-a-quote with tiered bulk discounts, Google Merchant Center feed, Product JSON-LD, GA4/Google Tag and Meta Pixel, captcha-protected quote/merchant APIs wired into CRM and Quotations.
- **Why it helps:** Wholesale quote flow on a retail storefront, with the SEO/marketing plumbing clients usually find missing after go-live.
- **Note:** Repo created 22 Nov 2026, announced 24 Dec, 0 stars. Built for South Africa (SARS VAT, Payfast/Bob Go pairing) — swap payments/courier/tax for other markets. Test on a dev site first.
- **GitHub:** https://github.com/ravi854/promo_theme
- **Install:** `bench get-app https://github.com/ravi854/promo_theme --branch version-16` then `bench --site <site> install-app promo_theme`
- **Source:** https://discuss.frappe.io/t/erpnext-v16-e-commerce-b2b-b2c-storefront-payfast-gateway-sage-teal-theme/166540

## 2026-12-23

### ArabyBot (arabybot) — WhatsApp template messages from any ERPNext document, no code

- **What:** MIT Frappe app (v15/v16; ERPNext, HRMS or Frappe alone) that sends Meta-approved WhatsApp templates from any document — submitted Sales Invoice with PDF link, Delivery Note shipped, Payment Entry received, due-date reminders. Rules are Desk configuration (document + moment + condition + template + `{field}` values), no code; per-message references stop double-sends, delivery/read/failure is logged, and a broken rule never blocks the document save. CI on Frappe 15/16 and ERPNext.
- **Why it helps:** WhatsApp invoice/payment reminders are a top client ask in Pakistan; this makes it setup instead of custom code per client, custom DocTypes included. Weigh against the official `frappe/whatsapp` route (CRM v16.10.0, Helpdesk v16.4.0) per client.
- **Note:** Brand-new — created 23 Dec 2026, 0 stars. Needs a paid ArabyBot account with Developer tools + Meta-approved templates; `{pdf_link}` is a share link anyone with the message can open until expiry, site must be internet-reachable. Test on your own number first.
- **GitHub:** https://github.com/arabybot/frappe-arabybot
- **Install:** `bench get-app https://github.com/arabybot/frappe-arabybot` then `bench --site <site> install-app arabybot`
- **Source:** https://github.com/arabybot/frappe-arabybot

## 2026-12-17

### Frappe Provisioning (frappe_provisioning) — configuration as code for Frappe apps

- **What:** Apache-2.0 developer tool: declare site configuration in JSON manifests kept in Git, preview with `provisioning plan`, apply through Frappe's native APIs, and detect drift when a site changes by hand. Manages Custom Fields, Property Setters, documents, Single DocTypes and child tables (replace/merge/append), with dependencies between resources and per-resource policies (`default` create-if-missing, `managed` reconcile, `validate` report-and-block). Runs as an installed Frappe app via Bench or embedded as a Python library. CI on Frappe v15.130.1 and v16.65.0; current release v0.6.0.
- **Why it helps:** NexTash keeps custom fields and settings across many client sites in fixtures, patches and memory. A plan/apply manifest makes "what will change on this site" reviewable in Git before anything is written, and hand-edits on a client site show up as drift in the next plan instead of during an upgrade.
- **Note:** Pre-1.0 — pin `--branch v0.6.0`, review release notes before upgrading, start on a development site. Repo created 11 Dec 2026, 1 star, but substantial (docs, tests, 7 releases in week one). Install/migrate does not auto-apply manifests.
- **GitHub:** https://github.com/DEV-ASSESSORIA-TECH/frappe-provisioning
- **Install:** `bench get-app --branch v0.6.0 https://github.com/DEV-ASSESSORIA-TECH/frappe-provisioning` then `bench --site <site> install-app frappe_provisioning`
- **Source:** https://discuss.frappe.io/t/introducing-frappe-provisioning-configuration-as-code-for-frappe-apps/166404

## 2026-12-15

### Shopify Integration (shopify_integration) — Shopify orders in ERPNext with exact sales tax for TaxJar

- **What:** ERPNext v16 app by UnifyXperts: each new Shopify order becomes a submitted Sales Order (exact Shopify tax copied, never recalculated), POS orders get Delivery Note/Sales Invoice with serial numbers; opt-in shipment tracking back to Shopify, Payment Entries, invoicing, payouts with Journal Entries, stock sync, order-edit amendments, auto-create missing records, and TaxJar handling with Frappe's TaxJar Integration app. Guided five-step store setup; GraphQL Admin API.
- **Why it helps:** Shopify-to-ERPNext is a top integration ask and tax mismatch is the usual failure — exact-tax copy plus opt-in features is a credible fixed-price offer for US-facing Shopify clients.
- **Note:** GPL-3.0, created 14 Dec 2026, 0 stars — brand-new but substantial (CI, wiki). Needs v16, Python 3.14, scheduler, Shopify Admin API token. Test on a dev store first.
- **GitHub:** https://github.com/UnifyXperts/Shopify_Integration
- **Install:** `bench get-app https://github.com/UnifyXperts/Shopify_Integration --branch version-16` then `bench --site <site> install-app shopify_integration`
- **Source:** https://github.com/UnifyXperts/Shopify_Integration

### Tremol Fiscalization (tremol_fiscalization) — Tremol TIMS fiscal-device integration for ERPNext v16

- **What:** MIT app connecting ERPNext v16 Sales Invoices to Tremol TIMS fiscal devices (Kenya) via ZFPLabServer; disabled by default, Redis locks against concurrent device commands, scheduler flags stuck transactions as Uncertain for manual reconciliation; staging checklist for invoices, credit notes, cancellation and timeouts.
- **Why it helps:** Fiscal-device compliance is a legal gate for Kenyan retail/POS; extends NexTash's localisation shelf (FBR, ZATCA, Peppol) into East Africa.
- **Note:** MIT, created 14 Dec 2026, 0 stars — brand-new. Secure the Lab Server on a trusted network; staging-test with the actual device before enabling (synchronous on submit/cancel).
- **GitHub:** https://github.com/pius-mn/tremol-fiscalization
- **Install:** `bench get-app https://github.com/pius-mn/tremol-fiscalization --branch version-16` then `bench --site <site> install-app tremol_fiscalization`
- **Source:** https://github.com/pius-mn/tremol-fiscalization

### Japan Workplace (japan_workplace) — Japanese workplace practices on Frappe v16

- **What:** GPL-3.0 Lifegence app: facility booking, ringi approval workflows with date-sealed printouts, circulation/surveys, bulletin board, group schedule, employee directory, whereabouts/phone memos, LINE clock-in and expense claims — on standard User/Employee/Company masters. Optional HR, Raven, japan_hr_compliance.
- **Why it helps:** Ringi and circulation are how decisions move in Japanese companies — a ready suite lets NexTash say yes to Japan-facing rollouts.
- **Note:** GPL-3.0, created 15 Dec 2026, 0 stars — brand-new, Japanese-first UI/docs. Requires Frappe/ERPNext v16.
- **GitHub:** https://github.com/lifegence/japan_workplace
- **Install:** `bench get-app https://github.com/lifegence/japan_workplace` then `bench --site <site> install-app japan_workplace`
- **Source:** https://github.com/lifegence/japan_workplace

## EasyPost Shipping (easypost_shipping) — carrier rates, labels and tracking in ERPNext via EasyPost

- **What:** ERPNext v16 app by UnifyXperts (same author as this morning's Shopify Integration). Make a Shipment from a Delivery Note, fetch all your EasyPost carrier rates in one table, pick one and the app buys the label and writes carrier + tracking number back to the Delivery Notes; one PDF with a label page per parcel (4x6, 4x8 or 8.5x11), refunds, signed tracking webhook (updates within a minute, daily otherwise), Completed status when all parcels are delivered, tracking emails, shipping estimates on Quotation/Sales Order, customer shipping accounts and markup on shipping charges — each option off until enabled in EasyPost Settings.
- **Why it helps:** US-facing ERPNext sellers live on carrier labels; this pairs with the morning's Shopify app into one "store to doorstep" offer — orders in, labels out, tracking back to the customer, all inside ERPNext.
- **Note:** GPL-3.0, created 15 Dec 2026 (06:39 UTC), 0 stars — brand-new but substantial (CI, wiki user guide). Use either this or frappe/erpnext-shipping on a site, not both — it replaces Shipment Tracking Status options with EasyPost statuses. Needs an EasyPost account; test label purchase in EasyPost test mode first.
- **GitHub:** https://github.com/UnifyXperts/EasyPost_Shipping
- **Install:** `bench get-app https://github.com/UnifyXperts/EasyPost_Shipping --branch version-16` then `bench --site <site> install-app easypost_shipping`
- **Source:** https://github.com/UnifyXperts/EasyPost_Shipping

### Approval Matrix (approval_matrix) — amount-based, multi-level approvals for ERPNext

- **What:** MIT app for Frappe/ERPNext v16: approval rules by amount, company and department for any submittable document (Purchase Orders, invoices, payments, Journal Entries, Expense Claims, custom DocTypes) — submit is blocked until the required levels approve. Approvals are tied to content: change the amount, party, bank account or items (even a same-total swap like 1×100 → 2×50) and the approval no longer counts. Separation of duties (creators cannot approve their own documents, even via a stand-in), dated stand-ins for leave, notifications/reminders, full audit trail on the document timeline, a Pending Approvals report, and English + Arabic (RTL) UI.
- **Why it helps:** "PO above X needs manager, above Y needs finance too" is one of the most common ERPNext customisation asks, and stock Workflow makes it a state/transition maze. This turns it into rules a finance manager can read and change — a ready answer for Gulf/Arabic and Pakistani clients alike.
- **Note:** MIT, created 15 Dec 2026 (11:23 UTC), 0 stars — brand-new, with CI, screenshots and a demo-data command for dev sites. Reminders need the scheduler; emails need a default outgoing account. Test the blocked-submit path on staging before enabling on live documents.
- **GitHub:** https://github.com/Mernakhalil/approval_matrix
- **Install:** `bench get-app https://github.com/Mernakhalil/approval_matrix` then `bench --site <site> install-app approval_matrix`
- **Source:** https://github.com/Mernakhalil/approval_matrix

### Go-Live Migration Checker (migration_checker) — rehearse an ERPNext data migration before go-live

- **What:** MIT app for Frappe/ERPNext v16 that treats opening-data migration as one unit: seven Excel files (customers, suppliers, items, unpaid sales/purchase invoices, opening stock, trial balance) with auto-matched English/Arabic headings. Check Files lists mistakes with row numbers without touching data; Rehearse really imports everything, compares every balance line-by-line with the old system (receivables/payables/stock must equal the trial balance, Temporary Opening must end at zero), then undoes it; Import keeps the data only if it passes — all or nothing, and importing with a difference requires a written reason. Duplicate detection (including Arabic spelling variants), old-system codes keep working, and a printable sign-off sheet for finance/operations.
- **Why it helps:** Opening balances are where go-lives quietly go wrong and surface weeks later. A rehearsal + sign-off sheet is exactly the artefact that makes a NexTash migration look professional and de-risks cut-over day.
- **Note:** MIT, created 15 Dec 2026 (11:53 UTC), 0 stars — brand-new, with CI and sample data. Needs background workers; migration users need the Migration Manager role plus create permissions for the records imported. Rehearse on a staging copy first.
- **GitHub:** https://github.com/Mernakhalil/migration_checker
- **Install:** `bench get-app https://github.com/Mernakhalil/migration_checker` then `bench --site <site> install-app migration_checker`
- **Source:** https://github.com/Mernakhalil/migration_checker

### Espresso (frappe_espresso) — typed document helpers, type exporter and Semgrep rules for Frappe

- **What:** MIT developer library by Gaia Family, open-sourced and announced on the Frappe Forum today (15 Dec). `espresso.get_doc(Note, name)` returns the Note controller class instead of an untyped Document, so mypy and the editor know every field; a type exporter writes field types and Select enums into controllers when a DocType is saved; Semgrep rules flag untyped document loaders and risky Frappe calls; `sendmail` logs every email as a Communication. Adds no DocTypes, so installing it changes no site data. Tested on Frappe 15 and 16 (MariaDB and Postgres), Python 3.11+.
- **Why it helps:** Field-name typos and wrong-type assignments are a whole class of Frappe bugs that only fail at runtime. Typed helpers + lint rules catch them in the editor/CI — directly useful for NexTash custom apps and for Irfaan's own code quality story.
- **Note:** MIT, repo created 20 Nov 2026, 7 stars, announced 15 Dec; status beta — until 1.0 a minor release can change the API (changelog lists changes). Pin the version (README installs `--branch v0.2.0`) and list it in `required_apps` with the org prefix.
- **GitHub:** https://github.com/gaia-family/frappe_espresso
- **Install:** `bench get-app https://github.com/gaia-family/frappe_espresso --branch v0.2.0` then `bench --site <site> install-app frappe_espresso`
- **Source:** https://discuss.frappe.io/t/espresso-typed-document-helpers-a-type-exporter-and-semgrep-rules-for-frappe/166373

## 2026-12-14

### Commera (commera) — open-source storefront + merchant dashboard for ERPNext

- **What:** Turns an ERPNext site into a complete online shop. Shoppers get a fast, bilingual (EN/AR, RTL-ready), themeable server-rendered storefront (Jinja/Tailwind/Alpine, SEO-friendly, sitemap + `llms.txt`); shop staff get a Vue 3 + Frappe UI merchant dashboard at `/commera` (orders, products/variants, customers, collections, analytics, theme/navigation editing with live preview). ERPNext stays the system of record for stock, pricing, tax and accounting. Payments via the bundled `bwh_payments_core` library: Razorpay (India), Stripe (worldwide), Telr (GCC), Tabby BNPL (MENA), cash on delivery with its own fee/threshold; idempotent gateway callbacks. Shipping via Shiprocket (India) and AfterShip (global), extensible through a `shipping_providers` hook. Returns/refunds, style-attribute variant configurator, search index, GA4 + Meta pixel with numbers read back into the dashboard.
- **Why it helps:** E-commerce on ERPNext usually means a separate storefront platform and endless catalogue/stock reconciliation. Commera keeps one copy of everything, and the GCC/MENA payment options (Telr, Tabby, COD) plus Arabic RTL storefront fit NexTash's Pakistan + Gulf market directly — a credible fixed-price "ERPNext + online shop" offer.
- **Note:** AGPL-3.0 (license.txt), created 14 Dec 2026 (03:32 UTC), 0 stars — brand-new public repo by BWH Tech, but a substantial, screenshot-documented app. Requires Frappe/ERPNext >=16 and Frappe Builder >=1.40. Test on a dev bench with COD first before quoting it to a client.
- **GitHub:** https://github.com/callmevan1120/commera
- **Install:** `bench get-app https://github.com/callmevan1120/commera` then `bench --site <site> install-app commera` (needs Builder installed)
- **Source:** https://github.com/callmevan1120/commera

### Green E-Invoicing KSA (green_einvoicing_ksa) — Saudi ZATCA Phase 1 + 2 for ERPNext

- **What:** Free MIT ZATCA (Fatoora) e-invoicing for ERPNext v15/v16, by the same Green Digitize author as yesterday's Green E-Invoicing FBR (Pakistan) and Green Expense. Phase 1 QR on every invoice; Phase 2 UBL 2.1 XML, hash chain, XAdES signature, clearance of Standard (B2B) and reporting of Simplified (B2C) invoices, credit/debit notes, Sales + POS Invoice including POS returns. Guided onboarding from the Company form (Sandbox/Simulation/Production, OTP from Fatoora portal, secrets in encrypted Password fields, System Manager only). Auto or manual submission, accepted invoices never sent twice, issued invoices locked with corrections via credit/debit note, bilingual EN/AR A4 + 80mm thermal print formats, Saudi VAT 15% templates prepared automatically, Green VAT Summary + Green ZATCA Status reports.
- **Why it helps:** ZATCA Phase 2 is a hard legal requirement for Saudi clients, and this is a second MIT option alongside NBrain MENA Compliance (6 Dec) — with guided onboarding and POS support. Together with the FBR app, NexTash can now pitch Pakistan + Saudi e-invoicing from the same author's suite.
- **Note:** MIT, created 13 Dec 2026 — catch-up: yesterday's evening run checked the empty `green_einvoicing_zatca` repo and missed this one, which has the real code. Validate against ZATCA sandbox on a dev bench before promising compliance.
- **GitHub:** https://github.com/greendigitize/green_einvoicing_ksa
- **Install:** `bench get-app https://github.com/greendigitize/green_einvoicing_ksa.git` then `bench --site <site> install-app green_einvoicing_ksa`
- **Source:** https://github.com/greendigitize/green_einvoicing_ksa

### Dev Grab (dev_grab) — copy Desk element context for AI coding agents

- **What:** Dev-only element grabber for Frappe Desk, active only when `developer_mode` is on. `Ctrl+Shift+X` toggles grab mode; click any element to copy its context (route, doctype, docname, fieldname, fieldtype, label, section, tab, button, child-table row, selector, HTML); drag a rectangle to copy every field/button/section/row inside it; Shift keeps grab mode on for multiple grabs. Copied text is also logged to the console.
- **Why it helps:** When pair-coding with an AI agent on a client customization, half the time goes on explaining which field/section you mean. Dev Grab turns that into one click + paste — a small, free speed-up for Irfaan's daily Desk work.
- **Note:** MIT, created 13 Dec 2026 (16:02 UTC), 0 stars — tiny single-purpose tool. Dev benches only; never install on production (it is inert without developer_mode, but keep it off client sites anyway).
- **GitHub:** https://github.com/techountant/dev_grab
- **Install:** `bench get-app https://github.com/techountant/dev_grab` then `bench --site <site> install-app dev_grab`
- **Source:** https://github.com/techountant/dev_grab


### UAE E-Invoicing for ERPNext (emirait_uae_einvoice) — Peppol PINT AE send + receive

- **What:** Free MIT app by EmiraIT for UAE e-invoicing in the Peppol PINT AE format via an accredited service provider. Sends submitted Sales Invoices and credit notes (single, bulk, or auto on submit), free pre-send check naming missing fields, status with rejection reasons on every invoice (updated every 15 minutes), e-invoice PDF/compliance record, and received e-invoices arrive hourly as draft Purchase Invoices. UAE VAT category mapping per item/tax template. ERPNext v15/v16.
- **Why it helps:** Completes the Gulf e-invoicing trio — Pakistan FBR + Saudi ZATCA + UAE Peppol, all MIT — for NexTash's Pakistan + Gulf market.
- **Note:** MIT, created 14 Dec 2026, 1 star. Needs an EmiraIT API key (sandbox, then paid plan to go live) — app free, service not. Sandbox-test before promising compliance.
- **GitHub:** https://github.com/emirait/uae-einvoice-erpnext
- **Install:** `bench get-app https://github.com/emirait/uae-einvoice-erpnext` then `bench --site <site> install-app emirait_uae_einvoice`
- **Source:** https://github.com/emirait/uae-einvoice-erpnext

### DTK Finance (dtk_finance) — per-invoice VAT expense claims with clean GL lines

- **What:** ERPNext / Frappe HR expense claims where each row is one invoice with its own VAT (15% default), attachment and supplier VAT number. Taxes table rebuilt on every save; one VAT GL line per invoice on Input VAT Account, each line remarked with the invoice description; project rows post to CWIP; GL Preview included. Works via Desk, HR mobile, REST API or Data Import.
- **Why it helps:** Input-VAT recovery with per-invoice audit traceability for Saudi/UAE clients — a concrete HRMS add-on.
- **Note:** MIT, created 14 Dec 2026, 0 stars; author-tested on v15 (needs ERPNext + HRMS v15), v16 not yet claimed.
- **GitHub:** https://github.com/t1nk333r/dtk_finance
- **Install:** `bench get-app https://github.com/t1nk333r/dtk_finance` then `bench --site <site> install-app dtk_finance`
- **Source:** https://github.com/t1nk333r/dtk_finance

### Travel Reimbursement (travel_reimbursement) — local conveyance claims for HRMS

- **What:** Employees claim mileage (car/two-wheeler) and actual fares (metro, rail, bus, auto, rickshaw, taxi, toll, parking); manager + Finance approval; reimbursement via standard ERPNext/HRMS documents. Per-km rates are effective-dated data with company/department overrides. No core files modified.
- **Why it helps:** Conveyance claims are a near-universal Pakistan/Gulf HR ask; policy changes need no code.
- **Note:** MIT (placeholder copyright in license), created 14 Dec 2026, 0 stars — evaluate on a dev bench first.
- **GitHub:** https://github.com/Yaiphalemba/travel_reimbursement
- **Install:** `bench get-app https://github.com/Yaiphalemba/travel_reimbursement` then `bench --site <site> install-app travel_reimbursement`
- **Source:** https://github.com/Yaiphalemba/travel_reimbursement

## 2026-12-13

## frappe-sec-audit(frappe_sec_audit) — read-only security, RBAC and database-health auditor

- **What:** A read-only auditor for ERPNext & Frappe v15/v16 with an in-Desk HTML executive security scorecard, a printable board PDF report, and an optional `bench` CLI runner. 24 read-only controls across 6 domains, including filesystem & secrets (`site_config.json` permissions, `developer_mode`, `allow_tests`, leaked `.sql`/`.env` files in public files), network & services (MariaDB/Redis binding, HTTPS host_name, wildcard CORS), and API & credentials (Administrator API-key misuse, System Manager sprawl).
- **Why it helps:** After the 10–11 Dec attack campaign on self-hosted sites, every NexTash client site needs exactly this check — and a scorecard PDF is something you can hand to a client as a paid security-review deliverable instead of a verbal "we checked". Read-only means it is safe to run on production.
- **Note:** MIT, created 12 Dec 2026 (17:23 UTC), 0 stars — brand-new, but real app code (41 files, hooks, engine checks, MARKETPLACE.md). Test on a dev bench first, then run read-only on a client site.
- **GitHub:** https://github.com/maxfuzion/frappe-sec-audit
- **Install:** `bench get-app https://github.com/maxfuzion/frappe-sec-audit` then `bench --site <site> install-app frappe_sec_audit`
- **Source:** https://github.com/maxfuzion/frappe-sec-audit

## frappe-rtl-shield (frappe_rtl_shield) — Urdu/Arabic RTL hygiene for Desk

- **What:** A scoped Urdu (`ur`) & Arabic (`ar`) RTL utility for Frappe & ERPNext v15/v16. It fixes Desk RTL grid alignment, LTR technical-field inversion (phone numbers, emails, invoice codes, IBANs, currency figures flipping in RTL), breadcrumb/sidebar mirroring, print-format alignment, and Urdu/Arabic label clipping — in five independently toggleable layers, without touching English/LTR sessions and without overriding core Desk templates.
- **Why it helps:** Urdu/Arabic clients are a real NexTash market (Pakistan + Gulf), and RTL breakage — especially phone/IBAN/invoice numbers rendering backwards — is the kind of polish issue that makes a client call ERPNext "not ready for Urdu". This is a ready MIT fix to bundle into any Urdu/Arabic rollout instead of writing CSS overrides per project.
- **Note:** MIT, created 12 Dec 2026 (17:24 UTC), 0 stars — brand-new, real app code (40 files). Test with an Urdu user on a dev bench and check print formats before client use.
- **GitHub:** https://github.com/maxfuzion/frappe-rtl-shield
- **Install:** `bench get-app https://github.com/maxfuzion/frappe-rtl-shield` then `bench --site <site> install-app frappe_rtl_shield`
- **Source:** https://github.com/maxfuzion/frappe-rtl-shield

## Caffyne Connect (caffyne_connect) — run ERPNext through an AI assistant, as yourself

- **What:** Links a Frappe / ERPNext site to Caffyne (app.caffyne.ai) so staff can ask questions about their data, prepare and change records, send emails and set up routines through Caffyne — always acting as the signed-in person, with that person's own site permissions. Installed once per site; a System Manager connects it from the app's Caffyne page by signing in or with a connection code, no command line needed, on Frappe Cloud or self-hosted. Also documents Docker (frappe_docker) installs.
- **Why it helps:** Another entry in this month's wave of AI-inside-ERPNext apps (Q Agent, ERPilot, Agent Guard), but with the permission model front and centre — "acts as you, with your permissions" is the right answer to the usual client objection. Worth comparing against Agent Guard's approval flow when pitching AI to a client.
- **Note:** AGPL-3.0, created 12 Dec 2026 (20:45 UTC), 0 stars — brand-new, substantial (127 files, changelog, code-check). It depends on the external Caffyne service; check data handling/pricing before client use.
- **GitHub:** https://github.com/caffyne-ai/caffyne-connect
- **Install:** `bench get-app https://github.com/caffyne-ai/caffyne-connect` then `bench --site <site> install-app caffyne_connect`
- **Source:** https://github.com/caffyne-ai/caffyne-connect

## Helcim Integration (helcim_integration) — card-present POS payments for ERPNext v16

- **What:** Card-present payments for ERPNext v16 Point of Sale using Helcim's Payment Hardware API (Smart Terminal / Card Reader Gen 3). Depends only on Frappe and ERPNext; each till is a Helcim Terminal row linked to a standard POS Profile. The cashier rings the sale in standard Desk POS, enters cash/other modes as usual, presses **Charge on Helcim**, the reader prompts for tap/chip/PIN, and on approval the payment row is filled with the amount and Helcim transactionId as `reference_no`. A decline/cancel/timeout leaves the invoice as a draft. Version 0.1.0; first store currency CAD.
- **Why it helps:** Retail clients keep asking for tap-to-pay at the till inside ERPNext POS, not a separate card machine reconciled by hand. Helcim serves Canada/US, so this is for North-American clients or as a reference implementation for building a local (Pakistan/Gulf) terminal integration the same way.
- **Note:** MIT, created 12 Dec 2026 (20:49 UTC), 0 stars — brand-new v0.1.0, real app code with tests (73 files). Needs Helcim hardware/account to test end to end.
- **GitHub:** https://github.com/LeoKogan/helcim_integration
- **Install:** `bench get-app https://github.com/LeoKogan/helcim_integration` then `bench --site <site> install-app helcim_integration`
- **Source:** https://github.com/LeoKogan/helcim_integration

## Green E-Invoicing FBR (green_einvoicing_fbr) — Pakistan FBR / PRAL digital invoicing

- **What:** FBR / PRAL Digital Invoicing (DI API v1.12) for ERPNext v15 & v16 Sales and POS Invoices: Valid / Invalid / Failed status, FBR invoice number and QR code, Sandbox / Production / Offline Test (built-in simulator, no IRIS account needed to test), automatic send on submit or manual/bulk send, auto-retry every 10 minutes, returns sent as Debit Note with the original FBR number, and a Valid invoice is never sent twice. Native-first mapping (Tax ID = NTN/CNIC, Customs Tariff Number = HS Code, Address State = Province), live FBR buyer-registration / UOM / HS-code sync, and a full Pakistan tax structure auto-created per company (18% / 17% output, Further Tax 4%, Extra Tax 3%, FED, withholding, provincial PRA 16% / SRB 15% / KPRA 15% / BRA 15% / ICT 15%, Advance Income Tax 236G/236H) with FBR reports and print formats.
- **Why it helps:** FBR digital invoicing is now a make-or-break requirement for Pakistani ERPNext clients, and this is a free MIT app covering Sales + POS, offline retry at the till, and the whole Pakistan tax template set — exactly what NexTash would otherwise build per client. The Offline Test simulator means it can be demoed and tested before a client has IRIS credentials.
- **Note:** MIT, created 13 Dec 2026 (10:25 UTC), 0 stars — brand-new but substantial (87 files, changelog). Test in Offline Test / Sandbox on a dev bench first; never point an untested build at Production FBR.
- **GitHub:** https://github.com/greendigitize/green_einvoicing_fbr
- **Install:** `bench get-app https://github.com/greendigitize/green_einvoicing_fbr` then `bench --site <site> install-app green_einvoicing_fbr`
- **Source:** https://github.com/greendigitize/green_einvoicing_fbr

## Green Expense (green_expense) — native-style expense management for ERPNext

- **What:** Simple expense recording for ERPNext v15 & v16, by the same Green Digitize author: Expense Entry (one line or hundreds) with a separate Expense Vendor list (does not mix with Supplier), Expense Heads auto-linked to (or auto-created in) the Chart of Accounts, monthly budget per head, tax for any country via native Purchase Taxes templates (Add/Deduct, rate or fixed), duplicate bill-number warning, Paid From cash/bank with cheque/reference rules, auto Journal Entry, approval limit, bill photo option, Expense Voucher print and a live native-style workspace. Works alongside HRMS Employee Expense Claims.
- **Why it helps:** Rent, utilities, fuel and bank charges are the expenses clients currently track in Excel because HRMS claims are employee-only. This fills that gap with native posting to the books, so month-end stops depending on a spreadsheet.
- **Note:** MIT, created 13 Dec 2026 (14:30 UTC), 0 stars — brand-new (96 files). Test posting, tax and approval flow on a dev bench first.
- **GitHub:** https://github.com/greendigitize/green_expense
- **Install:** `bench get-app https://github.com/greendigitize/green_expense` then `bench --site <site> install-app green_expense`
- **Source:** https://github.com/greendigitize/green_expense

## Next FCM (next_fcm) — Firebase push notifications from ERPNext

- **What:** Mobile push notifications through Firebase Cloud Messaging (FCM HTTP v1) for Frappe / ERPNext v14, v15 and v16. Multiple Firebase projects (service-account JSON validated and stored encrypted), device registry with multi-device per user and dynamic linking to any DocType (Customer, Driver, Employee, Supplier), unified targeting (users, roles, customer groups, specific devices, all devices, topics) with token deduplication, bilingual EN/AR content, rich images, silent/data-only push, deep-link routing, immediate / scheduled / recurring sends, DocType event rules, dry-run mode and automatic invalid-token cleanup.
- **Why it helps:** Any client with a customer/driver/staff mobile app on ERPNext needs push, and building FCM plumbing (tokens, targeting, scheduling, cleanup) from scratch is days of work. This is a ready MIT base NexTash can bundle with mobile-app projects.
- **Note:** MIT, created 13 Dec 2026 (09:52 UTC), 0 stars — brand-new (98 files, default branch `master`). Test with a Firebase test project and dry-run mode first; service-account keys are secrets, keep them out of repos.
- **GitHub:** https://github.com/Abdulrhman-Khaled/next_fcm
- **Install:** `bench get-app https://github.com/Abdulrhman-Khaled/next_fcm` then `bench --site <site> install-app next_fcm`
- **Source:** https://github.com/Abdulrhman-Khaled/next_fcm

## Frappe AI (frappe_ai) — AI Chat button inside Desk (Frappe v16)

- **What:** Adds an AI Chat button to Desk on Frappe v16. It uses the signed-in Desk account to query standard and custom DocTypes, inspect records and permitted child tables, aggregate data, and run named Query and Script Reports; ERPNext and HRMS schemas/tools are discovered when installed, and personal HR tools use the Employee linked to the Desk account. Runs inside Bench (Frappe handles auth, CSRF, database access); Gemini is the default provider, key stored in site_config.
- **Why it helps:** Another permission-aware in-Desk AI option to compare against Caffyne Connect (this morning) and Frappe Agent Guard (yesterday) when pitching AI to a client — this one is self-hosted inside Bench with your own provider key, no external SaaS connector.
- **Note:** MIT, created 13 Dec 2026 (11:28 UTC), 0 stars — brand-new (132 files). README install mentions a `version-16` branch but only `main` exists on GitHub today, so install from `main` and test on a dev bench; check what data leaves the site to the AI provider before client use.
- **GitHub:** https://github.com/abu-ferdous-shawon/Frappe_ai
- **Install:** `bench get-app https://github.com/abu-ferdous-shawon/Frappe_ai` then `bench --site <site> install-app frappe_ai`
- **Source:** https://github.com/abu-ferdous-shawon/Frappe_ai

## ERPNext UI (erpnext_ui) — SKYDOTERP design-token theme engine for Desk v16

- **What:** A design system and theme engine for Frappe/ERPNext v16 Desk: central design-token registry (`--ui-*` CSS variables), six restrained theme presets (four light, two dark), Light/Dark/Automatic appearance, per-user preferences with site-wide admin defaults, live preview before saving, and a layout layer (content cards, restyled sidebar with menu filter, page header, cleaner workspaces/forms/lists/reports) that changes presentation only — no business logic, permissions or workspace data touched. Tested by the author on Frappe 16.34 / ERPNext 16.35; other majors load but stay inactive.
- **Why it helps:** A professional, consistent Desk look is often what makes a client demo feel "premium" versus stock ERPNext. A token-based theme with per-user choice is safer to offer than hand-written CSS overrides that break on upgrade.
- **Note:** MIT, created 13 Dec 2026 (15:35 UTC), 0 stars — brand-new (398 files). README install mentions a `version-16` branch but only `main` exists today; build assets after get-app and test on staging at phone + desktop widths first.
- **GitHub:** https://github.com/Anshum25/ERPNEXT-THEME
- **Install:** `bench get-app https://github.com/Anshum25/ERPNEXT-THEME` then `bench build --app erpnext_ui` and `bench --site <site> install-app erpnext_ui`
- **Source:** https://github.com/Anshum25/ERPNEXT-THEME

## 2026-12-12

### Frappe Agent Guard (frappe_agent_guard) — scope, log and approve what AI agents do in ERPNext

- **What:** A governance layer over Frappe v16's built-in MCP server. Register an Agent Profile for the user an AI agent signs in as, then set per-DocType policy (read/create/write/submit/cancel/delete = Allow / Require Approval / Deny). Modes: Enforce, Monitor (log everything, block nothing), Disabled. Immutable Agent Action Log with field diffs; Require-Approval actions are stopped and captured as Agent Action Requests for a reviewer in Desk, then run server-side on approval. Hooks standard document events — no MCP patching, provider-agnostic, no AI key needed.

- **Why it helps:** Answers the client objection to AI in ERP — "what stops it submitting a wrong payment?" Monitor first, then Enforce with approvals on sensitive submits. Makes AI-agent demos sellable as a controlled, auditable feature.

- **Note:** MIT, created 12 Dec 2026, 0 stars, 4 commits — brand-new but complete README with install + quick-start. Test on a dev bench in Monitor mode first.

- **GitHub:** https://github.com/0xsarfo/frappe-agent-guard

- **Install:** `bench get-app https://github.com/0xsarfo/frappe-agent-guard` then `bench --site your-site install-app frappe_agent_guard`

- **Source:** https://github.com/0xsarfo/frappe-agent-guard

### Vormela Fleet (vormela_fleet) — car rental and fleet management for ERPNext v16

- **What:** Runs a car rental business or a company's own vehicles inside ERPNext v16 (16.61+, MariaDB): reservations with day/week/month price lists become rental contracts, handover/return inspections (odometer, fuel, damage), rental invoices as standard Sales Invoices, security deposits as standard Payment Entries, and one allocation ledger under locks so the same car cannot be double-booked. Also workshop/maintenance, fuel and operating costs, corporate vehicle assignment, document-expiry tracking, utilization/revenue/profitability reports, print formats and removable demo data. No GPS, booking website or customer portal.
- **Why it helps:** Rent-a-car and corporate-fleet clients have no rental desk in stock ERPNext — this MIT vertical turns that into a fixed-price implementation offer instead of a from-scratch build.
- **Note:** MIT, created 12 Dec 2026, 0 stars — brand-new but substantial (screenshots, manual, CI, demo data); README asks for Python 3.14. Test on a dev bench first.
- **GitHub:** https://github.com/VORMELA-CORE/vormela_fleet
- **Install:** `bench get-app https://github.com/VORMELA-CORE/vormela_fleet --branch version-16` then `bench --site <site> install-app vormela_fleet`
- **Source:** https://github.com/VORMELA-CORE/vormela_fleet

### Japan Banking (japan_banking) — Zengin bank transfers and deposit reconciliation for ERPNext

- **What:** Japanese banking for ERPNext v16: Zengin-format transfer files (general/salary/bonus, 120-byte Shift_JIS), payment runs grouping unpaid Purchase Invoices by supplier into transfer data + draft Payment Entries, and deposit reconciliation from Bank Statement Import matching payer kana name + amount to open Sales Invoices, including sender-deducted transfer fees. Separate from the author's japan_compliance app.
- **Why it helps:** Bank transfers and deposit reconciliation are the daily pain in Japanese accounting — a ready package for any Japan-facing ERPNext work instead of custom-building the Zengin format.
- **Note:** GPL-3.0, created 12 Dec 2026, 0 stars — brand-new, README in Japanese, region-specific (Japan only); tests need japan_compliance masters. Verify transfer files before sending to a bank.
- **GitHub:** https://github.com/lifegence/japan_banking
- **Install:** `bench get-app https://github.com/lifegence/japan_banking` then `bench --site <site> install-app japan_banking`
- **Source:** https://github.com/lifegence/japan_banking

## 2026-12-11

### ProcuraNest (procuranest) — supplier portal with sealed bidding for ERPNext v16

- **What:** A Frappe v16 procurement app (`procuranest`) with a supplier-facing portal and **sealed bidding** on Request for Quotation. The portal (`/supplier`, React built with Doppio) lets suppliers see open RFQs, enter quotations, and track purchase orders, invoices and their account. On an RFQ you set **Bid Start, Bid End and Bid Opening** — supplier quotations stay hidden from procurement users until Bid Opening, and quantities are fixed to the RFQ (the supplier enters rates only, and can edit a draft until Bid End). Item Tax Templates are honoured in the portal (tax column and totals when a template exists). Portal users are flagged "Portal User" and reach only the portal and the `procuranest.portal_api` methods. Fixtures ship custom fields for the bidding schedule on Request for Quotation, plus portal styling (`public/css/portal.css`).

- **Why it helps:** Sealed-bid procurement is exactly how government, NGO and large-enterprise tenders work in Pakistan — and ERPNext has no sealed bidding out of the box. This is a ready-made add-on to offer procurement-heavy clients (public-sector suppliers, construction, pharma, textiles) as a fixed-price module, and it turns the supplier portal into a selling point instead of an email-and-Excel process.

- **Note:** No licence declared yet — confirm the licence with the author before using it in client work. Created 10 Dec 2026, 0 stars, 1 commit — brand-new and hours old, but substantial: 75 files, real app code, fixtures, portal JS/CSS and a thorough README. Frappe/ERPNext v16. Test on a dev bench first.

- **GitHub:** https://github.com/akshaykrish264/procuranest

- **Install:** `bench get-app https://github.com/akshaykrish264/procuranest` then `bench --site your-site install-app procuranest`

- **Source:** https://github.com/akshaykrish264/procuranest

### MeetFlow (meetflow) — real-time video conferencing backend on Frappe + LiveKit

- **What:** A Frappe app (`meetflow`) that adds real-time video conferencing to a Frappe site, using **LiveKit** as the media server. It ships Meeting and Admission DocTypes (with admission control for who may join), an API layer (`meetflow/api.py`, `admission.py`), and a standard `bench get-app` install. MIT licensed, with pre-commit (ruff, eslint, prettier, pyupgrade) configured.

- **Why it helps:** Client training calls, support walkthroughs and internal standups currently happen on Zoom/Meet, outside the system. Meetings that live inside ERPNext — linked to the customer, project or ticket being discussed — are a small but real differentiator to offer clients, and a useful building block for support/training workflows (e.g. a "join meeting" link on a Helpdesk ticket or a training session record).

- **Note:** MIT, created 10 Dec 2026, 0 stars, 1 commit — brand-new and hours old, but real: 49 files, DocTypes, API code and an install README. It needs a **LiveKit server** running (self-hosted or LiveKit Cloud) — that is the real setup cost. Test on a dev bench first, and check the Meeting/Admission flow against a real use case before offering it.

- **GitHub:** https://github.com/Virus-0000/meetflow-backend

- **Install:** `bench get-app https://github.com/Virus-0000/meetflow-backend --branch main` then `bench --site your-site install-app meetflow`

- **Source:** https://github.com/Virus-0000/meetflow-backend


### Telegram Approvals & Alerts (telegram_approvals_alerts) — approve POs, leave and expenses from Telegram

- **What:** A Frappe/ERPNext app that bridges ERPNext (Purchase Orders, Sales Invoices, Payment Entries) and HRMS (Leave Applications, Expense Claims) with the Telegram Bot API. Approvers get a Telegram message with inline **Approve / Reject** buttons — the decision lands back in ERPNext with an audit comment. Also sends a scheduled daily business summary (20:00) and overdue Sales Invoice reminders (09:00), enforces role/permission checks plus Telegram User Mapping, blocks duplicate clicks and replayed callbacks, and keeps a full audit trail with secrets masked. A Mock Telegram API Mode lets you test everything without a real bot token.
- **Why it helps:** Managers live on Telegram, not in ERPNext — approvals sitting in inboxes for days is the most common client complaint about ERP workflows. Approve-from-Telegram removes that friction, and the daily summary + overdue-invoice reminders are two more automations clients ask for by name.
- **Note:** No licence declared yet — confirm with the author before client work. Created 11 Dec 2026, 0 stars — brand-new but substantial: real app code, Docker test setup (ERPNext v15 + HRMS), pytest suite, thorough docs. README is Docker-first; the app itself installs with `bench get-app`. Test on a dev bench in Mock Mode first.
- **GitHub:** https://github.com/AJFRISNA1219/telegram_approvals_alerts
- **Install:** `bench get-app https://github.com/AJFRISNA1219/telegram_approvals_alerts` then `bench --site your-site install-app telegram_approvals_alerts`
- **Source:** https://github.com/AJFRISNA1219/telegram_approvals_alerts

### ERPilot (erpilot) — free AI copilot for ERPNext: ask questions, flag anomalies, draft docs

- **What:** A free, self-hostable AI copilot for ERPNext — a standalone Python tool (not a bench app) that connects over the REST API. Ask plain-language questions ("what's overdue?", "which SKUs are running low?") and get real answers computed from your data. Scans for anomalies (overdue receivables, low stock, thin/negative margins, duplicate invoices) with severity, drafts payment-reminder emails and reorder lists, and turns a plain-text order email into a structured Sales Order proposal. **Read-only by default** — writes need explicit opt-in plus confirmation, and the write path is only a stub in v1. Runs with zero API keys in mock mode; optional Claude routing.
- **Why it helps:** "Can AI answer questions from our ERP data?" is the demo every client now asks for — ERPilot shows it in ten seconds with no keys and no install. The anomaly scan finds real money (duplicate invoices, below-cost SKUs, 90-day overdue receivables), and drafted payment reminders turn into billable follow-up work.
- **Note:** MIT, created 11 Dec 2026, 0 stars — brand-new but real: working CLI, test suite, captured demo transcript, docs. Not a `bench get-app` app — clone and run from Python 3.9+; ERPNext connection is read-only GET requests only.
- **GitHub:** https://github.com/DM-WebSoft-LLP/erpilot
- **Install:** `git clone https://github.com/DM-WebSoft-LLP/erpilot && cd erpilot && python3 -m erpilot demo` (then set `ERPNEXT_URL`, `ERPNEXT_API_KEY`, `ERPNEXT_API_SECRET` to connect a real site)
- **Source:** https://github.com/DM-WebSoft-LLP/erpilot

### HR Requests (hr_requests) — overtime and work-from-home requests for HRMS

- **What:** A Frappe app for **Overtime Requests** and **Work From Home Requests** in ERPNext / HRMS v15. Both follow the same flow: Draft → Pending Manager (approver from the employee's Reports To) → Approved/Rejected, escalating to Pending HR after a configurable number of days. Nobody can approve their own request; after sending, only HR can change what the manager is approving. Overtime hours computed from From/To times (overnight handled), Day Type from the Holiday List, overtime must fall outside the shift. On approval, WFH days are marked Work From Home in Attendance (cancelling undoes it). Ships an Overtime Summary report, HR Requests Settings (max hours, max WFH days/month, escalation), and a test suite.
- **Why it helps:** Overtime and WFH requests are the two HR workflows every company with shifts asks for and HRMS does not ship — clients track them in WhatsApp and spreadsheets today. A small, clean, well-tested add-on to bundle into every HRMS implementation.
- **Note:** MIT, created 11 Dec 2026, 0 stars — brand-new but thorough: full README, workflows on install, GitHub Actions tests, Arabic translations. Written for Frappe/ERPNext/HRMS **v15** — check v16 compatibility on a dev bench first. Approving overtime only records it; it does not change Attendance or salary.
- **GitHub:** https://github.com/AbdulrahmanAloqayli-nss/hr_requests
- **Install:** `bench get-app https://github.com/AbdulrahmanAloqayli-nss/hr_requests` then `bench --site your-site install-app hr_requests` (needs HRMS on the site)
- **Source:** https://github.com/AbdulrahmanAloqayli-nss/hr_requests

## 2026-12-10

### Package Desk (package_desk) — the guard-room parcel desk: receive, search, collect, WhatsApp the resident

- **What:** A Frappe 15 app (`package_desk`) for the security-guard package desk at a residential building, office or hospital. A `package-desk` page (`/app/package-desk`) with three zones: **Receive** — enter the receiver (optionally a linked Resident), block, storage location and an optional package photo; the Package is saved at once and the WhatsApp notice goes out in the background; **Search / "Where is it?"** — find packages by block, name or package number; **Collect** — needs the collector's name, a phone, a native signature and a collection photo, and only `Received` packages can be collected. Roles keep the desk honest: **Security Guard** uses the page but cannot change status or notification fields (enforced by the Package controller), **Package Desk Manager** owns masters, settings and corrections, **System Manager** has full access. Notifications go over WhatsApp through WAHA, enqueued on the `short` queue after commit with up to 5 retries and exponential backoff; a `notification_sent` flag stops duplicates. A fully mocked test suite covers the sender, retries, phone normalisation, page services, controller guards, roles and report columns.

- **Why it helps:** Every housing society, office tower and hospital in Pakistan has a guard desk where parcels land in a paper register — and "mera parcel kahan hai?" is a daily question. This puts the whole flow (receive → find → collect with proof → WhatsApp notice) inside Frappe, with a signature and photo as proof of handover. It is a ready-made add-on to offer any residential or commercial client, and it pairs naturally with a property-management or facility-management implementation.

- **Note:** MIT, created 10 Dec 2026, 0 stars, 2 commits — brand-new and hours old, but complete: real app code, a thorough README and a mocked test suite. Frappe 15 only (the README says "A Frappe 15 app"); installs from the `develop` branch; phone numbers are normalised to the Malaysian form (a leading `0` becomes `60`), so adapt that to Pakistan (`92`) before offering it locally; and it needs a WAHA WhatsApp gateway running (default `http://localhost:3000`). Test on a dev bench first.

- **GitHub:** https://github.com/hisham733/package_desk

- **Install:** `bench get-app https://github.com/hisham733/package_desk --branch develop` then `bench --site your-site install-app package_desk`

- **Source:** https://github.com/hisham733/package_desk


## Evening — 21:06 PKT

### Q Agent (ai_quantumberg) — a permission-aware AI chat agent that lives in Desk

- **What:** A Frappe v16 AI chat app (`ai_quantumberg`) that works across any installed app — ERPNext, CRM, HRMS, Education, Healthcare, custom apps. It adds a Q Agent page (`/desk/q-agent`), a side panel and a persistent floating bot (Alt+Q to open/close), plus Q Agent Settings. You pick the LLM provider — Anthropic, OpenAI, OpenAI-compatible, Google Gemini, Mistral and more — with your own API key. The safety design is the point: the LLM never touches the database directly, it can only call registered tools, and every result passes permission checks (current user's Frappe permissions, Q agent restrictions, protected-field filtering). Writes (create, update, delete, submit, cancel, bulk) are proposed first and only run after you confirm on a card, with the server re-checking everything; no `ignore_permissions`, no arbitrary SQL, no `frappe.set_user`. It also does voice (edge-tts), generated files, web links and a chat/audit log.

- **Why it helps:** Clients keep asking "can AI answer questions from our ERP data?" — this is the ready-made, permission-safe answer inside Desk, with your own provider key. The confirmed-write flow is exactly what makes it sellable: the AI proposes, a human confirms, nothing silent happens. Compare with Frappe's own v16 MCP endpoint and Flow before choosing.

- **Note:** MIT, created 10 Dec 2026, 0 stars, 1 commit — brand-new and hours old, but substantial: real app code, hooks, tests, a thorough README. Bring your own LLM API key (cost is yours); Frappe v16 only. Test on a dev bench first, and check the Q Agent restrictions against your doctypes before offering it.

- **GitHub:** https://github.com/erp-quantumberg/erpnext-qdynamics-ai-assistant

- **Install:** `bench get-app https://github.com/erp-quantumberg/erpnext-qdynamics-ai-assistant` then `bench --site your-site install-app ai_quantumberg`

- **Source:** https://github.com/erp-quantumberg/erpnext-qdynamics-ai-assistant

### Nodecode AI (frappe_nodecode) — zero-data-retention AI workbench + security screening for Frappe

- **What:** A Frappe app (`frappe_nodecode`, v15 and v16) from Foresight Labs (EU, GDPR compliant) that adds an AI workbench to Desk, powered by Nodecode Cyber v1 (1M-context coding/security model) and Decide v1 (fast policy/spam/security classifier) — with **memory-only zero data retention**, so ERP records, tickets and audits are never logged, stored or trained on. It adds a Nodecode Settings single DocType (API key in Frappe's encrypted Password store, model defaults, timeouts, token limits, field redaction rules, one-click Test Connection), a Prompt Template DocType (reusable prompts scoped to DocTypes, safe `{field}` substitution), and a Workbench Desk page for document analysis, drafting, translation, security review and ad-hoc completions. It also ships a deterministic, offline security screener (secrets/API keys, inline XSS, cloud-metadata/RFC1918 SSRF detection) with optional Decide v1 policy classification, and automatic redaction of sensitive fields (password, api_key, token, secret, IBAN, credit card, SSN…) before any document data leaves the site. Every endpoint enforces Frappe RBAC; zero wildcard hooks, zero core DocType overrides, zero extra Python dependencies.

- **Why it helps:** The zero-retention promise is the selling point for clients who will not let ERP data near an AI — support tickets, contracts and audits can be analysed in Desk without the data being stored or trained on. The offline secret/SSRF screener is a free security win on any site, and the redaction rules mean a consultant can demo AI on real client data without leaking credentials.

- **Note:** MIT, created 10 Dec 2026, 0 stars, several commits today — brand-new but complete: real app code, tests, CI, thorough README. Needs a Nodecode API key from nodecode.ai (pricing not stated — check before quoting a client). Test on a dev bench first.

- **GitHub:** https://github.com/nodecode-ai/frappe_nodecode

- **Install:** `bench get-app https://github.com/nodecode-ai/frappe_nodecode` then `bench --site your-site install-app frappe_nodecode`

- **Source:** https://github.com/nodecode-ai/frappe_nodecode

### Frappe API Contract (frappe_api_contract) — generate OpenAPI specs + TypeScript declarations from your Frappe APIs

- **What:** A developer tool (`frappe_api_contract`) that generates an **OpenAPI 3 specification from the whitelisted Frappe methods you select**, plus optional **TypeScript declarations** for the frontend that consumes them. It adds two bench commands and a read-only `/swagger` page, with no DocTypes, no database tables, no scheduled jobs and no runtime hooks — nothing is generated at install, migrate or startup; a contract is produced only when a developer runs a command or a CI job does. It covers API discovery, schema generation, contract validation and CI integration.

- **Why it helps:** Any custom frontend, mobile app or integration against ERPNext starts with "what does the API look like?" — this generates the answer from the code itself, and the TypeScript declarations keep the frontend in sync. It is the missing piece for the React/PWA and Flutter work clients keep asking for, and the `/swagger` page gives a client a browsable API without extra tooling.

- **Note:** GPL-3.0, created 10 Dec 2026, 0 stars — brand-new, several commits today, real code with tests and docs. Developer tool only (no end-user features); installs from the `develop` branch. Test on a dev bench first.

- **GitHub:** https://github.com/dgitau-icrc/frappe_api_contract

- **Install:** `bench get-app https://github.com/dgitau-icrc/frappe_api_contract --branch develop` then `bench --site your-site install-app frappe_api_contract`

- **Source:** https://github.com/dgitau-icrc/frappe_api_contract

### Floating Raven (raven_chat) — a floating Raven chat drawer on any Desk page

- **What:** A small Frappe app (`raven_chat`, v16) that brings back the old Frappe Chat launcher: a floating drawer for the Raven account you already use, so you can answer a coworker mid-form and get back to the form without losing your place. Direct messages and instant, clickable notifications arrive from any ERPNext Desk page, even when the chat drawer is closed; Alt+R opens the drawer. Ships with a demo GIF and screenshots in the README.

- **Why it helps:** Teams that live in Raven lose time switching away from forms to check messages — this keeps the chat one click away without leaving the record you are working on. It is a tiny quality-of-life add-on to bundle into any Raven rollout, and the demo GIF makes it an easy sell in a walkthrough.

- **Note:** MIT, created 10 Dec 2026, 2 stars — brand-new, real app code, several commits today. Needs Raven installed (it is a drawer for your Raven account, not a chat system on its own). Test on a dev bench first.

- **GitHub:** https://github.com/Amankumar022001/Floating_Raven

- **Install:** `bench get-app https://github.com/Amankumar022001/Floating_Raven` then `bench --site your-site install-app raven_chat`

- **Source:** https://github.com/Amankumar022001/Floating_Raven

### Pibigmao (pibigmao) — maintenance management (GMAO) for HVAC, with AI and IoT

- **What:** A Frappe app (`pibigmao`, v15) for maintenance management — GMAO (the French CMMS term) for HVAC, with AI and IoT angles — from Mobilytics AIoT. It ships modules for GMAO, GMAO Settings and Mobilytics AIoT, with fixtures, translations, doctypes and a www folder; the repo is actively committed today (fixtures, custom fields, print formats).

- **Why it helps:** Maintenance is a real ERPNext gap for facility and HVAC clients: work orders, preventive schedules and asset history live in spreadsheets. A maintenance app that plugs into ERPNext assets and stock is a concrete add-on for any building-services or facilities client, and it pairs with the morning's Package Desk for a full facility-management pitch.

- **Note:** MIT, created 10 Dec 2026, 0 stars — brand-new, real app structure, but the README is only two lines ("GMAO HVAC with AI and IoT") and much of the repo history is in Spanish, so what each DocType does is not documented yet. Installs from the `v15` branch. Inspect the doctypes on a dev bench before offering it to a client.

- **GitHub:** https://github.com/pibico/pibigmao

- **Install:** `bench get-app https://github.com/pibico/pibigmao --branch v15` then `bench --site your-site install-app pibigmao`

- **Source:** https://github.com/pibico/pibigmao

### Library Management (library_management) — a basic library app for Frappe

- **What:** A Frappe app (`library_management`) that adds library management to a site — an Article DocType with form layout, form settings and permissions so far, installed from the `develop` branch with standard bench install instructions.

- **Why it helps:** Schools, colleges and training institutes running ERPNext/Education keep asking for a simple library register (books in, books out) without the weight of a full Education setup — this is the seed of that, and a small add-on to offer an education client.

- **Note:** MIT, created 9 Dec 2026, 0 stars — very early: only the Article DocType exists so far (3 commits), no issue/return flow yet. Watch it, don't quote it. Test on a dev bench first.

- **GitHub:** https://github.com/ksudip17/library_management_frappe

- **Install:** `bench get-app https://github.com/ksudip17/library_management_frappe --branch develop` then `bench --site your-site install-app library_management`

- **Source:** https://github.com/ksudip17/library_management_frappe

### NextHR Philippines (nexthrph) — Philippine HR and payroll configuration package for HRMS

- **What:** A configuration package (`nexthrph`) for Frappe HR / HRMS payroll in the Philippines. It loads master data and draft salary structures from a Philippine HR and payroll configuration design (council decisions dated 10 Dec 2026), with fixture builders, company scoping and gap checks. It does **not** calculate statutory pesos — rates, ceilings and brackets are records an implementer fills from the official tables named on each record — and it is not installed on a live site by the repository itself.

- **Why it helps:** A Philippine client (or a Pakistani firm with a PH team) gets the HRMS payroll skeleton pre-built instead of starting from blank masters — the draft salary structures and master data are the tedious part, and this ships them. It is a localisation starting point, not a finished payroll.

- **Note:** Created 10 Dec 2026, 0 stars, 2 commits — brand-new; licence not declared on GitHub (a license.txt file is present). Philippines only, configuration package only — no statutory calculations. Test on a dev bench first.

- **GitHub:** https://github.com/agilasoft/nexthrph

- **Install:** `bench get-app https://github.com/agilasoft/nexthrph` then `bench --site your-site install-app nexthrph`

- **Source:** https://github.com/agilasoft/nexthrph

## 2026-12-09

### BOTS4.me Connect (bots4me_connect) — guided setup page connecting ERPNext to BOTS4.me (email orders in, payment reminders out)

- **What:** A Frappe app (`bots4me_connect`) that adds a guided setup page (**BOTS4.me Connect**, `/app/bots4me-connect`) for System Managers, walking them through connecting their ERPNext site to BOTS4.me, an external service by TreeLab OÜ (Estonia). The page covers the three connection steps and explains why each role is needed: (1) create an integration user "BOTS4.me Integration" with the roles Sales User, Purchase User, Stock User, Accounts User, Sales Master Manager and Purchase Master Manager — without the two Master Manager roles ERPNext hides prices from the API; a button opens an empty New User form, you fill it in and save it yourself; (2) generate the API key and API secret on the user (Settings → API Access — the secret is shown once); (3) enter the ERPNext URL, API key and API secret in BOTS4.me. The app itself contains no business logic and makes no network calls — it sends no data, stores no data and creates no users, roles or keys; it only adds the page and an entry on the apps screen. The site's own address is shown on the page, ready to copy into BOTS4.me. The BOTS4.me apps that work with ERPNext today: **Mail2ERP** (ERPNext 15–16 — customer orders and RFQs that arrive by email, PDF, Excel or scanned images, in any language, go into ERPNext) and **AutoCASH** (finds overdue invoices in ERPNext and sends payment reminders). BOTS4.me accesses records only through the API key and only as far as the integration user's roles allow; the key and secret are encrypted with RSA-2048 the moment they are saved; to stop access, generate new keys or disable the user.

- **Why it helps:** Orders arriving by email is how most trading and distribution clients actually work in Pakistan — a customer emails a PDF order and someone retypes it into ERPNext. Mail2ERP is the ready-made answer for that, and AutoCASH is the same for the other daily chore: chasing overdue invoices. The setup page itself is the useful part for a consultant: the roles and the Master Manager detail are exactly what trips people up when wiring an external service to ERPNext's REST API. It is a small, honest on-ramp to offer a client: install the page, walk the three steps, and the email-order flow is live without writing an integration.

- **Note:** MIT, created 9 Dec 2026, 0 stars, 4 commits — brand-new and hours old, but complete: real app code, screenshots folder, CI and a thorough README. The app itself does nothing except guide the setup — the real work (Mail2ERP, AutoCASH) runs on BOTS4.me's servers and needs a BOTS4.me account; pricing is not stated, so check it before quoting a client. Requires ERPNext (v15 and v16). Test on a dev bench first, and use a dedicated integration user with only the roles the service needs.

- **GitHub:** https://github.com/support-bots4me/bots4me_connect

- **Install:** `bench get-app https://github.com/support-bots4me/bots4me_connect` then `bench --site your-site install-app bots4me_connect`

- **Marketplace:** https://frappecloud.com/marketplace/apps/bots4me_connect

- **Source:** https://github.com/support-bots4me/bots4me_connect


### StageSafe (stagesafe) — one command that turns a restored production backup into a safe staging site

- **What:** A Frappe app (`stagesafe`) that adds a bench command, `bench --site <site> sanitize`, for the job every consultant does by hand: restoring a production backup onto a test site without leaking real data or letting the clone act on the world. It disables outbound integrations and locks outgoing mail, removes stored secrets, resets passwords (the new password for every user, Administrator included, is printed once before the report), and masks personal data (users, contacts, addresses, employees, and the main ERPNext party and transaction doctypes). `--dry-run` shows the plan first and changes nothing; `--rules` takes your own rules for custom fields. A `sanitize-protect` command run once on production makes it impossible to run there by mistake. It prints what it did not cover too: `User.name` and document names stay as they are, so real emails and names can still show up in links and `owner` fields; files, free-text fields and custom fields outside your rules are not touched. Frappe v15 and v16, MariaDB only (parts use raw SQL on `__Auth` and `tabSessions`, so no Postgres). ERPNext, HRMS, India Compliance and payments doctypes are handled when installed.
- **Why it helps:** Every staging restore today is a manual checklist — and missing one item means a test site emailing real customers or an integration firing twice. This turns it into one command with a dry run, and the protect command is the guard against running it on production by accident. It is the first thing to install on any bench that restores client backups.
- **Note:** MIT, repo created 8 Dec 2026, announced on the Forum 9 Dec, 0 stars — brand-new, but complete: real app code, CI, PRIVACY.md, SUPPORT.md and a thorough README. Large sites untested — it has only run on small data, says the author. Test on a dev bench first, and run `--dry-run` before the real thing.
- **GitHub:** https://github.com/s1dharthpv/stagesafe
- **Install:** `bench get-app https://github.com/s1dharthpv/stagesafe` then `bench --site your-site install-app stagesafe`
- **Marketplace:** https://frappecloud.com/marketplace/apps/stagesafe
- **Source:** https://discuss.frappe.io/t/stagesafe-make-a-restored-production-backup-safe-to-test-on-frappe-v15-and-v16/166282

### Lifegence Scanner (lifegence_scanner) — Vision AI document scanning: receipts, POs and quotations into structured ERPNext data

- **What:** A Frappe app (`lifegence_scanner`) that reads receipts, business cards, quotations, purchase orders, delivery notes and other documents from images or PDFs with Vision AI, and saves the extracted fields as structured data next to the files in Lifegence Drive. Scan templates define the fields to extract (label, type, required), the instructions for the model and a JSON Schema for the output; background scan jobs run the extraction and results land in Lifegence Drive. Part of Lifegence Cloud, where it is one of the standard apps.
- **Why it helps:** Supplier invoices and receipts arriving as paper/PDF scans is the same manual-entry problem as emailed orders — this is the OCR side of it, and the template + JSON Schema approach means the fields land structured instead of as loose text. The natural pair for a client that already scans paperwork into ERPNext.
- **Note:** Apache-2.0, created 9 Dec 2026, 0 stars — brand-new, but complete: real app code, CI, issue/PR templates and a thorough README. Needs the companion app Lifegence Drive (https://github.com/lifegence/lifegence_drive) for the results to land in, and the Vision AI extraction runs through Lifegence's service — check what it costs before quoting a client. Test on a dev bench first.
- **GitHub:** https://github.com/lifegence/lifegence_scanner
- **Install:** `bench get-app https://github.com/lifegence/lifegence_scanner` then `bench --site your-site install-app lifegence_scanner`
- **Source:** https://github.com/lifegence/lifegence_scanner

### Supplier Portal (supplier_portal) — suppliers register themselves, pass KYC, and see their POs, RFQs and invoices

- **What:** A Frappe app (`supplier_portal`) for ERPNext v16 that gives suppliers a self-service portal. Suppliers register themselves through an open link (`/supplier-registration`, shareable on WhatsApp or a website) or an emailed invitation that expires after a set number of days; they upload KYC documents and sign agreements, and verifiers approve or reject each document. Once approved, the supplier sees their Purchase Orders, RFQs (and can quote against them) and Invoices.
- **Why it helps:** Supplier onboarding and RFQ chasing is email-and-WhatsApp work for most trading and manufacturing clients — a portal that collects KYC and lets suppliers quote against RFQs themselves takes that off the buyer's desk. The invitation link with expiry is the practical detail: it keeps the open registration link from becoming a spam door.
- **Note:** No licence file stated, created 9 Dec 2026, 0 stars — brand-new and hours old, but complete: real app code, four doctypes (Supplier Registration, Supplier Invitation, Supplier Document Type, Supplier Portal Settings) and a thorough README. No licence means check with the author before using it for a paying client. Test on a dev bench first.
- **GitHub:** https://github.com/sumitsinghyadav-glitch/supplier-portal
- **Install:** `bench get-app https://github.com/sumitsinghyadav-glitch/supplier-portal` then `bench --site your-site install-app supplier_portal`
- **Source:** https://github.com/sumitsinghyadav-glitch/supplier-portal

### My Alerts (my_alerts) — every bell notification as a real-time popup, plus desktop notifications

- **What:** A small Frappe app (`my_alerts`) that shows every ERPNext bell notification (Alert, Assignment, Mention, Share, Energy Point) as a bottom-right popup in real time, plus a desktop notification when the browser is minimised or another tab is in front. Clicking a popup opens the document. Energy Point popups can be switched off in `my_alerts/alerts.py` (`SKIP_TYPES`).
- **Why it helps:** Desk notifications are easy to miss — an assignment or mention sits in the bell until someone looks. A popup that follows the user across tabs is the smallest fix for "I didn't see the assignment", and the desktop notification covers the minimised-browser case. A five-minute install for any client whose team complains about missing assignments.
- **Note:** MIT, created 9 Dec 2026, 0 stars — brand-new and hours old, small (13 files) but complete: real code, install steps in the README. Test on a dev bench first.
- **GitHub:** https://github.com/SarveshLahare/my_alerts
- **Install:** `bench get-app https://github.com/SarveshLahare/my_alerts` then `bench --site YOUR_SITE install-app my_alerts` then `bench build --app my_alerts` and `bench restart`
- **Source:** https://github.com/SarveshLahare/my_alerts

### Sales Esign (sales_esign) — e-signing for sales orders

- **What:** A Frappe app (`sales_esign`) for signing sales orders — the app adds e-signature support to the sales flow, with a full design doc (FSD, setup guide, technical design) in its `docs/` folder.
- **Why it helps:** Clients that email quotations and orders back and forth still print, sign, scan and re-upload — an in-ERPNext signature step closes that loop inside the Sales Order itself. Small, but it removes a paper step from the most common document in the system.
- **Note:** MIT (copyright line still has `[year] [fullname]` placeholders), created 9 Dec 2026, 0 stars — brand-new, real app code with docs, but the README is thin (install only) and it installs from the `develop` branch, so treat it as early: read the docs folder before offering it to a client, and test on a dev bench first.
- **GitHub:** https://github.com/laidalavenia/Sales-Esign-Erpnext
- **Install:** `bench get-app https://github.com/laidalavenia/Sales-Esign-Erpnext --branch develop` then `bench --site your-site install-app sales_esign`
- **Source:** https://github.com/laidalavenia/Sales-Esign-Erpnext

## 2026-12-08

### Rx Delivery (rx_delivery) — pharmacy deliveries on ERPNext, from the till to the door

- **What:** A Frappe app (`rx_delivery`) for pharmacy deliveries on ERPNext: one **Rx Delivery** per order to deliver, made from a Sales Invoice (a POS sale), a Delivery Note or a Sales Order. It carries the address, GhanaPost GPS code, landmark, phone, zone and fee, whether to collect on delivery, and flags for controlled drugs (a pharmacist checks and signs before it leaves) and cold-chain items. A **dispatch board** shows what is waiting by zone — tick some, pick a courier, and a draft **Delivery Trip** is made with them as stops. **Rx Courier** keeps an ERPNext Driver and a Vehicle in step for couriers using their own bike or car. At the till (POS Next) a **Deliver** button opens a short form; the fee goes on the cart as the Delivery Fee item, and the Rx Delivery is made when the sale is submitted. If the customer pays the courier, the cashier takes payment as **Pay on Delivery** (a Cash-type clearing account, emptied at the courier's cash-up). A **driver page** on the courier's phone shows their runs with Call, WhatsApp, "On my way" and Map, and records each stop: Delivered (who received it, cash / MoMo collected, photo, signature; ID and name for controlled drugs) or Not delivered (why) — offline, it keeps what they record and sends it when back online. **Cash-up** settles each courier: deliveries since the last cash-up, cash and MoMo collected, their pay (per delivery, trip, km or a share of the fee) and what they hand in — on submit it raises a Purchase Invoice for non-employees' pay and a Journal Entry that clears the Pay on Delivery clearing account. Messages to customers go by WhatsApp links with fill-ins. Reports: **Deliveries** and **Courier Performance**.
- **Why it helps:** Pharmacies and small retailers that deliver are exactly the clients whose delivery work lives on paper and WhatsApp — this puts the whole flow (till → dispatch → courier phone → cash-up → ledger) inside ERPNext, with the money reconciled instead of trusted. The cash-up journal entries are the part other delivery apps skip, and the MoMo collection + per-delivery courier pay is the pattern a JazzCash/Easypaisa flow for a Pakistani pharmacy would follow. A ready-made add-on to offer pharmacy, retail and restaurant clients that already run POS.
- **Note:** No licence file visible, created 7 Dec 2026, 0 stars, 8 commits — brand-new and hours old, but complete: real code, guides and a thorough README. Ghana-specific as written (GhanaPost GPS codes, MoMo mobile money, Bolt/Yango couriers) — adapting the payment and address fields to Pakistan is work, not a given. The README also mentions an `rx_setup` companion app for the Guide buttons and feature switches, but no public `rx_setup` repo exists under the same author — those guide features are unavailable until it is published, while the delivery features live in this repo. Test on a dev bench first.
- **GitHub:** https://github.com/AlexanderApps/rx_delivery
- **Install:** `bench get-app https://github.com/AlexanderApps/rx_delivery.git` then `bench --site your-site install-app rx_delivery`
- **Source:** https://github.com/AlexanderApps/rx_delivery

### ai-bookkeeping-erpnext — a tested template for running double-entry books with AI agents on ERPNext

- **What:** A template (Python, standard library only) for running real double-entry books for several small companies with ERPNext and AI agents: a bank feed, payee rules, transfer pairing, separation of duties, an independent audit, reconciliation to the cent, a gated poster that is idempotent by bank transaction id, a month-end close calendar, period locks and a Monday CFO summary. AI prepares; a person approves anything that touches the ledger. The pieces: `books/engine.py` validates bank lines, classifies by payee rules, pairs transfers between own accounts and drafts one journal entry per bank line; `books/audit.py` is an independent auditor that does not import the engine; `books/reconcile.py` proves opening + movement = closing to the cent and lists likely causes, never plugs; `books/poster.py` is the only writer (backup, dry run, an approval file that must name the backup and the batch hash, all-or-nothing post, read back, one-month-at-a-time lock); `books/erpnext.py` builds the Journal Entry, reversal and Accounting Period payloads for ERPNext's REST API. `agents/books-ops/` is a Claude Code plugin: eight role agents, four skills and a gate hook that denies ledger writes without an approval tied to a backup. `python examples/demo.py` runs one invented month for two sample companies end to end.
- **Why it helps:** The most complete AI-bookkeeping pattern seen so far — and the governance is the point: separation of duties, an independent auditor that cannot see the preparer's reasoning, one writer, idempotency by bank id, and reconciliation to the cent with no plugging. It is the starting point for an "AI bookkeeping" service for small clients: the template plus a bank feed (SimpleFIN, from yesterday's app, is the obvious pair) turns monthly bookkeeping into a repeatable, sellable job. It also plugs straight into the Claude Code / agent work already in progress.
- **Note:** MIT, created 7 Dec 2026, 0 stars, 2 commits — a reference template, not a drop-in product, by its own README. Sample data only; the local JSON ledger stands in for ERPNext so the whole gate runs and is tested anywhere. Not accounting, tax or legal advice — check the setup with a licensed CPA before posting real entries to a real ledger, and keep your own backups. Write-up: https://ginojohn.com/ai-bookkeeping-erpnext
- **GitHub:** https://github.com/ginogeorge/ai-bookkeeping-erpnext
- **Install:** Not a Frappe app — no `bench get-app`. Clone the repo and run `python examples/demo.py` (Python 3.11+, standard library only); `books/erpnext.py` shows the real ERPNext REST calls to wire to a live site
- **Source:** https://github.com/ginogeorge/ai-bookkeeping-erpnext

### zk-attendance-erpnext — import ZKTeco fingerprint exports into ERPNext Attendance, with break-aware hours

- **What:** A small Python CLI tool that imports ZKTeco fingerprint terminal exports (`attlog.dat`, from the terminal menu: USB Manager → Download → Attendance Data) into ERPNext / Frappe HR Attendance, turning each person's day into **one Attendance record with net hours** and telling you why each day came out the way it did. The default policy assumes a four-punch day (morning in → break out → break in → evening out): double taps less than 3 minutes apart are merged; the break is found from the times (a gap of 20 min to 2 h starting between 12:00 and 15:29); clean break found → hours = last − first − break (net), otherwise gross, flagged; a single punch gives Present with 0 hours; status is Present at 4 h or more, Half Day below that; it never creates Absent records. All thresholds are configurable, and a `[[clock_corrections]]` entry shifts punches when a device clock was wrong. Safe by default: `sync` is a dry run until you pass `--apply`, only writes draft records, never touches submitted ones; re-runnable (the tool diffs against what is already in ERPNext and only creates or updates what changed). Each record gets a flag such as `4-punch ✓ net hours` or `no evening check-out — morning hours only`. No dependencies — pure Python 3.11+ standard library. Tests included.
- **Why it helps:** ZKTeco terminals are the standard fingerprint hardware in Pakistani offices, and the forum is full of people struggling to get their punches into ERPNext today. This is the smallest honest answer: no server, no paid app, no raw check-in mess — a USB export becomes draft Attendance records with net hours, ready to review and submit. A quick billable fix for any client whose HR attendance is still a spreadsheet.
- **Note:** MIT, created 7 Dec 2026, 0 stars, 2 commits — brand-new and hours old, but complete: real code, tests, examples and a thorough README. Built at an engineering consultancy in Saudi Arabia to replace manual attendance spreadsheets. Tested with ZKTeco firmware that writes the documented `attlog.dat` layout — other firmware may differ. Dry-run first on a dev site.
- **GitHub:** https://github.com/TDC-HussainAJ/zk-attendance-erpnext
- **Install:** Not a Frappe app — no `bench get-app`. `pip install git+https://github.com/TDC-HussainAJ/zk-attendance-erpnext`, then `zk-attendance sync attlog.dat -c config.toml --from 2026-03-01 --to 2026-03-31 --apply` (dry run without `--apply`)
- **Source:** https://github.com/TDC-HussainAJ/zk-attendance-erpnext


### Solvronix Pilot Connector — ask ERPNext questions in plain language, read-only

- **What:** A Frappe Cloud Marketplace app that adds an **Ask Pilot** button to every ERPNext desk page. Ask in plain language — "which customers are overdue more than 60 days?", "top 10 items by sales this quarter" — and get an answer with links to the source lists, records and reports it used, so every number can be checked. Read-only: it never creates, edits or submits documents. Users sign in through ERPNext's own OAuth 2.0 (with PKCE), each with their own account, so role permissions apply as normal, and you choose which roles see the button. It also makes phone alerts instant (assignments, mentions, approvals) and gives a short address (`your-erpnext/pilot`).
- **Why it helps:** The first AI-over-your-own-data offer that is safe to put in front of a client: read-only, permission-respecting, every answer checkable against the records it cites. A low-risk demo for any client who asks "can AI answer questions about my business?" — and a natural front end for the AI-bookkeeping work (Pilot answers the questions, the bookkeeping template does the posting).
- **Note:** Works with ERPNext / Frappe **version 16 only**. A Pilot account is required; free plan to try. No public GitHub repo found; announced on the forum 8 Dec by its builder (Solvronix). Pricing beyond the free plan is not stated — check before quoting.
- **Marketplace:** https://frappecloud.com/marketplace/apps/solvronix_pilot_connector
- **Install:** Frappe Cloud Marketplace (install on the site, connect at pilot.solvronix.com, reload). Self-hosted bench steps in the docs at https://pilot.solvronix.com.
- **Source:** https://discuss.frappe.io/t/pilot-connector-ask-your-erpnext-questions-in-plain-language-read-only/166266

### ERPNext Archive (erpnext_archive) — invoice PDFs locked in S3, unchanged, for as long as the law demands

- **What:** A Frappe app that archives each submitted Sales Invoice **once, unchanged**, in Amazon S3 (or any S3-compatible store) with Object Lock. Renders the PDF once, stores it as a private File on the invoice, records its SHA-256 in read-only fields; later calls return the same file and refuse if it was changed or deleted. A background job uploads with the checksum; in **Production** mode it sets an Object Lock (`COMPLIANCE`) until 31 December of the posting year plus the retention years. A daily check verifies every invoice has a matching locked object; missing objects are re-uploaded from the stored file, never re-rendered. Cancelling never deletes (object tagged `storniert=1`, credit note is a new object). Other apps can request the archived PDF through an `invoice_pdf_provider` hook.
- **Why it helps:** Audit-proof invoice retention is a requirement clients discover only when an auditor asks — and by then the original PDF is usually gone or re-rendered. Built for German retention rules (GoBD, 8 years), but the pattern is universal: any client who must prove "this is the invoice the customer received" needs render-once + hash + lock, and this app does all three with a daily reconciliation check.
- **Note:** GPL-3.0, created 8 Dec 2026, 0 stars — brand-new, but complete: real DocTypes, hooks, storage + reconcile code, CI and tests. Default branch is `develop`, not `main`. Switch to Production only with an Object Lock bucket and final invoice data — compliance-locked objects cannot be deleted by anyone, including the account root, until the date passes. Test on a dev bench with a test bucket first.
- **GitHub:** https://github.com/clicktrend/erpnext_archive
- **Install:** `bench get-app https://github.com/clicktrend/erpnext_archive` then `bench --site <site> install-app erpnext_archive`. S3 credentials in `site_config.json` (`archive_s3_key`, `archive_s3_secret`); bucket/mode in *Archive Settings*.
- **Source:** https://github.com/clicktrend/erpnext_archive
## 2026-12-07

### frappe-simplefin — US bank feeds into ERPNext via SimpleFIN Bridge

- **What:** A Frappe app (`frappe_simplefin`) that pulls US/Canadian bank transactions into ERPNext through SimpleFIN Bridge ($15/year, read-only by design, works with most US/Canadian banks via MX). On a daily schedule or a **Sync Now** click, it queries SimpleFIN's `/accounts` endpoint with a sliding 14-day lookback, auto-creates any new SimpleFIN account as a `Bank`, GL `Account` and `Bank Account` (keyed on `integration_id = "sfin:<account_id>"`), and inserts settled transactions as submitted `Bank Transaction` rows — straight into the built-in **Bank Reconciliation Tool**, with no ERPNext core changes. Transactions are deduplicated on a composite ID, syncs are idempotent, and every sync updates two read-only checksum fields on the Bank Account so you can verify the ERPNext GL balance against what the bank reports. If SimpleFIN later changes an already-imported transaction, unreconciled rows are cancelled and replaced with an audit comment; reconciled rows are left alone and the diff is logged. Outbound calls are SSRF-hardened (HTTPS only, no redirects, hostnames restricted to `*.simplefin.org`, private/loopback DNS rejected). A live public SimpleFIN demo bridge means you can test the whole flow without a paid account or real bank credentials. Tests included.
- **Why it helps:** Automated bank feeds are the awkward part of self-hosted ERPNext for a small US business — Plaid production access for a single-company internal ERP is hit-or-miss, and Teller shut its API down in mid-2026. This is a $15/year, read-only answer that lands transactions in the standard reconciliation flow. For NexTash it is also a complete, tested reference for how a bank feed should be built — the same pattern (scheduled sync, dedup keys, checksum fields, reconciled-row protection) is what a Pakistani bank/JazzCash feed would need.
- **Note:** MIT, created 7 Dec 2026, 0 stars, 1 commit — brand-new and hours old, but complete: real code, tests, a demo mode and a thorough README. Tested on Frappe v16.62.2 / ERPNext v16.62.0 (should also work on v15+). US/Canadian banks only — no use for Pakistani bank accounts directly. Test on a dev bench first, and set **Sync Start Date** to the opening balance date before the first real sync.
- **GitHub:** https://github.com/KANNAHWORLD/frappe-simplefin
- **Install:** `bench get-app https://github.com/KANNAHWORLD/frappe-simplefin.git`
- **Source:** https://github.com/KANNAHWORLD/frappe-simplefin

### mise — a phone companion for ERPNext stock: check stock, log waste, receive, close the shift

- **What:** A mobile companion app (TypeScript, React, Vite, Tailwind, wrapped with Capacitor for iOS and Android, plus web) that talks directly to a live ERPNext instance over Frappe's REST API (`/api/method/login`, `/api/resource/Bin`, `/api/resource/Item`, `/api/resource/Stock Entry`) using staff credentials or an API key/secret. Kitchen and floor staff can check stock and low stock (search + native camera barcode scanning), log waste and spoilage in three steps (submits a `Stock Entry` — Material Issue — with reason Spoilage, Over-prep, Damaged or Expired plus an optional note), run a quick restock/receiving flow (Material Receipt), see a daily shift summary of today's waste and restock entries with a low-stock count, and work through a persistent closing checklist. Settings screen switches the active warehouse; a hidden offline demo mode lets you try it without a live server. Builds for iOS (Xcode) and Android (Android Studio); camera permission already set on both.
- **Why it helps:** The warehouse floor and the kitchen are where stock data goes stale — staff without a laptop either don't record waste or write it on paper and it never reaches ERPNext. This puts the three floor actions (check, waste, receive) on a phone, writing real Stock Entries, with barcode scanning and a shift checklist. It is a ready-made add-on to offer restaurant, catering, bakery, manufacturing and warehouse clients — and a working example of a Capacitor + REST API companion for any client who asks for a mobile app without a full custom build.
- **Note:** No licence file visible, created 6 Dec 2026, 0 stars, 17 commits, v0.1.0 — early, but real code with tests (`npm test`) and a demo mode. Test against a dev ERPNext site first, and use a limited-permission API user for floor staff rather than an admin key. Not a Frappe app — no `bench get-app`; clone the repo, `npm install`, `npm run dev` for web, `npm run cap:sync` + `npm run cap:ios` / `npm run cap:android` for the native apps.
- **GitHub:** https://github.com/Remgr12/mise
- **Install:** `npm install && npm run dev` (web) or `npm run cap:sync` + `npm run cap:ios` / `npm run cap:android` (native) — see the repo README for the ERPNext connection steps
- **Source:** https://github.com/Remgr12/mise

### Audrey — a Gemini Live voice co-worker for the factory floor, linked to ERPNext

- **What:** A standalone FastAPI + Gemini Live voice co-worker that turns spoken Hindi/Tamil-English floor requests into rule-checked, human-approved transactions in the plant's own systems — including a real ERPNext beside it. A worker with both hands busy speaks a sentence; Audrey records it, checks the plant's rules, reads it back, gets a named person's approval where it matters, and only then writes to the systems. Gemini suggests the action; deterministic code decides whether it is allowed — the model never writes to a plant system directly. Every sentence passes a commit protocol (Draft → read back → confirmed → approval → committed → final, with a 60-second undo), with four risk tiers, schema-checked typed drafts, plant rules as CEL expressions, a named approver who is never the speaker, re-checks at approval time, idempotent writes and an append-only audit trail. The demo ("One morning at Audrey Motors") runs one customer order through seven chapters in about ten minutes — Hinglish voice, discount rule, sales manager's approval, ERPNext Sales Order; a short delivery caught by camera, Purchase Receipt and stock; a machine stop in Tamil-English, warranty rule, three ERPNext documents from one sentence; quality stops, Quality Inspections and Non Conformance; and the MD asking "why did the order slip?" with an answer from live ERPNext, every fact linked to its source. Also: a live 3D digital twin per area, camera reads, and agent mode (worker, Audrey and approver agents, each its own Gemini conversation, no script). Runs without a Gemini key in recorded mode; a key switches on live voice and agent mode. Tests: 135 passing.
- **Why it helps:** This is the most complete voice-AI + ERPNext demo seen so far, and the governance is the point — approvals, separation of duties, undo and an audit trail are exactly what a manufacturing client needs before letting voice near their ERP. As a product it is a hackathon build, but as a reference it shows how to wire Gemini Live to ERPNext REST APIs safely, and the recorded demo runs offline with no key — so it can be shown in a client meeting tomorrow. For a factory client, the pitch is a voice layer on top of the ERPNext they already run: workers speak, the rules decide, a person approves, ERPNext records it.
- **Note:** No licence file visible, created 6 Dec 2026, 0 stars, 4 commits — built for the **Build with Google Gemini: Voice & Conversational AI Challenge** (team "May The Agents Be With You"), so treat it as a demo/reference build, not a supported product. Live model calls can incur charges with the provider. Test the recorded demo first; wire a real ERPNext only on a dev site. Not a Frappe app — no `bench get-app`; standalone Python 3.11+ service (`uv venv && uv pip install -e ".[dev]"`, `.venv/bin/python -m audrey.server`).
- **GitHub:** https://github.com/jaidevk04/Audrey
- **Install:** Standalone service — `uv venv && uv pip install -e ".[dev]"` then `.venv/bin/python -m audrey.server` (http://localhost:8040/overview); optional real ERPNext via `scripts/erp_seed.py`
- **Source:** https://github.com/jaidevk04/Audrey

### tillpost — offline-first POS for small clothing shops, on ERPNext

- **What:** Offline-first POS: an Android phone app and a Linux counter app from one Flutter codebase, with an ERPNext backend (the `tillpost` Frappe app). Phone sells offline (outbox, never counted twice), offline catalog with photos, camera barcode scan, Bluetooth label printing; counter does keyboard-first selling, held carts, discounts, split payment, bKash/Nagad mobile payments matched from SMS, purchasing with landed costs, customers/loyalty/halkhata credit, cash shifts and reports. ERPNext does the real bookkeeping.
- **Why it helps:** Built for shops where the internet comes and goes and payment is cash + mobile money — the exact conditions of small retail in Pakistan and Bangladesh. A ready-made POS offer for retail/clothing clients, and a Flutter + ERPNext reference.
- **Note:** GPL-3.0, created 7 Dec 2026, 0 stars — but running in production in a family clothing shop in Bangladesh since Nov 2026, 380 Flutter tests + ~290 backend tests, demo shop in Docker. bKash/Nagad are Bangladesh mobile money (JazzCash/Easypaisa would need adapting).
- **GitHub:** https://github.com/sbferdous/tillpost
- **Install:** No direct `bench get-app` — the Frappe app is in `backend/`; demo shop via `docker compose up -d`, see the repo README
- **Source:** https://github.com/sbferdous/tillpost

### WAsal for ERPNext — send invoices and orders to customers on WhatsApp

- **What:** A Frappe app that sends Sales Invoice, Quotation, Sales Order, Delivery Note and Payment Entry to customers on WhatsApp as a PDF with a message, via the WAsal service. Link the company number once by QR scan (no Meta approval, no templates); auto-send on submit; WhatsApp as a channel in ERPNext Notifications (incl. payment reminders); one number per company; Jinja messages; customer WhatsApp numbers auto-filled; delivery log (sent/delivered/read/failed).
- **Why it helps:** WhatsApp is where Pakistani customers actually read messages — invoices sent there get seen. One click or automatic on submit, plus payment reminders on the channel customers check.
- **Note:** MIT, created 7 Dec 2026, 0 stars — brand-new. Depends on the third-party WAsal service (free API key from wasal.codexters.io; plans/limits apply, one key per site). QR-linked sessions can be less stable than the official WhatsApp Business API. Test on a dev bench first.
- **GitHub:** https://github.com/UsmanSanawar/wasal_erpnext_whatsapp
- **Install:** `bench get-app --branch version-16 https://github.com/UsmanSanawar/wasal_erpnext_whatsapp` (branches version-14/15/16) then `bench --site your-site install-app wasal_erpnext`
- **Source:** https://github.com/UsmanSanawar/wasal_erpnext_whatsapp

### Closeout — pre-close checklist before you post a Period Closing Voucher

- **What:** A read-only "Close Readiness" report for one company and fiscal year: GL balanced to year end, no drafts, bank reconciled, no unallocated payments, earlier years closed, no pending/failed repost jobs, Stock Closing Entry done, depreciation booked, FX balances vs year-end rate.
- **Why it helps:** Period close is when hidden messes surface. Check them before submit instead of after — a small, repeatable year-end close service for every client with a December year end.
- **Note:** MIT, repo created 24 Nov 2026, announced on the forum 7 Dec 2026. Depreciation check flags rows booked via own journal entries; FX uses only the site's Currency Exchange records. Also on the Frappe Cloud Marketplace.
- **GitHub:** https://github.com/s1dharthpv/closeout
- **Install:** `bench get-app https://github.com/s1dharthpv/closeout` (default branch is `develop`)
- **Source:** https://discuss.frappe.io/t/closeout-a-pre-flight-checklist-before-you-post-a-period-closing-voucher-frappe-v16/166241

## 2026-12-06

### NBrain MENA Compliance — Pan-MENA e-invoicing for ERPNext (Saudi ZATCA, Egypt ETA, 8 VAT jurisdictions)

- **What:** Drop-in Frappe v15/v16 & ERPNext app for e-invoicing compliance across 8 MENA VAT jurisdictions: Saudi ZATCA Phase 1 & 2 (TLV Base64 QR + PIH Previous Invoice Hash SHA-256 chain from the official ZATCA genesis hash), Egypt ETA v1.0 (canonical serializer + SHA-256 document hash), 2- and 3-decimal MENA VAT (SA 15%, EG 14%, AE 5%, BH 10%, OM 5%, JO 16%, MA 20%, TN 19%), plus Jinja2 print-format filters for Arabic Tafqeet (amount in words), ZATCA QR, ETA hash, exact VAT and IBAN validation (18 Arab countries). Hooks on Sales Invoice and POS Invoice validate at submit.
- **Why it helps:** ZATCA Phase 2 is a hard legal requirement for any Saudi business — an invoice without a valid QR and hash chain is non-compliant. This is a ready-made, MIT-licensed answer for Gulf clients instead of a custom e-invoicing build, and the same app covers Egypt, UAE, Bahrain, Oman, Jordan, Morocco and Tunisia.
- **Note:** MIT, created 6 Dec 2026, 0 stars — small app (validation hooks + print-format helpers, no new DocTypes); test the ZATCA QR and PIH chain against ZATCA's own validator on a dev bench before promising compliance to a client. By NBrain (Eng. Nadeem Mohamed Badr El-Din).
- **GitHub:** https://github.com/NBrain-Studio/frappe-nbrain-mena-compliance
- **Install:** `bench get-app https://github.com/NBrain-Studio/frappe-nbrain-mena-compliance`
- **Source:** https://github.com/NBrain-Studio/frappe-nbrain-mena-compliance

### Frappe S3 Integration — S3-compatible attachment storage for Frappe v16 & ERPNext

- **What:** Offloads ERPNext/Frappe attachments to S3-compatible storage (AWS S3, Cloudflare R2, MinIO, Backblaze B2) with zero core modifications — native Frappe hooks (`write_file`, `delete_file_data_content`), DocType include/exclude lists, minimum file size and extension filters, multipart upload for files ≥ 8 MB, two-way migration (Local ↔ S3), private files behind Frappe permission checks + short-lived pre-signed URLs, audit logging, and a tabbed S3 Storage Settings dashboard with live counts. First-class Cloudflare R2 and custom CDN support for zero-egress public delivery.
- **Why it helps:** Attachments are what bloat ERPNext benches — invoices, HR documents and product images fill expensive SSDs and make `bench backup --with-files` balloon to tens of GB. Moving files to cheap object storage keeps servers lean and backups fast, and R2's zero egress makes it cheap to serve.
- **Note:** MIT, created 6 Dec 2026, 0 stars — Frappe v16, Python 3.14+, has CI; test on a dev bench first, and plan the migration of existing local files (the app supports two-way migration).
- **GitHub:** https://github.com/b0yx/frappe_s3_integration
- **Install:** `bench get-app https://github.com/b0yx/frappe_s3_integration`
- **Source:** https://github.com/b0yx/frappe_s3_integration

### Warehouse Labels — barcode/QR labels + hierarchical storage locations for ERPNext v16

- **What:** Warehouse location management (hierarchical physical storage locations up to 4 levels, bulk creation, automatic loose-stock locations, native ERPNext Warehouse integration) plus configurable barcode labels (Code 128 and QR, text-only, configurable dimensions/fonts, directional arrows, rendered previews, batch generation) printed via PDF, PNG, ZPL (thermal printers) or direct CUPS/IPP printing, with persistent printer profiles, print-job history, duplicate-submission protection and English/German translations. Hardware-tested on Brother PT-P700 (24 mm tape); Zebra-compatible via ZPL.
- **Why it helps:** Stock-heavy clients (spare parts, workshops, warehouses) need physical identification of items and locations — this turns ERPNext's Warehouse tree into labelled, scannable locations instead of a custom print workflow, and the CUPS/ZPL printing is the part that is usually painful to build.
- **Note:** MIT, v0.2.0, created 5 Dec 2026, 0 stars — requires ERPNext v16; test on a dev bench first, and confirm the label profile against the client's actual printer (Zebra hardware validation still pending per the README).
- **GitHub:** https://github.com/bebbo666/warehouse-labels
- **Install:** `bench get-app https://github.com/bebbo666/warehouse-labels`
- **Source:** https://github.com/bebbo666/warehouse-labels

### Frappe Files MCP — MCP gateway + ChatGPT file exchange + report/document exports for Frappe v16+

- **What:** A portable Frappe v16+ app that wraps Frappe's built-in MCP server and adds bidirectional ChatGPT file exchange, Desk-parity private attachment reading (native MCP image vision, pure-Python extraction for PDF/DOCX/XLSX/CSV/TXT/JSON), and on-demand report & document exports — all behind a single OAuth-protected Streamable HTTP endpoint. 21 tools: the 13 native `frappe.mcp.tools` plus 8 file-exchange/export tools (`get_attachment`, `upload_and_attach_files`, `create_document_with_files`, `list_reports`, `run_and_export_report`, `export_document_pdf`, …). SSRF-hardened streaming downloads, files default to private with SHA-256 proof, full docs in the repo.
- **Why it helps:** This is the missing piece for AI workflows on ERPNext: ChatGPT (or any MCP client) can read a client's attached invoice, upload a file straight onto a document, and export a report as XLSX/PDF — with Desk permissions enforced. It turns "AI assistant for ERPNext" from a demo into something that can touch real documents safely.
- **Note:** MIT, created 5 Dec 2026, 0 stars — requires enabling MCP in System Settings; test on a dev bench first, and review the OAuth/host-allowlist settings before exposing the endpoint. By ztechnium.
- **GitHub:** https://github.com/ztechnium/frappe_files_mcp
- **Install:** `bench get-app https://github.com/ztechnium/frappe_files_mcp`
- **Source:** https://github.com/ztechnium/frappe_files_mcp

### Crema — AI brochure writer + in-Desk AI chat for Frappe

- **What:** A Frappe app (`frappe_crema`, module **Crema AI**) with two Desk pages: a **Crema Brochure** page that takes a company name + website and writes a full company brochure in markdown (Save as PDF stores it as a Company Brochure record with the PDF attached), and a **CremaChat** page — a general chatbot with markdown replies, Stop/Copy/Regenerate/New chat, each chat saved as a Crema Assistant record. The LLM is configured in Crema Setting: Ollama, Gemini, OpenAI, Claude or Deepseek.
- **Why it helps:** Two things clients actually ask for in one small app — an AI-written company profile/brochure from their own website, and an AI chat that lives inside Desk. Ollama support means the demo can run on a local model with no API key cost.
- **Note:** MIT, created 6 Dec 2026, 0 stars, 2 commits — the README's install command uses `--branch version-1`, but no such branch/tag exists (default branch is `master`); install from the plain URL. The `openai` Python package is not in `pyproject.toml` yet — install it in the bench env before use. Test on a dev bench first.
- **GitHub:** https://github.com/PatelAasif-Official/CremaFrappe
- **Install:** `bench get-app https://github.com/PatelAasif-Official/CremaFrappe`
- **Source:** https://github.com/PatelAasif-Official/CremaFrappe

### frappe-part11 — FDA 21 CFR Part 11 compliance for ERPNext

- **What:** FDA 21 CFR Part 11 compliance for ERPNext — hash-chained audit trails, electronic signatures, immutable records. The app (`frappe_part11`, module `part11_core`) ships a `doctype` folder plus `audit.py` and `integrity.py` for the hash chain and signature logic.
- **Why it helps:** Pharma and life-science clients cannot use ERPNext in regulated production without Part 11 controls (e-signatures + tamper-evident audit trails). A ready-made starting point instead of a custom compliance build.
- **Note:** No licence file visible, created 6 Dec 2026, 0 stars, 1 commit, very thin README — verify the hash chain and e-signature flow on a dev bench before promising Part 11 compliance to any client.
- **GitHub:** https://github.com/GuapoCloud69/frappe-part11
- **Install:** `bench get-app https://github.com/GuapoCloud69/frappe-part11.git`
- **Source:** https://github.com/GuapoCloud69/frappe-part11

### VEX Pay — payment gateway for ERPNext (Venezuela, VES/USDT)

- **What:** A Frappe app (`vexpay_erpnext`, v0.1.0 beta) that adds VEX Pay as a payment gateway to ERPNext v15 and v16. Customers pay a Payment Request on VEX Pay's hosted checkout in bolívares or USDT; when VEX Pay reports the payment, ERPNext records the Payment Entry against the invoice or order. Webhook registered on save, plus a 10-minute scheduled check for missed webhooks. Full guide at https://docs.vexpay.app/erpnext.
- **Why it helps:** Venezuela-only, so not a product for NexTash clients directly — but a complete, tested reference for building a payment gateway on Frappe's `payments` app, which is exactly the pattern a JazzCash/Easypaisa gateway for Pakistani clients would follow.
- **Note:** MIT, created 6 Dec 2026, 0 stars — v0.1.0 beta, Venezuela-only (VES/USDT); requires the `payments` app on the same site; refunds are recorded by hand. Read-only mirror — issues welcome, PRs can't be merged there. Test with a Test key before any live payments.
- **GitHub:** https://github.com/chuventures/vexpay-erpnext
- **Install:** `bench get-app https://github.com/chuventures/vexpay-erpnext`
- **Source:** https://github.com/chuventures/vexpay-erpnext

### Project From Sales Order — templated projects on submit

- **What:** Creates the project for a submitted Sales Order using a **Project Template**, so the project starts with its tasks instead of starting empty. ERPNext's built-in Create → Project copies header fields but leaves the template empty, and a template set later never creates tasks — this app closes exactly that gap. Never blocks an order (creation is queued after commit), idempotent (one project per order), runs as Administrator, estimated costing defaults to net total.
- **Why it helps:** Project-based clients (engineering, services, construction, implementation work) live on Sales Order → Project, and today that handover is manual. This automates it with zero core changes and no monkeypatching.
- **Note:** MIT, created 6 Dec 2026, 0 stars — canonical repo is git.openso.de (the GitHub repo is its mirror); the app installs switched off until enabled in settings. ERPNext v15, v16 and v17 compatible.
- **GitHub:** https://github.com/openso-de/project-from-sales-order
- **Install:** `bench get-app https://git.openso.de/openso/project-from-sales-order`
- **Source:** https://github.com/openso-de/project-from-sales-order

## 2026-12-05

### Rao Rental — equipment rental (tools, generators, scaffolding) for ERPNext v16

- **What:** Rental of power tools, generators and scaffolding on ERPNext v16: Rental Order with deposit, serial-tracked issue from yard to "On Rent", extensions, returns counted good/damaged/lost, billing to Sales Invoice (daily/weekly rates) and deposit settlement. Setup command creates the warehouses, accounts, service items and price lists.
- **Why it helps:** Equipment hire is a real client vertical (tool hire, generator rental, scaffolding — common in construction) and this is a complete, ready-made workflow instead of custom-building rental on top of stock and sales.
- **Note:** MIT, created 5 Dec 2026, 0 stars — test on a dev bench first; built for one hire business (Rao Tool Hire), drafted with Claude Code and reviewed by the author.
- **GitHub:** https://github.com/satyambitm/rao_rental
- **Install:** `bench get-app https://github.com/satyambitm/rao_rental`
- **Source:** https://github.com/satyambitm/rao_rental

### Rebuilds — rebuild jobs for Frappe/ERPNext (ECUs, gearboxes, …)

- **What:** A customer asks for a unit to be rebuilt: public web form with instant reply (job number, price, shipping instructions), an 8-stage workflow (Requested → Received → Pre-tested → Handed Off → Received Back → Post-tested → Paid → Shipped), stage emails, pricing from Item Prices, then a Sales Invoice + payment link and a Purchase Invoice to the rebuilder. Leans on ERPNext's own wiring (Web Forms, Workflow, Email Templates, Item Prices, Payment Request); optional CRM Lead per request when Frappe CRM is installed.
- **Why it helps:** Rebuild/remanufacturing service businesses (ECU, gearbox, electronics repair) are a real niche, and this is a complete self-serve flow — request, price, pay — that would otherwise be custom-built per client.
- **Note:** AGPL-3.0, created 5 Dec 2026, 0 stars — requires ERPNext; test on a dev bench first. Published by Zephyrex Technologies Limited.
- **GitHub:** https://github.com/JamesonRGrieve/frappe-rebuilds
- **Install:** `bench get-app https://github.com/JamesonRGrieve/frappe-rebuilds`
- **Source:** https://github.com/JamesonRGrieve/frappe-rebuilds

## 2026-12-04

### Benchpress Scheduler — self-hosted booking links on your own Frappe site (Frappe v16)

- **What:** Booking and scheduling for Frappe v16: booking links, team round robin, Google Meet and Zoho integrations, embeds on any page, and reports. Vue + Reka UI frontend, a wiki user guide and screenshots in the repo. By Benchpress.
- **Why it helps:** Booking links on the team's own Frappe site instead of an external scheduler — and every service client that takes appointments (clinics, consultants, training) is a buyer for the same setup.
- **Note:** MIT, created 4 Dec 2026, 0 stars — Frappe v16 only; test on a dev bench first.
- **GitHub:** https://github.com/Venkateshvenki404224/benchpress_scheduler
- **Install:** `bench get-app https://github.com/Venkateshvenki404224/benchpress_scheduler`
- **Source:** https://github.com/Venkateshvenki404224/benchpress_scheduler

### ZoomOps — multi-account Zoom meetings + webinars from Frappe Desk

- **What:** Manage meetings and webinars across about 10 separate Zoom accounts from Desk: schedule, edit and cancel; two-way sync; attendance tracking; audit trail of every Zoom API call and meeting change. One Zoom Meeting DocType holds meetings and webinars; panelists with personal join links; registration with approve/deny in bulk; Find Free Account across all accounts; double-booking check per host. Server-to-Server OAuth per account, encrypted secrets. Built for Frappe v15, also targets v16.
- **Why it helps:** Training sessions, webinars and client demos all run on Zoom — managing them from inside ERPNext, with attendance next to the customer record, turns a calendar chore into a sellable "training & webinar" workflow.
- **Note:** MIT, created 4 Dec 2026, 0 stars — test on a dev bench first; needs a Zoom Server-to-Server OAuth app per account.
- **GitHub:** https://github.com/sharif-basha/zoomops
- **Install:** `bench get-app https://github.com/sharif-basha/zoomops`
- **Source:** https://github.com/sharif-basha/zoomops

### Welcome Aboard — access-request approvals in Telegram for ERPNext onboarding

- **What:** Employee access requests live in ERPNext and managers approve them in Telegram (via Activepieces flows). Core rules are database-free and unit-tested without a bench. The project repo (AlionaVr/WelcomeAboard) holds the plan and deployment files; this is the app repo.
- **Why it helps:** Onboarding access is a manual WhatsApp/email chase at most clients — a Telegram approval flow inside the HR process is a concrete onboarding improvement to offer with every HRMS implementation.
- **Note:** MIT, created 4 Dec 2026, 0 stars — needs the Activepieces flows from the project repo to run end to end; test on a dev bench first.
- **GitHub:** https://github.com/AlionaVr/welcome_aboard
- **Install:** `bench get-app https://github.com/AlionaVr/welcome_aboard --branch main` then `bench install-app welcome_aboard`
- **Source:** https://github.com/AlionaVr/welcome_aboard

## 2026-12-03

### gohighlevel_app — two-way GoHighLevel ↔ Frappe/ERPNext contact sync

- **What:** Two-way contact synchronisation between GoHighLevel (leads, tags, owners, conversations) and Frappe/ERPNext (customers, quotes, invoices, projects). Names, email, phone and address sync both ways with a conflict policy, normalised before comparing, without either side overwriting the other's business data.
- **Why it helps:** Agency and sales-led clients live in GoHighLevel while their money lives in ERPNext — this bridge replaces manual re-keying, and a working sync is a sellable integration service.
- **Note:** MIT (licence added since yesterday — the repo was renamed from gohighlevel_connector to gohighlevel_app). Hours old, 0 stars — read the conflict policy and test on a dev bench before promising it to a client.
- **GitHub:** https://github.com/Get-Growth-Venture/gohighlevel_app
- **Install:** `bench get-app https://github.com/Get-Growth-Venture/gohighlevel_app`
- **Source:** https://github.com/Get-Growth-Venture/gohighlevel_app

### frappe-euer — German EÜR cash-basis profit report + VAT annual return (ERPNext v16)

- **What:** A Frappe/ERPNext v16 app for German sole traders using the cash-basis profit calculation (Einnahmenüberschussrechnung, EÜR). It reads the ERPNext ledger and produces the EÜR profit report, VAT annual return figures and AVEÜR. GPL-3.0, with CI.
- **Why it helps:** German compliance is the local requirement that wins or loses a DACH deal — an EÜR app in the catalogue means a German sole-trader prospect gets an answer instead of a custom-build quote.
- **Note:** Germany-only. Brand-new, 0 stars — verify the output against a real German tax adviser's expectations before proposing.
- **GitHub:** https://github.com/hotfix/frappe-euer
- **Install:** `bench get-app https://github.com/hotfix/frappe-euer`
- **Source:** https://github.com/hotfix/frappe-euer

### frappe_van_sales — van-sales backend API for ERPNext v15/v16

- **What:** The backend for a Van Sales Flutter app: token-auth login returning API key/secret and the POS Profiles the user may use, a one-call bootstrap (item images, item groups, prices, stock), and order sync — so a delivery rep's van route runs off ERPNext data. Works with ERPNext v15 and v16.
- **Why it helps:** Van sales / route distribution is a standard ask from FMCG and distribution clients, and ERPNext has no built-in van-sales flow — this is the backend half of one, ready to build on.
- **Note:** No licence stated. Backend only — it needs the companion Flutter app to be a complete solution, so treat it as a starting point, not a finished product.
- **GitHub:** https://github.com/hafeesk/frappe_van_sales
- **Install:** `bench get-app https://github.com/hafeesk/frappe_van_sales`
- **Source:** https://github.com/hafeesk/frappe_van_sales

### erpnext_ui_theme — design-token theme engine for Desk

- **What:** A design system and theme engine for Frappe/ERPNext Desk: a central design-token registry exposed as `--ui-*` CSS custom properties, six restrained theme presets (four light, two dark), Light/Dark/Automatic appearance, per-user preferences and site-wide admin defaults, and live preview before saving. MIT.
- **Why it helps:** First impressions win demos — a token-based theme is a cheap, reversible way to make a demo site look like a finished product.
- **Note:** Brand-new, 0 stars; default branch is `master`. Test on staging first — theme engines touch every Desk screen.
- **GitHub:** https://github.com/Kunalgadgi/erpnext_ui_theme
- **Install:** `bench get-app https://github.com/Kunalgadgi/erpnext_ui_theme`
- **Source:** https://github.com/Kunalgadgi/erpnext_ui_theme

### Shopify Integration — standalone Shopify connector, now GraphQL (announced 30 Nov)

- **What:** A standalone integration connecting ERPNext with Shopify, now GraphQL-based (was REST). Webhooks register on the shop, so orders, payments, fulfilments and cancellations flow into ERPNext the moment Shopify records them — Sales Order on `orders/create`, Sales Invoice + Payment Entry on `orders/paid`, Delivery Note on fulfilment. Items and stock move the other way, with historical order import and multi-store support with store-based filters. GPL-3.0, `develop` branch, Frappe/ERPNext v16.
- **Why it helps:** Shopify is the storefront most e-commerce clients already run — the modern, webhook-driven answer when a Shopify seller asks for ERPNext, replacing the old bundled REST connector.
- **Note:** Needs Ecommerce Core installed first. Static tokens only work for custom apps created before 1 Jan 2026 — new shops use the OAuth 2.0 client-credentials flow.
- **GitHub:** https://github.com/aerele/shopify
- **Install:** `bench get-app https://github.com/aerele/ecommerce-core.git --branch develop` then `bench get-app https://github.com/aerele/shopify.git --branch develop`, then `bench --site <site> install-app ecommerce_core` and `install-app shopify_integration`
- **Source:** https://discuss.frappe.io/t/whats-new-in-frappe-ecommerce-integrations/166093

### Unicommerce Integration — standalone Unicommerce Uniware connector (announced 30 Nov)

- **What:** A standalone integration connecting ERPNext with Unicommerce Uniware: catalogue and stock push to every connected channel, order/invoice/fulfilment import, cancellations and RTO/customer returns with draft Credit Notes, shipment manifests with PDF, and GRN upload through the Auto GRN API. GPL-3.0, `develop` branch, Frappe/ERPNext v16.
- **Why it helps:** Unicommerce is the multichannel backbone for sellers on Indian marketplaces — a client on Uniware gets ERPNext as the back office without double entry, and the GRN/manifest flows cover the warehouse side too.
- **Note:** Needs Ecommerce Core installed first. India/marketplace-focused — only relevant where the client actually runs Uniware.
- **GitHub:** https://github.com/aerele/unicommerce
- **Install:** `bench get-app https://github.com/aerele/ecommerce-core.git --branch develop` then `bench get-app https://github.com/aerele/unicommerce.git --branch develop`
- **Source:** https://discuss.frappe.io/t/whats-new-in-frappe-ecommerce-integrations/166093

### Ecommerce Core — shared foundation for the standalone connectors (announced 30 Nov)

- **What:** The shared foundation the Shopify and Unicommerce apps sit on: product mapping, integration logs, warehouse mapping, inventory synchronisation, scheduling, customer and address mapping, and shared tax/pricing utilities. GPL-3.0, `develop` branch, Frappe/ERPNext v16.
- **Why it helps:** Any future ecommerce connector (WooCommerce, Amazon, Daraz) can be built on the same contracts instead of from scratch — it is the piece that makes the next integration a week of work instead of a month.
- **Note:** Not a connector by itself — install a compatible connector app after it.
- **GitHub:** https://github.com/aerele/ecommerce-core
- **Install:** `bench get-app https://github.com/aerele/ecommerce-core --branch develop`
- **Source:** https://discuss.frappe.io/t/whats-new-in-frappe-ecommerce-integrations/166093

### frappe-web-form-recaptcha — Google reCAPTCHA v2 on public Frappe Web Forms (evening)

- **What:** A Frappe v16 app that puts Google reCAPTCHA v2 (checkbox) on every public Web Form, including ones created later — no per-form setup. The site key is served to Guest web-form pages, the token is verified with Google before anything is saved, and a missing, invalid or reused token, a wrong hostname or an unreachable Google refuses the form. Logged-in users and API calls are not checked. MIT.
- **Why it helps:** Every public lead/contact form on an ERPNext site is a spam target, and Frappe keeps captchas out of core. A small, well-tested fix — five minutes to install, and it protects every form at once.
- **Note:** Needs a Google reCAPTCHA site key + secret in site config; without both keys the app does nothing. Do not write the secret with `bench set-config` — bench logs the whole command.
- **GitHub:** https://github.com/team-obi-wan/frappe-web-form-recaptcha
- **Install:** `bench get-app https://github.com/team-obi-wan/frappe-web-form-recaptcha`
- **Source:** https://github.com/team-obi-wan/frappe-web-form-recaptcha

### erpnext-shipping-integrations — PostNL shipping labels from the Delivery Note (evening)

- **What:** Creates carrier shipping labels directly from ERPNext, starting with PostNL for parcels to the Netherlands, Belgium and Germany via the official PostNL APIs: one-click label from the Delivery Note, bulk print runs merged into one PDF for a thermal (A6) printer, void and reprint, tracking polled back into ERPNext, return labels on request or in the box, and a daily email when something needs attention. Carrier-neutral — other apps can add carriers and subscribe to its shipping events. MIT.
- **Why it helps:** Clients who ship their own orders currently leave ERPNext to make labels. This keeps labels, printing, tracking and returns inside ERPNext — and the carrier-neutral design is the template for adding a Pakistani carrier the same way later.
- **Note:** PostNL only for now, and NL/BE/DE only — a Europe-facing offer, not a Pakistan one. Test the print-run flow with a real thermal printer before promising it.
- **GitHub:** https://github.com/candemiralp/erpnext-shipping-integrations
- **Install:** `bench get-app https://github.com/candemiralp/erpnext-shipping-integrations`
- **Source:** https://github.com/candemiralp/erpnext-shipping-integrations

### rfm_erpnext — RFM customer segmentation, churn alerts and win-back (evening)

- **What:** Scores every customer on Recency, Frequency and Monetary value from submitted Sales Invoices, places them in segments (Champions, Loyal Customers, At Risk, Cannot Lose Them) and shows the result in a visual workspace and on the Customer list/form. Configurable quantile or threshold scoring, churn alerts and win-back follow-ups. Reads only standard doctypes, no data export or BI tool needed. MIT, 1 star.
- **Why it helps:** ERPNext reports answer "what did we sell", not "who stopped buying". This turns the same invoice data into a call list of slipping customers — a concrete, demo-able win for any sales-led client.
- **Note:** Hours old, 1 star; default branch is `develop`. Run it against a copy of real data first and sanity-check the segments before showing a client.
- **GitHub:** https://github.com/OneBook-ERP/rfm_erpnext
- **Install:** `bench get-app https://github.com/OneBook-ERP/rfm_erpnext --branch develop`
- **Source:** https://github.com/OneBook-ERP/rfm_erpnext

### Real-Estate — full property management for ERPNext v15/v16 (evening)

- **What:** End-to-end real-estate and property portfolio management: property/unit master with geo-coordinates and document vault, submittable lease agreements with renewal wizard and rent escalation, security-deposit ledger with automatic Journal Entries, a daily billing engine for rent, maintenance tracking, sales, owner statements, listings/inquiries, a tenant portal, portfolio dashboard and AI-generated tenancy clauses.
- **Why it helps:** Property management is a real ERPNext vertical — builders, housing societies and property managers in Lahore all run on spreadsheets. A complete leasing + billing + maintenance suite is a pitchable package, not a custom build.
- **Note:** No licence stated. Published today; screenshots in the README are from June 2026, so the code predates today's publication. The README's install command still points at the original `Zaryab03/real_estate` repo, which is no longer public — install from this copy instead. The repo also carries an empty `reve_consult` submodule; verify the install on a dev bench before quoting it.
- **GitHub:** https://github.com/salmanadayatt/Real-Estate
- **Install:** `bench get-app https://github.com/salmanadayatt/Real-Estate`
- **Source:** https://github.com/salmanadayatt/Real-Estate

### express_tally — Tally Prime → ERPNext migration, masters + transactions (evening)

- **What:** Migrates data from Tally Prime to ERPNext over the Frappe REST API: masters (Account, Customer, Supplier, Contact, Address) and transactions (Purchase Invoice, Sales Invoice, Payment Entry, Journal Entry), driven by TDL files loaded in Tally Prime. A fixed fork of laxmantandon/express_tally. Requires the india-compliance app.
- **Why it helps:** Tally is the accounting system most Pakistani and Indian SMEs already run — every Tally-to-ERPNext migration starts with this exact data move. A working migration tool turns a "we'll re-key everything" objection into a fixed-scope migration offer.
- **Note:** A fork, not the original — the README's install command still points at laxmantandon/express_tally; install from this repo instead. Needs india-compliance installed first and TDL files loaded in Tally Prime; test the full migration on a trial company before quoting a client migration.
- **GitHub:** https://github.com/omthakuralera/express_tally
- **Install:** `bench get-app https://github.com/omthakuralera/express_tally`
- **Source:** https://github.com/omthakuralera/express_tally

### erpnext-ecommerce-integrations-shopify-extensions — refunds, payouts and fulfilment back to Shopify (evening)

- **What:** Fills the gaps in the old `ecommerce_integrations` Shopify connector (v15): fulfilment and tracking pushed back to Shopify from ERPNext labels, delivery updates as the parcel moves, Shopify refunds becoming credit notes and refund payments with restocked items back in stock, return labels for Shopify-approved returns, Shopify Payments payouts and fees booked against the bank, and customer data requests/retention. MIT.
- **Why it helps:** The old connector only brings Shopify data in — refunds and payouts never reached the books. For any client still on the v15 connector, this closes the loop without replacing the connector.
- **Note:** Under construction — each feature arrives behind its own setting, off by default. Requires ERPNext + the old `ecommerce_integrations` app on version-15; it does NOT work with the new standalone Aerele Shopify app.
- **GitHub:** https://github.com/candemiralp/erpnext-ecommerce-integrations-shopify-extensions
- **Install:** `bench get-app https://github.com/candemiralp/erpnext-ecommerce-integrations-shopify-extensions`
- **Source:** https://github.com/candemiralp/erpnext-ecommerce-integrations-shopify-extensions

### assets_addon — Asset Card depreciation report for ERPNext Assets (evening)

- **What:** Adds an Asset Card report (monthly depreciation schedule + summary) to ERPNext Assets, with a button on the submitted Asset form and automatic linking into the Assets workspace; includes an optional demo seed of 5 assets. MIT.
- **Why it helps:** Asset-heavy clients (manufacturing, fleet, construction) ask for a per-asset depreciation card constantly, and ERPNext's standard asset reports don't show it this way. A small, focused add-on that answers a recurring accounts question.
- **Note:** README is in Arabic (the app UI is standard ERPNext); single-report add-on, not a suite. Default branch is literally named `N`.
- **GitHub:** https://github.com/wazen1/assets_addon
- **Install:** `bench get-app https://github.com/wazen1/assets_addon.git --branch N`
- **Source:** https://github.com/wazen1/assets_addon

## 2026-12-02

### frappe_voice_ai — conversational payment reminders: AI voice agents that phone customers about overdue invoices

- **What:** Build a voice agent in ERPNext (ElevenLabs or Bolna) and let it phone customers about overdue Sales Invoices via a Plivo SIP trunk. The agent verifies the caller, looks up the invoice, and extracts the outcome plus any promised payment date. ERPNext stores each reminder, the extracted result, a transcript and a private audio attachment, and creates an invoice-linked ToDo when finance needs to follow up. Voice Reminder Rules schedule calls by days after due date, minimum outstanding and calling window.
- **Why it helps:** Chasing overdue invoices by phone is the most awkward, most skipped collections work on every accounts-heavy site — this automates the call itself while keeping the result, transcript and follow-up inside ERPNext. A ready-made "AI collections" service to offer clients with receivables trouble.
- **Note:** No licence stated. Needs an ElevenLabs API key and a Plivo number (paid telephony); Bolna trial accounts can only call verified numbers. Install is non-standard (pip install + apps.txt edit). Test on a dev bench with a test invoice first.
- **GitHub:** https://github.com/Sandeepambala/frappe_voice_ai
- **Install:** `bench get-app https://github.com/Sandeepambala/frappe_voice_ai.git`, then `env/bin/python -m pip install -e apps/frappe_voice_ai`, add `frappe_voice_ai` to `sites/apps.txt`, then `bench --site <site> install-app frappe_voice_ai` and `bench build --app frappe_voice_ai`
- **Source:** https://github.com/Sandeepambala/frappe_voice_ai

### erp_enhancements — Arabic base for Frappe / ERPNext v16: local font, Arabic wording, RTL and Desk fixes

- **What:** Improvements for Frappe and ERPNext v16 for any business that works in Arabic: the Almarai font served by the app itself (works offline), Arabic wording of core strings (Frappe, ERPNext, HRMS, Insights), an RTL fix for chart pages, narrow-screen header fixes, a Stock Entry Difference Account column, and accounting sidebar ordering. MIT licensed. No core edits, no monkey patches.
- **Why it helps:** Arabic-speaking clients (Gulf / Middle East) get a properly localised Desk out of the box — a real differentiator for NexTash's remote work in the region, and a cheap add-on for any Arabic demo.
- **Note:** Frappe v16 and ERPNext v16 only.
- **GitHub:** https://github.com/ahmadibrahimdev47/erp_enhancements
- **Install:** `bench get-app https://github.com/ahmadibrahimdev47/erp_enhancements.git` then `bench --site <site> install-app erp_enhancements` then `bench --site <site> migrate`
- **Source:** https://github.com/ahmadibrahimdev47/erp_enhancements

### frappe-flow-batch — run Frappe Flow agents on documents selected from Desk forms and lists

- **What:** Run Frappe Flow agents on documents you select in Desk — up to 25 rows in a List, Actions → Process with Flow, with live per-document progress under Flow → Batches. Apache-2.0 licensed. Requires Frappe v16.60.2+ with native Flow and a configured Flow agent.
- **Why it helps:** Flow on its own runs one document at a time — this turns it into batch processing, e.g. run a review agent over 25 draft invoices in one go. It pairs directly with the automation-flows builder in Framework v16.62.0.
- **Note:** Install from the `feat/run-selected-trigger` branch until PR #2 is merged. No filter-wide mode or resumable batches yet. Use a read-only or proposal-only agent if writes are not intended. Test on a test site first.
- **GitHub:** https://github.com/aXeTech-NL/frappe-flow-batch
- **Install:** `bench get-app --branch feat/run-selected-trigger https://github.com/aXeTech-NL/frappe-flow-batch.git` then `bench --site <site> install-app frappe_flow_batch`
- **Source:** https://github.com/aXeTech-NL/frappe-flow-batch

### sales_commission_management — complete sales-commission engine: plans, pools, accruals, clawbacks, GL reconciliation

- **What:** Multi-tier Commission Plans, Rules and Slabs; Contributor Pools splitting commissions across sales persons, partners or teams; accrual and collection-based tracking; automatic return-adjustment clawbacks; settlements with variance tracking and GL reconciliation; a dedicated workspace with KPIs plus 15+ built-in reports. 124 test functions. MIT licensed. Announced on the forum 30 Nov 2026.
- **Why it helps:** Commissions beyond ERPNext's native fields is a request on almost every sales-heavy implementation — this is a complete, tested package with the accounting done properly (native commissions are neutralised on submit, so nothing is double-counted).
- **Note:** The author is working on an expanded feature branch (`feature/improvment_commission`) and asks for feedback/testing. Test the accrual/settlement flow on a dev bench before proposing.
- **GitHub:** https://github.com/Manaa-Soft/sales_commission_management
- **Install:** `bench get-app https://github.com/Manaa-Soft/sales_commission_management.git` then `bench --site <site> install-app sales_commission_management`
- **Source:** https://discuss.frappe.io/t/sales-commission-management-for-erpnext/166104

### lily-productivity — ERPNext enhancement suite: universal toolbar, 10 themes, direct payment vouchers

- **What:** An enhancement suite for ERPNext by Liliyan Solutions: a universal toolbar with 37 context-sensitive functions (document navigation, native actions, accounting and inventory report shortcuts, linked documents, printing/export); a Theme Manager with 10 professional presets and light/dark customisation; and a Direct Payment Voucher for cash, bank-transfer and cheque expense payments with multiple expense allocations, cost centre and project allocation, payee search, automatic native Journal Entry posting, duplicate posting protection, and native cancellation/ledger reversal. MIT licensed. Tested on Frappe/ERPNext v16.61.0.
- **Why it helps:** Small cash/bank expenses currently need a full Journal Entry or a Payment Entry workaround — this makes them a one-screen job with the accounting still native. The toolbar is a daily time-saver for heavy Desk users.
- **Note:** Brand-new (0 stars, 5 commits, created 2 Dec 2026). Direct Payment Voucher is company-currency only — no foreign-currency accounts, no post-dated cheques, and it does not settle supplier/customer invoices. Only v16.61.0 certified so far. Back up before installing.
- **GitHub:** https://github.com/Nuwankcs/lily-productivity
- **Install:** `bench get-app https://github.com/Nuwankcs/lily-productivity.git` then `bench --site <site> install-app lily` then `bench --site <site> migrate` then `bench build --app lily`
- **Source:** https://github.com/Nuwankcs/lily-productivity

### launch_check — read-only go-live readiness checks for ERPNext v16

- **What:** Before a site starts posting real transactions, the Launch Readiness report shows in one place what is still wrong with the opening setup: opening balances that do not net to zero, a missing fiscal year covering the go-live date, missing company defaults, stock without a valuation rate, negative stock, duplicate customers/suppliers by tax ID, items whose UOM lacks a conversion factor, and test documents left in draft. Each check is Pass, Warning or Blocker with a count, an amount and a hint. Read-only — it changes nothing. MIT licensed.
- **Why it helps:** Every go-live has the same last-mile checklist, usually in a spreadsheet or someone's head — this turns it into a report you run on the client site the day before go-live. Because it is read-only, there is no risk in running it on a live site.
- **Note:** Brand-new (0 stars, 2 commits, created 2 Dec 2026). Tested only on a small demo company with the standard Indian chart of accounts — try it on a copy of client data first. Reports do not apply per-user company permissions, so control access with roles.
- **GitHub:** https://github.com/s1dharthpv/launch_check
- **Install:** `bench get-app https://github.com/s1dharthpv/launch_check --branch develop` then `bench --site <site> install-app launch_check` — then open the "Launch Readiness" report from the search bar
- **Source:** https://github.com/s1dharthpv/launch_check

### alad-frappe — Alad payment gateway for Ethiopia: Telebirr, CBE and Ethiopian bank payments

- **What:** Adds Alad (alad.et) as a payment gateway to Frappe/ERPNext v15 and v16, so customers can pay Payment Requests, sales orders and invoices with Telebirr, CBE and other Ethiopian banks and wallets. Alad confirms each payment with the bank or wallet before ERPNext records it; the webhook payload is never trusted — the app re-fetches the checkout session from the Alad API. Only ETB is supported. MIT licensed, with tests and CI on v15 and v16. Requires the Payments app; ERPNext is optional.
- **Why it helps:** Ethiopia is a real ERPNext market with its own payment rails — a ready-made Telebirr/CBE gateway is the missing piece for any Ethiopian client that takes online payments, instead of a custom integration per client.
- **Note:** Brand-new (0 stars, 1 commit, created 2 Dec 2026). Needs an Alad API key from the Alad dashboard and the Payments app installed first. ETB only.
- **GitHub:** https://github.com/aladpay/alad-frappe
- **Install:** `bench get-app payments --branch version-16` (if not installed yet) then `bench get-app https://github.com/aladpay/alad-frappe` then `bench --site <site> install-app alad_payments` — then open Alad Settings and paste the API key
- **Source:** https://github.com/aladpay/alad-frappe

### swift_theme — theming layer for Frappe v16: twelve presets, custom colours, themed login

- **What:** A theming layer for Frappe v16 that colours the whole desk — navbar, sidebar, list, report, kanban, dashboards, forms, child tables, modals and the login page — from one palette. Twelve presets (six light, six dark), each checked against a 4.5:1 contrast floor; custom colours from a primary + secondary; a themed login page in three layouts; per-user density, shape, font scale and family; a focus/reading mode, a command palette, and an optional desk home page in eight designs. MIT licensed (README; repo licence field unasserted). Frappe v16 and Python 3.10+.
- **Why it helps:** A branded, modern-looking Desk is the cheapest first-impression upgrade on a client site — twelve ready presets plus custom brand colours, per-user choice, and no core changes.
- **Note:** Brand-new (0 stars, 1 commit, created 2 Dec 2026). No images ship — CSS plus inline SVG only.
- **GitHub:** https://github.com/spandit230496/swift_theme
- **Install:** `bench get-app https://github.com/spandit230496/swift_theme.git` then `bench --site <site> install-app swift_theme` — setup steps are in the repo wiki
- **Source:** https://github.com/spandit230496/swift_theme

### festival_themes — festival decorations plus ten professional colour themes for a Frappe site

- **What:** Festival decorations for a Frappe site, switched on by the Administrator only: Christmas, Halloween, Aluth Avurudu (Sinhala & Tamil New Year), Vesak, Deepavali, New Year and Ramazan — each with animations, sounds (generated in-browser, no audio files) and a date window so it switches itself on and off. It also ships ten professional colour themes (Ocean Blue, Emerald, Royal Purple, Ruby, Amber Gold, Teal Lagoon, Corporate Navy, Midnight Indigo, Sunset Coral, Graphite), each with a light and a dark look. MIT licensed, with tests.
- **Why it helps:** The ten professional colour themes are the usable part — a quick, reversible Desk refresh for a client site. The festival decorations are seasonal fun that costs nothing to enable for a holiday demo.
- **Note:** Brand-new (0 stars, 1 commit, created 2 Dec 2026). Decorations show for everyone once enabled; each user can hide them. Sounds play only on click and can be switched off.
- **GitHub:** https://github.com/pasinduthambugala/Frappe-Theme-App
- **Install:** `bench get-app https://github.com/pasinduthambugala/Frappe-Theme-App.git` then `bench --site <site> install-app festival_themes` then `bench build --app festival_themes` then `bench restart`
- **Source:** https://github.com/pasinduthambugala/Frappe-Theme-App

## 2026-12-01

### erpnext-ai-assistant (Desk Dictation) — voice dictation + AI assistant inside ERPNext Desk

- **What:** A Frappe app that adds voice dictation to ERPNext Desk — in the app it is called **AI Assistant**. Record or type, review, then Send. An optional assistant works out the task and prepares leads and quotes. Nothing is created until you Confirm; quotations stay drafts. Small changes to existing records are saved by the server as the signed-in user, listed, and can be undone. Speech runs on local Whisper large-v3 (3.1 GB download on first start, GPU when available) or an external STT service. The AI runner works through the Claude CLI (or Codex CLI) under your own login. GPL-3.0 licensed.
- **Why it helps:** Hands-free data entry is the feature sales and ops staff actually feel — dictate a note after a client visit and get a draft lead or quotation to confirm, instead of typing it all in Desk. The draft-first design means it cannot silently create wrong documents. A strong demo for any sales-heavy client.
- **Note:** Still in active development; the README says to use made-up data unless the deploy setup has run — test on a dev bench first. Needs a Whisper model download or an STT service, plus a Claude/Codex CLI login for the AI runner.
- **GitHub:** https://github.com/BrasidasVI/erpnext-ai-assistant
- **Install:** `bench get-app https://github.com/BrasidasVI/erpnext-ai-assistant.git` then `bench --site <site> install-app desk_dictation`
- **Source:** https://github.com/BrasidasVI/erpnext-ai-assistant

### fizmoh-theme — modern ERPNext v16 theme for Frappe Desk

- **What:** A clean blue ERPNext theme for Frappe / ERPNext v16: a new home dashboard with side menu, welcome banner with the user's photo, permission-aware shortcut buttons, coloured figure cards and a tidy app grid; redesigned login page; styled forms, lists, workspaces, reports, dialogs and POS; styling for the Frappe HR, CRM and Helpdesk apps; and a new sign-in screen, colours, icons and splash screens for the Frappe HR mobile app (PWA). Arabic-friendly typography (IBM Plex Sans Arabic) with Plus Jakarta Sans headings. A normal Frappe app — no core files are changed, and it can be removed at any time. MIT licensed.
- **Why it helps:** First impressions win implementations — a modern home dashboard and login page make ERPNext look like a 2026 product in the very first demo, without touching core code. Also a cheap "Desk refresh" offer for existing clients who find the default Desk dated. Removable any time, so the risk is low.
- **Note:** ERPNext v16 only — older versions are not supported. Take a backup first, as the README says.
- **GitHub:** https://github.com/uiuxnick/fizmoh-theme
- **Install:** `bench get-app https://github.com/uiuxnick/fizmoh-theme.git` then `bench --site <site> install-app fizmoh_theme` then `bench build --app fizmoh_theme`
- **Source:** https://github.com/uiuxnick/fizmoh-theme

## 2026-11-30

### automatisierungsbote — rules-based bookkeeping automation for ERPNext 16 (bank + PayPal)

- **What:** Automates business transactions in ERPNext by rules. Every decision passes fixed checks, lands in a review queue when it is not certain, and is recorded in a decision log. The first pack books from bank and PayPal data: transfers between own accounts, payment of an open invoice, fees, and payments to authorities and payroll against posted liabilities. A Frappe app for Frappe 16 and ERPNext 16. AGPL-3.0 licensed.
- **Why it helps:** Bank reconciliation and booking bank/PayPal transactions is the most repetitive bookkeeping work on every client site — a rules engine with a human review queue is exactly the automation clients ask for, and the decision log makes it auditable instead of a black box.
- **Note:** The README is explicit — **under construction, not ready for production; test sites only, do not install on a site with real data.** Watch it, test it, don't sell it yet.
- **GitHub:** https://github.com/encircle360-oss/automatisierungsbote
- **Install:** `bench get-app https://github.com/encircle360-oss/automatisierungsbote.git` then `bench --site <site> install-app automatisierungsbote`
- **Source:** https://github.com/encircle360-oss/automatisierungsbote

### frappe_swagger_ui — interactive Swagger UI for your Frappe site's APIs

- **What:** A Frappe app that scans your site's whitelisted API methods and serves interactive Swagger UI documentation for them — try endpoints, see request/response shapes, and share API docs with anyone integrating against the site. Works on Frappe v15 and v16. MIT licensed.
- **Why it helps:** Every integration project starts with "what APIs does the site expose?" — this answers it with a live, browsable page instead of a hand-written document that goes stale. Useful on every client project that has a mobile app, a website, or a third-party integration.
- **GitHub:** https://github.com/jaihindkushwah/frappe_swagger_ui
- **Install:** `bench get-app https://github.com/jaihindkushwah/frappe_swagger_ui.git` then `bench --site <site> install-app frappe_swagger_ui`
- **Source:** https://github.com/jaihindkushwah/frappe_swagger_ui

### erpnext_sci (mx51_sci) — Australian EFTPOS terminal integration for ERPNext POS

- **What:** Connects ERPNext POS with Australian EFTPOS terminals powered by mx51 (e.g. CommBank Smart Sync, Westpac Presto). MIT licensed.
- **Why it helps:** Card-terminal integration is the missing piece in most ERPNext POS rollouts — this one covers the Australian terminal market directly, so it is a ready answer for any Australian retail or hospitality client.
- **Note:** Australia-only (mx51 terminals). Install from the `develop` branch per the README.
- **GitHub:** https://github.com/shodgson/erpnext_sci
- **Install:** `bench get-app https://github.com/shodgson/erpnext_sci.git --branch develop` then `bench --site <site> install-app mx51_sci`
- **Source:** https://github.com/shodgson/erpnext_sci

### payment_recovery — customer payment recovery management for ERPNext v16

- **What:** Manages recovery of overdue customer payments: payment commitments, follow-ups, recovery accounts and payment allocations. DocTypes: Customer Payment Commitment, Customer Recovery Account, Payment Recovery Follow Up, Payment Recovery Settings, Recovery Payment Allocation. MIT licensed, for ERPNext v16.
- **Why it helps:** Chasing overdue payments is a daily job on every accounts-heavy client site — commitments plus a follow-up trail inside ERPNext beats spreadsheets and memory. A small, sellable add-on for any client with receivables trouble.
- **Note:** The README is minimal — install instructions only, no feature walkthrough or screenshots. Test the commitment/follow-up flow on a dev bench before proposing it to a client.
- **GitHub:** https://github.com/defendicon/payment_recovery
- **Install:** `bench get-app https://github.com/defendicon/payment_recovery.git --branch main` then `bench --site <site> install-app payment_recovery`
- **Source:** https://github.com/defendicon/payment_recovery

## 2026-11-29

### school_erp — CBSE/PSEB school ERP for Indian K-12

- **What:** A Frappe app for Indian K-12 schools: CBSE & PSEB compliance, regulatory identifiers (PEN, APAAR, UDISE+), academic evaluation workflows, fee-head accounting, attendance tools, and role-based school management. MIT licensed.
- **Why it helps:** Schools are a steady ERPNext vertical, and regulatory IDs are the compliance detail schools ask about first. A ready starting point instead of building school workflows from scratch.
- **GitHub:** https://github.com/nyxxxtech-ai/school_erp
- **Install:** `bench get-app https://github.com/nyxxxtech-ai/school_erp.git` then `bench --site <site> install-app school_erp`
- **Source:** https://github.com/nyxxxtech-ai/school_erp

### lease-desk — commercial lease management on ERPNext (Chinese PDF notices, QQ/WeChat)

- **What:** Self-hosted commercial lease management on ERPNext: review rent, service charges and concessions per payment period, then generate a Chinese PDF payment notice locally. With AstrBot configured, authorised users retrieve the archived PDF in QQ or WeChat. Lease terms can be extracted with a local model (Qwen via Ollama) or an online AI service; billing and PDF generation work without AI. v0.4.17.1, MIT licensed.
- **Why it helps:** Property and mall management is a real ERPNext niche, and rent billing + payment notices is the core workflow — this does it inside ERPNext instead of spreadsheets. China-focused, so it fits Chinese-facing property clients.
- **Note:** Install via the repo README installer (Docker-based deployment); the Frappe app inside the repo is `mall_ops`.
- **GitHub:** https://github.com/ominilin-cmyk/lease-desk
- **Install:** follow the installer in the repo README; the Frappe app is `mall_ops`
- **Source:** https://github.com/ominilin-cmyk/lease-desk

### becda_erpnext — AI account + cost center suggestions on Purchase Invoice lines

- **What:** Suggests the expense account and cost center of each Purchase Invoice line, learning from the invoices your accountants submit. Sure → auto-fills; unsure → suggestion only; never blocks saving/submitting. On submit it learns from what the accountant chose; on cancel it undoes exactly what that invoice taught. MIT licensed.
- **Why it helps:** Wrong expense accounts on purchase invoices are the most common bookkeeping error in client sites. This turns every submitted invoice into training data, so coding gets better the more the client uses it.
- **Note:** Needs a Becda portal account (tenant ID + API key). README says ERPNext v15.
- **GitHub:** https://github.com/becda/becda_erpnext
- **Install:** `bench get-app https://github.com/becda/becda_erpnext.git` then `bench --site <site> install-app becda_erpnext`
- **Source:** https://github.com/becda/becda_erpnext

### beep-etims-erpnext — Kenya KRA eTIMS invoice signing + SMS for ERPNext 15

- **What:** Every submitted Sales Invoice is signed by Kenya Revenue Authority eTIMS through the Beep eTIMS API; returns become eTIMS credit notes; the KRA invoice number, receipt numbers, signature and QR code print on the invoice. A queue with retries means ERPNext never waits for Beep or KRA. Also Beep SMS to customers on invoice submit/pay. GPL-3.0.
- **Why it helps:** eTIMS is mandatory in Kenya — any Kenyan client selling on ERPNext needs exactly this. A direct door-opener for East Africa work.
- **Note:** Needs a Beep eTIMS account/API.
- **GitHub:** https://github.com/beepafricatech/beep-etims-erpnext
- **Install:** `bench get-app https://github.com/beepafricatech/beep-etims-erpnext.git` then `bench --site <site> install-app beep_etims`
- **Source:** https://github.com/beepafricatech/beep-etims-erpnext

### SUMU E-Invoicing — Oman Fawtara e-invoices from ERPNext over Peppol

- **What:** Sends Oman Fawtara e-invoices from ERPNext over Peppol, through SUMU. On submit, the Sales Invoice goes to SUMU, which builds the Oman PINT invoice, delivers it to the buyer over Peppol and reports it to the Oman Tax Authority; ERPNext shows the Fawtara status on the invoice with SUMU's PDF, invoice XML and Tax Data Document attached. Pre-send checks, duplicate protection, automatic retries, signed webhooks. Works with ERPNext v15 and v16. MIT licensed, with CI and tests.
- **Why it helps:** Oman e-invoicing is now live for B2B — Gulf clients need this to stay compliant, and Peppol delivery plus the tax-authority report in one app is the whole job.
- **Note:** Needs a SUMU account and API key (joinsumu.com). Also on the Frappe Cloud Marketplace.
- **GitHub:** https://github.com/Shihar-sumu/ErpNext_plugin
- **Install:** `bench get-app https://github.com/Shihar-sumu/ErpNext_plugin --branch version-16` (or `version-15`) then `bench --site <site> install-app erpnext_sumu_einvoice`
- **Source:** https://github.com/Shihar-sumu/ErpNext_plugin

### chat_assistant — AI chat assistant that answers from your own ERPNext data

- **What:** A chat assistant for Frappe / ERPNext sites. It answers from the site's own data — every doctype that holds records, every field the user may read, with the user's permissions applied — and needs no other custom app. Pick the provider in AI Settings (Anthropic, or any OpenAI-compatible API such as Gemini), set the API base, key and model (a comma list tries the next model when one is busy). Optional per-user daily question cap, optional pages where the chat button stays hidden. Every question is logged in an AI Question doctype (System Manager). MIT licensed.
- **Why it helps:** This is the "ask your ERP anything" feature clients keep requesting, and it respects Frappe permissions instead of leaking data to a generic chatbot. A ready-made offer for any client who wants AI on top of their existing ERPNext — no data export, no separate app to maintain.
- **GitHub:** https://github.com/pritheeS/chat_assistant
- **Install:** `bench get-app https://github.com/pritheeS/chat_assistant.git` then `bench --site <site> install-app chat_assistant`
- **Source:** https://github.com/pritheeS/chat_assistant

### a2frappe — MCP Apps + A2UI engine: AI agents that render live ERPNext screens

- **What:** A pure-Frappe Streamable HTTP MCP Apps and Hybrid A2UI 1.0 engine for Frappe / ERPNext v16+. Any MCP Apps-compatible AI host (Antigravity, Claude Desktop, or a custom A2UI client) connects straight to your Frappe site over Streamable HTTP and renders live, schema-validated ERPNext components inside sandboxed MCP App iframes or inside Frappe Desk itself — with permissions enforced, no external Node sidecar, and no core patches (Frappe Cloud compatible). MIT licensed.
- **Why it helps:** This is the infrastructure for offering "AI agent that actually works inside your ERP" — instead of a chatbot that only talks, the agent can show and operate real ERPNext screens. Very early, but the architecture (no core patches, permission-enforced) is exactly right. Worth a test install to understand where agentic ERP is heading, and a strong talking point with clients asking about AI.
- **GitHub:** https://github.com/ludobouan/a2frappe
- **Install:** `bench get-app https://github.com/ludobouan/a2frappe.git` then `bench --site <site> install-app a2frappe`
- **Source:** https://github.com/ludobouan/a2frappe

### clover-payment — Clover card payments for ERPNext POS (test version)

- **What:** Routes ERPNext standard POS card payments to Clover terminals (Canada, REST Pay Display via Clover Cloud). A separate Frappe app that depends only on `frappe` and `erpnext` — no ERPNext core files are edited. MIT licensed, with privacy policy and terms in the repo.
- **Why it helps:** Card payments at the counter are the missing piece of ERPNext POS for retail clients, and Clover is a major terminal brand in North America — for a client already on Clover, this closes the loop between the POS screen and the card terminal.
- **Note:** Status is **v0.2.0-test, TEST SITE ONLY** — the author says it is not installed on production. Watch it and test it, but do not sell it to a client until it leaves test status.
- **GitHub:** https://github.com/LeoKogan/clover-payment
- **Install:** `bench get-app https://github.com/LeoKogan/clover-payment.git` then `bench --site <site> install-app clover_payment` — test site only for now
- **Source:** https://github.com/LeoKogan/clover-payment

## 2026-11-28

### mypos — POS for coffee shop chains on Frappe/ERPNext v16
- **What:** A full point-of-sale app for coffee / drinks chains, built on ERPNext v16's own POS Invoice, POS Profile, shifts and accounting/stock — the app adds the counter operation layer: menu by Price List with sizes and paid toppings, takeaway/dine-in, walk-in customers, loyalty points, cash and VietQR/SePay bank transfer, kitchen screen (not started → done → completed, paid orders only), table cards, QR self-ordering from the phone, a customer-facing display, and an order-status TV board. Role-based workspaces (Cashier / Kitchen / Manager / Admin), shifts cannot close with open orders. Brand data lives on the Branch, so one install serves many branches. Tested on ERPNext 16.61.0. MIT licensed, with install and operations docs.
- **Why it helps:** POS is one of the most-requested ERPNext add-ons for retail and food clients, and this one is complete and documented rather than a scaffold — cashier, kitchen and customer screens in one app, on top of native POS Invoices so accounting stays clean. A ready-made offer for cafes, juice bars and small restaurant chains.
- **Note:** Payments are Vietnam-specific (VietQR via SePay) and prices are in VND — the payment methods would need swapping for Pakistani banks / QR payments, but the POS operation layer is generic.
- **GitHub:** https://github.com/bvt1207/mypos
- **Install:** `bench get-app https://github.com/bvt1207/mypos.git --branch version-16` then `bench --site <site> install-app mypos`
- **Source:** https://github.com/bvt1207/mypos

### erpnext-agent-tools — QuickBooks Online to ERPNext migration with full history, plus AI bookkeeping agents
- **What:** Moves a QuickBooks Online company to ERPNext with its full history, proven correct against QuickBooks' own numbers — a CLI (`eat migrate extract` takes a read-only snapshot of every record, monthly trial balances and the journal; `eat migrate plan` dry-runs every document to be created, in order, for review). Then AI agents work the books: read-only by default, writing only through proposals a person approves inside ERPNext, with every call audited. Comes with a 6-minute narrated video demoed on a real Intuit sandbox company. MIT licensed.
- **Why it helps:** QuickBooks-to-ERPNext migration is a classic NexTash service, and this tool does the hard part — verified full-history migration — plus a safe, auditable way to offer "AI bookkeeper" work on top of ERPNext. A strong demo for winning migration clients.
- **Note:** The Frappe app lives in the `frappe_app/` subfolder (app name `agent_tools`) — install from that folder, not the repo root; the migration CLI is the main entry point. Video: https://youtu.be/cfwKiii5rdk
- **GitHub:** https://github.com/nschwermann/erpnext-agent-tools
- **Install:** Frappe app in `frappe_app/` (app `agent_tools`); migration CLI `eat` per the repo README
- **Source:** https://github.com/nschwermann/erpnext-agent-tools

### servepos — open-source restaurant POS for ERPNext (Frappe app + desktop + waiter app)
- **What:** A restaurant POS: the Frappe app (41 doctypes) plus a Windows/macOS desktop POS and an Android waiter app, with guest menu and QR ordering. The project is mature — desktop releases are already at v2.19.3 — and was newly published on GitHub on 26 November 2026. AGPL-3.0.
- **Why it helps:** Restaurants are a natural ERPNext POS vertical, and this covers the whole flow (tables, kitchen, payments, guest menu) with ready-made desktop and mobile apps instead of just a web screen. A credible package to offer restaurant clients.
- **GitHub:** https://github.com/badeeltechnology/servepos
- **Install:** `bench get-app https://github.com/badeeltechnology/servepos --branch version-16` then `bench --site <site> install-app servepos` — desktop POS and waiter APK from the repo README
- **Source:** https://github.com/badeeltechnology/servepos

### washingtonia_attendance — ZKTeco ADMS push-protocol attendance gateway for Frappe/HRMS v16
- **What:** A ZKTeco attendance gateway that serves the ADMS `/iclock` endpoints itself (no nginx rewrite or proxy rule): terminals push punches, roster rows and biometric templates; the app keeps them as an append-only event log and projects punches into HRMS Employee Checkin records. The protocol ("wire") layer is stdlib-only and fixture-driven — every protocol rule is covered by a test fixture — with explicit invariants (persist, then acknowledge). Built for Frappe v16. MIT licensed, with CI and tests.
- **Why it helps:** ZKTeco devices are everywhere in Pakistani offices and factories, and pushing their attendance into HRMS is a constant implementation ask. This is a well-engineered, tested gateway instead of a one-off script — a ready-made piece for HRMS implementations.
- **GitHub:** https://github.com/azharul-islam/washingtonia_attendance
- **Install:** `bench get-app https://github.com/azharul-islam/washingtonia_attendance.git` then `bench --site <site> install-app washingtonia_attendance`
- **Source:** https://github.com/azharul-islam/washingtonia_attendance

### contract_management — Contract Lifecycle Management for ERPNext (evening)
- **What:** A Contract Lifecycle Management app for Frappe/ERPNext: contracts with a counterparty portal API, built with CI (install + unit tests on every push to `develop`) and Frappe Semgrep linting. MIT licensed. The README is short on feature detail, so treat the scope as "contracts + counterparty portal" until a pilot confirms more.
- **Why it helps:** Contracts (supplier agreements, customer contracts, renewals) are usually tracked in spreadsheets even at ERPNext clients — a CLM app inside ERPNext closes that gap, and the counterparty portal is a genuinely useful piece for letting the other side see their contract.
- **GitHub:** https://github.com/susan2610/contract_management
- **Install:** `bench get-app https://github.com/susan2610/contract_management --branch develop` then `bench --site <site> install-app contract_management`
- **Source:** https://github.com/susan2610/contract_management

## 2026-11-27

### Fossible HIS (Biograph) — open-source hospital information system on Frappe/ERPNext
- **What:** Production-grade Hospital Information System built natively on Frappe/ERPNext — EHR, OPD/IPD, ADT, bed management, LIS (LOINC), RIS (DICOM), pharmacy, billing and insurance/RCM, inventory, HR/payroll and accounting on one database and one API. A fork and enhancement of Marley Healthcare, by Tacten / FossibleWorks, launched publicly 24 November 2026. Standards: FHIR R4, HL7, DICOM, LOINC, ICD-10, SNOMED-CT; HIPAA-ready, ABDM/NABH support. Agent-ready via Hydra MCP (typed MCP tools over every doctype). GPL-3.0, $0 per-user fees, self-host anywhere; also a one-click install on Frappe Cloud.
- **Why it helps:** Hospitals and clinics are a strong ERPNext vertical — they need OPD/IPD, pharmacy, lab, billing and HR in one system, and this is exactly that, already built. NexTash can offer hospital implementations without building the clinical side from scratch, and existing ERPNext Healthcare knowledge transfers directly.
- **Note:** the repo was renamed from `biograph` to `HealthCentral`, default branch `biograph-fh`; the Frappe app inside is named `healthcare`. The product site calls it "Fossible HIS", the repo README calls it "Biograph" — same system.
- **GitHub:** https://github.com/Tacten/HealthCentral
- **Install:** `bench get-app https://github.com/Tacten/HealthCentral`
- **Source:** https://www.fossibleworks.com/products/fossible-his/ · launch listing: https://www.nicheloom.com/launches/115993/

## 2026-11-26

### frappex-client — typed Python client for the Frappe / ERPNext REST API (sync + async)
- **What:** Open-source Python library for working with a Frappe/ERPNext site from outside code — backend services, scheduled jobs, data pipelines and bots. Typed sync `Client` and `AsyncClient` with identical methods, automatic pagination (`iter_list`), a typed exception per failure (`NotFoundError`, `PermissionDeniedError`, `ValidationError`, `RateLimitError`…), and safe retries — reads and 429s only, writes are never retried so a network error cannot create duplicate documents. Secure defaults: HTTPS only, certificate checks cannot be disabled, secrets never logged. Fully typed (`mypy --strict`), one dependency (`httpx`), Python 3.10+. Tested against Frappe v14, v15 and v16. MIT licensed, early release (0.1).
- **Why it helps:** The official `frappe-client` is archived and was never on PyPI, so integrations usually hand-write `requests` calls and re-solve pagination, error decoding and retry safety every time. This is the maintained replacement — very handy for NexTash integrations, sync jobs and bots talking to client ERPNext sites.
- **GitHub:** https://github.com/Padmapriyan27/frappex-client
- **Install:** Not a Frappe bench app — it is a Python package: `pip install frappex-client` — docs: https://frappex-client.zeal.ninja
- **Source:** https://discuss.frappe.io/t/frappex-client-a-typed-async-ready-python-client-for-the-frappe-erpnext-rest-api/165958

## 2026-11-25

### Vendalto — free Android app for taking ERPNext sales orders on the road (beta)
- **What:** Android app for salespeople: take sales orders on the phone and they land in ERPNext as submitted Sales Orders. It connects straight to your own ERPNext server through the standard REST API (API key/secret) — nothing to install on the server. Tested with ERPNext v16.
- **Why it helps:** Field sales teams taking orders on the road — a very common ask from distribution and trading clients. Free while in beta; Android only for now.
- **GitHub:** No public GitHub repo found — it is an Android app, not a Frappe bench app, so there is no `bench get-app` install.
- **Install:** Google Play: https://play.google.com/store/apps/details?id=com.vendalto.sales — website: https://vendalto.netlify.app/
- **Source:** https://discuss.frappe.io/t/vendalto-a-free-android-app-for-taking-erpnext-sales-orders-on-the-road-beta/165896

## 2026-11-24

### RedLine — offline-first mobile app for ERPNext field sales reps
- **What:** Flutter mobile app (Android/iOS) that connects directly to your ERPNext site: sales orders, invoices, customers, collections, field visits with GPS, warehouse ops and approvals — with offline-first sync.
- **Why it helps:** Field sales and distribution teams — very common among ERPNext clients — can keep working without internet and sync when back online. A direct fit for distributors and trading businesses.
- **Note:** The UI is Arabic (RTL) only for now — English (LTR) is not available yet, so check language needs before promising it to a client.
- **License:** GPL-3.0.
- **GitHub:** https://github.com/abdullla00/Redline-Representative-App-ERPNEXT
- **Install:** Not a Frappe bench app — it’s a Flutter app. Get it on Google Play, or clone and build it: `git clone https://github.com/abdullla00/Redline-Representative-App-ERPNEXT`
- **Source:** https://discuss.frappe.io/t/introducing-redline-an-offline-first-mobile-app-for-erpnext-sales-representatives/165882

### Itemflow Community — friendly item browser for teams new to ERPNext (v2.9.2)
- **What:** A community Frappe app that gives teams a familiar file-explorer-style interface for ERPNext items: search items, manage multi-UOMs, monitor stock thresholds, toggle product photos, and link documents (Sales Orders, Purchase Orders, Quotations, Purchase Receipts). It does not replace core ERPNext — it is an auxiliary front-end to make daily navigation less overwhelming while staff get trained. Latest release v2.9.2 (24 Nov 2026) focused on item search and selection.
- **Why it helps:** Client teams with no ERP experience often struggle with the standard Desk; this is a gentle on-ramp that can be shown to a client during onboarding. Built by a non-developer for their own small electrical-equipment business, so expect rough edges — check the code before promising it.
- **GitHub:** https://github.com/TheManuNext/itemflow-community
- **Install:** `bench get-app https://github.com/TheManuNext/itemflow-community`
- **Source:** https://discuss.frappe.io/t/itemflow-community-a-custom-frappe-erpnext-app-built-for-my-small-business/165365

## 2026-11-23

### Frappe Flow (alpha) — AI harness inside ERPNext
- **What:** Frappe’s own AI harness that runs alongside Frappe apps, inside Desk. Permission-aware.
- **Why it helps:** AI on your own ERP data, without sending data to a random tool. Still alpha — try on staging first.
- **GitHub:** https://github.com/frappe/frappe — Flow ships with Frappe Framework v16.60, no separate app to install.
- **Source:** https://frappe.io/blog/product-updates/announcing-framework-erpnext-and-frappe-hr-v1660

### Frappe Studio (now in Framework, not a separate app)
- **What:** Build complete apps and custom UIs without writing code. Merged into Frappe Framework in v16.60.
- **Why it helps:** Small internal apps (visitor register, checklist, sample tracker) can now be built by a business analyst, on the same database and permissions as ERPNext.
- **GitHub:** https://github.com/frappe/frappe — Studio ships with Framework v16.60. Open `/studio` on your site.
- **Source:** https://frappe.io/blog/product-updates/announcing-framework-erpnext-and-frappe-hr-v1660

### Frappe Assistant Core — MCP server for ERPNext (Claude / ChatGPT → ERPNext)
- **What:** Open-source MCP server that connects Claude and ChatGPT to your ERPNext site.
- **Why it helps:** Ask AI questions about your real ERP data, create records, and automate checks — with permissions.
- **Status:** 1,100+ installs on Frappe Cloud Marketplace, v15/v16, free core.
- **GitHub:** https://github.com/buildswithpaul/Frappe_Assistant_Core
- **Install:** `bench get-app https://github.com/buildswithpaul/Frappe_Assistant_Core`
- **Source:** https://erpnova.co/resources/blog/ai-in-erpnext-real-vs-marketing

### Raven v3 — team chat with AI agents (official Frappe app)
- **What:** Frappe’s official team chat, now with no-code AI agents and native iOS/Android apps.
- **Why it helps:** Agents in chat can create records, read receipts, and alert on documents — useful for support and operations teams.
- **GitHub:** https://github.com/frappe/raven
- **Install:** `bench get-app https://github.com/frappe/raven`
- **Source:** https://frappe.io/times/october-2026

### Orchestra AI for ERPNext
- **What:** AI assistant + scheduled routines inside ERPNext — chat with your ERP, and routines that run by themselves (reports drafted overnight, documents prepared).
- **Why it helps:** Daily reporting and follow-ups without manual work.
- **Requires:** Frappe/ERPNext v15 or v16.
- **GitHub:** No public GitHub repo found — install from the Marketplace only.
- **Marketplace:** https://cloud.frappe.io/marketplace/apps/concerto

### ChangAI — AI chatbot for ERPNext
- **What:** Ask business questions in plain English inside ERPNext, get answers without SQL.
- **Why it helps:** Managers and accounts teams can query stock, sales, and ledgers in plain language.
- **GitHub:** https://github.com/ERPGulf/changAI
- **Install:** `bench get-app https://github.com/ERPGulf/changAI`
- **Marketplace:** https://cloud.frappe.io/marketplace/apps/changai

### Zikpro AI Invoice OCR
- **What:** Extracts data from PDF/image invoices, validates totals and taxes, matches suppliers, creates Purchase Invoices.
- **Why it helps:** Accounts teams processing many supplier bills — less manual data entry.
- **Status:** Paid, v15/v16, 5 installs as of Nov 2026 — early, but real.
- **GitHub:** https://github.com/Zikpro/invoice-ocr-ai
- **Install:** `bench get-app https://github.com/Zikpro/invoice-ocr-ai`
- **Source:** https://erpnova.co/resources/blog/ai-in-erpnext-real-vs-marketing

### Invoice OCR (free, Tesseract-based)
- **What:** Free OCR for invoices, can auto-create Items.
- **Why it helps:** Same invoice-entry problem as above, free to try for simple invoices. Note: it auto-creates Items it can’t find — supervise that path.
- **Status:** Free, v15, 8 installs as of Nov 2026.
- **GitHub:** https://github.com/Mohtashim-1/Invoice-OCR
- **Install:** `bench get-app https://github.com/Mohtashim-1/Invoice-OCR.git`
- **Source:** https://erpnova.co/resources/blog/ai-in-erpnext-real-vs-marketing

### Frappe Email Flow
- **What:** Provider-neutral email queue rules, delays, and delivery-flow control for Frappe.
- **Why it helps:** Control when outgoing emails leave the Email Queue, without replacing SMTP or your provider.
- **Requires:** Frappe Framework v16.
- **GitHub:** https://github.com/Alex-Yablonsky/frappe-email-flow
- **Install:** `bench get-app frappe_email_flow https://github.com/Alex-Yablonsky/frappe-email-flow`

### New on Frappe Cloud Marketplace — October 2026
- **DocStudio, VunaPOS, Lumen Restaurants, Auri PMS, Jarvis, mForm, Sales AI, Zikpro UK VAT, Tabadul, Compendium** — plus ERPNext Sri Lankan Localisation and OHADA ERPNext Localisation.
- **Why it helps:** POS, restaurants, hotels (PMS), sales AI, and country localisations — check the ones matching your clients’ industries.
- **Marketplace:** https://cloud.frappe.io/marketplace
- **Source:** https://frappe.io/times/october-2026

### ERPNext Sri Lanka — Sri Lanka localisation (EPF/ETF/APIT, VAT, bank exports)
- **What:** Sri Lanka localisation for ERPNext + HRMS: EPF, ETF and APIT statutory payroll, EPF C-Form / ETF Return / APIT Schedule reports, VAT settings and returns with Sri Lanka tax-invoice print formats, SLIPS and local bank payment exports (COMBANK, SAMPATH, HNB, BOC).
- **Why it helps:** Statutory payroll and bank exports are the hard requirements that win a localisation deal — a complete free package instead of custom-building EPF/ETF/APIT each time.
- **Status:** Free, MIT, created 1 Dec 2026, 0 stars — test on a dev bench with a sample payroll before proposing. A different app from the October 2026 Marketplace "ERPNext Sri Lankan Localisation".
- **GitHub:** https://github.com/sivathees/erpnext_sri_lanka
- **Install:** `bench get-app https://github.com/sivathees/erpnext_sri_lanka.git`
- **Source:** https://github.com/sivathees/erpnext_sri_lanka
