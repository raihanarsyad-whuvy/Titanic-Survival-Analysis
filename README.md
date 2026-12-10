# Titanic Passenger Survival Analysis

## Project Overview

This project explores the Titanic passenger dataset from Kaggle to identify the characteristics of passengers who were more likely to survive the disaster.

The analysis focuses on gender, passenger class, age groups, and the relationship between gender and passenger class.

## Business Question

What kind of passengers were more likely to survive the Titanic disaster?

## Objectives

- Inspect and understand the dataset.
- Identify missing values and perform data cleaning.
- Analyze survival rates by gender, passenger class, and age group.
- Create visualizations using Matplotlib and Seaborn.
- Generate meaningful insights from the data.

## Dataset

Source: [Kaggle Titanic Competition](https://www.kaggle.com/c/titanic/data)

Dataset: `train.csv`

- 891 passenger records
- 12 columns
- 3 columns containing missing values

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Data Cleaning

- Filled missing Age values using median values grouped by gender and passenger class.
- Filled missing Embarked values using the mode.
- Retained Cabin for potential future analysis because of its high percentage of missing values.

## Key Findings

| Analysis | Survival Rate |
|---|---:|
| Female | 74.20% |
| Male | 18.89% |
| First Class | 62.96% |
| Second Class | 47.28% |
| Third Class | 24.24% |
| Child | 57.97% |

Female passengers in first class had a survival rate of 96.81%.

## Conclusion

The analysis indicates that gender, passenger class, and age were associated with survival outcomes.

Female passengers, first-class passengers, and children generally had higher survival rates in the dataset.

## Project Structure

```text
Titanic-Survival-Analysis/
├── data/
├── notebooks/
├── visualizations/
├── reports/
└── README.md
```

## Author

Data Analyst Portfolio Project

Dataset Source

https://www.kaggle.com/c/titanic/data
https://roadmap.sh/projects/titanic-eda-python