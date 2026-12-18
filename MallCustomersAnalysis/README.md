# Mall Customer Analysis

A Python data analysis project exploring customer demographics, annual income, and spending behaviour using the **Mall Customers** dataset.

The project is implemented in a Jupyter Notebook and focuses on data inspection, quality auditing, exploratory data analysis, visualization, pandas operations, and customer segmentation using rule-based filters.

## Notebook

📓 **[Open MallCustomersAnalysis.ipynb](MallCustomersAnalysis.ipynb)**

The linked notebook is the original notebook supplied with this project. It has been included unchanged.

## Dataset

The notebook uses the Mall Customers dataset (`Mall_Customers.csv`), containing 200 customer records and these fields:

- `CustomerID`
- `Gender`
- `Age`
- `Annual Income (k$)`
- `Spending Score (1-100)`

**Note:** The CSV dataset is not included in this package. Download or place `Mall_Customers.csv` in your project and update the `pd.read_csv()` path in the notebook to match its location. The current notebook contains a local Windows file path.

## Project Contents

The notebook is organized into the following sections:

1. **Environment Setup** – imports pandas, Matplotlib, and Seaborn.
2. **Load and Inspect the Data** – load the CSV, preview records, inspect dimensions, data types, summary statistics, and column names.
3. **Data Quality Audit** – check missing values, duplicate rows, duplicate customer IDs, and spending-score validity.
4. **Customer Characteristics** – explore descriptive statistics and gender distribution.
5. **Visualization and Relationships** – feature distributions, income-versus-spending scatter plot, and correlation matrix.
6. **Data Selection and Exploration** – conditional filtering, `loc`, `iloc`, customer lookup, frequency counts, and percentages.
7. **Group-Based Analysis by Age** – compare highest and lowest income and spending values across age groups.
8. **Customizing the Index** – replace the default numeric index with descriptive labels.
9. **Customer Segmentation with Boolean Filters** – identify high-value customers, high-income/low-spending customers, and low-income/high-spending customers.
10. **Aggregations by Gender** – grouped averages, multiple statistics, and comparisons by age and gender.
11. **Feature Engineering** – create age groups with `pd.cut` and classify spending levels.
12. **Additional Data Operations and Statistics** – sampling, sorting, quantiles, skewness, kurtosis, crosstabs, and pivot tables.

## Libraries

- **pandas** – data loading, inspection, filtering, grouping, aggregation, and transformation.
- **Matplotlib** – plotting and visualization.
- **Seaborn** – statistical visualizations.

## How to Run

1. Clone or download this repository.
2. Install the required libraries:

   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```

3. Place `Mall_Customers.csv` in your project directory.
4. Open `MallCustomersAnalysis.ipynb` using Jupyter Notebook or VS Code.
5. Update the CSV path in the data-loading cell.
6. Run the notebook cells.

## Repository Structure

```text
MallCustomersAnalysis/
├── README.md
└── MallCustomersAnalysis.ipynb
```

## Project Goal

Practice and demonstrate practical data analysis with pandas by exploring customer characteristics, identifying patterns in income and spending behaviour, and creating interpretable customer groups.

---

*Notebook: `MallCustomersAnalysis.ipynb`*
