# E-Commerce-Data-Analytics-and-Preprocessing
Python EDA project analyzing customer behavior, including data cleaning, visualization, and feature engineering using Pandas, Matplotlib, and Seaborn.

## E-Commerce Customer Behavior Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-orange)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-green)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-red)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Visualization-purple)

---

## Project Overview
This project performs **Exploratory Data Analysis (EDA)** on an E-Commerce customer shopping dataset to uncover patterns in customer behavior, product pricing, and purchasing trends.

The analysis focuses on **data cleaning, preprocessing, visualization, and feature engineering** to generate insights about customer demographics, product categories, and pricing distribution.

The goal is to transform raw data into meaningful insights that can help businesses make **data-driven decisions**.

---

## Dataset Information
The dataset contains **2010 records and 12 columns** including customer information and product related attributes.

Key dataset features:

- CustomerAge
- CustomerGender
- CustomerLocation
- CustomerTenure
- ProductCategory
- ProductPrice
- ProductRating
- PaymentMethod
- DeliveryType
- ReturnStatus

---

## Project Structure

```
E-Commerce-Customer-Behavior-Analysis
│
├── data
│   └── ecommerce_dataset.csv
│
├── notebooks
│   └── EDA_Analysis.ipynb
│
├── images
│   ├── price_distribution.png
│   ├── age_group_distribution.png
│   └── correlation_heatmap.png
│
├── cleaned_data
│   └── Cleaned_Dataset2.csv
│
└── README.md
```

---

## Data Preprocessing Steps

### Data Cleaning
- Loaded dataset using **Pandas**
- Checked dataset structure and summary statistics
- Handled missing values using **median imputation**

### Duplicate Detection
- Identified duplicate rows
- Removed duplicates to maintain data quality

### Outlier Detection
- Applied **IQR method** to detect extreme values
- Visualized outliers using **boxplots**

### Categorical Data Standardization
- Converted text to lowercase
- Removed unnecessary spaces for consistency

---

## Feature Engineering

New features were created to improve analysis:

### AgeGroup
Customers categorized into:
- Teen
- Young Adult
- Adult
- Middle Age
- Senior

### PriceSegment
Products categorized into:
- Low
- Medium
- High
- Premium
- Luxury

### TenureCategory
Customer tenure categorized into:
- New
- 0–1 Year
- 1–2 Years
- 2–5 Years
- Long Term

---

## Data Visualizations

The project includes several visualizations to understand the dataset:

- Product Price Distribution
- Missing Value Analysis
- Customer Age Group Distribution
- Product Price Segment Distribution
- Outlier Detection Boxplots
- Correlation Heatmap

These visualizations reveal important relationships between variables.

---

## Key Insights

- Most products fall within the **low to medium price range**
- Customers aged **25–40 dominate purchasing activity**
- Product price distribution shows **right skewness**
- Some extreme values exist in product prices
- Certain numerical variables show moderate correlations

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Future Improvements

- Build **predictive models for customer purchase behavior**
- Develop **interactive dashboards using Power BI**
- Perform **advanced customer segmentation using machine learning**

---

## Author

**Pranali Chougule**  
Data Analyst
