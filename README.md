# Hi, I'm Jingjing Zhang

**Data & Business Intelligence Analyst | Ph.D. Information Science (Management Science & Engineering)**  
Burnaby, BC, Canada · [LinkedIn](https://www.linkedin.com/in/jingjing-zhang-data) · [Tableau Public](https://public.tableau.com/app/profile/jingjing.zhang6933) · [jingjizh@gmail.com](mailto:jingjizh@gmail.com)

I build reproducible ETL pipelines, reusable SQL data-quality controls, geospatial & climate-risk workflows, time-series forecasting models, and interactive dashboards that turn messy multi-source datasets into reliable insights for decision-makers across British Columbia.

---

### Core Technical Stack

- **SQL & Data Quality:** Microsoft SQL Server (T-SQL: joins, CTEs, window functions, staging tables, reusable reconciliation & validation scripts), Star Schema modelling, data dictionaries
- **BI Visualization & Spreadsheets:** Tableau (interactive KPI dashboards, LOD expressions, multi-region benchmarking, geospatial mapping), Plotly interactive HTML explorers, Advanced Excel (Power Query, Pivot Tables, XLOOKUP, reconciliation & scenario workbooks)
- **Python, GIS & Quantitative Analytics:** Python (`pandas`, `geopandas`, `scipy`, `matplotlib`, `plotly`, `scikit-learn`, `selenium`, REST & OGC APIs), spatial statistics (Global/Local Moran's I, Getis-Ord Gi*), time-series forecasting & out-of-sample backtesting (`MAPE/RMSE`), BC Albers (`EPSG:3005`) geospatial mapping, multivariate & longitudinal cohort modelling, SPSS, HTML/CSS

---

### Featured British Columbia Analytics Repositories

| Repository | Tech Stack | Live Dashboard / Artifact | Key Highlights |
| :--- | :--- | :--- | :--- |
| **[bc-climate-heat-vulnerability-index](https://github.com/Jingjing0912/bc-climate-heat-vulnerability-index)** | Python (`pandas`, `geopandas`, `scipy`, `matplotlib`, `plotly`), BC Albers (`EPSG:3005`) | [Live Interactive Map](https://jingjing0912.github.io/bc-climate-heat-vulnerability-index/outputs/bc_heat_vulnerability_explorer.html) | 3-pillar IPCC AR6 heat vulnerability index across all 16 BC HSDAs integrating ECCC/PCIC CanDCS-U6 CMIP6 (`27,145` BC grid cells, `SSP2-4.5` & `SSP5-8.5` `p10–p90`), observed 2021 Heat Dome peaks (`218` stations), StatCan 2021 Census & BCCDC diabetes; Global Moran's `I = 0.44` (`p = 0.002`), Getis-Ord Gi* hotspots & 1,000-draw Monte Carlo weight sensitivity |
| **[bc-electricity-demand-forecasting-bi](https://github.com/Jingjing0912/bc-electricity-demand-forecasting-bi)** | Python, MS SQL Server (T-SQL), Excel, Power BI (DAX ready) | [Code & Forecast Model](https://github.com/Jingjing0912/bc-electricity-demand-forecasting-bi) | 129-month Statistics Canada BC electricity pipeline (`2016-01..2026-09`), 3-way reconciliation QA catching real StatCan `2019-02` (`-70,931 MWh`) & `2026-08` variances, drought-to-2026 trade-shift analysis, and leak-free 4-model 12-month forecast backtest (`2.21%` MAPE) |
| **[bc-ed-wait-times-sql-qa](https://github.com/Jingjing0912/bc-ed-wait-times-sql-qa)** | Python (`pandas`), MS SQL Server (T-SQL), Tableau | [Live Tableau Dashboard](https://public.tableau.com/app/profile/jingjing.zhang6933/viz/BCEmergencyDepartmentWaitTimesDashboard/BCEmergencyDepartmentWaitTimesAnalytics) | 5-year CIHI ED wait-time ETL (`FY 2021–2026`, 30 BC hospitals & 6 Health Authorities), 6 reusable T-SQL QA gates auditing 14 CIHI `Suppressed` rows, plus `CTE` / `LAG()` / `DENSE_RANK()` views surfacing 6 of BC's 8 longest-wait hospitals in Fraser Health |
| **[bc-diabetes-geospatial-analytics](https://github.com/Jingjing0912/bc-diabetes-geospatial-analytics)** | Python (`pandas`, `geopandas`, `matplotlib`), BC Albers (`EPSG:3005`), Tableau | [Live Tableau Dashboard](https://public.tableau.com/app/profile/jingjing.zhang6933/viz/BCDiabetesPrevalenceAcrossHealthServiceDeliveryAreas201516202425/BCDiabetesPrevalence) | 10-year BCCDC diabetes surveillance pipeline (`2015/16–2024/25`), hierarchical CHSA-to-16-HSDA boundary dissolve with automated 100% join assertions (`160` rows, `0` nulls), and 300-DPI BC Albers comparison choropleth highlighting a >2× regional gap (`13.20%` vs `6.50%`) |
