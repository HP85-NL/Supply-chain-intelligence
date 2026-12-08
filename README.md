# 🏭 Patel Mart Supply Chain Intelligence
### AI-Powered Order & Inventory Analytics | End-to-End Data Pipeline

<div align="center">

![Supply Chain](https://img.shields.io/badge/Domain-Supply%20Chain%20Analytics-0f6e56?style=for-the-badge)
![n8n](https://img.shields.io/badge/Automation-n8n-ea4b71?style=for-the-badge&logo=n8n)
![Supabase](https://img.shields.io/badge/Database-Supabase%20%2F%20PostgreSQL-3ecf8e?style=for-the-badge&logo=supabase)
![Docker](https://img.shields.io/badge/Container-Docker-2496ed?style=for-the-badge&logo=docker)
![Quadratic](https://img.shields.io/badge/Analysis-Quadratic%20AI-7c3aed?style=for-the-badge)

**Built to demonstrate modern supply chain analytics for top FMCG companies in the Netherlands**

[KPI Results](Screenshots/KPI_result.png) · [Data model](Screenshots/Data%20Model.png) · [Workflow video](N8N%20workflow.mp4) · [Case study](https://hp85-nl.github.io/Portfolio/patel-mart.html)

</div>

---

## 📌 Project Overview

> **Course dataset, renamed.** The order data comes from the [Codebasics](https://codebasics.io) supply chain challenge (the "AtliQ Mart" FMCG case), renamed here as Patel Mart. It is not a real company's data, and the stakeholder names below come from the challenge brief. Dates were shifted to 2025. A separate project, [DemandIQ NL](https://github.com/HP85-NL/demandiq-nl), uses the name "Patel Mart B.V." for a different fictional business; the two are not connected. All figures below are observed in the dataset; no savings are estimated.

In the challenge scenario, Patel Mart is a **Gujarat-based food manufacturer** that recently expanded to the United States. Rapid growth exposed a critical supply chain vulnerability: **immature order management** causing customer dissatisfaction.

| Stakeholder | Problem Identified |
|---|---|
| COO — Bruce Hurali (fictional) | Supply chain immaturity causing poor order management |
| Head of Analytics — Tony Sharma (fictional) | Root cause: failure to maintain optimum inventory levels |

**This project delivers an end-to-end AI-powered analytics system** that automatically ingests daily supply chain data, stores it in a cloud database, and calculates fulfilment KPIs per customer — removing a manual daily loading step (time saved not measured).

---

## 🏗️ Architecture
![Data Pipeline Architecture](Screenshots/data_pipeline_architecture.png)

```
📧 Gmail Inbox (Daily CSV Attachments)
         │
         ▼  every 15 minutes
┌─────────────────────────┐
│        n8n              │  ← Running in Docker on Windows
│  Gmail Trigger          │
│  Extract from CSV       │  ← Two attachments processed in parallel
│  Insert to Postgres     │
└─────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│        Supabase / PostgreSQL            │
│                                         │
│  dim_customers      dim_products        │
│  dim_targets_orders                     │
│  fact_order_line    fact_aggregate      │
└─────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────┐
│      Quadratic AI       │  ← Natural language → SQL → Analysis
│  KPI Calculations       │
│  Customer Rankings      │
│  Business Insights      │
└─────────────────────────┘
         │
         ▼
📊 COO-Ready Insights: OTIF%, Revenue Loss, Customer Performance
```

---

## 🗄️ Data Model — Star Schema
![Pipeline](Screenshots/Data%20Model.png)

---

## ⚙️ Data Pipeline (n8n)

The automated workflow runs inside **Docker on Windows** and processes daily supply chain emails:

```
Gmail Trigger (INBOX + Subject: "Daily Sales")
    │
    ├──► Extract from File: order_line  ──► Insert rows → fact_order_line
    │         (128 rows per day)
    │
    └──► Extract from File: Aggregate  ──► Insert rows → fact_aggregate
              (226 rows per day)
```

**Key configurations:**
| Setting | Value |
|---|---|
| Poll frequency | Every minute (production: every 15 min) |
| Gmail filter | `INBOX` + `Subject: Daily Sales` |
| Date transform | `DD-MM-YYYY` → `YYYY-MM-DD` (ISO 8601) |
| Live test | Day 17 (2025-05-17) — 354 rows auto-ingested ✅ |

---

## 📊 KPI Results

> Calculated by Quadratic AI via natural language prompts connected directly to Supabase

| # | KPI | Result | Benchmark | Status |
|---|---|---|---|---|
| 1 | Total Order Lines | **25,886** | — | — |
| 2 | Total Orders | **13,652** | — | — |
| 3 | Line Fill Rate | **65.99%** | 90%+ | 🟡 Below Target |
| 4 | Volume Fill Rate | **96.62%** | 95%+ | 🟢 On Target |
| 5 | On Time Delivery % | **59.18%** | 80%+ | 🔴 Critical |
| 6 | In Full Delivery % | **52.91%** | 80%+ | 🔴 Critical |
| 7 | **OTIF %** | **28.89%** | 70%+ | 🔴 Critical |

> 💡 **OTIF at 28.89%** means only 1 in 3.5 orders arrives both on time AND in full — the primary area requiring executive attention.

---

## 👥 Customer Performance

### Top 5 Global (by Order Value)

| # | Customer | Order Value | OT % | IF % | OTIF % |
|---|---|---|---|---|---|
| 1 | Foodtown (NJ, US) | $51.3M | 69.07% | 58.51% | 33.25% |
| 2 | Whole Foods Market (NJ, US) | $50.7M | 70.63% | 61.11% | 39.15% |
| 3 | Lidl (NJ, US) | $50.6M | 29.55% | 68.47% | 🔴 21.98% |
| 4 | Wegmans (NJ, US) | $49.9M | 71.16% | 57.94% | 37.04% |
| 5 | Price Rite (NJ, US) | $49.3M | 72.63% | 16.58% | 🔴 8.42% |

### Top 5 India (by Order Value)

| # | Customer | City | Order Value | OT % | IF % | OTIF % |
|---|---|---|---|---|---|---|
| 1 | Acclaimed Stores | Ahmedabad | INR 20.5M | 29.67% | 67.75% | 🔴 19.21% |
| 2 | Rel Fresh | Ahmedabad | INR 20.1M | 72.32% | 55.36% | 35.16% |
| 3 | Elite Mart | Ahmedabad | INR 20.1M | 73.38% | 56.72% | 37.06% |
| 4 | Propel Mart | Vadodara | INR 19.9M | 73.47% | 63.40% | 🟢 44.30% |
| 5 | Propel Mart | Ahmedabad | INR 19.9M | 74.48% | 57.22% | 39.69% |

---

## 🔍 Key Business Insights

### 💰 Revenue Loss from Undelivered Orders
```
Total Ordered Revenue  : INR 103.60 Crore
Total Delivered Revenue: INR  99.67 Crore
Revenue at Risk        : INR   3.93 Crore  (3.79%)
```

### ⚠️ Biggest OTIF Gaps vs SLA Target
| Customer | Actual OTIF | Target | Gap |
|---|---|---|---|
| Price Rite (US) | 8.42% | 62% | **-53.58 pts** |
| Vijay Stores (Vadodara) | 10.87% | 62% | **-51.13 pts** |
| Elite Mart (Vadodara) | 10.70% | 60% | **-49.30 pts** |

### 📦 Supply Chain Bottleneck Analysis
```
Category    In Full Rate   Volume Fill   Signal
──────────────────────────────────────────────
Beverages     65.88%         96.60%    ← Inventory allocation
Dairy         65.99%         96.62%    ← Inventory allocation  
Food          66.13%         96.60%    ← Inventory allocation

All categories show the same pattern → points to how stock is allocated
across orders rather than one product group. The data has no stock levels,
so it cannot prove the cause.
```

### ⏱️ Delivery Delay Analysis
- **Total late deliveries:** 7,444
- **Average delay:** 1.69 days
- **Maximum delay:** 3 days
- **Implication:** short but frequent delays; the data has no transport details, so the cause cannot be confirmed

---

## 📁 Repository Structure

```
Supply-chain-intelligence/
│
├── N8N workflow.mp4                  # Screen recording of the n8n workflow running
│
├── 📁 SQL/
│   ├── schema.sql                    # Table creation scripts
│   ├── supply_chain_kpis.sql         # Fulfilment KPI calculations
│   ├── kpi_queries.sql               # Customer and revenue queries
│   └── top_customers_kpi.sql         # Top customers by order value
│
├── 📁 Screenshots/                   # Pipeline, data model, Supabase, Quadratic AI results
│
└── README.md
```

Not yet published: the exported n8n workflow (JSON, without credentials), the raw and cleaned CSV files, and a written report.

---

## 🚀 Local Setup

### Prerequisites
- Docker Desktop installed and running
- Supabase account (free tier)
- Gmail account
- Google Cloud project with Gmail API enabled

### Step 1 — Clone the Repository
```bash
git clone https://github.com/HP85-NL/Supply-chain-intelligence.git
cd Supply-chain-intelligence
```

### Step 2 — Start n8n with Docker
```bash
docker run -d \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  -e N8N_HOST=localhost \
  -e WEBHOOK_URL=http://localhost:5678/ \
  docker.n8n.io/n8nio/n8n
```
Then open: `http://localhost:5678`

### Step 3 — Set Up Supabase
1. Create a new project at [supabase.com](https://supabase.com)
2. Run `SQL/schema.sql` in the Supabase SQL Editor
3. Import the challenge CSV files via Table Editor (not included in this repository; available from the Codebasics challenge)

### Step 4 — Import n8n Workflow
The workflow JSON is not yet in the repository; see `N8N workflow.mp4` and `Screenshots/WorkFlow.png` for its structure (Gmail Trigger → two Extract from File nodes → two Postgres inserts). To rebuild it:
1. In n8n, create a Gmail Trigger filtered on `INBOX` + `Subject: Daily Sales`
2. Add two **Extract from File** nodes (order_line and aggregate CSVs)
3. Add two **Postgres** insert nodes with your Supabase connection details
4. Activate the workflow ✅

### Step 5 — Connect Quadratic AI
1. Sign up at [quadratichq.com](https://quadratichq.com)
2. Create new spreadsheet → **Connect data** → PostgreSQL
3. Use your Supabase pooler connection details
4. Ask for the KPIs in plain language, or run the queries in `SQL/supply_chain_kpis.sql`

---

## 🔑 Environment Variables

Create a `.env` file (never commit this):
```env
SUPABASE_HOST=aws-0-eu-west-1.pooler.supabase.com
SUPABASE_PORT=5432
SUPABASE_DB=postgres
SUPABASE_USER=postgres.YOUR_PROJECT_ID
SUPABASE_PASSWORD=your_password_here
```

---

## 📈 KPI Definitions

| KPI | Formula | Why It Matters |
|---|---|---|
| **OTIF %** | Orders delivered on-time AND in-full / Total orders | Most critical — directly tied to customer retention |
| **On Time %** | On-time deliveries / Total deliveries | Measures logistics reliability |
| **In Full %** | Full-quantity deliveries / Total deliveries | Measures inventory adequacy |
| **Line Fill Rate** | Fully completed order lines / Total order lines | Measures order fulfilment precision |
| **Volume Fill Rate** | Total delivered qty / Total ordered qty | Measures quantity fulfilment efficiency |

---

## 🛠️ Tech Stack

| Tool | Version | Purpose |
|---|---|---|
| [n8n](https://n8n.io) | Latest | Workflow automation — Gmail → CSV → Postgres |
| [Supabase](https://supabase.com) | Cloud | PostgreSQL database + REST API |
| [Docker Desktop](https://docker.com) | 4.69+ | n8n container environment |
| [Quadratic AI](https://quadratichq.com) | Latest | AI-powered spreadsheet analysis |
| PostgreSQL | 15 | Relational database (via Supabase) |

---

## 👤 About

**Harshil Patel** — Supply Chain Data Analyst

Passionate about combining supply chain domain expertise with modern AI tools to deliver real business intelligence. This project demonstrates end-to-end analytical ownership: from raw data ingestion to C-suite insights.

📍 Based in the Netherlands | Targeting roles at Unilever, Philips, PostNL, Jumbo, Heineken

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077b5?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/harshil-patel-188b2274/) · [Portfolio](https://hp85-nl.github.io/Portfolio/)

---

## 📄 License

This project is for portfolio and educational purposes.

---

<div align="center">
<sub>Built with n8n · Supabase · Quadratic AI · SQL · Docker</sub>
</div>
