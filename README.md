# Smart Retail Insights: Uncovering Sales Trends, Customer Behaviour & Profitability

## Project overview
An exploratory data analysis (EDA) project using the Sample Superstore dataset. The project studies retail sales, profit, product performance, customer segments, regional performance and discount patterns to develop evidence-based business observations.

## Objectives
- Inspect and clean retail transaction data.
- Explore sales and profit trends over time.
- Compare product categories and sub-categories.
- Understand customer segment and regional performance.
- Examine the association between discounts and profit.
- Communicate findings through visualizations and practical recommendations.

## Dataset
Download **Sample - Superstore.csv** from the Kaggle dataset:
https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

After downloading and extracting the dataset, place the CSV in this folder:

`data/Sample - Superstore.csv`

The dataset is a fictionalized educational sample, not proprietary real-company data. Keep the dataset's original source and attribution when sharing this project.

## Project structure
```text
Smart-Retail-Insights/
├── data/
│   └── (place Sample - Superstore.csv here)
├── notebooks/
│   └── Smart_Retail_Insights_EDA.ipynb
├── visualizations/
│   └── (charts are saved here when notebook cells run)
├── reports/
│   └── (add your final findings here)
├── README.md
├── requirements.txt
└── .gitignore
```

## Tools and libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Run locally (macOS / Windows / Linux)
> **Important:** Run the commands below in your **system Terminal** (macOS: `Cmd + Space` → `Terminal`, Windows: Command Prompt / PowerShell, Linux: Terminal) — **not** inside a Jupyter Notebook code cell.

1. Clone your repository or download this project.
2. Put the CSV dataset in the `data/` folder.
3. Open a terminal and move into the project folder:
   ```bash
   cd path/to/Smart-Retail-Insights
   ```
4. Create and activate a virtual environment:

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

   You should see `(.venv)` at the start of your terminal prompt once activated.

5. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

6. Start Jupyter:
   ```bash
   jupyter notebook
   ```
7. In the browser window that opens, navigate to `notebooks/`, open `Smart_Retail_Insights_EDA.ipynb`, and select **Kernel → Restart Kernel and Run All Cells**. *(You do not need to create a new blank notebook.)*
8. When finished, stop Jupyter by pressing `Ctrl + C` (twice if prompted) in the terminal, then exit the virtual environment with `deactivate`.

### Optional: Register `.venv` as a Jupyter kernel
If you ever launch Jupyter without activating `.venv` first, register it once while `(.venv)` is active:
```bash
python -m ipykernel install --user --name=smart-retail --display-name="Smart Retail (.venv)"
```
Then inside Jupyter, choose **Kernel → Change Kernel → Smart Retail (.venv)**.

### Optional: Run from Terminal without opening a browser
With `(.venv)` active:
```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/Smart_Retail_Insights_EDA.ipynb
```

### Troubleshooting
- **`NameError: name 'source' is not defined`:** This happens when `source .venv/bin/activate` is pasted into a Jupyter Notebook code cell instead of your terminal. Delete that cell, activate `.venv` in Terminal as shown in steps 3–4, and launch `jupyter notebook` from there.

## Analysis included
- Dataset inspection and missing-value checks
- Duplicate removal and data type conversion
- Feature engineering (month, year, shipping days and profit margin)
- KPI summary
- Monthly sales and profit trends
- Category and sub-category performance
- Customer segment and regional analysis
- Discount versus profit analysis
- Numeric correlation heatmap
- Automatically generated observations to support the final report

## Important
Do not claim a result until you have run the notebook and checked the actual output. Add your own short interpretation of the charts and findings before submitting the project. The notebook generates chart images in the `visualizations/` folder.

## Author
- **Name:** Shashanka Biswas
- **GitHub:** [Shashanka25](https://github.com/Shashanka25)
