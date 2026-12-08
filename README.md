# Thiago Vinicius

**Analytics Engineer · Data & BI**
📍 Curitiba – PR, Brazil

I build the data layer that decisions rely on: I model the warehouse, orchestrate the pipeline, test data quality, and deliver the number that turns into action.

---

## 🎯 About

Before data, I spent **10 years in industrial multinationals**: Volkswagen, Bosch, Leão (Coca-Cola system), KYB and Sumitomo. My background is Production Engineering, with DMAIC and Lean Six Sigma.

I've been on the other side of the dashboard: I was the one who depended on the number to make a call, and paid the price when it was wrong.

My focus isn't producing reports. It's making sure the data has earned the right to become a decision.

---

## 🛠️ Stack

**Analytics engineering**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white)
![Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

`Dimensional modeling` · `star schema` · `grain` · `raw → staging → marts` · `advanced SQL (CTEs, window functions)` · `idempotency` · `automated testing`

**Data warehouse & cloud**

![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)

**BI & visualization**

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Qlik](https://img.shields.io/badge/Qlik_Sense-009848?style=for-the-badge&logo=qlik&logoColor=white)
![Looker](https://img.shields.io/badge/Looker_Studio-4285F4?style=for-the-badge&logo=looker&logoColor=white)

**Methodologies**

`Lean Six Sigma` · `DMAIC` · `Scrum` · `Kanban` · `Data quality` · `Data governance`

---

## 🚀 Projects

### 🏭 [oee-analytics-engineering](https://github.com/ThiagoVinicius2/oee-analytics-engineering)
**End-to-end pipeline for a factory, from raw data to dashboard**

`Python` · `DuckDB` · `dbt` · `Qlik Sense` · `SQL` · `GitHub Actions`

18 months of operation · 12 machines · ~84k downtime events

- Full ELT: simulated MES data → load into DuckDB → transformation with dbt
- Dimensional model in a star schema: **2 fact tables and 6 dimensions**
- **24 automated data quality tests** (keys, referential integrity, domains), with CI that fails the build if any test fails
- Qlik Sense dashboard: OEE KPIs, downtime Pareto, monthly trend

> The deliverable wasn't the dashboard. It was finding that a 70.6% plant OEE was hiding two bottlenecks, Painting at 57.2% and Press 2 at 60.3%, and that 3 stoppage reasons carried more than half of the lost time.
> **The average is where information goes to die.**

### 📊 [pipeline-ibge](https://github.com/ThiagoVinicius2/pipeline-ibge)
**Airflow orchestration on an open-source stack**

`Apache Airflow` · `PostgreSQL` · `Python` · `Docker` · `SQL`

5,571 municipalities · ~50k records · annual backfill since 2015

- Idempotent DAG: UPSERT on dimensions, DELETE by year on the fact table, composite primary key
- `raw` → `marts` layers in PostgreSQL, fully reproducible environment with Docker Compose
- Retries to absorb rate limiting from IBGE's public APIs

> The most interesting problem wasn't technical: population estimates changed their baseline after the 2022 Census. Comparing 2021 with 2024 makes São Paulo "lose" 675k inhabitants, a change that never happened. I solved it in the model, with `PARTITION BY` over the methodological series.
> **A pipeline that confidently delivers the wrong number is worse than a broken one. The broken one warns you.**

### ⚽ [sql-esportes](https://github.com/ThiagoVinicius2/sql-esportes)
**Analytical database in PostgreSQL, from modeling to triggers**

`PostgreSQL` · `SQL` · `Docker` · `PL/pgSQL`

- 5 normalized tables with referential integrity through foreign keys
- 11 modules: DDL, joins, CTEs, window functions, views, indexes and EXPLAIN, transactions, functions and triggers
- A final query that builds the full league standings table in a single statement

---

## 💼 Current role

**Data & BI Analyst @ Basis Tecnologia da Informação** *(2026 – present)*

- Remodel source tables that arrive poorly structured into clean star schemas in the Qlik Sense load script, fixing grain, keys and duplicates before data reaches the dashboards
- Integrate **5 sources** into analytical models of up to **20 million rows**, with validation checks before publishing
- Automated data cleaning and validation with Python and SQL: a **4h/week routine now runs in 15 min**

Before that: **BI Analyst @ Quality Digital**, building analytical SQL models on **Google BigQuery**.

> Full history on [LinkedIn](https://www.linkedin.com/in/thiagovinicius1).

---

## 🎓 Education

- **Postgraduate Diploma in Data Analysis for Decision-Making** — PUC-PR (2024–2025)
- **B.Eng. in Production Engineering** — Universidade Positivo (2018–2023)
- **Technical Degree in Industrial Mechanics** — SENAI/PR (2013–2015)

Professional working English · Native Portuguese.

---

## 📫 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/thiagovinicius1)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:thiagoo_2662@outlook.com)

---

*If your company has operational data and nobody trusts the number, I'm probably your person.*
