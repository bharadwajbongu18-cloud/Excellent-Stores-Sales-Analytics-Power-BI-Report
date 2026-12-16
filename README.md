# Excellent-Stores-Sales-Analytics-Power-BI-Report
A comprehensive, 6-page interactive Power BI dashboard analyzing retail sales, profitability, moving averages, year-over-year performance, top product/customer concentration, and target tracking across 2019–2022.
📊 Report Architecture & Pages

Cover Page (Sales Analytics Report): Executive overview, report navigation, and key analytical highlights.

Total Sales and Profit %: Category-level sales vs. profit margin analysis (Line & Clustered Column chart), overall profit breakdown, and geographical profit distribution across US states.

Average Sales (KPI 1 — Moving Average): Daily average sales trend (Average_Sales), 7-day rolling average (Moving_AVG_Sales), ship mode profit distribution (Donut chart with center KPI), and sub-category profit margins.

All Sales Parameter (KPI 2 — YoY Comparison): Executive KPI cards (Net_Sales, Total_Cost, Net_Profit_%), Year/Category/Region slicers, monthly Current vs. Last Year sales comparison (Last_Yr_Sales), and regional/category sales breakdowns.

Top N Sales and Share (KPI 3 — Concentration Analysis): Top 3 product and customer revenue share cards, synced slicers, and dynamic Top 5, Top 8, Top 10, and Top 12 product rankings powered by Power BI Bookmarks.

Current Sales vs Target (KPI 4 — What-If Analysis): Interactive Target % parameter slider (0%–50%), Gauge visual comparing actual sales against target benchmarks, and a monthly performance table.

🗂️ Data Model (Star Schema)

Fact Table: sales_2019 (8,965 cleaned transaction rows combined from 2019–2022 sales records with returned orders excluded).

Dimension Tables:

DateTable — Calculated DAX calendar table marked as Date Table, sorted chronologically via Month Number.

Product Data — Product ID, Category, Sub-Category, Product.

Customer Data — Customer ID, Customer Name.

Region Data — Postal Code, City, State, Region, Country.

People — Region, Person, Target.

Relationships: 5 active one-to-many (1:*) relationships connecting dimension tables to the central fact table.

🛠️ Repository Structure

├── Excellent_Stores_Sales_Analytics.pbix   # Main Power BI Desktop report file
├── README.md                               # Project overview and setup guide
├── DAX_Measures.md                         # Complete reference of DAX measures & calendar logic
├── .gitignore                              # Ignores temporary Power BI cache and local backup files
└── data/                                   # (Optional) Source Excel datasets
