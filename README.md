# Frappe Updates — Daily Frappe / ERPNext News, Releases & New Apps

> **Daily Frappe / ERPNext updates — releases, new apps, features, and what they mean for ERP users and developers. Curated daily, verified from official sources.**

![Frappe](https://img.shields.io/badge/Frappe-v16-blue)
![ERPNext](https://img.shields.io/badge/ERPNext-v16.60-blue)
![Updated Daily](https://img.shields.io/badge/Updated-Daily-brightgreen)
![License](https://img.shields.io/badge/License-CC--BY--4.0-lightgrey)

**Keywords:** Frappe, ERPNext, Frappe Framework, ERPNext updates, Frappe news, ERPNext releases, Frappe apps, ERPNext v16, Frappe Studio, Frappe Flow, Frappe Insights, ERPNext daily updates, open-source ERP, business software, workflow automation.

## What is this?

A daily log of what’s happening in the Frappe / ERPNext world — for developers, consultants, and businesses running ERPNext. Every entry is researched from official sources, checked, and written in plain language with **what it means for you**.

- 📅 **Two updates a day** — morning 09:00 and evening 21:00 PKT: `updates/YYYY-MM-DD.md` (releases/news), `apps/YYYY-MM-DD.md` (that day's new apps), `benefits/YYYY-MM-DD.md` (how to use them for your benefit)
- 🆕 **New apps in one page** — [new-apps.md](new-apps.md) — every useful new Frappe / ERPNext app, with its GitHub link and install command
- 📚 **Backfill** — [history.md](history.md) — what changed in the last 2 years (Nov 2024 – Nov 2026); [apps-catalog.md](apps-catalog.md) — 66 useful Frappe / ERPNext apps in 11 categories, each with a "how we can use it" line
- ✅ **Verified only** — no invented releases, no rumours. If there is no real update on a day, a short honest quiet-day note is committed instead, so the log never skips a day.

Made by [Irfan Zahoor](https://github.com/irfanzahoor) — Full-Stack Developer & ERP Specialist, NexTash, Lahore. Follow on [LinkedIn](https://www.linkedin.com/in/irfan-zahoor555/).

## How it works

- Every morning and evening, the latest Frappe / ERPNext releases, Frappe Forum posts, and official blog updates are checked.
- New Frappe apps from the Frappe Cloud Marketplace and GitHub are also checked — only apps that are useful for ERPNext users/developers are listed, with why they help.
- Only verified updates are added — nothing is invented.
- On days with no real update, a short honest note is still committed — the log never skips a day.

## Updates

- [2027-01-02](updates/2027-01-02.md) ([apps](apps/2027-01-02.md), [benefits](benefits/2027-01-02.md)) — Quiet day: no new releases, blog posts, forum announcements or genuinely useful new apps verified in the last 24 hours. Latest unchanged: Framework v16.69.1 / v15.133.1 (+ v14.101.2 security backport), ERPNext v16.64.2 / v15.129.5, HR v16.62.1 / v15.64.15, CRM v16.11.0 / v15.1.4, Helpdesk v16.4.0 / v15.3.1, Insights v3.52.2, Raven v3.3.0, LMS v16.9.0. Frappe Cloud incident page unchanged (last updated 31 Dec). Benefits: use yesterday's DemoGen January v16 snapshots for a same-day client demo / app trial on fictional data (test site only, localise company/currency/tax, change default Administrator password).

- [2027-01-01](updates/2027-01-01.md) ([apps](apps/2027-01-01.md), [benefits](benefits/2027-01-01.md)) — Quiet New Year's Day: no new releases, blog posts, forum announcements or genuinely useful new apps verified in the last 24 hours. Latest: Framework v16.69.1 / v15.133.1 (+ v14.101.2 security backport 31 Dec), ERPNext v16.64.2 / v15.129.5, HR v16.62.1 / v15.64.15, CRM v16.11.0 / v15.1.4, Helpdesk v16.4.0 / v15.3.1, Insights v3.52.2, Raven v3.3.0, LMS v16.9.0. Frappe Cloud incident page unchanged (last updated 31 Dec; earlier attack traces on 30 Nov / 5 Dec — check connected-service usage from late November).

- [2026-12-31](updates/2026-12-31.md) ([apps](apps/2026-12-31.md), [benefits](benefits/2026-12-31.md)) — Frappe HR v16.62.1 / v15.64.15 released overnight (30 Dec UTC / 31 Dec PKT): bug-fix patch — consecutive-leave check excludes the application being edited, PWA notification links use the configured site address; v16 adds amber on-leave badges, Employee Profile uploads use Desk's current security token, Leave Adjustments count toward Leave Encashment balance, Employee CTC Break-up matches Salary Slip amounts; v15 keeps Branch/Department in work history on promotion/transfer under strict permissions. One new app: Automatio Web Research (MIT, Frappe 15/16) — ask a plain-words question about a customer/supplier/lead/contact, an AI agent researches the web and the sourced answer lands as a comment on the record (needs a capped automatio.ai key/credits; record details shared only if ticked). No other core releases (Framework v16.69.1 / v15.133.1, ERPNext v16.64.2 / v15.129.5, CRM v16.11.0 / v15.1.4, Helpdesk v16.4.0 / v15.3.1, Insights v3.52.2, Raven v3.3.0, LMS v16.9.0 latest); Frappe Cloud incident page unchanged (last updated 30 Dec).

- [2026-12-30](updates/2026-12-30.md) ([apps](apps/2026-12-30.md), [benefits](benefits/2026-12-30.md)) — Frappe Framework v16.69.0 / v15.133.0 released this morning: breaking change — user API secrets are now stored as one-way hashes (existing credentials keep working after migration, new secrets are 64 characters, unmigratable secrets must be regenerated; staging-test API integrations and custom code reading `api_secret`, plus PDFs/Print Designer after the pypdf bump). Security fixes: password-field read permission, blank-state Connected App rejection, NAT64/site-local IPv6 outbound checks, guarded script requests, session/2FA fixes, non-admin Flow authors held to their own permissions; v16 adds website-user Flow chat, Studio islands, MCP tool override hook, reload-after-update prompt and sign-in/impersonation monitor logging. Frappe Cloud reset user API keys on possibly-exposed sites 29 Dec 21:00 IST — integrations that stopped need new keys (Administrator → user → API Access → Generate Keys); passwords, encryption key and third-party keys were not reset, checklist still applies. Two new apps: Deal Room (MIT, quotation sales-room page with expiring links, questions/changes/acceptance and visit tracking) and PunchCore (MIT, biometric punches → HR exception approval → overtime payroll for Frappe HR v16); both brand-new, test site first. No other core releases (ERPNext v16.64.1 / v15.129.5, HR v16.62.0 / v15.64.14, CRM v16.10.0, Helpdesk v16.4.0 / v15.3.1, Insights v3.52.2, Raven v3.3.0 latest).

- [2026-12-29](updates/2026-12-29.md) ([apps](apps/2026-12-29.md), [benefits](benefits/2026-12-29.md)) — Frappe Blog published its account of the 23 Dec security incidents (28 Dec): three parallel attack chains, AI agents using ARTEX, credentials downloaded from thousands of sites plus GitHub tokens of thousands of teams and encryption keys of thousands of sites, logins to thousands of sites (API keys/Server Scripts added on a smaller number — owners being contacted), AI-provider keys the main target, no ransomware/deleted databases, business data not the main target but not ruled out, forensics report still to come. Checklist unchanged for every managed site; new Require two-factor login dashboard action (Security Actions, merged 28 Dec). One new app: ProcureAwesome (GPL-3.0, ERPNext v16) — one keyboard-driven purchasing screen for Purchase Order/Receipt/Invoice with Pakistan retail tax columns (trade discount, GST, advance tax, special discount per row); early release, test site first. No new core releases (Framework v16.68.0 / v15.132.1, ERPNext v16.64.1 / v15.129.5, HR v16.62.0 / v15.64.14, CRM v16.10.0, Helpdesk v16.4.0 / v15.3.1, Insights v3.52.2, Raven v3.3.0 latest).

- [2026-12-28](updates/2026-12-28.md) ([apps](apps/2026-12-28.md), [benefits](benefits/2026-12-28.md)) — Frappe Cloud security incident, official 28 Dec 01:30 IST update: active sites from the Virginia server `f4-virginia` are back online on a new server (database passwords changed by Frappe) — log in, verify data especially 26 Dec changes, ticket Frappe if anything is missing, and redo all-user password reset + encryption-key change + connected-service API key replacement even if done before 27 Dec 04:46 IST. New dashboard bulk action: Reset all user passwords (Actions → Security Actions). SSH/CDC restrictions continue. Marketplace weekly 21–27 Dec out: pipeline breaking changes (Helpdesk Working Hours/SLA assignment, LMS permissions/API split, Press account deletion, cookie endpoint removal, access-log format) plus ERPNext supplier portal in pipeline. No new releases (Framework v16.68.0 / v15.132.1, ERPNext v16.64.1 / v15.129.5, HR v16.62.0 / v15.64.14, CRM v16.10.0, Helpdesk v16.4.0 / v15.3.1, Insights v3.52.2, Raven v3.3.0 latest), no new blog post, no new apps.

- [2026-12-27](updates/2026-12-27.md) ([apps](apps/2026-12-27.md), [benefits](benefits/2026-12-27.md)) — Frappe Cloud security incident, official 27 Dec update: unauthorised access found on one N. Virginia server (`f4-virginia`), server turned off 04:46 IST, sites on it offline with 4–8 hour recovery estimate — do not drop or migrate those sites. Secret/password rotation for every Frappe Cloud site still required; SSH/CDC restrictions continue. Watch: reported unresolved `employee_request` import in Frappe HR v16.61.0/v16.62.0 (#5973) — staging-test the HR update first. No new releases (Framework v16.68.0 / v15.132.1, ERPNext v16.64.1 / v15.129.5, HR v16.62.0 / v15.64.14, CRM v16.10.0, Helpdesk v16.4.0 / v15.3.1, Insights v3.52.2, Raven v3.3.0 latest), no new blog post, no new weekly report, no new apps.

- [2026-12-26](updates/2026-12-26.md) ([apps](apps/2026-12-26.md), [benefits](benefits/2026-12-26.md)) — Frappe Cloud security incident, official 26 Dec 04:00 IST update: most of the dashboard is back, but server/site/backup deletions are paused for a few days, SSH to benches stays off (up to 1 week — use app patches for small changes), all old database users were deleted (ProxySQL works again — recreate users and update BI/ETL tools), direct CDC database setups were revoked (up to 1 week to re-set up), and bulk IP blocks may catch legitimate IPs (support ticket with the IP to unblock). Secret rotation for every Frappe Cloud site still required. No new releases (Framework v16.68.0 / v15.132.1, ERPNext v16.64.1 / v15.129.5, HR v16.62.0 / v15.64.14, CRM v16.10.0, Helpdesk v16.4.0 / v15.3.1, Insights v3.52.2, Raven v3.3.0 latest), no new blog post, no new weekly report, no new apps.

- [2026-12-25](updates/2026-12-25.md) — Catch-up correction: ERPNext v16.64.1 and v15.129.4/v15.129.5 were published 24 Dec and missed by yesterday's evening run — all three blocking hotfix regressions (Batch-table scan on Delivery Note/Sales Invoice submit, asset sale/scrap error, Job Card Complete freeze) are fixed in released tags; staging-test those three flows, then update production (watch: foreign-currency Price List now requires an exchange rate instead of assuming 1). Frappe Cloud security incident: no new official update overnight, secret rotation for every Frappe Cloud site still required. No new apps (forum announcements, Warehouse Theatre 3D, Orchestra AI, Nila AI checked — existing or proposal only).

- [2026-12-24](updates/2026-12-24.md) — Quiet morning: no new releases since yesterday evening (Framework v16.68.0 / v15.132.1, ERPNext v16.64.0 / v15.129.3, HR v16.62.0 / v15.64.14, CRM v16.10.0, Helpdesk v16.4.0 / v15.3.1, Insights v3.52.2, Raven v3.3.0 latest), no new blog post, no new weekly report, no new apps (Data Steward, Carbon Theme, DeskEasy 1.0.5, UpeoAsk checked — existing or no public repo). Watch: second blocking-release hotfix regression in two days — Delivery Note / stock Sales Invoice submit scans the whole Batch table per row on both hotfix branches (#72695 v16, #72749 v15, filed 23 Dec); released tags unaffected, do not pull hotfix branches to production. Forum: Frappe Flow roadmap (scheduled AI jobs, AI reconciliation, report alerts, invoice extraction). Catch-up: Lending v16.8.7. Evening: **URGENT — Frappe Cloud security incident (23 Dec, contained 24 Dec): treat every Frappe Cloud site as affected and rotate secrets (AI keys first, then encryption_key, API secrets; never change db_password)**; frappe-release-bot CI token exposed in a public log (revoked, no misuse seen); third blocking hotfix regression (Job Card Complete freeze #72785); three new apps: workshop_dealership, fleet_roadcall, promo_theme (A1ITS, MIT, v16, SA defaults to localise).

- [2026-12-23](updates/2026-12-23.md) — Quiet morning: no new releases since yesterday evening (Framework v16.68.0 / v15.132.0, ERPNext v16.64.0 / v15.129.3, HR v16.61.0 / v15.64.13, CRM v16.10.0, Helpdesk v16.3.0, Insights v3.52.2, Raven v3.3.0 latest), no new blog post, no new weekly report, no new apps (PropMS, AV Field, TaskView, Employee Timeclock, Next Hire checked — all existing). Watch: new blocking-release regression on the ERPNext hotfix branches (#72594, filed 22 Dec night) — submitted assets with opening depreciations cannot be sold/scrapped on version-16-hotfix (v15 backport same, #72593); released tags unaffected, do not pull hotfix branches to production. Forum: security-deposits bookkeeping guide (liability account, not a sales invoice). Evening: Framework v15.132.1 (Only If Creator users can import again), HR v16.62.0 / v15.64.14 (Employee Promotion pay revision + promotion letters), Helpdesk v16.4.0 / v15.3.1 (official WhatsApp integration, spam view; breaking: `via_customer_portal` replaced by ticket source — grep custom code before updating); one new app: ArabyBot (WhatsApp template messages from any document, no code, MIT).

- [2026-12-22](updates/2026-12-22.md) — Quiet day: no new releases in the last 24 hours (Framework v16.67.1 / v15.131.1, ERPNext v16.64.0 / v15.129.3, HR v16.61.0 / v15.64.13, CRM v16.10.0, Raven v3.3.0 latest), no new blog post, no new weekly report, no new apps (Supplier Lifecycle checked — publish date unverified, India-specific KYC). Catch-up: Bench v5.32.0 (18 Dec) now requires Python 3.11+ and adds `--yes` flags for Procfile/Let's Encrypt/NGINX so server maintenance can run unattended — check Python before upgrading bench on self-hosted servers. Evening: Framework v16.68.0 / v15.132.0 (breaking: Restrict IP now CIDR ranges, X-Forwarded-For trusted only from local/private proxies — verify IP settings and proxy chain on staging before updating; plus session-clearing, upload-rate-limit, PKCE and Newsletter-template security fixes) and Insights v3.52.2 (local DuckDB/SQLite files moved to private files); forum: Hasr 1.1 warehouse phone app update and Nila AI marketplace launch checked, neither added to new-apps.md (existing / unproven).

- [2026-12-21](updates/2026-12-21.md) — Quiet day: no new releases (Framework v16.67.1 / v15.131.1, ERPNext v16.64.0 / v15.129.3, HR v16.61.0 / v15.64.13, CRM v16.10.0 latest), no new blog post, no new weekly report, no new apps (Frappe Wiki v3 and Warehouse Theatre 3D checked — both existing apps, not new). Still worth using: trial Frappe Wiki v3 for NexTash SOPs / client help centers (needs Frappe v15.121.3+ or v16.36.1+), and plan the CRM v16.10.0 WhatsApp migration before any client updates. Evening: Frappe Raven v3.3.0 (voice notes, scheduled send, location/contact sharing, RTL translations, chunked uploads) and the 14–20 Dec weekly report flagging three breaking changes (website users denied on whitelisted methods by default, Helpdesk/ERPNext enforce the same check, User Permission bulk delete removed).

- [2026-12-20](updates/2026-12-20.md) — Catch-up releases (announced 18 Dec, not in yesterday's file): Frappe Framework v16.67.1 / v15.131.1 (PDF downloads now proceed when an external resource fails to load, skipping it — check print-format layout after updating); Frappe CRM v16.10.0 moves WhatsApp to the official Frappe WhatsApp app — action required on sites using the community frappe_whatsapp app (install new app, change Meta webhook + App Secret, sync templates; v15 unchanged). ERPNext unchanged v16.64.0 / v15.129.3. No new apps (Vormela Fleet forum walkthrough 19 Dec — already listed; Frappe MultiBench checked, introduced 15 Dec).

- [2026-12-19](updates/2026-12-19.md) — Quiet release day: no new releases (ERPNext v16.64.0 / v15.129.3, Framework v16.67.0 / v15.131.0 latest), no new apps (Automated Subscriptions and Next Hire checked, not listed — not verified as newly published). Watch: single-column indexes added via `frappe.db.add_index()` in install/migrate hooks are silently dropped on the next schema sync (frappe/frappe #49724 — audit custom apps, use multi-column indexes or an explicit `search_index` Property Setter); v16 global search hides document IDs and does not list an exact ID match first (#49736, fixes on develop, backports pending); forum: safe AI-agent access setup for ERPNext using only standard features, Relationship Map fork for the quotation-to-payment chain.

- [2026-12-18](updates/2026-12-18.md) — No new release that morning; watch: CRM Note full-scan regression on both hotfix branches (issues #72153 / #72154, filed late 17 Dec) blocks the next v15 and v16 releases — released tags are unaffected, do not pull hotfix branches to production; no new apps (TaskView checked, not listed yet — pre-release). Evening correction: Framework v16.67.0 and ERPNext v15.129.3 (both 17 Dec) are the latest versions.

- [2026-12-17](updates/2026-12-17.md) — ERPNext v16.64.0 / v15.129.1+v15.129.2 released overnight (stock-reservation, POS, payment-reconciliation and inter-company fixes; includes the sales-invoice-item index fix for yesterday's Delivery Note full-scan regression — test on staging, then take the released tag); one new app: Frappe Provisioning (configuration as code — JSON manifests in Git, plan/apply with drift detection for Custom Fields, Property Setters, documents and child tables, Apache-2.0, pre-1.0 v0.6.0); forum: Jarvis AI teammate introduced (already known from October, not re-listed).

- [2026-12-16](updates/2026-12-16.md) — Quiet morning: no new releases (ERPNext v16.63.0, Framework v16.66.0 latest), no new apps. Evening: Frappe HR v16.61.0 / v15.64.13 (HR permission hardening — employee self-edit limits, payroll/report access restrictions, PWA notification privacy, fractional earned leave); watch: Delivery Note submit full-scan regression on version-16-hotfix (issue #71990) — hold hotfix pulls until fixed.

- [2026-12-15](updates/2026-12-15.md) — No new releases (ERPNext v16.63.0, Framework v16.65.0 latest); three new apps: Shopify Integration (Shopify orders into ERPNext v16 with exact sales tax for TaxJar, tracking/stock/payouts opt-in), Tremol Fiscalization (Kenya TIMS fiscal-device integration, MIT), Japan Workplace (ringi approvals, circulation, facility booking on Frappe v16); forum: variant-driven Template BOM for textile, Excel attachment preview limits in v16. Evening: Framework v16.66.0/v15.131.0 (Connect AI tab, email-visibility and log-masking security fixes) + CRM v16.9.0/v15.1.2; four more apps: EasyPost Shipping, Approval Matrix, Go-Live Migration Checker, Espresso.

- [2026-12-14](updates/2026-12-14.md) — No new releases (ERPNext v16.63.0, Framework v16.65.0 latest); weekly report 7–13 Dec out: 2 breaking changes in the pipeline (Portal removal, telemetry opt-in by default), report descriptions for 194/196 standard reports, BOM Creator manufacturing type, phone table-cards, RTL icon mirroring; three new apps: Commera (open-source ERPNext storefront + merchant dashboard, EN/AR RTL, Telr/Tabby/COD), Green E-Invoicing KSA (Saudi ZATCA Phase 1+2, catch-up from yesterday), Dev Grab (copy Desk element context for AI coding agents).

- [2026-12-13](updates/2026-12-13.md) — Quiet Sunday: no new releases (ERPNext v16.63.0, Framework v16.65.0 latest); four new apps overnight: frappe-sec-audit (read-only security/RBAC auditor with scorecard PDF — timely after the attack campaign), frappe-rtl-shield (Urdu/Arabic RTL fixes for Desk), Caffyne Connect (AI assistant acting with your own permissions), Helcim Integration (card-present POS payments, Canada/US); forum: SaaS Platform Architect (ERPNext/Nextcloud/Azure) role active.

- [2026-12-12](updates/2026-12-12.md) — Quiet morning: no new releases (ERPNext v16.63.0, Framework v16.65.0 latest); one new app: Frappe Agent Guard (scope, log and approve what AI agents do in ERPNext over the built-in MCP server — Monitor/Enforce modes, per-DocType Allow/Require Approval/Deny, immutable action log); forum: Oil & Gas functional consultant and Tally Migration / UAE VAT hiring threads active.

- [2026-12-11](updates/2026-12-11.md) — No new releases; **security alert: active attack campaign on self-hosted ERPNext/Frappe** (30+ sites, suspicious Administrator login, malicious Server Scripts, XMRig miner — checks inside); two new apps: ProcuraNest (supplier portal with sealed bidding for ERPNext v16) and MeetFlow (real-time video conferencing on Frappe + LiveKit); forum: TallyPrime-to-ERPNext live-sync question, Frappeverse 2027 in Bangalore announced. ERPNext 42,060 stars.

- [2026-12-10](updates/2026-12-10.md) — No new releases; one new app in the morning: Package Desk (Frappe 15 app for the security-guard parcel desk — receive, search, collect with signature, WhatsApp notices via WAHA). Evening: Frappe Blog — $5/month Frappe Cloud plan closed to new customers (existing sites keep it); seven new apps: Q Agent (permission-aware AI chat in Desk), Nodecode AI (zero-retention AI workbench + security screening), Frappe API Contract (OpenAPI + TypeScript from Frappe APIs), Floating Raven (floating Raven chat drawer), Pibigmao (maintenance/GMAO for HVAC), Library Management, NextHR Philippines. Frappe Gems 4,323 apps, ERPNext 42,039 stars.

- [2026-12-09](updates/2026-12-09.md) — Morning: no new releases; one new app: BOTS4.me Connect (guided setup page connecting ERPNext to BOTS4.me — Mail2ERP email orders/RFQs into ERPNext, AutoCASH overdue payment reminders). Evening: ERPNext v16.63.0 + v15.129.0 (breaking change: Financial Report Template custom API rows need registered methods), Framework v16.65.0, CRM v16.8.0, Insights v3.51.2; five new apps: StageSafe (safe staging restores), Lifegence Scanner (Vision AI document scanning), Supplier Portal, My Alerts, Sales Esign; Frappe Gems 4,320 apps, ERPNext 42,013 stars.

- [2026-12-08](updates/2026-12-08.md) — No new releases; three new apps: Rx Delivery (pharmacy deliveries on ERPNext, till → dispatch → courier phone → cash-up), ai-bookkeeping-erpnext (tested template for AI agents running double-entry books on ERPNext), zk-attendance-erpnext (ZKTeco USB export → ERPNext Attendance with break-aware hours); forum: Maxwell Morais returns to the community, three live ZKTeco/biometric threads; Frappe Gems 4,312 apps, ERPNext 41,965 stars.
- [2026-12-07](updates/2026-12-07.md) — No new releases; weekly report 30 Nov–6 Dec out (4 breaking changes: Financial Report Template custom API rows now need registered methods, LMS certificate/pricing switches, app passwords on demand, release process; BOM Browser, SO/PO qty over quotation with a warning, Lumi AI tutor for LMS, AES-256 PDF encryption, expression lockdown); three new apps: frappe-simplefin (US bank feeds via SimpleFIN), mise (phone companion for stock/waste/receiving), Audrey (Gemini Live voice co-worker for factory floors, ERPNext-linked); catch-up: frappe.page hosted Builder launched 4 Dec.
- [2026-12-06](updates/2026-12-06.md) — No new releases; four new apps: NBrain MENA Compliance (Saudi ZATCA + Egypt ETA e-invoicing, 8 VAT jurisdictions), Frappe S3 Integration (S3/R2/MinIO attachment storage), Warehouse Labels (barcode/QR + CUPS/ZPL printing), Frappe Files MCP (ChatGPT file exchange + report exports); forum: Amazon integration question on the Ecommerce Core thread (Orders API deadline 27 Mar 2027).
- [2026-12-05](updates/2026-12-05.md) — Quiet day: no new releases, no new blog post, no new weekly report, no new forum announcement; three new GitHub repos checked, none listable; still worth using: trial Frappe Cloud 2.0 public beta. Evening: CRM module removal in v17 confirmed — new CRM work goes on Frappe CRM; two new apps: Rao Rental (equipment hire) and Rebuilds (rebuild jobs with payment link).
- [2026-12-04](updates/2026-12-04.md) — No new releases; DeskEasy 1.0.5 Data Teleport (copy records + settings between sites); new dev tools: creme multi-site bench runner, LedgerGate governed AI finance (MCP); GoHighLevel repo renamed to gohighlevel_app (links fixed)
- [2026-12-03](updates/2026-12-03.md) — Framework v16.62.1 patch (single Flow fix); caught up the 30 Nov standalone Shopify/Unicommerce apps on Ecommerce Core; new apps: gohighlevel_app GoHighLevel sync, frappe-euer German EÜR, frappe_van_sales van-sales backend, erpnext_ui_theme design-token themes
- [2026-12-02](updates/2026-12-02.md) — Four new apps: frappe_voice_ai AI voice payment reminders, erp_enhancements Arabic base for v16, frappe-flow-batch batch Flow runs, sales_commission_management commission engine; forum: construction implementation estimate request. Evening: ERPNext v16.62.0 released (Standard Cost valuation, Manufacturing operations toggle, BOM Browser, permission hardening) + five more apps: lily-productivity, launch_check go-live checks, alad-frappe Ethiopia payments, swift_theme, festival_themes
- [2026-12-01](updates/2026-12-01.md) — No new ERPNext release; two new apps: erpnext-ai-assistant voice dictation + AI assistant for Desk, fizmoh-theme modern ERPNext v16 theme; forum: 50% back-office automation discussion. Evening: Frappe Framework v16.62.0 released (automation flows builder, print/PDF fixes) + Sri Lanka localisation app (EPF/ETF/APIT, VAT, bank exports)
- [2026-11-30](updates/2026-11-30.md) — Weekly changes 23–29 Nov: Record Payment on invoices, Plant Floor Work Orders without a BOM, CRM WhatsApp Flows, print/PDF fixes in the pipeline for December; new apps: automatisierungsbote bank/PayPal auto-booking (test-only), frappe_swagger_ui API docs, mx51 Australian EFTPOS
- [2026-11-29](updates/2026-11-29.md) — No new releases; v16.61.0 print-to-PDF bug still unfixed; new apps: chat_assistant AI chat on your own ERPNext data, a2frappe MCP/A2UI agentic engine, clover-payment Clover card payments for POS (test-only)
- [2026-11-28](updates/2026-11-28.md) — No new releases; v16.61.0 print-to-PDF bug, India E-Way Bill changes from 1 Jan 2027, CVE-2026-134426 note; new apps: mypos coffee-chain POS, QuickBooks-to-ERPNext migration + AI agents, servepos restaurant POS, ZKTeco attendance gateway
- [2026-11-27](updates/2026-11-27.md) — No new releases; Fossible HIS hospital system (launched 24 Nov) picked up, rx_pharmily pharmacy connector noted
- [2026-11-26](updates/2026-11-26.md) — ERPNext v16.61.0 & v15.127.0, CRM v16.4.0, Helpdesk v16.2.2, frappex-client Python library, Frappe Cloud 2.0 beta
- [2026-11-25](updates/2026-11-25.md) — Frappe Framework v16.61.0, Vendalto field-sales app
- [2026-11-24](updates/2026-11-24.md) — ERPNext v15.126.0, CRM v16.3.0, Helpdesk v16.2.1, Insights v3.50.3, weekly changes 16–22 Nov, RedLine field-sales app
- [2026-11-23](updates/2026-11-23.md) — ERPNext v16.60: Studio in Framework, Frappe Flow AI (alpha), Insights dashboards, Projects revamp

## New Apps — all in one place

- [new-apps.md](new-apps.md) — every useful new Frappe / ERPNext app found, with date, what it does, why it helps, GitHub link, and `bench get-app` install command.

## Backfill — the last 2 years

- [history.md](history.md) — what changed in Frappe / ERPNext in the last 2 years (Nov 2024 – Nov 2026): v15 era, Insights v3, Raven v2/v3, Studio, v16 beta and final, v16.50, v16.60 (Studio + Flow in core), CRM/Helpdesk renumbering, Frappe Cloud 2.0 beta, v16.61.0. Each item is short — what came, when, and one "How we can use it" line.
- [apps-catalog.md](apps-catalog.md) — 66 useful Frappe / ERPNext apps in 11 categories, each category in its own file under `apps-catalog/` (AI, POS, invoicing/OCR, HR, CRM, manufacturing, e-commerce, integrations, localisations, developer tools, productivity) — each app with what it does, why it helps, a "How we can use it" line, GitHub link and `bench get-app` install command.

## Topics

`frappe` `erpnext` `frappe-framework` `erp` `daily-updates` `frappe-apps` `erpnext-updates` `business-software` `python` `open-source` `ai` `frappe-cloud` `erpnext-v16` `frappe-hr` `frappe-crm` `automation` `workflow-automation` `insights` `manufacturing-erp` `accounting-software`

> Set these topics on the repository itself (repo page → About gear icon) so the repo shows up in GitHub topic search for `frappe` and `erpnext`.

## FAQ

**Is this official?**
No — this is an independent daily digest by Irfan Zahoor. All sources are linked, so you can verify everything.

**How often is it updated?**
Twice daily — morning 09:00 and evening 21:00 Asia/Karachi. Each day has three files: `updates/YYYY-MM-DD.md` (releases/news), `apps/YYYY-MM-DD.md` (new apps), `benefits/YYYY-MM-DD.md` (how to use them for your benefit).

**Where do the updates come from?**
See the full source list below — Frappe Blog, Frappe Forum, Frappe Cloud Marketplace, and GitHub releases.

**Can I use this for ERPNext upgrade planning?**
Yes — each update includes "What it means for you", including upgrade and staging advice. Always test upgrades on staging first.

## Sources checked daily

### Official Frappe sources
- [Frappe Blog](https://frappe.io/blog)
- [Frappe Times — monthly newsletter](https://frappe.io/times)
- [Frappe Forum — Announcements](https://discuss.frappe.io/c/announcement/20)
- [Frappe Forum — ERPNext](https://discuss.frappe.io/c/erpnext)
- [Frappe Forum — Frappe Framework](https://discuss.frappe.io/c/framework)
- [Frappe Cloud Marketplace — new apps](https://cloud.frappe.io/marketplace)
- [Frappe Cloud Blog / Changelog](https://frappecloud.com/blog)

### GitHub releases
- [ERPNext releases](https://github.com/frappe/erpnext/releases)
- [Frappe Framework releases](https://github.com/frappe/frappe/releases)
- [Frappe HR releases](https://github.com/frappe/hrms/releases)
- [Frappe CRM releases](https://github.com/frappe/crm/releases)
- [Frappe Helpdesk releases](https://github.com/frappe/helpdesk/releases)
- [Frappe Insights releases](https://github.com/frappe/insights/releases)
- [Raven releases](https://github.com/frappe/raven/releases)
- [Frappe Builder / Studio](https://github.com/frappe/builder)

### Community & weekly summaries
- [Frappe Marketplace — weekly changes](https://www.frappemarketplace.com/weekly)
- [Frappe Forum — Show Your App / New App](https://discuss.frappe.io/c/developers)
- [GitHub search: new Frappe apps](https://github.com/search?q=frappe+app+created%3A%3E2026-11-01&type=repositories)
- [ERPNext documentation — What’s New](https://docs.erpnext.com/)

### AI & integrations (useful for ERPNext)
- [Frappe Assistant Core (MCP server)](https://github.com/buildswithpaul/Frappe_Assistant_Core)
- [Frappe Cloud Marketplace — AI apps](https://cloud.frappe.io/marketplace/search?search=AI)
