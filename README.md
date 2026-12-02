# U.S. Natural Resources Revenue Analysis

An end-to-end data analytics project using SQL Server, Power BI and Python to examine historical natural resource revenue, identify major revenue drivers, build baseline predictive models and support data-informed planning.

## 1. Project overview

This project examines U.S. natural resources revenue from 2003 to 2023 across commodities, states, land categories and revenue types. It combines database analysis, interactive reporting and machine learning to provide a structured view of historical performance and revenue concentration risks.

## 2. Business objectives

- Measure total revenue, annual revenue trends and year-over-year changes.
- Identify leading revenue-generating commodities, states and revenue types.
- Compare onshore and offshore revenue and examine renewable energy revenue trends.
- Identify the categories contributing to major revenue fluctuations.
- Classify individual records into high- and low-revenue categories and estimate a baseline annual revenue trend.
- Develop practical recommendations for revenue monitoring, diversification and budget planning.

## 3. Dataset

| Attribute | Description |
| --- | --- |
| Dataset | Calendar year natural resources revenue |
| Period | 2003–2023 |
| Records | 48,413 |
| Columns | 12 |
| Currency | U.S. dollars (USD) |
| Scope | Revenue associated with federal lands and waters and Native American lands; not total U.S. natural resource industry sales |

Key fields include Calendar Year, Land Class, Land Category, State, County, FIPS Code, Offshore Region, Revenue Type, Mineral Lease Type, Commodity, Product and Revenue.

Missing geographic values were treated separately to avoid incorrect state-level revenue attribution. Geographic analysis considers land categories and the availability of location information.

## 4. Tools and technologies

| Tool | Purpose |
| --- | --- |
| Microsoft SQL Server / SSMS | Data storage, cleaning, validation and exploratory SQL queries |
| Microsoft Excel | Initial data inspection and supporting documentation |
| Power BI | KPI reporting, interactive dashboards and visual analysis |
| Python (Pandas, NumPy) | Data preparation and analytical calculations |
| Scikit-learn | Logistic Regression, Linear Regression and model evaluation |
| Jupyter Notebook / Anaconda | Code execution, documentation and saved analytical outputs |
| SQLAlchemy / PyODBC | SQL Server connectivity from Python |
| GitHub / Google Drive | Project documentation, version sharing and submission |

## 5. Analytical methodology

### Data preparation

- Inspect dataset dimensions, data types, missing values and duplicate records.
- Standardize column names and convert revenue to a numeric data type.
- Label missing state values as `Not Applicable` for analysis.
- Exclude records with invalid revenue or missing calendar year from the analytical dataset.
- Retain negative revenue adjustments and review their effect on net revenue rather than automatically deleting them.

### Descriptive analysis — What happened?

Calculate total revenue, average annual revenue, record counts, state and commodity counts, annual trends, leading commodities and states, land category shares and revenue type contributions.

### Diagnostic analysis — What contributed to the changes?

Calculate year-over-year revenue changes and break down major fluctuations by commodity, revenue type and land category. Review data quality issues that may affect interpretation. These comparisons identify contributors to changes, not proven external economic causes.

### Predictive analysis — What is likely to happen?

| Model | Logistic Regression | Linear Regression |
| --- | --- | --- |
| Objective | Classify an individual revenue record | Estimate annual aggregate revenue trend |
| Target | High revenue (≥ $100,000) or low revenue (< $100,000) | Annual revenue in billions of USD |
| Features | Calendar year, land class, land category, revenue type, commodity and state | Calendar year |
| Approach | One-hot encoding, numeric scaling, balanced class weights and stratified 80/20 train-test split | Fit a linear trend to historical annual totals |
| Evaluation | Accuracy, precision, recall, F1 score and ROC AUC | In-sample R² |
| Output | Estimated high-revenue probability and classification | Three-year baseline forecast following 2023 |

The classification model uses the 15 most frequent commodities and states, grouping remaining categories as `Other`. The $100,000 threshold is a project-defined classification rule. The random test split evaluates classification on held-out historical records, not future-year performance. The linear forecast is exploratory and is not a validated financial forecast. Model evaluation results are documented in the executed notebook.

### Prescriptive analysis — What actions should be considered?

Assess commodity and geographic concentration, distinguish recurring royalties from irregular bonus payments, and construct low, base and high budget scenarios using historical minimum, median and maximum annual revenue. These scenarios are planning references, not future predictions.

## 6. Key findings

The following figures are calculated from the project CSV and rounded for readability.

| Metric | Result |
| --- | ---: |
| Total historical revenue | $249.99 billion |
| 2022 revenue | $23.91 billion |
| 2023 revenue | $17.29 billion |
| 2023 year-over-year change | -27.69% |
| Oil revenue | $124.45 billion |
| Gas revenue | $54.88 billion |
| Offshore revenue | $141.42 billion |
| Onshore revenue | $108.45 billion |
| Royalties | $204.43 billion |
| Wind revenue | $5.75 billion |

Oil accounts for approximately half of total revenue, indicating significant commodity concentration. Royalties are the largest revenue type. New Mexico and Wyoming are the leading states among records with a named state. Offshore revenue exceeds onshore revenue over the study period; a small additional category is not tied to a lease.

## 7. Business recommendations

- Monitor oil and gas revenue concentration and evaluate opportunities to diversify revenue sources.
- Track renewable energy revenue separately to assess its contribution and growth over time.
- Monitor leading states while keeping revenue without state attribution separate from state rankings.
- Plan recurring royalties and irregular bonus receipts separately.
- Use historical revenue ranges for budget planning and monitor year-over-year changes regularly.
- Strengthen data quality checks and validate geographic classifications before regional reporting.

## 8. Project structure

```text
YourEmailID/
├── Data_and_Data_Dictionary/
│   ├── Dataset
│   ├── Data Dictionary
│   └── ER Diagram
├── SQL_Codes/
│   └── SQL cleaning and analysis scripts
├── PowerBI_Dashboards_Links/
│   ├── Power BI dashboard (.pbix)
│   └── Dashboard link
├── Python_Codes_App/
│   ├── Natural_Resources_Analysis.ipynb
│   ├── Natural_Resources_Analysis.html
│   └── requirements.txt
├── Presentation/
│   └── Final project presentation
└── README.md
```

The repository is organized into dedicated folders for datasets, SQL scripts, Power BI dashboards, Python analysis, predictive models, and the final presentation.

## 9. How to run the project

### Python notebook

1. Install Anaconda or use an existing Python environment with Jupyter Notebook.
2. Install the required Python libraries: `pandas`, `numpy`, `scikit-learn`, `notebook`, `sqlalchemy` and `pyodbc`.
3. For SQL Server access, install a compatible Microsoft ODBC Driver for SQL Server and configure the notebook with your own server, database, table and authentication settings.
4. Open `Natural_Resources_Analysis.ipynb` and run the cells in order.
5. Save the notebook with outputs. The HTML export can be opened in a browser without running Python or connecting to SQL Server.

## 10. Project access links

| Deliverable | Access |
| --- | --- |
| Power BI dashboard | Add published dashboard URL |
| GitHub repository | Add repository URL |
| Google Drive project folder | Add shared folder URL |

## 11. Conclusion

This project demonstrates an integrated approach to data analytics, from data preparation and SQL exploration to dashboard reporting, predictive modelling and business recommendations. The results highlight the importance of commodity concentration, revenue volatility and reliable data quality in supporting informed revenue planning. The predictive models provide a baseline for further analysis rather than a guarantee of future revenue performance.
