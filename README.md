# Atharva Sathaye

Data analyst. I spent two and a half years at Accenture building Power BI and Excel reports that operations managers used to track service performance and decide where their teams needed support. I have an M.S. in Information Management from the University of Illinois Urbana-Champaign, and I currently run operations reporting as an Executive Intern at A Work of Faith Ministries.

I work mostly in SQL, Python, dbt and Power BI. Each project below starts from a business question and ends with an answer, including the cases where the answer was "keep the simple rule."

## Projects

| Project | Question | Result | Stack |
|---|---|---|---|
| [8 AM Dispatch Review](https://github.com/atharvasathaye/nyc-8am-dispatch-review) | With five investigations a week, which NYC zones should a dispatch team look at first? | On 251.6M ride-hail trips, a mix-adjusted ranking did not beat a simple rule on a locked 12-week holdout (0.91x), so the recommendation is to keep the simple rule. | Python, DuckDB, dbt, Streamlit |
| [E-Commerce Growth Analytics](https://github.com/atharvasathaye/ecom-growth-analytics) | Where does revenue drop out of the GA4 purchase funnel? | 2.63% session-to-purchase conversion; mobile checkout trails desktop by 11.4 points; repeat-purchase model ROC-AUC 0.784. | BigQuery, dbt, Python, Looker Studio |
| [Banking Benchmark](https://github.com/atharvasathaye/banking-benchmark) | How does Truist's complaint rate compare with five peer banks once you adjust for size? | 381,669 CFPB complaints since 2020; Truist has the second-highest rate per $100B of deposits. Data refreshes monthly. | JavaScript, CFPB API, GitHub Actions |
| [Warehouse Operations Analytics](https://github.com/atharvasathaye/warehouse-ops-analytics) | Do warehouse, ERP and transport feeds agree before a KPI gets published? | Reconciliation flags orphaned records, quantity mismatches and out-of-order timestamps before the Power BI model refreshes. | Python, pandas, FastAPI, Power BI |
| [Supply Chain Pressure and Inflation](https://github.com/atharvasathaye/Supply-chain) | Does the NY Fed supply chain index lead US CPI inflation? | Correlation peaks at r = 0.62 with a 10-month lag; Granger tests are significant at lags 1 to 12. | Python, statsmodels, Streamlit, Power BI |
| [Formula 1 Winner Model](https://github.com/atharvasathaye/formula-1) | Can pre-race information pick the winner better than the pole sitter? | Not yet: over 42 races the model's favourite won 64% of the time, the same as pole. | Python, FastF1, scikit-learn |

[Portfolio](https://atharvasathaye.github.io) · [LinkedIn](https://www.linkedin.com/in/atharva-sathaye)
