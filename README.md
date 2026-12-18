# Smart Retail Insights: Sales Trends, Customer Behavior & Profitability

An end-to-end exploratory data analysis (EDA) project using the Sample Superstore retail transaction dataset (`2014-01-03` to `2024-12-30`). The analysis examines revenue and profit trends, product and regional performance, customer segments, and the relationship between discounting and profitability.

---

## Business Questions
1. How do monthly sales and profit evolve over time?
2. Which product categories and sub-categories drive sales, profit, and losses?
3. How do customer segments and geographic regions compare on revenue and margin?
4. How are discount levels associated with transaction profit and profit margin?
5. What practical actions should be investigated to improve overall profitability?

---

## Executive KPI Summary

Computed from the cleaned dataset (`9,993` transaction line items after deduplication; figures reported in the dataset's raw numeric units):

| Metric | Value |
| --- | ---: |
| Total Sales | 2,296,919.49 |
| Total Profit | 286,409.08 |
| Overall Profit Margin | 12.47% |
| Unique Orders | 5,009 |
| Units Sold | 37,871 |

---

## Key Findings

- **Category profitability gap:** **Technology** leads both sales (`836,154.03`) and profit (`145,454.95`, `17.40%` margin), followed by **Office Supplies** (`719,047.03` sales, `122,490.80` profit, `17.04%` margin). **Furniture** ranks second in sales (`741,718.42`) but generates only `18,463.33` in profit (`2.49%` margin).
- **Loss-making sub-categories:** Three sub-categories post net losses overall — **Tables** (`-17,725.48` on `206,965.53` sales), **Bookcases** (`-3,472.56`), and **Supplies** (`-1,189.10`). **Fasteners** (`949.52`) and **Machines** (`3,384.76`) are the next lowest.
- **Customer segments:** **Consumer** generates the highest sales (`1,161,401.34`, `11.55%` margin), **Corporate** delivers `706,146.37` (`13.03%` margin), and **Home Office** records the highest margin (`14.05%` on `429,371.78` sales).
- **Regional performance:** **West** leads total profit (`108,418.45`, `14.94%` margin), ahead of **East** (`91,534.84`, `13.49%`), **South** (`46,749.43`, `11.93%`), and **Central** (`39,706.36`, `7.92%` margin — despite higher sales than South).
- **Discounting association:** Nondiscounted line items (`0.00` discount, `4,798` rows / `2,644` unique orders) earn `320,987.60` profit (`29.51%` margin). At `0.20`, margin drops to `11.82%`; from `0.30` (`-10.06%`) through `0.80` (`-180.03%`), every discount tier is net negative. Overall correlation is **`-0.219`** between `discount` and `profit`, and **`-0.86`** between `discount` and `profit_margin` (`sales` vs `profit`: `0.48`). *Correlation does not establish causation.*

---

## Visual Highlights

### Monthly Sales & Profit Trends
![Monthly Sales Trend](visualizations/monthly_sales_trend.png)
![Monthly Profit Trend](visualizations/monthly_profit_trend.png)

### Profit by Sub-Category
![Profit by Sub-Category](visualizations/profit_by_subcategory.png)

### Discount vs Profit
![Discount vs Profit](visualizations/discount_vs_profit.png)

<details>
<summary>View remaining 4 charts (category, segment, region, correlation heatmap)</summary>

<br>

![Total Sales by Product Category](visualizations/sales_by_category.png)
![Sales by Customer Segment](visualizations/sales_by_segment.png)
![Profit by Region](visualizations/profit_by_region.png)
![Correlation Heatmap](visualizations/correlation_heatmap.png)

</details>

---

## Data Cleaning & Feature Engineering

Implemented in [notebooks/Smart_Retail_Insights_EDA.ipynb](notebooks/Smart_Retail_Insights_EDA.ipynb):

- Loaded `data/Sample - Superstore.csv` with `encoding="latin1"` (required due to non-UTF-8 byte `0xa0`).
- Standardized column names to `snake_case`, parsed `order_date` and `ship_date` as datetimes, coerced numeric columns, trimmed whitespace on categorical strings, and cast `postal_code` to nullable `Int64`.
- Removed **`1` duplicate transaction** ignoring `row_id` (`9,994 × 21` → `9,993 × 26`), with `0` rows dropped for missing core fields and `0` missing values remaining.
- Verified data-quality checks: `0` negative `shipping_days`, `0` non-positive `quantity`, and `0` out-of-range `discount` values (`< 0` or `> 1`).
- Engineered `shipping_days`, `order_year`, `order_month`, `order_month_name`, and row-level `profit_margin`.
- Reported both `unique_orders` and `line_items` in the discount summary and excluded identifier/calendar fields (`row_id`, `postal_code`, `order_year`) from the correlation heatmap.

---

## Dataset & Attribution

- **Source:** [Sample - Superstore (Kaggle — vivek468/superstore-dataset-final)](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- **File included:** `data/Sample - Superstore.csv` (`9,994` rows × `21` columns, covering `2014-01-03` to `2017-12-30`).
- **Note:** This is a fictionalized educational sample dataset, not proprietary real-company data. Original Kaggle source attribution is preserved above.

---

## Project Structure

```text
Smart-Retail-Insights/
├── data/
│   ├── README.txt
│   └── Sample - Superstore.csv
├── notebooks/
│   └── Smart_Retail_Insights_EDA.ipynb
├── reports/
│   └── FINAL_FINDINGS_TEMPLATE.md
├── visualizations/
│   ├── .gitkeep
│   ├── correlation_heatmap.png
│   ├── discount_vs_profit.png
│   ├── monthly_profit_trend.png
│   ├── monthly_sales_trend.png
│   ├── profit_by_region.png
│   ├── profit_by_subcategory.png
│   ├── sales_by_category.png
│   └── sales_by_segment.png
├── .gitignore
├── README.md
└── requirements.txt
```

---

## Tech Stack

- **Language:** Python 3 (verified on Python `3.14.7`)
- **Analysis:** Pandas (`>=2.0`), NumPy (`>=1.24`)
- **Visualization:** Matplotlib (`>=3.7`), Seaborn (`>=0.12`)
- **Environment:** Jupyter (`>=1.0`), Notebook (`>=7.0`)

---

## Run Locally

> **Important:** Run these commands in your **system Terminal** (macOS: `Cmd + Space` → `Terminal`, Windows: Command Prompt / PowerShell, Linux: Terminal) — **not** inside a Jupyter Notebook code cell.

1. **Clone the repository and enter the folder:**
   ```bash
   git clone https://github.com/Shashanka25/Smart-Retail-Insights.git
   cd Smart-Retail-Insights
   ```

2. **Create and activate a virtual environment:**

   macOS / Linux:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

   Windows:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```

   Confirm `(.venv)` appears at the start of your terminal prompt.

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

5. In the browser, open `notebooks/Smart_Retail_Insights_EDA.ipynb` and select **Kernel → Restart Kernel and Run All Cells**.

6. When finished, press `Ctrl + C` (twice if prompted) in the terminal to stop Jupyter, then run `deactivate`.

### Optional: Register `.venv` as a Jupyter Kernel
```bash
python -m ipykernel install --user --name=smart-retail --display-name="Smart Retail (.venv)"
```
Then select **Kernel → Change Kernel → Smart Retail (.venv)** inside Jupyter.

### Optional: Headless CLI Execution
With `(.venv)` active:
```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/Smart_Retail_Insights_EDA.ipynb
```

### Troubleshooting
- **`NameError: name 'source' is not defined`:** Occurs when `source .venv/bin/activate` is executed inside a Jupyter code cell instead of the system terminal. Remove that cell, activate `.venv` in Terminal (step 2), and launch `jupyter notebook` from there.

---

## Limitations & Next Steps

- **Synthetic educational dataset:** Findings reflect the Sample Superstore teaching dataset and should not be generalized to real retailers or current market conditions.
- **Association, not causation:** Negative correlations between discount and profit/margin do not alone prove that discounts caused losses without SKU-level cost, competitor pricing, and demand-elasticity data.
- **Next steps:** Complete a written executive summary in [reports/FINAL_FINDINGS_TEMPLATE.md](reports/FINAL_FINDINGS_TEMPLATE.md) (and Sections 12–13 of the notebook), break down discount tiers by `sub_category` and `region`, and evaluate return/shipping cost drivers if corresponding data becomes available.

---

## Author

- **Name:** Shashanka Biswas
- **GitHub:** [Shashanka25](https://github.com/Shashanka25)
