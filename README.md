<div align="right">
  <b>🌐 Language / Bahasa:</b> &nbsp;
  <a href="https://github.com/omeko42/omeko42/blob/main/README.md"><b>🇬🇧 English (Default)</b></a> &nbsp;|&nbsp;
  <a href="https://github.com/omeko42/omeko42/blob/main/README.id.md">🇮🇩 Bahasa Indonesia</a>
</div>

# Eko Agung (`@omeko42`)
### Full-Stack Software Engineer & System Architect
*Founder of **CAS (Community Anggota Serse — 1,024+ Members)**, Lead Architect of **Big Data Binops (BDB)** & Creator of **StashinMe***

[![Flagship Platform](https://img.shields.io/badge/Flagship%20Platform-Big%20Data%20Binops%20(BDB)%20v2.5-1E40AF.svg?style=flat-square)](https://github.com/omeko42/big-data-binops)
[![Personal SaaS](https://img.shields.io/badge/Personal%20SaaS-StashinMe%20(stashinme.biz.id)-0D9668.svg?style=flat-square&logo=vercel&logoColor=white)](https://stashinme.biz.id)
[![Community](https://img.shields.io/badge/Community-CAS%20(1,024%2B%20Active%20Members)-25D366.svg?style=flat-square&logo=whatsapp&logoColor=white)](https://github.com/omeko42/big-data-binops)
[![Production Scale](https://img.shields.io/badge/Production%20DB-68.89M%2B%20Rows%20%7C%20171%20Tables-336791.svg?style=flat-square&logo=postgresql&logoColor=white)](https://github.com/omeko42/big-data-binops/blob/main/database/schema/DATABASE_INVENTORY.md)
[![Analytical Latency](https://img.shields.io/badge/Analytical%20Latency-%3C100ms%20(Snapshot%20Engine)-10B981.svg?style=flat-square)](https://github.com/omeko42/big-data-binops/blob/main/ARCHITECTURE.md)
[![Security & License](https://img.shields.io/badge/License%20%7C%20NDA%20%7C%20SLA-FIDO2%20WebAuthn%20%2B%20Zero--Trust-059669.svg?style=flat-square)](https://github.com/omeko42/big-data-binops/blob/main/LICENSE.md)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Eko%20Agung%20(%40omeko42)-0A66C2.svg?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/omeko42/)
[![Saweria](https://img.shields.io/badge/Support%20Creator-Saweria-F59E0B.svg?style=flat-square&logo=buymeacoffee&logoColor=111827)](https://saweria.co/omeko42)

---

## 👋 Executive Profile

I am an **Operational Data Analyst turned Full-Stack Software Engineer and System Architect**, specializing in high-scale operational data governance, distributed relational database engineering, and zero-trust enterprise web systems.

Starting my journey on the front lines of national operational data analysis at **Biro Pembinaan dan Operasional (Robinopsnal) Bareskrim Polri**, I experienced firsthand the complexity of reconciling multi-million-row law enforcement records across Indonesia. Rather than treating data discrepancies as purely administrative problems, I transitioned into full-stack systems engineering to solve them structurally:

1. **Founded CAS (*Community Anggota Serse*)**: Built an organic, bottom-up operational community uniting **1,024+ active criminal investigation personnel, operators, Kanit Reskrim Polsek, and Kaur Binops (KBO)** across Indonesia via tactical WhatsApp groups and the in-app **SHARESE** forum — creating a direct real-time feedback loop between field investigators and core engineering.
2. **Architected Big Data Binops (BDB)**: Designed and engineered a sovereign, enterprise-grade operational data platform from the ground up — consolidating multi-source law enforcement records, eliminating double data entry (*zero double-input*), and delivering sub-100ms national analytical dashboards across **Mabes Polri → 36 Polda → 508+ Polres → 4,900+ Polsek**.
3. **Built StashinMe ([`stashinme.biz.id`](https://stashinme.biz.id))**: Independently designed, engineered, and launched a full-stack personal & collaborative finance SaaS platform — combining **Gemini AI receipt scanning**, **bank-grade E-Statement reporting**, **SBM 2025 unit budgeting**, and a **4-mode loan/PayLater schedule engine** on Next.js 16, Supabase, and Vercel.

---

## 🏛️ Flagship Engineering Portfolio: [Big Data Binops (BDB) — Powered by CAS (Community Anggota Serse)](https://github.com/omeko42/big-data-binops)

[**`omeko42/big-data-binops`**](https://github.com/omeko42/big-data-binops) is a production law enforcement data governance, 4-tier case lifecycle management, and document automation platform (**🇮🇩 [Baca Dokumentasi Bahasa Indonesia](https://github.com/omeko42/big-data-binops/blob/main/README.id.md)** | **🇬🇧 [Read English Documentation](https://github.com/omeko42/big-data-binops/blob/main/README.md)**).

### 📊 Production Scale at a Glance
| Domain | Verified Production Scale | Engineering Highlights |
| :--- | :--- | :--- |
| **Database Scale** | **~68.89 Million Active Rows** | **171 active PostgreSQL tables**, **433 indexes** (`B-Tree`, `GIN pg_trgm`), **7 PL/pgSQL functions**, **5 real-time triggers**, and **90 sequential migrations**. |
| **National Case Lifecycle** | **2.84+ Million Police Reports (LP)** | Automated ingestion from **DORS Stamaops Polri (Staf Utama Kapolri Bidang Operasi)** into immutable JSONB staging → normalized relational core across **14,217 Satker nodes**. |
| **Entity & Evidence Graph** | **11.16M+ Parties & 5.84M+ Evidence Items** | Cross-province NIK/NRP entity resolution, multi-Polda syndicate scoring, and dual-source national evidence tracking. |
| **Forensic Auditability** | **5.46+ Million Audit Trail Records** | Immutable JSONB operational telemetry capturing actor, IP, jurisdiction scope, and before/after state transitions. |
| **Sub-100ms Analytics** | **2.11+ Million Pre-Computed Snapshots** | Event-driven PL/pgSQL triggers + non-blocking worker queues guarded by PostgreSQL Advisory Locks, reducing 36-Polda aggregation latency from **>10s to <100ms**. |

### ⚡ Core Architectural Pillars
* **Dual-Node Production Topology**:
  * **Node 1 (Edge Portal & Document Engine)**: Nginx Reverse Proxy (`TLS 1.2/1.3`, HSTS), **Next.js 16.2 + React 19.2** standalone server (**73 App Router pages**, **21 feature bundles**, and offline-first `IndexedDB` preloading **13 temporal partitions**), paired with a Python 3 **Jukminu Polri Document Microservice** (`cas_doc_service.py`) and **ONLYOFFICE Document Server** for real-time collaborative `.docx` drafting.
  * **Node 2 (Core API, Cache, Storage & DB)**: **NestJS 11.1** running **32 PM2 cluster workers** across **26 operational `bdb` submodules** on a 32-core server, backed by **Redis** (`1.5 GB allkeys-lru`), **MinIO S3 Object Storage**, and a dedicated 32-core / 64 GB RAM **PostgreSQL** server.
* **Zero-Trust Security & Hardware MFA**: FIDO2 / WebAuthn Hardware Passkey authentication (`@simplewebauthn/server`), RFC 6238 TOTP 2FA, 6-Digit Security PIN, Proof-of-Work + SVG Captcha, step-up MFA for **Trusted Device Revocation**, and AES-GCM opaque ID encryption.
* **Regulatory & Organizational Precision**: Built in full alignment with **UU No. 27/2022 (UU PDP)**, **Perkap 6/2017 jo. Perpol 4/2025** (supporting all 4 core divisions of Robinopsnal and cleanly separating `INTERNAL_RESERSE` from `EKSTERNAL_RESERSE`), **Perkap 6/2019** (investigation SLA monitoring), and **KUHAP**.

### 🔗 Quick Navigation to Repository Artifacts
* 📘 [**Main Repository (`README.md` / `README.id.md`)**](https://github.com/omeko42/big-data-binops) — Full bilingual system overview & architecture diagrams.
* 📐 [**Architecture Decision Records (`ARCHITECTURE.md`)**](https://github.com/omeko42/big-data-binops/blob/main/ARCHITECTURE.md) — Bilingual ADRs (`ADR-001` through `ADR-005`).
* 🧭 [**Strategic Governance & Platform Evolution (`docs/STRATEGIC_GOVERNANCE_AND_EVOLUTION.md`)**](https://github.com/omeko42/big-data-binops/blob/main/docs/STRATEGIC_GOVERNANCE_AND_EVOLUTION.md) — 4-stage platform evolution, Perpol 4/2025 governance matrix, and 6-pillar roadmap.
* 🖥️ [**Dual-Node Server Inventory (`docs/SERVER_ARCHITECTURE_AND_INVENTORY.md`)**](https://github.com/omeko42/big-data-binops/blob/main/docs/SERVER_ARCHITECTURE_AND_INVENTORY.md) — Production topology, Docker/Nginx/Systemd blueprints, and 26 NestJS submodules.
* 🗄️ [**Live PostgreSQL Schema & Inventory (`database/`)**](https://github.com/omeko42/big-data-binops/tree/main/database) — [`000_live_production_schema.sql`](https://github.com/omeko42/big-data-binops/blob/main/database/schema/000_live_production_schema.sql) (4,878 lines of DDL), [`DATABASE_INVENTORY.md`](https://github.com/omeko42/big-data-binops/blob/main/database/schema/DATABASE_INVENTORY.md), and 90 SQL migrations.
* ⚖️ [**Institutional License, NDA, SLA & Security Policy (`LICENSE.md`)**](https://github.com/omeko42/big-data-binops/blob/main/LICENSE.md) — Bilingual legal, NDA confidentiality, 99.9% SLA & cryptographic governance.

---

## 💸 Independent SaaS Product: [StashinMe](https://stashinme.biz.id) ([`omeko42/stashinmeid`](https://github.com/omeko42/stashinmeid))

[**`StashinMe`**](https://stashinme.biz.id) is an independent personal & collaborative financial management web application built with a *Calm Editorial Fintech* design language (**[Live App](https://stashinme.biz.id)** | **[Interactive Sandbox Demo](https://stashinme.biz.id/demo)** | **[GitHub Repository](https://github.com/omeko42/stashinmeid)** | **[Design System (`DESIGN.md`)](https://github.com/omeko42/stashinmeid/blob/main/DESIGN.md)**).

[![Live App](https://img.shields.io/badge/Live%20App-stashinme.biz.id-0D9668.svg?style=flat-square&logo=vercel&logoColor=white)](https://stashinme.biz.id)
[![Interactive Demo](https://img.shields.io/badge/Try%20Sandbox-Interactive%20Demo-2563EB.svg?style=flat-square)](https://stashinme.biz.id/demo)
[![Stack](https://img.shields.io/badge/Stack-Next.js%2016%20%7C%20Supabase%20%7C%20Gemini%20AI-111827.svg?style=flat-square&logo=nextdotjs&logoColor=white)](https://github.com/omeko42/stashinmeid)

### ✨ Key Product Capabilities
| Capability | Engineering & UX Highlights |
| :--- | :--- |
| **Multi-Space & Multi-Wallet Ledger** | Unified **Cash vs Non-Cash** balance tracking across banks, e-wallets, and crypto with live FX conversion (`IDR`, `USD`, `SGD`, `USDT`), separated cleanly into **All**, **Personal**, and **Shared Group Workspaces** (*Ruang Keuangan*). |
| **Gemini AI Receipt Scanner & Archive** | Client-side high-efficiency image compression, automatic outflow extraction via **Google Gemini API**, private **Supabase Storage** receipt vault, and tier-aware daily AI & storage quotas. |
| **Bank-Grade E-Statement Export** | 4-format export suite: **PDF E-Statement** (vector balance icons, 3-row aligned Total/Cash/Non-Cash running balances & WIB timestamps), **Multi-Sheet Excel (`.xlsx`)**, **Word (`.docx`)**, and **CSV**. |
| **SBM 2025 Budgeting & 4-Mode Loan Engine** | Unit-based budgeting (`Qty × Price` with `OH`, `OT`, `OB`, `OJ`, `OK` + custom saved units) and mutually exclusive loan modes (**Fixed**, **Per-Month Variable PayLater**, **Flat/Floating Interest Calc**, **One-Time Lumpsum**) with Auto-Payment & Payoff Simulator. |
| **Adaptive Multi-Device UI & Security** | Semantic `DESIGN.md` architecture (inspired by Google Labs `stitch-skills`), fluid typography, bento responsive grids across phone/tablet/desktop, bilingual `ID`/`EN` (`504+` parity keys), FIDO2 Passkey, 6-Digit PIN, 2FA, and privacy balance masking. |

---

## 🛠️ Technology Stack & Engineering Competencies

| Layer | Technologies & Tools |
| :--- | :--- |
| **Languages** | TypeScript 5.7, JavaScript (Node.js 22/26), Python 3, SQL / PL/pgSQL |
| **Backend, AI & Distributed API** | NestJS 11.1.6, Next.js Route Handlers, Supabase (Auth, RLS, Storage), Google Gemini API, TypeORM 0.3.24, PM2 Cluster (32 workers), `@simplewebauthn/server` (FIDO2), Passport JWT, `otplib` (TOTP), Midtrans & PayPal Webhooks |
| **Frontend & Web Client** | Next.js 16 (App Router, Turbopack), React 19, Tailwind CSS 4, Framer Motion, Recharts, Chart.js 4.5, PrimeReact 10.9, `next-intl`, Lucide React, Offline-First IndexedDB |
| **Document & E-Statement Engines** | Python 3 `ThreadingHTTPServer` (`cas_doc_service.py` — Jukminu Polri Engine), ONLYOFFICE Document Server, Puppeteer + `qpdf`, `jsPDF` + `jspdf-autotable`, ExcelJS, `docx`, `pdfmake` |
| **Database & Caching** | PostgreSQL 15/16 (171 tables, 433 indexes, `pg_trgm`, Advisory Locks, custom PL/pgSQL triggers, RLS), Redis (`redis:alpine`, `ioredis`, `@keyv/redis` — 1.5 GB `allkeys-lru`) |
| **Infrastructure & DevOps** | Vercel, Cloudflare DNS, MinIO S3 & Supabase Storage, Nginx Reverse Proxy (TLS 1.2/1.3, HSTS), Docker & Docker Compose, Systemd, Linux Crontab |

---

## 🎨 Personal Creative Channels & Open-Source Support

Outside enterprise systems engineering, I also build independent open-source tools and produce educational & retro low-poly PS2 animation content across multi-platform social channels:

[![YouTube](https://img.shields.io/badge/YouTube-%40omeko42-DC2626.svg?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@omeko42)
[![Instagram](https://img.shields.io/badge/Instagram-%40om.eko__42-E4405F.svg?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/om.eko_42)
[![TikTok](https://img.shields.io/badge/TikTok-%40omeko__42-111827.svg?style=flat-square&logo=tiktok&logoColor=white)](https://www.tiktok.com/@omeko_42)
[![Facebook](https://img.shields.io/badge/Facebook-Eko%20Agung-1877F2.svg?style=flat-square&logo=facebook&logoColor=white)](https://www.facebook.com/profile.php?id=61597308326386)

If my independent open-source work, engineering notes, or creative content has been helpful to you and you would like to support future personal projects:

[![Support via Saweria](https://img.shields.io/badge/Saweria-Support%20Open--Source%20%26%20Creative%20Work-F59E0B?style=for-the-badge&logo=buymeacoffee&logoColor=111827)](https://saweria.co/omeko42)

> *Note: Voluntary support via Saweria is strictly for personal creative content and independent open-source projects, completely separate from official institutional systems.*

---

<div align="center">
  <b>Eko Agung (`@omeko42`)</b> — <a href="https://github.com/omeko42">GitHub</a> &nbsp;|&nbsp; <a href="https://stashinme.biz.id">StashinMe</a> &nbsp;|&nbsp; <a href="https://www.linkedin.com/in/omeko42/">LinkedIn</a> &nbsp;|&nbsp; <a href="https://saweria.co/omeko42">Saweria</a><br/>
  <i>Full-Stack Software Engineer & System Architect • Founder of CAS, Lead Architect of Big Data Binops (BDB) & Creator of StashinMe</i>
</div>
