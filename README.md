# Big Data Analytics – Task 2

## Project Overview

This project is part of the **Big Data Analytics (BDA)** coursework.
The objective of this task is to perform **data analysis and visualization** using the **Sample Superstore dataset**.

The project uses Python libraries such as **Pandas, NumPy, Matplotlib, and Seaborn** to explore the dataset, analyze sales and profit, and identify relationships between different numerical variables.

---

## Objectives

* Load and explore the Sample Superstore dataset
* Perform basic data inspection and preprocessing
* Convert date columns into proper datetime format
* Calculate delivery duration
* Analyze sales and profit based on categories
* Create different data visualizations
* Analyze the relationship between discount and profit
* Identify correlations between numerical variables

---

## Technologies Used

* **Python**
* **Pandas** – Data manipulation and analysis
* **NumPy** – Numerical operations
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical visualization
* **Google Colab / Jupyter Notebook**

---

## Dataset

### Sample Superstore Dataset

The project uses the **Sample Superstore** dataset containing information about orders, sales, profit, categories, discounts, order dates, and shipping dates.

The dataset is loaded using Pandas:

```python
df = pd.read_csv("samplesuperstore - samplesuperstore.csv")
```

---

## Data Preprocessing

The dataset is first inspected using:

```python
df.head()
df.info()
df.describe()
```

The `Order Date` and `Ship Date` columns are converted into datetime format.

```python
df['Order Date'] = pd.to_datetime(df['Order Date'])
df['Ship Date'] = pd.to_datetime(df['Ship Date'])
```

A new **Delivery Days** column is calculated to determine the number of days between ordering and shipping.

```python
df['Delivery Days'] = (df['Ship Date'] - df['Order Date']).dt.days
```

Missing values are also checked using:

```python
df.isnull().sum()
```

---

## Data Analysis & Visualization

### 1. Sales Analysis by Category

The total sales for each category are calculated using `groupby()`.

```python
category_sales = df.groupby('Category')['Sales'].sum()
```

A bar chart is created to compare sales across different categories.

**Purpose:**
To identify which product category contributes the most to total sales.

---

### 2. Sales Distribution

A histogram is used to visualize the distribution of sales values.

```python
sns.histplot(df['Sales'], bins=30)
```

**Purpose:**

* Understand the distribution of sales
* Identify the concentration of sales values
* Observe possible unusual values

---

### 3. Profit by Category

A bar plot is used to compare profit across different categories.

```python
sns.barplot(
    data=df,
    x="Category",
    y="Profit"
)
```

**Question addressed:**

> Which category generates maximum profit?

---

### 4. Sales Distribution by Category

Another bar plot is created to compare sales between categories.

```python
sns.barplot(
    data=df,
    x="Category",
    y="Sales"
)
```

This helps in understanding the sales contribution of each category.

---

### 5. Profit Distribution Using Box Plot

A box plot is used to analyze the overall distribution of profit.

```python
sns.boxplot(
    data=df,
    y="Profit"
)
```

Box plots help identify:

* Data distribution
* Median
* Outliers
* Variation

---

### 6. Profit Variation Across Categories

Profit variation between different categories is analyzed using:

```python
sns.boxplot(
    data=df,
    x="Category",
    y="Profit"
)
```

This helps compare the spread and variation of profit among categories.

---

### 7. Discount vs Profit Analysis

A scatter plot is used to analyze the relationship between discount and profit.

```python
sns.scatterplot(
    data=df,
    x="Discount",
    y="Profit"
)
```

**Purpose:**

To investigate whether increasing discounts have an impact on profitability.

**Question addressed:**

> At what discount level does profit start decreasing?

---

### 8. Correlation Heatmap

The numerical columns are selected and their correlation is calculated.

```python
numeric_df = df.select_dtypes(include="number")
corr = numeric_df.corr()
```

A heatmap is then created:

```python
sns.heatmap(corr, annot=True)
```

**Purpose:**

Correlation helps understand the relationship between numerical variables in the dataset.

---

## Visualizations Included

The project contains the following visualizations:

*  Sales by Category – Bar Plot
*  Profit by Category – Bar Plot
*  Sales Distribution – Histogram
*  Profit Distribution – Box Plot
*  Profit Variation Across Categories – Box Plot
*  Discount vs Profit – Scatter Plot
*  Numerical Variable Correlation – Heatmap

---

## Project Structure

```text
Big-Data-Task-2/
│
├── BDA_Task_02.ipynb
├── bda_task_02.py
├── samplesuperstore - samplesuperstore.csv
└── README.md
```

---

## How to Run

### Using Google Colab

1. Open `BDA_Task_02.ipynb` in Google Colab.
2. Upload the Sample Superstore CSV dataset.
3. Run the cells sequentially.
4. Observe the generated analysis and visualizations.

### Using Jupyter Notebook

```bash
jupyter notebook BDA_Task_02.ipynb
```

### Using Python

```bash
python bda_task_02.py
```

---

## Key Learning Outcomes

Through this task, the following concepts were practiced:

* Data loading using Pandas
* Data inspection and exploration
* Date and time preprocessing
* Creating calculated columns
* Grouping and aggregation
* Sales and profit analysis
* Data visualization
* Bar charts
* Histograms
* Box plots
* Scatter plots
* Correlation analysis
* Heatmaps

---

## 📝 Conclusion

This task demonstrates how **Python-based data analysis and visualization techniques** can be applied to a real-world Superstore dataset. The analysis helps understand **sales, profit, category performance, discount impact, data distribution, and correlations** among numerical variables.

Overall, the task provides practical experience in **exploratory data analysis (EDA)** and visualization using Pandas, Matplotlib, and Seaborn.
