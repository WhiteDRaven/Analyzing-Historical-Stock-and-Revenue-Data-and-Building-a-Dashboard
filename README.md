# E-Commerce Growth Strategy: Data Analysis Portfolio
**Turning Transactional Logs into Actionable Business Insights**

## Project Overview
This project analyzes a dataset of +500,000 transactions from a UK-based online retailer. The goal was to move beyond simple reporting and use advanced data science techniques to solve specific business problems: high return rates, customer retention, and cross-selling opportunities.

The project is structured into two modular notebooks to simulate a production pipeline:
1.  **Data Processing (ETL):** Cleaning, formatting, and feature engineering.
2.  **Strategic Analysis:** EDA, RFM Segmentation, Market Basket Analysis, and Cohorts.

note: before run the notebooks please unzip OnlineRetail.zip in data folder
---

## Key Findings & Visualizations

### 1. Operational Diagnostics: The Cost of Returns
Before optimizing for growth, we analyzed the "leaks" in revenue.
* **Insight:** A specific subset of products ("Paper Craft", "Ceramic Jars") accounts for a disproportionate amount of returns.
* **Action:** Immediate quality control audit required for top 10 returned items.

### 2. Revenue Trends & Seasonality
* **Insight:** The business shows a strong upward trend with a massive dependency on the Q4 holiday season (November peak).

### 3. Customer Segmentation (RFM)
We moved away from "one-size-fits-all" marketing.
* **Insight:** The "Lost" segment is the largest, indicating a churn problem. However, a solid core of "Champions" drives the majority of revenue.
* **Action:** Shift budget from acquisition to retention campaigns for "At Risk" customers.

### 4. Market Basket Analysis (Cross-Selling)
* **Insight:** Discovered high-confidence rules (e.g., Pink Teacup → Green Teacup).
* **Action:** Implement automatic "Complete the Set" recommendations on product pages.

### 5. Cohort Analysis (Retention)
* **Insight:** While natural retention decays, we found a **"November Reactivation" anomaly**. Old cohorts return specifically for Christmas shopping.
* **Action:** Launch "Welcome Back" campaigns in October to capitalize on this natural behavior.

---

## Technical Approach

### Structure
* `cleaning_processing.ipynb`: Handles data cleaning, date parsing, and removing nulls.
* `analisys_visualizations.ipynb`: Imports the cleaning logic using the `%run` command and performs the statistical analysis.

### Tech Stack
* **Python 3.x**
* **Pandas:** Data manipulation and time-series handling.
* **Matplotlib & Seaborn:** Advanced visualizations.
* **Mlxtend:** Machine Learning library for the Apriori algorithm (Association Rules).

---

## How to Run
This project uses Jupyter's magic commands to link notebooks.
1.  Ensure the dataset `OnlineRetail.csv` is in the `data/` folder.
2.  Open `analisys_visualizations.ipynb`.
3.  Run the first cell containing `%run cleaning_processing.ipynb`. This will automatically execute the cleaning pipeline and load the data for analysis.
