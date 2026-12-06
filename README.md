# Telco Customer Churn Analysis Using Python
<p align="center">
  <img src="https://github.com/tusharsharmaofficially-bit/Telco-Customer-Churn-Python-Analysis/blob/main/Logo.png.png" width="500" alt="Telco Customer Churn Logo">
</p>

## Overview
Customer churn is one of the major challenges faced by telecommunications companies. It refers to customers discontinuing or cancelling the services provided by a company.

The main purpose of this project is to analyze customer data and understand the factors associated with customer churn.

In this project, I performed Exploratory Data Analysis (EDA) on a Telco Customer Churn dataset using Python. The dataset contains 7,043 customer records and 21 columns, including customer demographics, subscribed services, contract details, payment methods, monthly charges, total charges, and churn status.

Using Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn, I explored customer information, performed data cleaning, generated statistical summaries, and created different visualizations to identify patterns in customer behavior.

The analysis focuses on understanding which customer categories are more likely to leave the company and identifying factors that may influence customer retention.

## Objectives

1. To understand the structure and characteristics of the telecommunications customer dataset.
2. To perform data cleaning and preprocessing to make the dataset suitable for analysis.
3. To identify and handle blank values and incorrect data types.
4. To check for missing values and duplicate customer records.
5. To perform descriptive statistical analysis on numerical columns.
6. To calculate and understand the overall customer churn percentage.
7. To analyze customer churn based on demographic characteristics such as gender and senior citizen status.
8. To examine the relationship between customer tenure and churn.
9. To analyze customer churn across different contract types.
10. To investigate how different subscribed services are associated with customer churn.
11. To analyze customer churn based on different payment methods.
12. To generate meaningful business insights that can help improve customer retention.

## Dataset

The data for this project is sourced from the Kaggle dataset:

- **Dataset Link:** [Telco Customer Churn Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

## Technologies and Libraries Used

The following Python libraries were used in this project:

#### Technology / Library : Purpose

Python : Programming language used for analysis.

Jupyter Notebook : Environment used to write and execute Python code.

Pandas : Data manipulation, cleaning, and analysis.

NumPy : Numerical operations.

Matplotlib : Data visualization.

Seaborn : Statistical data visualization.

## Data Cleaning and Preprocessing

Before performing Exploratory Data Analysis, I examined and prepared the dataset for analysis.
The following data cleaning steps were performed:

#### Loading the Dataset
Imported the required Python libraries and loaded the CSV dataset using Pandas.
```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.read_csv('Telco-Customer-Churn.csv')
```

#### Understanding Dataset Information

Used df.info() to examine the dataset structure, column names, number of records, non-null values, and data types.
```
df.info()
```

#### Handling Blank Values and Converting Data Types

The TotalCharges column was initially stored as a string data type. Blank string values were replaced with zero, and the column was converted into float format.
```
df["TotalCharges"] = df["TotalCharges"].replace(" ", "0")
df["TotalCharges"] = df["TotalCharges"].astype("float")
```

#### Checking Missing Values

Checked the total number of missing values present in the dataset.
```
df.isnull().sum().sum()
```
Result: 0 missing values.

#### Generating Descriptive Statistics

Used the describe() function to generate statistical summaries of numerical columns.
```
df.describe()
```

#### Checking Duplicate Records

Checked whether any customer IDs were duplicated.
```
df["customerID"].duplicated().sum()
```
Result: 0 duplicate customer IDs.

#### Converting SeniorCitizen Values

Converted numerical values in the SeniorCitizen column into understandable categorical values.
1 = Yes
0 = No
```
def conv(value):
    if value == 1:
        return "yes"
    else:
        return "no"

df['SeniorCitizen'] = df["SeniorCitizen"].apply(conv)
```






