# Thiago Vinicius

**Analytics Engineer | Analista de Dados & BI**
📍 Curitiba – PR, Brasil

Construo a camada de dados que sustenta a decisão: modelo o warehouse, orquestro o pipeline, testo a qualidade e entrego o número que vira ação.

---

## 🎯 Sobre

Antes de dados, passei **10 anos em multinacionais industriais** — Volkswagen, Bosch, Leão/Coca-Cola, KYB, Sumitomo. Venho da Engenharia de Produção, com DMAIC e Lean Six Sigma.

Já estive do outro lado do dashboard: era eu quem dependia do número para decidir e pagava a conta quando ele estava errado.

Meu foco não é gerar relatório. É garantir que o dado tenha o direito de virar decisão.

---

## 🛠️ Stack

**Engenharia analítica**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white)
![Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

`Modelagem dimensional` · `star schema` · `granularidade` · `raw → staging → marts` · `SQL avançado (CTEs, window functions)` · `idempotência` · `testes automatizados`

**Data Warehouse & Cloud**

![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)

**BI & Visualização**

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Qlik](https://img.shields.io/badge/Qlik_Sense-009848?style=for-the-badge&logo=qlik&logoColor=white)
![Looker](https://img.shields.io/badge/Looker_Studio-4285F4?style=for-the-badge&logo=looker&logoColor=white)

**Metodologias**

`Lean Six Sigma` · `DMAIC` · `Scrum` · `Kanban` · `Data Quality` · `Governança de Dados`

---

## 🚀 Projetos

### 🏭 [oee-analytics-engineering](https://github.com/ThiagoVinicius2/oee-analytics-engineering)
**Pipeline de ponta a ponta de uma fábrica — do dado bruto ao dashboard**

`Python` · `DuckDB` · `dbt` · `Qlik Sense` · `SQL`

18 meses de operação · 12 máquinas · ~84 mil eventos de parada

- ELT completo: geração de dados de um MES simulado → carga no DuckDB → transformação com dbt
- Modelagem dimensional em star schema: **2 tabelas-fato e 6 dimensões**
- **24 testes automatizados** de qualidade (chaves, integridade referencial, domínios)
- Dashboard em Qlik Sense: KPIs de OEE, Pareto de paradas, tendência mensal

> A entrega não foi o dashboard. Foi descobrir que o OEE de 70,7% escondia um gargalo único — Pintura, 57,3% — e que 3 causas concentravam a maior parte das paradas.
> **Média é o lugar onde a informação vai morrer.**

### 📊 [pipeline-ibge](https://github.com/ThiagoVinicius2/pipeline-ibge)
**Orquestração com Airflow em stack open source**

`Apache Airflow` · `PostgreSQL` · `Python` · `Docker` · `SQL`

5.571 municípios · ~50 mil registros · backfill anual desde 2015

- DAG idempotente: UPSERT nas dimensões, DELETE por ano no fato, chave primária composta
- Camadas `raw` → `marts` em PostgreSQL, ambiente 100% reproduzível via Docker Compose
- Retries para absorver rate limiting das APIs públicas do IBGE

> O problema mais interessante não era técnico: as estimativas mudaram de base após o Censo de 2022. Comparar 2021 com 2024 faz São Paulo "perder" 675 mil habitantes — variação que nunca existiu. Resolvi na modelagem, com `PARTITION BY` sobre a série metodológica.
> **Pipeline que entrega número errado com confiança é pior que pipeline quebrado. O quebrado avisa.**

### ⚽ [sql-esportes](https://github.com/ThiagoVinicius2/sql-esportes)
**Base analítica em PostgreSQL — da modelagem aos triggers**

`PostgreSQL` · `SQL` · `Docker` · `PL/pgSQL`

- 5 tabelas normalizadas com integridade referencial por FK
- 11 módulos: DDL, joins, CTEs, window functions, views, índices e EXPLAIN, transações, funções e triggers
- Consulta final que gera a tabela de classificação completa em uma única query

---

## 💼 Experiência atual

**Analista de Dados & BI @ Basis Tecnologia da Informação** *(2026 – Atual)*

- Transformações SQL modulares em camadas (staging → intermediate → marts) integrando **5 fontes distintas**, com modelagem dimensional, testes de qualidade e documentação técnica
- Datasets analíticos de até **20 milhões de linhas**, com foco em performance e confiabilidade na camada de consumo
- Automação de tratamentos e validações com Python e SQL: rotina de **4h/semana passou a rodar em 15min**

> Histórico completo no [LinkedIn](https://www.linkedin.com/in/thiagovinicius1).

---

## 🎓 Formação

- **Pós-graduação em Análise de Dados para Tomada de Decisão** — PUC-PR (2024–2025)
- **Engenharia de Produção** — Universidade Positivo (2018–2023)
- **Técnico em Mecânica Industrial** — SENAI/PR (2013–2015)

Inglês avançado para ambientes corporativos globais.

---

## 📫 Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/thiagovinicius1)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:thiagoo_2662@outlook.com)

---

*Se sua empresa tem dado de operação e ninguém confia no número, provavelmente é comigo mesmo.*
