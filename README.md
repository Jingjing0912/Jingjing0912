# Hi, I'm Jingjing Zhang

**Data & Business Intelligence Analyst | Ph.D. Information Science (Management Science & Engineering)**  
Burnaby, BC, Canada · [LinkedIn](https://www.linkedin.com/in/jingjing-zhang-data) · [Tableau Public](https://public.tableau.com/app/profile/jingjing.zhang6933) · [jingjizh@gmail.com](mailto:jingjizh@gmail.com)

I build automated ETL pipelines, reusable SQL data-quality controls, geospatial workflows, and interactive dashboards that turn messy multi-source datasets into reliable insights for decision-makers across British Columbia.

---

### Core Technical Stack

- **SQL & Data Quality:** Microsoft SQL Server (T-SQL: joins, CTEs, window functions, staging tables, reusable reconciliation & validation scripts), data dictionaries, relational modelling
- **BI Visualization & Spreadsheets:** Tableau (interactive KPI dashboards, LOD expressions, multi-region benchmarking, geospatial mapping), Advanced Excel (Power Query, Pivot Tables, XLOOKUP)
- **Python, GIS & Quantitative Analytics:** Python (`pandas`, `geopandas`, `matplotlib`, `scikit-learn`, `selenium`, REST APIs), BC Albers (`EPSG:3005`) geospatial mapping, multivariate & longitudinal cohort modelling, SPSS, HTML/CSS

---

### Featured British Columbia Analytics Repositories

| Repository | Tech Stack | Live Dashboard | Key Highlights |
| :--- | :--- | :--- | :--- |
| **[bc-ed-wait-times-sql-qa](https://github.com/Jingjing0912/bc-ed-wait-times-sql-qa)** | Python (`pandas`), MS SQL Server (T-SQL), Tableau | [Live Tableau Dashboard](https://public.tableau.com/app/profile/jingjing.zhang6933/viz/BCEmergencyDepartmentWaitTimesDashboard/BCEmergencyDepartmentWaitTimesAnalytics) | 5-year CIHI ED wait-time ETL (`FY 2021–2026`, 30 BC hospitals & 6 Health Authorities), 6 reusable T-SQL QA gates auditing 14 CIHI `Suppressed` rows, plus `CTE` / `LAG()` / `DENSE_RANK()` views surfacing 6 of BC's 8 longest-wait hospitals in Fraser Health |
| **[bc-diabetes-geospatial-analytics](https://github.com/Jingjing0912/bc-diabetes-geospatial-analytics)** | Python (`pandas`, `geopandas`, `matplotlib`), BC Albers (`EPSG:3005`), Tableau | [Live Tableau Dashboard](https://public.tableau.com/app/profile/jingjing.zhang6933/viz/BCDiabetesPrevalenceAcrossHealthServiceDeliveryAreas201516202425/BCDiabetesPrevalence) | 10-year BCCDC diabetes surveillance pipeline (`2015/16–2024/25`), hierarchical CHSA-to-16-HSDA boundary dissolve with automated 100% join assertions (`160` rows, `0` nulls), and 300-DPI BC Albers comparison choropleth highlighting a >2× regional gap (`13.20%` vs `6.50%`) |
