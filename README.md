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

### Loading the Dataset
Imported the required Python libraries and loaded the CSV dataset using Pandas.
```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.read_csv('Telco-Customer-Churn.csv')
```

### Understanding Dataset Information

Used df.info() to examine the dataset structure, column names, number of records, non-null values, and data types.
```
df.info()
```

### Handling Blank Values and Converting Data Types

The TotalCharges column was initially stored as a string data type. Blank string values were replaced with zero, and the column was converted into float format.
```
df["TotalCharges"] = df["TotalCharges"].replace(" ", "0")
df["TotalCharges"] = df["TotalCharges"].astype("float")
```

### Checking Missing Values

Checked the total number of missing values present in the dataset.
```
df.isnull().sum().sum()
```
Result: 0 missing values.

### Generating Descriptive Statistics

Used the describe() function to generate statistical summaries of numerical columns.
```
df.describe()
```

### Checking Duplicate Records

Checked whether any customer IDs were duplicated.
```
df["customerID"].duplicated().sum()
```
Result: 0 duplicate customer IDs.

### Converting SeniorCitizen Values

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

## Exploratory Data Analysis (EDA)

After completing the initial data cleaning and preprocessing, I performed different analyses to understand customer churn patterns.

## 1: Overall Customer Churn Analysis

Objective:
To identify the number of customers who have stayed with the company and those who have discontinued its services.

Python Code:
```
ax = sns.countplot(x='Churn', data=df)

ax.bar_label(ax.containers[0])

plt.title("Count of customers by Churn")

plt.show()
```
Analysis:
Created a count plot to compare the number of churned and non-churned customers.

Finding:
The visualization shows that the majority of customers have continued using the company's services, while a considerable number of customers have discontinued their subscriptions.

## 2: Percentage of Churned Customers

Objective:
To calculate the percentage distribution of customers based on their churn status.

Python Code:
```
plt.figure(figsize=(3,4))

gb = df.groupby("Churn").agg({'Churn': "count"})

plt.pie(
    gb['Churn'],
    labels=gb.index,
    autopct="%1.2f%%"
)

plt.title("Percentage of churned customers", fontsize=10)

plt.show()
```
Finding:
26.54% of customers have churned.
73.46% of customers have not churned.
This indicates that approximately one out of every four customers has discontinued the company's services.

## 3: Customer Churn by Gender

Objective:
To understand whether customer churn patterns differ between male and female customers.

Python Code:
```
plt.figure(figsize=(3,3))

sns.countplot(
    x="gender",
    data=df,
    hue="Churn"
)

plt.title("Churn by Gender")

plt.show()
```
Finding:
Both male and female customers demonstrate broadly similar churn patterns. Gender does not appear to be a major distinguishing factor in this analysis.

## 4: Customer Distribution by Senior Citizen Status

Objective:
To identify the number of senior citizen and non-senior citizen customers in the dataset.

Python Code:
```
plt.figure(figsize=(3,3))

ax = sns.countplot(
    x="SeniorCitizen",
    data=df
)

ax.bar_label(ax.containers[0])

plt.title("Count of Customers by Senior Citizen")

plt.show()
```

Finding:
The dataset contains considerably more non-senior citizen customers compared to senior citizen customers.

## 5: Customer Churn by Senior Citizen Status

Objective:
To compare the percentage of churned and non-churned customers between senior citizens and non-senior citizens.

Python Code:
```
churn_pct = pd.crosstab(
    df['SeniorCitizen'],
    df['Churn'],
    normalize='index'
) * 100

ax = churn_pct.plot(
    kind='bar',
    stacked=True,
    figsize=(4, 4),
    colormap='Set2'
)

for container in ax.containers:
    labels = [
        f'{v:.1f}%' if v > 0 else ''
        for v in container.datavalues
    ]

    ax.bar_label(
        container,
        labels=labels,
        label_type='center'
    )

plt.title('Churn by SeniorCitizen (%)')
plt.xlabel('Senior Citizen')
plt.ylabel('Percentage (%)')
plt.xticks(rotation=0)
plt.legend(title='Churn')
plt.tight_layout()
plt.show()
```

Finding:
A greater percentage of customers in the senior citizen category have churned compared to non-senior citizens.
This suggests that senior citizens may require additional attention from the company's customer retention team.

## 6: Customer Tenure Analysis

Objective:
To understand the relationship between customer tenure and churn and identify whether customers with shorter or longer service durations are more likely to leave.

Python Code:
```
plt.figure(figsize=(9,4))

sns.histplot(
    x="tenure",
    data=df,
    bins=72,
    hue="Churn"
)

plt.show()
```
Finding:
Customers who have used the company's services for longer periods are more likely to remain with the company.
Customers with shorter tenure, particularly those who have used the services for one or two months, demonstrate higher churn.
This highlights the importance of retaining newly acquired customers.

## 7: Customer Churn by Contract Type

Objective:
To analyze customer churn across different contract categories and identify which contract type has a higher number of churned customers.

Python Code:
```
plt.figure(figsize=(3,3))

ax = sns.countplot(
    x="Contract",
    data=df,
    hue="Churn"
)

ax.bar_label(ax.containers[0])

plt.title("Count of Customers by Contract")

plt.show()
```
Finding:
Customers with month-to-month contracts show a higher number of churned customers compared to customers with one-year and two-year contracts.
Longer-term contracts appear to be associated with better customer retention.

## 8: Exploring Dataset Columns

Objective:
To display all the available columns and identify service-related variables for further analysis.

Python Code:
```
df.columns.values
```
Finding:
Identified the service-related columns that can be used to examine customer churn patterns, including phone services, internet services, online security, technical support, and streaming services.

## 9: Customer Churn Across Different Services

Objective:
To examine customer churn across different subscribed services and identify service categories associated with higher customer churn.

#### Services Analyzed:

* PhoneService
* MultipleLines
* InternetService
* OnlineSecurity
* OnlineBackup
* DeviceProtection
* TechSupport
* StreamingTV
* StreamingMovies

Python Code:
```
cols = [
    'PhoneService',
    'MultipleLines',
    'InternetService',
    'OnlineSecurity',
    'OnlineBackup',
    'DeviceProtection',
    'TechSupport',
    'StreamingTV',
    'StreamingMovies'
]

fig, axes = plt.subplots(3, 3, figsize=(18, 12))

for col, ax in zip(cols, axes.flatten()):

    sns.countplot(
        x=col,
        data=df,
        ax=ax,
        hue=df["Churn"]
    )

    ax.set_title(f'{col} Distribution')
    ax.set_xlabel(col)
    ax.set_ylabel('Count')
    ax.tick_params(axis='x', rotation=30)

plt.tight_layout()
plt.show()
```
Findings:
Customers without Online Security show noticeably higher churn.
Customers without Tech Support demonstrate higher churn.
Fiber Optic internet users contribute to a higher number of churned customers compared to DSL users.
The other service visualizations help compare churn patterns across phone, backup, device protection, and streaming services.
These observations suggest that additional security and technical support services may be important when examining customer retention.

## 10: Customer Churn by Payment Method

Objective:
To examine the relationship between different payment methods and customer churn and identify which payment category has a higher number of churned customers.

Python Code:
```
plt.figure(figsize=(6,3))

ax = sns.countplot(
    x="PaymentMethod",
    data=df,
    hue="Churn"
)

ax.bar_label(ax.containers[0])
ax.bar_label(ax.containers[1])

plt.title("Count of Customers by PaymentMethod")

plt.xticks(rotation=45)

plt.show()
```
Finding:
Customers using Electronic Check show a higher number of churned customers compared to other payment methods, according to the observation in this analysis.
This suggests that payment methods and billing experiences deserve further investigation when studying customer churn.

## Key Findings and Business Insights

After performing Exploratory Data Analysis, the following important observations were identified:

1. Overall Churn: Approximately 26.54% of customers have discontinued the company's services.
2. Gender: Male and female customers demonstrate broadly similar churn patterns.
3. Senior Citizens: A greater percentage of senior citizen customers have churned compared to non-senior citizens.
4. Customer Tenure: Customers with shorter tenure, particularly those who have used the services for one or two months, show higher churn.
5. Contract Type: Month-to-month contract customers show a higher number of churned customers compared to customers with longer-term contracts.
6. Internet Service: Fiber Optic internet users contribute to a higher number of churned customers compared to DSL users.
7. Online Security: Customers without Online Security services demonstrate noticeably higher churn.
8. Technical Support: Customers without Tech Support services demonstrate higher churn.
9. Payment Method: Electronic Check users show a higher number of churned customers compared to other payment methods.
10. Additional Services: Different service categories demonstrate varying churn patterns, providing further opportunities to investigate customer behavior.

## Conclusion

The Telco Customer Churn Analysis project helped me understand customer behavior and identify important factors associated with customer churn using Exploratory Data Analysis techniques in Python.

The analysis revealed that approximately 26.54% of customers have discontinued the company's services. Customer tenure, contract type, senior citizen status, internet service, additional subscriptions, and payment methods showed important patterns related to churn.

Customers with shorter tenure and month-to-month contracts demonstrated notable churn patterns. Additionally, customers without Online Security and Tech Support services showed higher churn, while Fiber Optic internet users contributed to a higher number of churned customers compared to DSL users.

Based on these observations, the company should focus on improving the initial customer experience, strengthening technical support, offering valuable additional services, and investigating customer concerns related to different internet services and payment methods.

Overall, this project demonstrates how Exploratory Data Analysis can help transform raw customer data into meaningful business insights and support better customer retention strategies.

## Skills Demonstrated

Through this project, I practiced and demonstrated the following skills:

* Python Programming
* Data Cleaning and Preprocessing
* Exploratory Data Analysis (EDA)
* Data Manipulation Using Pandas
* Numerical Analysis Using NumPy
* Data Visualization
* Statistical Analysis
* Data Interpretation
* Business Insight Generation
* Customer Churn Analysis

## How to Run This Project

Follow these steps to run the project on your local machine:

Step 1: Clone this repository.
```
git clone YOUR_GITHUB_REPOSITORY_URL
```
Step 2: Navigate to the project folder.
```
cd Telco-Customer-Churn-Analysis
```
Step 3: Install the required Python libraries.
```
pip install pandas numpy matplotlib seaborn jupyter
```
Step 4: Open Jupyter Notebook.
```
jupyter notebook
```
Step 5: Open Telco_customer_churn Analysis.ipynb and run the notebook cells.

Note: Keep the CSV dataset in the same folder as the Jupyter Notebook so that the dataset can be loaded successfully.

Project Type: Exploratory Data Analysis (EDA)

Domain: Telecommunications

Language: Python

## Author - Tushar Sharma

Welcome to my portfolio project repository.

This project is part of my Data Analytics portfolio and reflects my passion for transforming raw data into meaningful insights that support informed decision-making. Through my projects, I focus on solving real-world business problems by analyzing data, identifying trends, and presenting actionable insights.

Each project is designed to strengthen my analytical thinking, problem-solving abilities, and technical skills while working with practical business scenarios. I enjoy exploring datasets, understanding the story behind the data, and converting complex information into clear and valuable business insights.

To achieve this, I utilize industry-relevant tools and technologies, including:

- Microsoft Excel
- Power BI
- Tableau
- SQL
- Python

My goal is to continuously improve my expertise in data analytics, business intelligence, data cleaning, data exploration, dashboard development, reporting, and data visualization while building projects that demonstrate both technical proficiency and business understanding.


This portfolio represents my ongoing learning journey and commitment to becoming a skilled Data Analyst. Every project contributes to expanding my knowledge, refining my analytical approach, and gaining hands-on experience with real-world data.

### Connect With Me

📧 **Email:** tusharsharma.officially@gmail.com
🔗 **LinkedIn:** www.linkedin.com/in/heistushar

I am always open to connecting with fellow data professionals, recruiters, hiring managers, and analytics enthusiasts. Whether you would like to discuss a project, share feedback, exchange ideas, or explore collaboration opportunities, I would be happy to connect.

Thank you for taking the time to review my work. I appreciate your interest and look forward to connecting with professionals who share a passion for data, analytics, and continuous learning.








