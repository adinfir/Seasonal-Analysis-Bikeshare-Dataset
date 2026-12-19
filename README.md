# Bike Sharing Dataset — Seasonal Analysis

## Project Overview

This project explores seasonal bike rental patterns using the Bike Sharing Dataset. The analysis focuses on comparing total and average daily rentals across seasons, examining differences in rental activity between Casual Users and Registered Users, and evaluating seasonal rental performance between 2011 and 2012.

Through this analysis, I aim to understand how bike rental demand varies across seasons, how each user category contributes to seasonal activity, and how rental patterns change from one year to another.

## Business Objectives

This project covers three business cases to explore different aspects of seasonal bike rental patterns.

### Business Case 1: Seasonal Rental Analysis

Objective: Identify which seasons record the highest and lowest total and average daily bike rentals during the 2011–2012 period.

### Business Case 2: Seasonal Rental Patterns by User Category

Objective: Compare the average daily rentals of Casual Users and Registered Users across seasons to understand differences in seasonal usage patterns.

### Business Case 3: Seasonal Rental Comparison Between Years

Objective: Compare average daily bike rentals across seasons between 2011 and 2012 to identify seasonal changes in rental activity.

## Dataset

This project uses the [Bike Sharing Dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset), which contains daily and hourly bike rental records along with information about weather conditions and calendar attributes.

Main Tables Used:

- `day.csv`

Data Scope:

- The analysis covers daily bike rental records from 2011 to 2012.
- The dataset contains 731 daily observations.
- Seasonal comparisons use four categories: Spring, Summer, Fall, and Winter.
- Total rentals are used to compare overall seasonal rental volume, while average daily rentals are used for user-category and year-to-year comparisons.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Tableau

## Analysis Workflow

1. Import Libraries — Import the Python libraries needed for data analysis and visualization.
2. Data Gathering — Load the daily bike rental dataset.
3. Data Understanding — Explore the dataset structure, dimensions, column names, and data types.
4. Data Quality Assessment & Cleaning — Check for missing values, duplicates, and inconsistencies, then handle the identified data quality issues where necessary.
5. Data Preparation — Prepare the data by selecting relevant columns and grouping rental records by season, user category, and year.
6. Exploratory Data Analysis (EDA) — Explore seasonal rental volume, compare user-category activity, and examine seasonal changes between years.
7. Key Insights — Highlight the main findings from each business case.
8. Business Implications — Discuss potential operational considerations based on seasonal rental patterns.

## Key Findings

### Business Case 1: Seasonal Rental Analysis

- Fall recorded the highest total rentals during 2011–2012, with **1,061,129 rentals** and an average of **5,644 rentals per day**.
- Spring recorded the lowest total rentals, with **471,348 rentals** and an average of **2,604 rentals per day**.

### Business Case 2: Seasonal Rental Patterns by User Category

- Registered Users recorded higher average daily rentals than Casual Users across all seasons.
- Both user categories reached their highest average daily rental activity during Fall, with **1,203 Casual Rentals** and **4,442 Registered Rentals** per day.
- Spring recorded the lowest average daily rentals for both categories, with **335 Casual Rentals** and **2,269 Registered Rentals** per day.

### Business Case 3: Seasonal Rental Comparison Between Years

- Average daily rentals in 2012 were higher than in 2011 across all seasons.
- Summer recorded the largest absolute increase, rising from **3,775 rentals per day in 2011** to **6,209 rentals per day in 2012**.
- Fall remained the season with the highest average daily rentals, while Spring recorded the lowest in both 2011 and 2012.

## Dashboard Preview

The dashboard brings together the main findings from the seasonal analysis, covering rental volume, user-category activity, and year-to-year seasonal comparisons.

### Interactive Dashboard

**[View the Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/adin4572/viz/SeasonalAnalysisBikeshareDataset/SeasonalAnalysisBikeshareDataset)**

### Dashboard Screenshot

![Seasonal Analysis Dashboard](Dashboard/Seasonal_Analysis_Bikeshare_Dataset.png)

## Business Implications

The findings offer a few areas worth considering for bike-sharing operations:

- **Seasonal Bike Availability:** Optimize bike availability and operational capacity during Fall to accommodate its consistently higher rental activity.
- **Registered User Retention:** Maintain services and loyalty programs for Registered Users, as this category records higher average daily rentals than Casual Users across all seasons.
- **Casual User Acquisition:** Develop promotions and acquisition programs for Casual Users, particularly during Spring, to encourage greater rental activity from this category.
- **Seasonal Capacity Planning:** Adjust operational planning based on the rental growth observed in 2012, considering the largest absolute increase during Summer and the consistently high rental demand during Fall.

## Repository Structure

```text
Seasonal-Analysis/
├── README.md
├── Seasonal Analysis.ipynb
└── Dashboard/
    └── Seasonal_Analysis_Bikeshare_Dataset.png
```

## Conclusion

This project provides an overview of seasonal bike rental patterns by examining total rental volume, differences between user categories, and changes in average daily rentals between 2011 and 2012.

The analysis highlights Fall as the season with the highest rental activity, while Spring records the lowest. Registered Users consistently contribute higher average daily rentals than Casual Users, and all seasons show increased average daily rentals in 2012 compared with 2011.

These findings provide useful insights for seasonal demand planning, user engagement strategies, and operational capacity adjustments.

## Project Category

Data Analysis | Transportation | Seasonal Analysis

Dataset: Bike Sharing Dataset (UCI Machine Learning Repository)
