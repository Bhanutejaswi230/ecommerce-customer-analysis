# E-Commerce Customer Behavior Analysis
## Overview

This project analyzes customer purchasing behavior in an e-commerce dataset using Python.
The goal is to explore customer demographics, purchasing patterns, and spending trends to understand how different factors influence buying decisions.

The analysis includes data loading, cleaning, exploratory data analysis (EDA), and visualization using Python libraries.

---

## Dataset

The dataset contains **1000 customer records** with information about:

* Customer demographics (Age, Gender, Income Level, Education)
* Shopping behavior (Purchase Category, Purchase Amount, Frequency)
* Customer engagement (Social Media Influence, Ads Engagement)
* Satisfaction and loyalty metrics
* Payment methods and devices used for shopping

Total columns: **28 features**

Some important columns:

* Age
* Gender
* Income_Level
* Purchase_Category
* Purchase_Amount
* Frequency_of_Purchase
* Customer_Satisfaction
* Device_Used_for_Shopping
* Payment_Method
* Purchase_Intent

---

## Tools & Technologies

* Python
* Pandas
* Matplotlib
* Google Colab
* CSV Dataset

Libraries used:

```python
import pandas as pd
import matplotlib.pyplot as plt
```

---

## Project Workflow

### 1. Data Loading

The dataset is uploaded and loaded using Pandas.

```python
data = pd.read_csv("E.commerce.csv.csv")
```

---

### 2. Data Exploration

Basic dataset inspection:

* `data.head()`
* `data.columns`
* `data.info()`
* `data.describe()`

This helps understand the dataset structure, datatypes, and statistics.

---

### 3. Data Cleaning

Handling missing values:

```python
data = data.dropna()
```

Cleaning the **Purchase Amount column** by removing `$` symbols and converting to numeric:

```python
data["Purchase_Amount"] = data["Purchase_Amount"].replace('[\$,]', '', regex=True)
data["Purchase_Amount"] = pd.to_numeric(data["Purchase_Amount"])
```

---

## Exploratory Data Analysis (EDA)

### 1. Purchase Category Distribution

Shows which product categories customers buy the most.

```python
category_counts = data["Purchase_Category"].value_counts()
category_counts.plot(kind="bar")
```

Insight:

* Categories like **Furniture, Electronics, and Health Products** are frequently purchased.

---

### 2. Average Spending per Category

Calculates the average purchase amount for each category.

```python
spending = data.groupby("Purchase_Category")["Purchase_Amount"].mean()
spending.plot(kind="bar")
```

Insight:

* Categories like **Software & Apps, Health Care, and Jewelry** have higher average spending.

---

### 3. Gender vs Spending

Analyzes how spending differs between male and female customers.

```python
gender_spending = data.groupby("Gender")["Purchase_Amount"].mean()
gender_spending.plot(kind="bar")
```

Insight:

* Helps identify gender-based purchasing trends.

---

### 4. Income Level vs Spending

Shows how income level affects average purchase amount.

```python
income_spending = data.groupby("Income_Level")["Purchase_Amount"].mean()
income_spending.plot(kind="bar")
```

Insight:

* Higher income customers generally spend more.

---

### 5. Customer Satisfaction Distribution

Visualizes satisfaction ratings.

```python
data["Customer_Satisfaction"].value_counts().plot(kind="bar")
```

Insight:

* Most ratings fall between **5–8**, indicating moderate to high satisfaction.

---

## Key Insights

* Customer spending varies across product categories.
* Higher income levels correlate with higher purchase amounts.
* Certain categories generate significantly higher average spending.
* Customer satisfaction levels show mostly positive feedback.

---

## How to Run the Project

1. Clone the repository

```bash
git clone https://github.com/your-username/ecommerce-customer-analysis.git
```

2. Install required libraries

```bash
pip install pandas matplotlib
```

3. Run the notebook or Python script

```bash
python analysis.py
```

or open the notebook in **Google Colab / Jupyter Notebook**.

---

## Project Structure

```
Ecommerce-Customer-Analysis
│
├── data/
│   └── E.commerce.csv
│
├── notebooks/
│   └── ecommerce_analysis.ipynb
│
├── images/
│   └── charts
│
└── README.md
```

---

## Future Improvements

* Add **Power BI dashboard**
* Build **customer segmentation model**
* Perform **predictive analysis**
* Apply **machine learning for purchase prediction**

---

## Author

**Bhanu Tejaswi**
Data Science Student
