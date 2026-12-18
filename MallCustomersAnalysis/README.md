# Mall Customer Analysis

Exploratory data analysis and rule-based customer segmentation using pandas, Matplotlib, and seaborn.

## Overview

This project explores 200 mall customers using demographic information, annual income, and spending scores. The notebook covers data inspection, quality checks, descriptive statistics, visualisation, filtering, grouping, feature engineering, and additional pandas operations.

## Notebook

Open the notebook using its exact supplied filename.

[20261219065432_f313b65b90c3401a7cd9.ipynb](./20261219065432_f313b65b90c3401a7cd9.ipynb)

The relative link assumes the notebook and this README are placed in the same repository directory. The complete supplied notebook text appears in the appendix below, including all 55 numbered code cells and their supplied textual outputs. The original notebook JSON and its two plot images were not supplied here. The appendix reproduces the supplied text and code, and does not constitute a byte-for-byte copy of the original `.ipynb` file.

## Dataset

The analysis expects `Mall_Customers.csv` with the following original columns.

| Column | Description |
| --- | --- |
| `CustomerID` | Customer identifier |
| `Gender` | Recorded gender category |
| `Age` | Customer age in years |
| `Annual Income (k$)` | Annual income in thousands of dollars |
| `Spending Score (1-100)` | Spending score on a scale from 1 to 100 |

The supplied output reports 200 rows and five original columns. Feature engineering adds `Age Group` and `Spending Level`, bringing the working DataFrame to seven columns.

The CSV is required to run the notebook. This README does not include the dataset, and the supplied material does not establish its source or licence.

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- pandas
- Matplotlib
- seaborn

Package versions were not supplied. Install the dependencies in your preferred Python environment.

```bash
python -m pip install pandas matplotlib seaborn notebook
```

## Run the analysis

1. Place `20261219065432_f313b65b90c3401a7cd9.ipynb` alongside this README.
2. Place `Mall_Customers.csv` in a `data` directory alongside the notebook.
3. Update the CSV loading path in cell `In [2]` for your environment. The original cell uses a local Windows path. With the layout above, the loading statement can be changed to the following.

   ```python
   df = pd.read_csv('data/Mall_Customers.csv')
   ```

4. Start Jupyter and open the notebook.

   ```bash
   jupyter notebook 20261219065432_f313b65b90c3401a7cd9.ipynb
   ```

5. Run the cells in order from a fresh kernel. Later cells reuse `df`, `features`, and engineered columns created earlier.

The alternative loading statement above is setup guidance. The original loading cell is preserved in the appendix.

## Analysis covered

- Data loading, previews, dimensions, data types, and summary statistics
- Missing values, duplicate rows, duplicate customer IDs, and score range validation
- Feature distributions, income versus spending, and Pearson correlations
- Label-based and position-based selection, conditional filtering, and frequency analysis
- Age-based and gender-based aggregations
- Custom row labels and boolean customer segments
- Age bands and spending level classification
- Sampling, ranking, quantiles, skewness, kurtosis, cross-tabulation, and pivot tables

## Key findings from the supplied outputs

These figures are transcribed from the supplied notebook outputs. The analysis has not been rerun for this README.

| Measure | Reported result |
| --- | --- |
| Customers | 200 |
| Missing values in original columns | 0 |
| Duplicate rows | 0 |
| Duplicate customer IDs | 0 |
| Spending scores within 1–100 | All customers |
| Mean age | 38.85 years |
| Mean annual income | $60,560 |
| Mean spending score | 50.20 |
| Recorded gender distribution | 112 female customers, 88 male customers |
| Age–spending score correlation | -0.327 |
| Income–spending score correlation | 0.010 |
| Customers with annual income between $50k and $70k, inclusive | 54 |

### Rule-based segments

| Segment | Filter | Customers in supplied output |
| --- | --- | --- |
| High income and high spending | Income > 70 k$, score > 80 | 20 |
| High income and low spending | Income > 70 k$, score < 40 | 36 |
| Low income and high spending | Income < 40 k$, score > 80 | 9 |

The second and third counts are obtained by counting the displayed customer records. These filters do not cover every customer. The notebook performs rule-based segmentation and does not train a clustering model. Spending scores alone do not establish profitability, customer lifetime value, or a causal relationship with age or income.

### Engineered features

| Age group | Customers |
| --- | --- |
| 18–25 | 38 |
| 26–35 | 60 |
| 36–45 | 36 |
| 46–55 | 37 |
| 56–70 | 29 |

| Spending level | Score rule | Customers |
| --- | --- | --- |
| High | Score ≥ 70 | 54 |
| Medium | 40 ≤ score < 70 | 87 |
| Low | Score < 40 | 59 |

## Reproducibility and interpretation notes

- Cell `In [33]` hard-codes 200 custom index labels, matching the supplied dataset size. A different row count requires adjusting that cell.
- After cell `In [33]`, `df` uses labels such as `customer 1`. Earlier label-based selections such as `df.loc[0]` require the original numeric index. Restart the kernel and run all cells in order when reproducing the analysis.
- Grouped `.max()` and `.min()` aggregations calculate each column independently. Income and spending extrema within an age group may belong to different customers.
- `df.sample(10, random_state=42)` sets a seed for repeatable sampling with the same data and a compatible software environment.
- Displayed data types, tied sort orders, formatting, and categorical aggregation behaviour can vary across library versions. No exact dependency versions were supplied.
- The supplied text includes figure descriptions for two plots. Their image outputs are unavailable and have not been reconstructed.
- No project licence was supplied.

## Supplied notebook transcript

The notebook text below is reproduced as supplied. Its original wording, code, headings, and textual outputs are retained, including typographical errors and the local Windows path.

---

# Mall Customer Analysis

**Dataset:** Mall Customers (`Mall_Customers.csv`) – 200 customers with `CustomerID`, `Gender`, `Age`, `Annual Income (k$)`, and `Spending Score (1-100)`.

**Objective:** Load and audit the data, describe customer characteristics, visualise key relationships, and segment customers using filtering, grouping, and feature engineering in pandas.

### Contents
1. Environment Setup
2. Task 1 – Load and Inspect the Data
3. Task 2 – Data Quality Audit
4. Task 3 – Customer Characteristics
5. Task 4 – Visualisation and Relationships
6. Additional Tasks – Data Selection and Exploration
7. Group-Based Analysis by Age
8. Customising the Index
9. Customer Segmentation with Boolean Filters
10. Aggregations by Gender
11. Feature Engineering
12. Additional Data Operations

> **Note:** The code cells below are the original script, unchanged. The CSV path in the loading cell is a local Windows path – update it only if you run the notebook on a different machine.

## 1. Environment Setup

Import the libraries used throughout this analysis:

- **pandas** – data loading, cleaning, and aggregation
- **matplotlib.pyplot** – base plotting engine
- **seaborn** – statistical visualisations built on top of matplotlib

### In [1]

```python
import pandas as pd 
from matplotlib import pyplot as plt
import seaborn as sns
```

## 2. Task 1 – Load and Inspect the Data

### 2.1 Load the dataset and preview the first rows
Read the *Mall Customers* CSV file into a DataFrame (`df`) and display the first five records with `head()` to confirm the data loaded correctly.

### In [2]

```python
df = pd.read_csv(r'D:\IMPORTANT FILES\vs code programs\Mall-Customer-Analysis\data\Mall_Customers.csv')
df.head()
```

输出：

```
   CustomerID  Gender  Age  Annual Income (k$)  Spending Score (1-100)
0           1    Male   19                  15                      39
1           2    Male   21                  15                      81
2           3  Female   20                  16                       6
3           4  Female   23                  16                      77
4           5  Female   31                  17                      40
```

### 2.2 Preview the last rows
`tail()` shows the final five records, which helps verify that the file was read completely and that no trailing junk rows exist.

### In [3]

```python
df.tail()
```

输出：

```
     CustomerID  Gender  Age  Annual Income (k$)  Spending Score (1-100)
195         196  Female   35                 120                      79
196         197  Female   45                 126                      28
197         198    Male   32                 126                      74
198         199    Male   32                 137                      18
199         200    Male   30                 137                      83
```

### 2.3 Dataset dimensions
`df.shape` returns a `(rows, columns)` tuple. Here it is printed in three ways: the row count, the column count, and the full tuple.

### In [4]

```python
print('Number or rows:', df.shape[0])
print('Number of columns:', df.shape[1])
df.shape
```

输出：

```
Number or rows: 200
Number of columns: 5
```

输出：

```
(200, 5)
```

### 2.4 Structure and data types
`info()` summarises the column names, non-null counts, data types, and memory usage – a quick way to spot missing values and wrongly typed columns.

### In [5]

```python
df.info()
```

输出：

```
<class 'pandas.DataFrame'>
RangeIndex: 200 entries, 0 to 199
Data columns (total 5 columns):
 #   Column                  Non-Null Count  Dtype
---  ------                  --------------  -----
 0   CustomerID              200 non-null    int64
 1   Gender                  200 non-null    str  
 2   Age                     200 non-null    int64
 3   Annual Income (k$)      200 non-null    int64
 4   Spending Score (1-100)  200 non-null    int64
dtypes: int64(4), str(1)
memory usage: 7.9 KB
```

### 2.5 Summary statistics
`describe()` computes count, mean, standard deviation, minimum, quartiles, and maximum for every numeric column.

### In [6]

```python
df.describe()
```

输出：

```
       CustomerID         Age  Annual Income (k$)  Spending Score (1-100)
count  200.000000  200.000000          200.000000              200.000000
mean   100.500000   38.850000           60.560000               50.200000
std     57.879185   13.969007           26.264721               25.823522
min      1.000000   18.000000           15.000000                1.000000
25%     50.750000   28.750000           41.500000               34.750000
50%    100.500000   36.000000           61.500000               50.000000
75%    150.250000   49.000000           78.000000               73.000000
max    200.000000   70.000000          137.000000               99.000000
```

### 2.6 Column names
Return the column labels as a plain Python list, useful for referencing columns exactly as they are spelled in the dataset.

### In [7]

```python
df.columns.tolist()
```

输出：

```
['CustomerID', 'Gender', 'Age', 'Annual Income (k$)', 'Spending Score (1-100)']
```

## 3. Task 2 – Data Quality Audit

Before analysing the data, verify its completeness and validity.

### 3.1 Missing values
Count the null entries in each column. A column with zero missing values requires no imputation.

### In [8]

```python
# Task 2 : audit completeness and constraints

df.isnull().sum()
```

输出：

```
CustomerID                0
Gender                    0
Age                       0
Annual Income (k$)        0
Spending Score (1-100)    0
dtype: int64
```

### 3.2 Duplicate rows
Count rows that are exact copies of another row. Duplicates can bias counts and averages.

### In [9]

```python
print('duplicate rows :', df.duplicated().sum())
```

输出：

```
duplicate rows : 0
```

### 3.3 Duplicate customer IDs
`CustomerID` should uniquely identify each customer, so any duplicate here would indicate a data-integrity issue.

### In [10]

```python
print(
    'duplicate customer ID:', 
    df['CustomerID'].duplicated().sum()
    )
```

输出：

```
duplicate customer ID: 0
```

### 3.4 Spending score range check
Confirm that every `Spending Score (1-100)` value falls between 1 and 100. `.all()` returns `True` only if every record satisfies the constraint.

### In [11]

```python
print(
    'scores with expected range :',
    df['Spending Score (1-100)'].between(1, 100).all()
)
```

输出：

```
scores with expected range : True
```

## 4. Task 3 – Customer Characteristics

### 4.1 Descriptive statistics of key features
Define the three numeric features of interest (age, annual income, spending score) and display their statistics transposed (`.T`) and rounded to two decimals for readability.

### In [12]

```python
# Task 3 describe customer characteristics 

features = [
    "Age",
    "Annual Income (k$)",
    "Spending Score (1-100)"
]
df[features].describe().T.round(2)
```

输出：

```
                        count   mean    std   min    25%   50%   75%    max
Age                     200.0  38.85  13.97  18.0  28.75  36.0  49.0   70.0
Annual Income (k$)      200.0  60.56  26.26  15.0  41.50  61.5  78.0  137.0
Spending Score (1-100)  200.0  50.20  25.82   1.0  34.75  50.0  73.0   99.0
```

### 4.2 Gender distribution
Count how many customers are recorded under each gender category.

### In [13]

```python
print('recorded gender counts:')
df['Gender'].value_counts()
```

输出：

```
recorded gender counts:
```

输出：

```
Gender
Female    112
Male       88
Name: count, dtype: int64
```

## 5. Task 4 – Visualisation and Relationships

### 5.1 Feature distributions
Plot a histogram (10 bins) for each of the three features side by side to understand their shape, spread, and any skew.

### In [14]

```python
# Task 4 : visualize and interpret relationship

fig, axes = plt.subplots(1, 3, figsize=(15, 5))

for ax, column in zip(axes, features):
    sns.histplot(data=df, x=column, bins=10, ax=ax)
    ax.set_title(column)
    ax.set_ylabel("Customers")

plt.tight_layout()
plt.show()
```

输出：

```
<Figure size 1500x500 with 3 Axes>
```

### 5.2 Income vs. spending score
A scatter plot of annual income against spending score reveals whether (and how) the two variables are related, and exposes possible customer clusters.

### In [15]

```python
sns.scatterplot(
    data=df,
    x='Annual Income (k$)',
    y="Spending Score (1-100)"
)

plt.title("Annual Income and Spending Score")
plt.tight_layout()
plt.show()
```

输出：

```
<Figure size 640x480 with 1 Axes>
```

### 5.3 Correlation matrix
Quantify the linear relationship between each pair of features using Pearson correlation (values range from -1 to 1).

### In [16]

```python
df[features].corr().round(3)
```

输出：

```
                          Age  Annual Income (k$)  Spending Score (1-100)
Age                     1.000              -0.012                  -0.327
Annual Income (k$)     -0.012               1.000                   0.010
Spending Score (1-100) -0.327               0.010                   1.000
```

## 6. Additional Tasks – Data Selection and Exploration

### 6.1 Conditional filtering
Combine two conditions with `&` to find female customers older than 40, and return only the first match using `head(1)`.

### In [17]

```python
# Additional Tasks 

print('first female customer with age greater than 40')
df[(df['Gender'] == 'Female') & (df['Age'] > 40)].head(1)
```

输出：

```
first female customer with age greater than 40
```

输出：

```
    CustomerID  Gender  Age  Annual Income (k$)  Spending Score (1-100)
12          13  Female   58                  20                      15
```

### 6.2 Selecting rows and slices with `loc` / `iloc`

- `df.loc[0]` – first row, selected **by label**
- `df.iloc[-1]` – last row, selected **by position**

### In [18]

```python
print('first row (label based) : \n')
print(df.loc[0])                
print()
print('last row (index based) : \n')
print(df.iloc[-1])               
```

输出：

```
first row (label based) : 

CustomerID                   1
Gender                    Male
Age                         19
Annual Income (k$)          15
Spending Score (1-100)      39
Name: 0, dtype: object

last row (index based) : 

CustomerID                 200
Gender                    Male
Age                         30
Annual Income (k$)         137
Spending Score (1-100)      83
Name: 199, dtype: object
```

- `df.loc[10:20, [...]]` – label-based slice of rows 10–20 for the *Age* and *Annual Income* columns (note: `loc` slices are inclusive of the end label)

### In [19]

```python

df.loc[10:20, ['Age', 'Annual Income (k$)']]
```

输出：

```
    Age  Annual Income (k$)
10   67                  19
11   35                  19
12   58                  20
13   24                  20
14   37                  20
15   22                  20
16   35                  21
17   20                  21
18   52                  23
19   35                  23
20   35                  24
```

### 6.3 Look up a specific customer
Filter the DataFrame with a boolean mask to retrieve the record whose `CustomerID` equals 100.

### In [20]

```python
df[df['CustomerID'] == 100]
```

输出：

```
    CustomerID Gender  Age  Annual Income (k$)  Spending Score (1-100)
99         100   Male   20                  61                      49
```

### 6.4 Gender distribution as percentages
`value_counts(normalize=True)` returns proportions, which are rounded and multiplied by 100 to express them as percentages. The commented line shows an equivalent alternative.

### In [21]

```python
print('recorded gender counts in percentage:')
df['Gender'].value_counts(normalize=True).round(2) * 100
# or 
#print(df['Gender'].value_counts().round(2) / df.shape[0] * 100)
```

输出：

```
recorded gender counts in percentage:
```

输出：

```
Gender
Female    56.0
Male      44.0
Name: proportion, dtype: float64
```

### 6.5 Most frequent ages
List the five age values that occur most often in the dataset.

### In [22]

```python
df['Age'].value_counts().head(5)
```

输出：

```
Age
32    11
35     9
19     8
31     8
30     7
Name: count, dtype: int64
```

### 6.6 Most frequent ages as a percentage of customers
Divide the counts by the total number of rows to express each age's share of the customer base.

### In [23]

```python
print('top 5 age groups in percentage:')
df['Age'].value_counts().head(5) / df.shape[0] * 100
```

输出：

```
top 5 age groups in percentage:
```

输出：

```
Age
32    5.5
35    4.5
19    4.0
31    4.0
30    3.5
Name: count, dtype: float64
```

### 6.7 Most frequent annual income values
Show the three income levels (in k$) shared by the largest number of customers.

### In [24]

```python
print('top 3 annual income groups:')
df['Annual Income (k$)'].value_counts().head(3)
```

输出：

```
top 3 annual income groups:
```

输出：

```
Annual Income (k$)
54    12
78    12
48     6
Name: count, dtype: int64
```

### 6.8 Most frequent spending scores
Store the five most common spending scores in a variable so they can be reused in the next step.

### In [25]

```python
top_5_spending_score_groups = df['Spending Score (1-100)'].value_counts().head(5)
top_5_spending_score_groups
```

输出：

```
Spending Score (1-100)
42    8
55    7
73    6
46    6
35    5
Name: count, dtype: int64
```

### 6.9 Most frequent spending scores as percentages
Convert the stored counts into percentages of the total customer base.

### In [26]

```python
print('top 5 spending score groups in percentage:')
top_5_spending_score_groups / df.shape[0] * 100
```

输出：

```
top 5 spending score groups in percentage:
```

输出：

```
Spending Score (1-100)
42    4.0
55    3.5
73    3.0
46    3.0
35    2.5
Name: count, dtype: float64
```

## 7. Group-Based Analysis by Age

### 7.1 Ages with the highest annual income
Group by `Age`, take the maximum income in each group, then sort in descending order and keep the top five.

### In [27]

```python
print('ages with highest annual income:')
df.groupby('Age')['Annual Income (k$)'].max().sort_values(ascending=False).head(5)
```

输出：

```
ages with highest annual income:
```

输出：

```
Age
32    137
30    137
45    126
47    120
35    120
Name: Annual Income (k$), dtype: int64
```

### 7.2 Ages with the highest spending score
Same approach applied to the spending score.

### In [28]

```python
print('ages with highest spending score:')
df.groupby('Age')['Spending Score (1-100)'].max().sort_values(ascending=False).head(5)
```

输出：

```
ages with highest spending score:
```

输出：

```
Age
35    99
28    97
30    97
33    95
40    95
Name: Spending Score (1-100), dtype: int64
```

### 7.3 Ages with the highest income *and* spending score
Aggregate both columns at once and sort by income first, then by spending score as a tie-breaker.

### In [29]

```python
df.groupby('Age')[['Annual Income (k$)', 'Spending Score (1-100)']].max().sort_values(by=['Annual Income (k$)', 'Spending Score (1-100)'], ascending=False).head(5)
```

输出：

```
     Annual Income (k$)  Spending Score (1-100)
Age                                            
30                  137                      97
32                  137                      93
45                  126                      53
35                  120                      99
47                  120                      47
```

### 7.4 Ages with the lowest annual income
Group by age, take the minimum income, and sort in ascending order.

### In [30]

```python
df.groupby('Age')['Annual Income (k$)'].min().sort_values(ascending=True).head(5)
```

输出：

```
Age
19    15
21    15
20    16
23    16
22    17
Name: Annual Income (k$), dtype: int64
```

### 7.5 Ages with the lowest spending score
Group by age and sort the minimum spending scores in ascending order.

### In [31]

```python
df.groupby('Age')['Spending Score (1-100)'].min().sort_values().head(5).reset_index() # reset_index to convert series to df
```

输出：

```
   Age  Spending Score (1-100)
0   37                       1
1   34                       1
2   64                       3
3   53                       4
4   60                       4
```

### 7.6 Ages with the lowest income *and* spending score
Aggregate both columns using the minimum, sorted ascending by income and then by spending score.

### In [32]

```python
df.groupby('Age')[['Annual Income (k$)', 'Spending Score (1-100)']].min().sort_values(by=['Annual Income (k$)', 'Spending Score (1-100)'], ascending=True).head(5)
```

输出：

```
     Annual Income (k$)  Spending Score (1-100)
Age                                            
19                   15                       5
21                   15                      42
20                   16                       5
23                   16                      29
31                   17                      40
```

## 8. Customising the Index

### 8.1 Replace the numeric index with descriptive labels
Build a list of labels (`customer 1` … `customer 200`) using a `while` loop and assign it to `df.index`. Rows can now be referenced by readable names instead of integers.

### In [33]

```python
idx = []
i = 0
int(i)
while i < 200:
    i = i + 1
    idx.append('customer '+str(i))

df.index = idx
df
```

输出：

```
              CustomerID  Gender  Age  Annual Income (k$)  \
customer 1             1    Male   19                  15   
customer 2             2    Male   21                  15   
customer 3             3  Female   20                  16   
customer 4             4  Female   23                  16   
customer 5             5  Female   31                  17   
...                  ...     ...  ...                 ...   
customer 196         196  Female   35                 120   
customer 197         197  Female   45                 126   
customer 198         198    Male   32                 126   
customer 199         199    Male   32                 137   
customer 200         200    Male   30                 137   

              Spending Score (1-100)  
customer 1                        39  
customer 2                        81  
customer 3                         6  
customer 4                        77  
customer 5                        40  
...                              ...  
customer 196                      79  
customer 197                      28  
customer 198                      74  
customer 199                      18  
customer 200                      83  

[200 rows x 5 columns]
```

## 9. Customer Segmentation with Boolean Filters

### 9.1 High-value customers
Customers earning more than 70k$ **and** scoring above 80 in spending – the most attractive segment. The count and the full records are displayed.

### In [34]

```python
print('customers with annual income greater than 70 & spending score greater than 80 : ')
high_value = df[(df['Annual Income (k$)'] > 70) & (df['Spending Score (1-100)'] > 80)]
print('High value customers:', len(high_value))
high_value
```

输出：

```
customers with annual income greater than 70 & spending score greater than 80 : 
High value customers: 20
```

输出：

```
              CustomerID  Gender  Age  Annual Income (k$)  \
customer 128         128    Male   40                  71   
customer 136         136  Female   29                  73   
customer 142         142    Male   32                  75   
customer 144         144  Female   32                  76   
customer 146         146    Male   28                  77   
customer 150         150    Male   34                  78   
customer 152         152    Male   39                  78   
customer 156         156  Female   27                  78   
customer 162         162  Female   29                  79   
customer 164         164  Female   31                  81   
customer 168         168  Female   33                  86   
customer 174         174    Male   36                  87   
customer 176         176  Female   30                  88   
customer 180         180    Male   35                  93   
customer 182         182  Female   32                  97   
customer 184         184  Female   29                  98   
customer 186         186    Male   30                  99   
customer 190         190  Female   36                 103   
customer 194         194  Female   38                 113   
customer 200         200    Male   30                 137   

              Spending Score (1-100)  
customer 128                      95  
customer 136                      88  
customer 142                      93  
customer 144                      87  
customer 146                      97  
customer 150                      90  
customer 152                      88  
customer 156                      89  
customer 162                      83  
customer 164                      93  
customer 168                      95  
customer 174                      92  
customer 176                      86  
customer 180                      90  
customer 182                      86  
customer 184                      88  
customer 186                      97  
customer 190                      85  
customer 194                      91  
customer 200                      83  
```

### 9.2 High income, low spending
Customers with high income (> 70k$) but a low spending score (< 40) – a segment with untapped purchasing potential.

### In [35]

```python

print('high annual income(greater than 70) low spending score(less than 40)')
df[(df['Annual Income (k$)'] > 70) & (df['Spending Score (1-100)'] < 40)]
```

输出：

```
high annual income(greater than 70) low spending score(less than 40)
```

输出：

```
              CustomerID  Gender  Age  Annual Income (k$)  \
customer 127         127    Male   43                  71   
customer 129         129    Male   59                  71   
customer 131         131    Male   47                  71   
customer 133         133  Female   25                  72   
customer 135         135    Male   20                  73   
customer 137         137  Female   44                  73   
customer 139         139    Male   19                  74   
customer 141         141  Female   57                  75   
customer 145         145    Male   25                  77   
customer 147         147    Male   48                  77   
customer 149         149  Female   34                  78   
customer 151         151    Male   43                  78   
customer 153         153  Female   44                  78   
customer 155         155  Female   47                  78   
customer 157         157    Male   37                  78   
customer 159         159    Male   34                  78   
customer 161         161  Female   56                  79   
customer 163         163    Male   19                  81   
customer 165         165    Male   50                  85   
customer 167         167    Male   42                  86   
customer 169         169  Female   36                  87   
customer 171         171    Male   40                  87   
customer 173         173    Male   36                  87   
customer 175         175  Female   52                  88   
customer 177         177    Male   58                  88   
customer 179         179    Male   59                  93   
customer 181         181  Female   37                  97   
customer 183         183    Male   46                  98   
customer 185         185  Female   41                  99   
customer 187         187  Female   54                 101   
customer 189         189  Female   41                 103   
customer 191         191  Female   34                 103   
customer 193         193    Male   33                 113   
customer 195         195  Female   47                 120   
customer 197         197  Female   45                 126   
customer 199         199    Male   32                 137   

              Spending Score (1-100)  
customer 127                      35  
customer 129                      11  
customer 131                       9  
customer 133                      34  
customer 135                       5  
customer 137                       7  
customer 139                      10  
customer 141                       5  
customer 145                      12  
customer 147                      36  
customer 149                      22  
customer 151                      17  
customer 153                      20  
customer 155                      16  
customer 157                       1  
customer 159                       1  
customer 161                      35  
customer 163                       5  
customer 165                      26  
customer 167                      20  
customer 169                      27  
customer 171                      13  
customer 173                      10  
customer 175                      13  
customer 177                      15  
customer 179                      14  
customer 181                      32  
customer 183                      15  
customer 185                      39  
customer 187                      24  
customer 189                      17  
customer 191                      23  
customer 193                       8  
customer 195                      16  
customer 197                      28  
customer 199                      18  
```

### 9.3 Low income, high spending
Customers with lower income (< 40k$) who nevertheless spend heavily (score > 80).

### In [36]

```python

print('low annual income(less than 40) high spending score(greater than 80)')
df[(df['Annual Income (k$)'] < 40) & (df['Spending Score (1-100)'] > 80)]
```

输出：

```
low annual income(less than 40) high spending score(greater than 80)
```

输出：

```
             CustomerID  Gender  Age  Annual Income (k$)  \
customer 2            2    Male   21                  15   
customer 8            8  Female   23                  18   
customer 12          12  Female   35                  19   
customer 20          20  Female   35                  23   
customer 26          26    Male   29                  28   
customer 30          30  Female   23                  29   
customer 34          34    Male   18                  33   
customer 36          36  Female   21                  33   
customer 42          42    Male   24                  38   

             Spending Score (1-100)  
customer 2                       81  
customer 8                       94  
customer 12                      99  
customer 20                      98  
customer 26                      82  
customer 30                      87  
customer 34                      92  
customer 36                      81  
customer 42                      92  
```

### 9.4 Membership filtering with `isin()`
Select customers whose age is one of several listed values (19, 20, or 21) without chaining multiple `or` conditions.

### In [37]

```python
df[df['Age'].isin([19, 20, 21])]
```

输出：

```
              CustomerID  Gender  Age  Annual Income (k$)  \
customer 1             1    Male   19                  15   
customer 2             2    Male   21                  15   
customer 3             3  Female   20                  16   
customer 18           18    Male   20                  21   
customer 32           32  Female   21                  30   
customer 36           36  Female   21                  33   
customer 40           40  Female   20                  37   
customer 62           62    Male   19                  46   
customer 69           69    Male   19                  48   
customer 85           85  Female   21                  54   
customer 100         100    Male   20                  61   
customer 106         106  Female   21                  62   
customer 112         112  Female   19                  63   
customer 114         114    Male   19                  64   
customer 116         116  Female   19                  65   
customer 135         135    Male   20                  73   
customer 139         139    Male   19                  74   
customer 163         163    Male   19                  81   

              Spending Score (1-100)  
customer 1                        39  
customer 2                        81  
customer 3                         6  
customer 18                       66  
customer 32                       73  
customer 36                       81  
customer 40                       75  
customer 62                       55  
customer 69                       59  
customer 85                       57  
customer 100                      49  
customer 106                      42  
customer 112                      54  
customer 114                      46  
customer 116                      50  
customer 135                       5  
customer 139                      10  
customer 163                       5  
```

### 9.5 Range filtering with `between()`
Count the customers whose annual income lies between 50k$ and 70k$ (inclusive).

### In [38]

```python
print('annual Income between 50 & 70')
print(df[df['Annual Income (k$)'].between(50, 70)].shape[0])
```

输出：

```
annual Income between 50 & 70
54
```

## 10. Aggregations by Gender

### 10.1 Average of the key features by gender
Group by `Gender` and compare the mean age, income, and spending score between groups.

### In [39]

```python
df.groupby('Gender')[features].mean().round(2)
```

输出：

```
          Age  Annual Income (k$)  Spending Score (1-100)
Gender                                                   
Female  38.10               59.25                   51.53
Male    39.81               62.23                   48.51
```

### 10.2 Multiple statistics at once
Use `agg()` to compute the mean, median, maximum, minimum, and standard deviation of the spending score for each gender in a single call.

### In [40]

```python
df.groupby('Gender')['Spending Score (1-100)'].agg(['mean', 'median', 'max', 'min', 'std']).round(2)
```

输出：

```
         mean  median  max  min    std
Gender                                
Female  51.53    50.0   99    5  24.11
Male    48.51    50.0   97    1  27.90
```

### 10.3 Maximum income by gender and age
Group by two keys (`Gender`, `Age`) and show the maximum annual income for each combination (first 50 rows).

### In [41]

```python
print('count both gender by age : ') 
df.groupby(['Gender', 'Age'])['Annual Income (k$)'].max().head(50).reset_index()
```

输出：

```
count both gender by age : 
```

输出：

```
    Gender  Age  Annual Income (k$)
0   Female   18                  65
1   Female   19                  65
2   Female   20                  37
3   Female   21                  62
4   Female   22                  57
5   Female   23                  70
6   Female   24                  39
7   Female   25                  72
8   Female   27                  78
9   Female   28                  76
10  Female   29                  98
11  Female   30                  88
12  Female   31                  81
13  Female   32                 103
14  Female   33                  86
15  Female   34                 103
16  Female   35                 120
17  Female   36                 103
18  Female   37                  97
19  Female   38                 113
20  Female   40                  69
21  Female   41                 103
22  Female   42                  34
23  Female   43                  48
24  Female   44                  78
25  Female   45                 126
26  Female   46                  54
27  Female   47                 120
28  Female   49                  65
29  Female   50                  67
30  Female   51                  67
31  Female   52                  88
32  Female   54                 101
33  Female   55                  57
34  Female   56                  79
35  Female   57                  75
36  Female   58                  20
37  Female   60                  50
38  Female   63                  65
39  Female   65                  38
40  Female   66                  63
41  Female   67                  47
42  Female   68                  59
43    Male   18                  59
44    Male   19                  81
45    Male   20                  73
46    Male   21                  15
47    Male   22                  20
48    Male   24                  60
49    Male   25                  77
```

### 10.4 Average spending score by age
Compute the mean spending score for each age, sort in descending order, and display the top results.

### In [42]

```python
df.groupby('Age')['Spending Score (1-100)'].mean().round(2).sort_values(ascending=False).head()
```

输出：

```
Age
39    84.67
30    80.29
29    76.60
24    71.50
28    70.00
Name: Spending Score (1-100), dtype: float64
```

## 11. Feature Engineering

### 11.1 Age groups with `pd.cut`
Bin the continuous `Age` column into five labelled categories (18-25, 26-35, 36-45, 46-55, 56-70) and count the customers in each, sorted by group order.

### In [43]

```python
print('categorize Age using cut')
df['Age Group'] = pd.cut(
    df['Age'],
    bins=[17, 25, 35, 45, 55, 70],
    labels=['18-25', '26-35', '36-45', '46-55', '56-70']
)
df['Age Group'].value_counts().sort_index().reset_index()
```

输出：

```
categorize Age using cut
```

输出：

```
  Age Group  count
0     18-25     38
1     26-35     60
2     36-45     36
3     46-55     37
4     56-70     29
```

### 11.2 Spending level classification
Define the function `label_score` and apply it to every spending score:

| Score | Level |
|-------|--------|
| ≥ 70 | High |
| 40 – 69 | Medium |
| < 40 | Low |

The resulting new column is then summarised with `value_counts()`.

### In [44]

```python
def label_score(s):
    if s >= 70: return 'High'
    elif s >= 40: return 'Medium'
    else: return 'Low'
df['Spending Level'] = df['Spending Score (1-100)'].apply(label_score)
df['Spending Level'].value_counts()
```

输出：

```
Spending Level
Medium    87
Low       59
High      54
Name: count, dtype: int64
```

## 12. Additional Data Operations

### 12.1 Check for zero spending scores
Count how many customers have a spending score of exactly 0 (the valid range starts at 1).

### In [45]

```python
print('customers with spending score 0 : ')
(df['Spending Score (1-100)'] == 0).sum()
```

输出：

```
customers with spending score 0 : 
```

输出：

```
np.int64(0)
```

### 12.2 Dropping a column
Create a copy (`df2`) without the `CustomerID` column and display its new shape. The original `df` is left untouched.

### In [46]

```python
print('drop a column')
df2 = df.drop(columns=['CustomerID'])
df2.shape
```

输出：

```
drop a column
```

输出：

```
(200, 6)
```

### 12.3 Renaming a column
Create `df3` with `Annual Income (k$)` renamed to the shorter label `Income`, then list the resulting column names.

### In [47]

```python
df3 = df.rename(columns={'Annual Income (k$)': 'Income'})
df3.columns.tolist()
```

输出：

```
['CustomerID',
 'Gender',
 'Age',
 'Income',
 'Spending Score (1-100)',
 'Age Group',
 'Spending Level']
```

### 12.4 Random sampling
Draw 10 random rows. Setting `random_state=42` makes the sample reproducible.

### In [48]

```python
print('\nsampling(randome sample)')
df.sample(10, random_state=42)
```

输出：

```

sampling(randome sample)
```

输出：

```
              CustomerID  Gender  Age  Annual Income (k$)  \
customer 96           96    Male   24                  60   
customer 16           16    Male   22                  20   
customer 31           31    Male   60                  30   
customer 159         159    Male   34                  78   
customer 129         129    Male   59                  71   
customer 116         116  Female   19                  65   
customer 70           70  Female   32                  48   
customer 171         171    Male   40                  87   
customer 175         175  Female   52                  88   
customer 46           46  Female   24                  39   

              Spending Score (1-100) Age Group Spending Level  
customer 96                       52     18-25         Medium  
customer 16                       79     18-25           High  
customer 31                        4     56-70            Low  
customer 159                       1     26-35            Low  
customer 129                      11     56-70            Low  
customer 116                      50     18-25         Medium  
customer 70                       47     26-35         Medium  
customer 171                      13     36-45            Low  
customer 175                      13     46-55            Low  
customer 46                       65     18-25         Medium  
```

### Top 5 customers spending

### In [49]

```python
df.nlargest(5, 'Spending Score (1-100)')
```

输出：

```
              CustomerID  Gender  Age  Annual Income (k$)  \
customer 12           12  Female   35                  19   
customer 20           20  Female   35                  23   
customer 146         146    Male   28                  77   
customer 186         186    Male   30                  99   
customer 128         128    Male   40                  71   

              Spending Score (1-100) Age Group Spending Level  
customer 12                       99     26-35           High  
customer 20                       98     26-35           High  
customer 146                      97     26-35           High  
customer 186                      97     26-35           High  
customer 128                      95     36-45           High  
```

### Min 5 CUstomers Income

### In [50]

```python
print(df.nsmallest(5, 'Annual Income (k$)')[['CustomerID', 'Gender', 'Annual Income (k$)', 'Spending Score (1-100)']])
```

输出：

```
            CustomerID  Gender  Annual Income (k$)  Spending Score (1-100)
customer 1           1    Male                  15                      39
customer 2           2    Male                  15                      81
customer 3           3  Female                  16                       6
customer 4           4  Female                  16                      77
customer 5           5  Female                  17                      40
```

### percentile / quantile

### In [51]

```python
df['Annual Income (k$)'].quantile([0.25, 0.5, 0.75])
```

输出：

```
0.25    41.5
0.50    61.5
0.75    78.0
Name: Annual Income (k$), dtype: float64
```

### skewness kurtosis 

### In [52]

```python
print(df[features].skew().round(3))
print('\n----------------------------\n')
print(df[features].kurtosis().round(3))
```

输出：

```
Age                       0.486
Annual Income (k$)        0.322
Spending Score (1-100)   -0.047
dtype: float64

----------------------------

Age                      -0.672
Annual Income (k$)       -0.098
Spending Score (1-100)   -0.827
dtype: float64
```

### gender median as a comparision 

### In [53]

```python
df.groupby('Gender')[features].median()
```

输出：

```
         Age  Annual Income (k$)  Spending Score (1-100)
Gender                                                  
Female  35.0                60.0                    50.0
Male    37.0                62.5                    50.0
```

### crosstab

### In [54]

```python
pd.crosstab(df['Age Group'], df['Gender'], values=df['Spending Score (1-100)'], aggfunc='mean').round(2)
```

输出：

```
Gender     Female   Male
Age Group               
18-25       58.65  50.83
26-35       64.65  64.13
36-45       42.19  48.53
46-55       38.13  34.36
56-70       40.27  37.22
```

### pivot_table

### In [55]

```python
df.pivot_table(index='Age Group', columns='Gender', values='Annual Income (k$)', aggfunc='mean', observed=False).round(2)
```

输出：

```
Gender     Female   Male
Age Group               
18-25       43.95  47.61
26-35       62.43  77.35
36-45       72.95  70.80
46-55       57.43  58.21
56-70       54.00  53.50
```


> 注：本笔记本含 2 个图像输出，已省略（仅提取代码与文本）。
