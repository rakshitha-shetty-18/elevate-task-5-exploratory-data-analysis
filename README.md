# Task 5 – Exploratory Data Analysis (EDA)

## Project Overview
This project focuses on performing Exploratory Data Analysis (EDA) on the Titanic dataset using Python. The objective is to explore the dataset, identify patterns, understand relationships between variables, and extract meaningful insights through statistical analysis and data visualization.

## Objectives
- Understand the structure and characteristics of the dataset.
- Identify and handle missing values.
- Explore data distributions and patterns.
- Analyze relationships between different variables.
- Identify potential outliers.
- Summarize important findings and insights.

## Tools and Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset
The Titanic dataset contains passenger information, including:
- Passenger survival status
- Passenger class
- Gender
- Age
- Ticket fare
- Number of siblings, spouses, parents and children aboard
- Embarkation details

## Data Cleaning
- Filled missing age values using the median.
- Filled missing embarkation values using the mode.
- Filled missing embarkation town values based on embarkation codes.
- Retained the deck column but excluded it from the main analysis due to a high percentage of missing values.
- Examined duplicate records and retained them rather than removing them without sufficient justification.

## Exploratory Data Analysis
The following analyses and visualizations were performed:

### 1. Univariate Analysis
- Survival distribution
- Gender distribution
- Passenger class distribution
- Age distribution
- Fare distribution
- Fare outlier detection using a boxplot and IQR method

### 2. Bivariate Analysis
- Gender vs Survival
- Passenger Class vs Survival
- Age vs Survival

### 3. Multivariate Analysis
- Correlation heatmap
- Age vs Fare scatterplot
- Pairplot of selected numerical variables

## Key Findings
- Out of 891 passengers, 342 survived and 549 did not survive.
- Female passengers had a higher survival rate (74.20%) than male passengers (18.89%).
- First-class passengers had a higher survival rate (62.96%) than third-class passengers (24.24%).
- Most passengers were concentrated around the 20–30 age range.
- The fare distribution was right-skewed.
- Passenger class showed a negative correlation with survival (-0.34).
- Fare showed a weak positive correlation with survival (0.26).

## Project Structure

```text
Task-5-Exploratory-Data-Analysis/
│
├── dataset/
│   └── titanic.csv
│
├── notebook/
│   └── Titanic_EDA_Analysis.ipynb
│
├── report/
│   └── Titanic_EDA_Report.pdf
│
└── README.md
```

## Conclusion
Exploratory Data Analysis helped identify important patterns and relationships in the Titanic dataset. The analysis showed that gender and passenger class were associated with survival outcomes. Statistical exploration and visualizations provided a better understanding of the dataset and helped convert raw data into meaningful insights.

## Author
**Rakshitha HA**  
BCA Student | CMR University| Data Analytics Internship Project – ElevateLabs
