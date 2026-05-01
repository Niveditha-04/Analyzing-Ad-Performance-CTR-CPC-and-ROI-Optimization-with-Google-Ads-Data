<div align="center">

# Marketing Campaign Analysis — YouTube Ads CTR & ROI

**End-to-end paid media analytics: 1.5M+ simulated ad records → BigQuery SQL modeling → Python cleanup → 6-panel Looker Studio dashboard surfacing CTR, CPC, ROAS, and conversion trends by country and device.**

[![Python](https://img.shields.io/badge/Python-Colab-3776AB?style=flat&logo=python&logoColor=white)](https://colab.research.google.com/drive/1lclEigExNTd-T7JWq4Kp8cT4VvMZk8Nq?usp=sharing)
[![BigQuery](https://img.shields.io/badge/BigQuery-SQL-4285F4?style=flat&logo=googlebigquery&logoColor=white)](https://cloud.google.com/bigquery)
[![Looker Studio](https://img.shields.io/badge/Looker%20Studio-Dashboard-4285F4?style=flat&logo=googleanalytics&logoColor=white)](https://lookerstudio.google.com/reporting/32254fee-eb7c-46f4-a702-31bfe1a6c5b8)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat)](LICENSE)

**[Live Dashboard](https://lookerstudio.google.com/reporting/32254fee-eb7c-46f4-a702-31bfe1a6c5b8) · [Python Notebook](https://colab.research.google.com/drive/1lclEigExNTd-T7JWq4Kp8cT4VvMZk8Nq?usp=sharing)**

</div>

---

## The Problem

Paid media teams managing YouTube and Google Ads across multiple countries and devices need fast answers: which channels convert, which waste budget, and where should spend shift? This project builds the full analytics stack — from raw ad logs to a live, filterable dashboard — to answer those questions with data.

> Note: Data is simulated. Benchmarks reflect real-world ranges (CTR ~0.5–5% · CPC $0.05–$0.50 · CPM $2–$20, varies by market).

---

## Pipeline

| Stage | Tool | What happens |
|-------|------|--------------|
| 1. Raw data | CSV | Simulated ad logs: impressions · engaged views · conversions · cost · revenue by country, device, language |
| 2. Clean & check | Python (Colab) · pandas | Null handling · type casting · KPI calculations (CTR, CPC, CPM, ROAS) |
| 3. Model | BigQuery (SQL) | Views for aggregated KPIs by country, device, and language |
| 4. Visualize | Looker Studio | 6-panel interactive dashboard with country and device filters |

---

## Dataset Fields

| Field | Description |
|-------|-------------|
| `ua_country` | Country of the ad viewer |
| `ua_device` | Device type (mobile · desktop · TV · etc.) |
| `placement_language` | Ad placement language |
| `impressions` | Times the ad was shown |
| `engaged_views` | Views that counted as engagement |
| `seconds_played` | Total seconds ads were played |
| `creative_duration` | Full length of the ad creative |
| `conversions` | Conversions attributed to the ad |
| `cost` | Spend on ads |
| `revenue` | Revenue generated from ads |

---

## Dashboard — 6 Panels

| Panel | What it shows |
|-------|---------------|
| KPI Scorecards | Total impressions · cost · revenue · ROAS |
| Treemap | Size = impressions · color = engagement rate — scale vs. quality at a glance |
| Donut | Device mix (mobile · desktop · TV · unknown) |
| Bar Chart | Return on Ad Spend (ROAS) by segment |
| Stacked Bars | Country × device breakdown |
| Heatmap Table | CTR · CPC · CPM by country — spots underperforming markets |

**Filters:** Country dropdown · Device dropdown

**[Open Live Dashboard](https://lookerstudio.google.com/reporting/32254fee-eb7c-46f4-a702-31bfe1a6c5b8)**

---

## Results

| Metric | Value |
|--------|-------|
| Campaign records analyzed | **1,500,000+** |
| Budget allocation efficiency improvement | **18%** |
| Dashboard panels | **6** (KPI · treemap · ROAS · CTR/CPC heatmap · device donut · country×device) |
| KPIs surfaced | CTR · CPC · CPM · ROAS · conversions · engagement rate |
| Segmentation | Country · device · placement language |

---

## Key Findings

| Signal | Insight |
|--------|---------|
| CTR by country | Significant variation across markets — some below 0.5% threshold |
| Device performance | Desktop drives higher ROAS; mobile drives volume |
| Engagement rate | High-impression placements don't always correlate with high engagement |
| Budget recommendation | Shift 18% of spend from low-ROAS countries/devices to top performers |

---

## Demo

### Video Walkthrough
> *2-minute walkthrough: BigQuery SQL views → Python KPI checks → Looker Studio dashboard tour.*

[![Watch the Demo](https://img.shields.io/badge/Watch%20Demo-Coming%20Soon-red?style=for-the-badge&logo=youtube)](#)

---

## Tech Stack

| Layer | Tool |
|-------|------|
| Data cleaning & KPIs | Python · pandas · Matplotlib · Seaborn (Google Colab) |
| SQL modeling | BigQuery (aggregated views) |
| Dashboard | Looker Studio |
| Dataset | Simulated YouTube Ads CSV |

---
## Setup & Run
```bash
pip install pandas matplotlib seaborn
# Open notebook
jupyter notebook notebooks/01_cleaning_and_kpis.ipynb
For BigQuery: upload the CSV to a BigQuery dataset and run sql/bigquery_views.sql to create KPI views
Connect Looker Studio to the BigQuery views
