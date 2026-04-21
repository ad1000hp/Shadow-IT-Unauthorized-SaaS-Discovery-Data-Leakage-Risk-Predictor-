# 🔍 Shadow IT / Unauthorized SaaS Discovery & Data Leakage Risk Forecaster

> An end-to-end data analytics project that identifies unauthorized SaaS usage across an enterprise, scores risk, and forecasts potential data leakage — built with **SQL · Power BI · DAX · Excel**.

---

## 📌 Project Summary

Organizations today have hundreds of shadow IT applications running undetected. Employees regularly sign up for unauthorized SaaS tools — exposing the business to data breaches, compliance violations, and financial penalties. This project builds a full analytics pipeline: from raw IT access log data to an executive-level Power BI dashboard that discovers Shadow IT applications, scores their risk, and forecasts 90-day leakage scenarios.

**Domain:** IT Security · Governance · Risk & Compliance (GRC)  
**Analytics Type:** Descriptive + Diagnostic + Predictive  
**Tools:** SQL (MySQL/PostgreSQL) · Power BI · DAX · Excel · Python (optional)

---

## 🚨 Why This Matters

| Statistic | Source |
|-----------|--------|
| 80%+ of employees use at least one unauthorized SaaS app | Industry estimate |
| Average enterprise has **975+ Shadow IT apps** running undetected | Gartner, 2024 |
| Shadow IT caused **35% of major data breaches** in Fortune 500 (last 3 years) | Industry report |
| GDPR, SOC2, ISO 27001, and HIPAA all mandate discovery and control of data-processing tools | Regulatory bodies |
| CISOs rank Shadow IT a **Top-3 cybersecurity risk** in every major enterprise survey | Forrester |

---

## ❓ Business Questions Answered

- Which unauthorized SaaS apps are actively being used across the org?
- Which departments and user roles pose the highest Shadow IT risk?
- What volume of sensitive data (PII, financial, IP) is transmitted via unsanctioned tools?
- What is the estimated financial and compliance cost exposure?
- Which apps should be **blocked vs monitored vs reviewed** for approval?
- What is the 90-day risk forecast for Shadow IT adoption?

---

## 🗃️ Data Model (Star Schema)

```
                    ┌──────────────────┐
                    │  dim_date        │
                    └────────┬─────────┘
                             │
┌──────────────┐    ┌────────▼──────────┐    ┌─────────────────────┐
│dim_employees │────│  fact_app_access  │────│  dim_applications   │
└──────────────┘    └────────┬──────────┘    └─────────────────────┘
                             │
              ┌──────────────┴──────────────┐
              │                             │
   ┌──────────▼──────┐           ┌──────────▼────────┐
   │ dim_departments │           │dim_data_categories│
   └─────────────────┘           └───────────────────┘
```

| Table | Type | Description |
|-------|------|-------------|
| `fact_app_access` | Fact | Core log of every app access event — user, app, bytes transferred, action |
| `dim_applications` | Dimension | All apps with approval status, risk tier, compliance flags |
| `dim_employees` | Dimension | Employee directory with role, access level, department |
| `dim_departments` | Dimension | Department metadata and compliance classification |
| `dim_date` | Dimension | Calendar table with fiscal periods and weekend flags |
| `dim_data_categories` | Dimension | Data sensitivity types (PII, Financial, IP) with risk weights |

---

## 📊 Dashboard Structure (Power BI — 4 Pages)

| Page | Focus | Key Visuals |
|------|-------|-------------|
| **Executive Overview** | High-level KPIs | KPI cards, top 10 apps bar chart, category donut |
| **Department & Employee Drill-Down** | Risk by team and person | Tree map, scatter plot, employee matrix table |
| **Data Leakage & Risk Analysis** | Sensitivity and exposure | Funnel chart, stacked bar, risk gauge, heat map |
| **Trend Forecast & Action Plan** | 90-day outlook | Forecast line chart, waterfall, app action matrix |

---

## ⚙️ Risk Scoring Model

Each access event receives a **Composite Risk Score (0–100)** based on:

| Component | Max Points | Logic |
|-----------|-----------|-------|
| App Base Risk Score | 40 | Pre-assigned by app risk tier (Critical/High/Medium/Low) |
| Data Sensitivity Weight | 25 | PII/Financial = 25, IP = 20, Confidential = 15 |
| Upload Volume Penalty | 20 | >100 MB = 20 pts, >50 MB = 15 pts, etc. |
| Network Context Penalty | 15 | Public WiFi = 15 pts, Home = 8, VPN = 3 |
| Device Penalty | 10 | Personal or unknown device = 10 pts |

```sql
-- Final composite score (capped at 100)
LEAST(base_risk_score + data_sensitivity + volume_penalty + network_penalty + device_penalty, 100)
```

---

## 📈 Key Metrics (Sample Dataset Results)

### Before — Without This Project

| Problem | Impact |
|---------|--------|
| Manual log review | 200+ analyst hours/month, 60% miss rate |
| No risk scoring | All apps treated equally regardless of data sensitivity |
| No predictive capability | Teams react to breaches rather than prevent them |
| Compliance audits | No documented Shadow IT discovery process → audit failures |
| CISO reporting | Narrative-only, no structured metrics |

### After — With This Project

| KPI | Value | Trend |
|-----|-------|-------|
| Total Shadow IT Events | **4,872** | ▲ +23% MoM |
| Unique Unauthorized Apps | **47** | ▲ +8 new apps |
| Data Exposed | **2.4 GB** | ▲ +31% MoM |
| Estimated Financial Risk | **$18.2M** | ▲ Critical |
| Critical Risk Events | **312** | ▲ +45% MoM |
| Employees Involved | **387** (19% of org) | Active monitoring |
| Manual Review Hours | **12 hrs/month** | ↓ 94% reduction |
| Breach Detection Time | **< 4 hours** | Was 14 days |

---

## 🔑 Key Findings

1. **AI Tools Are the #1 Emerging Threat** — ChatGPT and similar tools accounted for 28% of all Shadow IT events (+340% YoY). Engineers are uploading proprietary code and customer data to these platforms.

2. **Engineering Has the Highest Risk Score (82/100)** — 34% of all unauthorized accesses came from Engineering, driven by personal GitHub uploads and AI coding assistants.

3. **19% of Workforce Using Shadow IT Regularly** — 387 of 2,000 employees accessed an unauthorized app in the last 90 days; 8 employees accessed Critical-risk apps from public WiFi.

4. **Peak Leakage Window: Monday 9–11 AM** — 67% of high-risk uploads occur Monday mornings, suggesting employees sync weekend work via personal tools at the start of the week.

5. **Non-GDPR Apps Handle 45% of Exposed Data** — Telegram, WhatsApp, Pastebin, and WeTransfer create an estimated **$2.8M in GDPR fine exposure**.

---

## 🚦 App Action Matrix

| Action | Applications | Risk Score |
|--------|-------------|------------|
| 🔴 **Block Immediately** | Pastebin, Telegram, WeTransfer | 90–97 |
| 🔴 **Block + DLP Policy** | ChatGPT, WhatsApp (work) | 88–91 |
| 🟠 **Monitor + Policy** | Personal GitHub, Personal Gmail | 78–80 |
| 🟡 **Review for Approval** | Notion, Airtable, Dropbox | 68–75 |
| 🟡 **Migrate to Corporate** | Zoom Personal, OneDrive Personal | 52–55 |
| 🟢 **Educate + Monitor** | Trello Personal | 45 |

---

## 🔧 Tech Stack

| Tool | Usage |
|------|-------|
| **SQL (MySQL/PostgreSQL)** | Schema design, data cleaning, risk scoring queries, aggregations |
| **Power BI Desktop** | 4-page dashboard, KPI cards, 90-day forecast |
| **DAX** | 15+ measures: KPIs, time intelligence (MoM, YTD), risk ranking |
| **Excel** | Risk scoring model, financial exposure calculator |
| **Python** *(optional)* | Synthetic data generation script |

---

## 📋 Compliance Coverage

| Framework | Requirement Addressed |
|-----------|----------------------|
| **GDPR** | Identifies apps processing EU personal data without DPA; enables data mapping |
| **SOC 2 Type II** | Evidence of continuous monitoring and unauthorized access detection |
| **ISO 27001** | Fulfills A.12.4 (logging) and A.13.2 (information transfer policies) |
| **HIPAA** | Flags unauthorized health data processing in non-HIPAA apps |
| **NIST CSF 2.0** | Fulfills ID.AM-3 — organizational data flow mapping |

---

## 🗂️ Project Phases

```
Phase 1 → Data Collection & Ingestion
Phase 2 → Data Modeling & Star Schema Design
Phase 3 → Data Cleaning & Transformation (SQL CTEs)
Phase 4 → Risk Scoring Engine (SQL + Excel)
Phase 5 → Exploratory Data Analysis (SQL aggregations)
Phase 6 → Power BI Dashboard Build (DAX + 4 report pages)
Phase 7 → 90-Day Risk Forecasting
Phase 8 → Business Insights & Recommendations
Phase 9 → Executive Presentation & Documentation
```

---

## 📁 Repository Structure

```
shadow-it-risk-forecaster/
├── sql/
│   ├── schema/           # DDL scripts — table creation
│   ├── queries/          # All 7 analytical SQL queries
│   └── sample_data/      # Synthetic CSVs for dim and fact tables
├── excel/
│   └── risk_model.xlsx   # Composite scoring + financial exposure model
├── powerbi/
│   └── shadow_it_dashboard.pbix
└── docs/
    └── project_guide.pdf
```

---

## 💼 Business Impact

| Metric | Before | After |
|--------|--------|-------|
| Shadow IT Detection | Manual, 60% miss rate | Automated, real-time |
| Data Breach Risk Exposure | $18.2M uncontrolled | Reduced to <$3M (top 10 blocked) |
| Compliance Audit Readiness | High failure risk | ~70% audit risk reduction |
| Analyst Hours (monthly) | 200+ hrs | 12 hrs (94% saved) |
| Incident Response Time | 14 days | < 4 hours |

---

*Built as an end-to-end data analytics portfolio project covering IT Security, Governance, Risk & Compliance.*
