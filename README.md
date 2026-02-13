
# Gift Era Retail Analytics: Business Intelligence Dashboard (Power BI)
## Overview
Comprehensive business analytics project analyzing 1,067,371 transactions from a UK-based online gift retailer (December 2009 – December 2011), identifying £7.3 million in revenue opportunities and cost savings across 5 critical business areas. This project demonstrates end-to-end analytics—from data cleaning through deep exploratory analysis to executive-ready recommendations with actionable timelines.

## Business Context
The retailer specializes in unique all-occasion gift products serving both retail and wholesale customers across 43 countries. Key metrics: £19.3M total revenue, 5,942 registered customers + 243,007 guest purchases, 4,747 unique SKUs.

## Dashboard Structure (7 Pages)
### 1. Executive Summary
Strategic overview presenting total revenue opportunity (£7.41M) broken into 5 solved pain points with immediate action items and revenue impact.

Abandoned Aisle (bundling opportunity): £0.87M

Ghost Customer (churn prevention): £2.14M

Dead Stock (liquidation + inventory optimization): £0.03M

Returns (stop problem products): £1.53M

International (market expansion): £2.84M

### 2. Executive Overview
High-level KPIs and trends including total revenue (£19.96M), AOV (£372.17), total customers (6K), and return rate (215.02%).

Revenue by product, customer segment (Champions generate £11.8M), country, and transaction type

Monthly/yearly revenue trends (2009–2011) showing peak December performance

### 3. Abandoned Aisle (Bundling Strategy)
AOV analysis identifying cross-sell opportunities with 136 proven product combinations and bundle success rates.

Single-item vs multi-item order analysis (74.52% multi-item, 25.48% single)
​

Suggested product bundles with success rate % and lift metrics (e.g., Pink Regency Teacup + Green variant: 80% success, 47.25 lift)

Average basket size trends by quarter
​

### 4. Customer Intelligence (RFM Segmentation)
Customer lifecycle analysis using Recency, Frequency, Monetary (RFM) model segmenting 5,942 customers into 9 actionable groups.

Segment distribution: Champions (22.1%, £11.8M revenue), At Risk High Value (2,207 customers, £1.86M at risk), Loyal Customers (689), etc.

Customer-level detail table showing monetary value, recency, and segment assignment

Behavioral scatterplot (frequency vs recency vs monetary) for visual segmentation

### 5. Inventory Management
Product performance categorization identifying fast movers (917 SKUs, 38.32% Q4 revenue, £344.56K top product revenue) vs dead stock (475 SKUs, £30.33K value).

Monthly/yearly revenue trends with performance category breakdown (2009–2011)
​

Fast movers table with units sold and sales velocity (e.g., "World War 2 Gliders" 110,138 units, 149.24 velocity)

Stock code count and revenue by performance category (Fast Mover £13.55M, Dead Stock £30.33K)
​

### 6. Geographic Analysis
Country-level performance and market expansion opportunities across 43 markets.

UK dominates with £16.15M revenue (36,151 orders), followed by EIRE £0.6M and Netherlands £0.5M

International revenue: £2.74M (14.49%) with average basket size and AOV by country

Revenue by product description showing regional preferences (e.g., Regency Cakestand £0.34M)
​

Country performance table with orders, revenue, average order value, and basket size metrics
​

### 7. Returns Analysis
Product and customer return patterns identifying serial returners and problematic products.

Overall return rate 215.02%, revenue lost £1.53M, 950 return transactions

Products with 100% return rate (e.g., "Happy Anniversary Candle Letters" 96.84%, "Flag Of St George Car Flag" 95.43%)

Problem customers table (serial returners) with customer ID, returns count, orders, and return rate %

Monthly return count trend (January–December) showing seasonal patterns
​

## Problem-Solving Approach
The analysis identified and solved 5 critical pain points through data-driven insights:
​

Abandoned Aisle: Analyzed basket composition, identified 92.1% already buy multiple items, created 136 product bundle recommendations with proven success rates (Poppy's Playhouse: 84%).
​

Ghost Customer: Applied RFM segmentation revealing 40% of customers at churn risk (2,335), identified 146 high-value customers about to leave (£474K at risk), created retention strategy protecting £15.4M revenue.
​

Dead Stock: Categorized 4,747 SKUs by sales velocity; found 27% (1,290 items) are dead weight; recommended liquidation freeing £496K; created "Never Run Out" list for 917 fast movers generating 68% of revenue.
​

International Confusion: Discovered international customers spend 83% more (£863 vs £472 AOV); identified country-specific product preferences (France: Rabbit Night Light; Germany: Snack boxes; Netherlands: bulk wholesale £24K per customer).
​

Canceled Order Headache: Found 3.62% return rate (below industry 8-10%); identified 20 products with 100% return rate (never sold, only returned); flagged 886 serial returners (possible fraud); recommended supplier quality review.
​

## Data Processing & Methodology
Data source: Online Retail II - UCI Machine Learning Repository | License: CC BY 4.0

Citation: Chen, D. (2012). Online Retail II [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CG6D

Period: December 1, 2009 – December 9, 2011 (1,067,371 transactions)
​

Note: This is a portfolio project using publicly available data; business context and company name ("Gift Era") are illustrative.

## Data cleaning & preparation (Python):

Handled 4,382 missing product descriptions through automated backfilling
​

Corrected 705 price errors (data entry typos)
​

Properly categorized 22,951 return transactions (InvoiceNo starting with 'C')
​

Separated 2,980 staff notes into dedicated field
​

Created calculated fields for RFM segmentation, product performance categories, return rates
​

## Analysis techniques:

Exploratory data analysis (EDA) identifying trends, outliers, and patterns

RFM (Recency, Frequency, Monetary) customer segmentation with 9-segment model
​

Market basket analysis for cross-sell/bundle recommendations
​

Time-series analysis for seasonal inventory planning
​

Geographic market performance benchmarking
​

Visualization & reporting (Power BI):

DAX measures for dynamic KPIs, return rate calculations, segment assignments

Interactive filters by time period, transaction type, country, customer category

7-page executive-ready dashboard with drill-down capabilities

## Tools & Technologies
Python (Pandas, NumPy) – data cleaning, EDA, feature engineering

Microsoft Excel – intermediate transformations, validation

Power BI (Power Query, DAX) – dashboard design, measures, interactive visuals

## Business Impact Demonstrated
This portfolio project showcases ability to deliver:
​

Quantified insights: Every recommendation tied to specific revenue/cost impact (£7.3M total)
​

Actionable strategy: Prioritized action plan with owners, timelines, and success metrics
​

Executive communication: Complex analysis distilled into clear business language with urgency indicators
​

Data storytelling: 7 interconnected dashboard pages supporting a cohesive narrative

End-to-end ownership: Data quality → analysis → visualization → strategic recommendations
​

## Key Deliverables
Interactive Power BI dashboard (.pbix file) with 7 analytical pages

Executive Summary Report (comprehensive strategy document)
​

Cleaned dataset ready for monthly refresh
​

Action Items Master Spreadsheet with implementation roadmap

## Screenshot
Example: ![Dashboard Preview](https://github.com/black5kitten/UKGiftshop/blob/main/ukgiftshop.png)​

### Author
Akancha Kesarwani
Power BI Developer | Data Analyst | Software Developer
