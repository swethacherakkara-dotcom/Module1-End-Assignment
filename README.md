# Module1-End-Assignment

# Healthcare Data Analysis and Insights

An end-to-end Microsoft Excel analytics project that cleans, transforms, integrates, and visualizes healthcare records across **Medical Examinations**, **Hospitalization Details**, and **Customer Names** to uncover insights into patient health profiles, medical histories, and healthcare costs.

---

## Problem Statement

The healthcare industry generates vast amounts of data daily, providing valuable insights for healthcare providers and policymakers to improve patient care, allocate resources effectively, and manage healthcare costs. This project analyzes a comprehensive healthcare dataset comprising medical examinations, hospitalization details, and customer profiles to extract actionable insights through rigorous data cleaning, transformation, exploration, and interactive visualization.


### 1. Data Cleaning
* Audited missing values marked with `?` in each column of the **Medical Examinations** and **Hospitalization Details** tables.
* Imputed missing values in `month` with **`Sep`** and in `year` with the **column average rounded to the nearest integer**.
* Identified the most frequently occurring values (mode) in `smoker`, `Hospital tier`, and `City tier` and filled missing entries accordingly.
* Handled missing values in `State ID` by filling them with **`Unknown`**.

### 2. Data Transformation
* **Name Parsing:** Split the `names` column in the **Customer Names** table into three columns: `Title`, `First Name`, and `Last Name`.
* **Numeric Conversion:** Converted `NumberOfMajorSurgeries` in **Medical Examinations** to numerical values by replacing non-numeric characters with meaningful integers.
* **Consistency Checks:** Audited `Heart Issues` and `smoker` columns for formatting/label inconsistencies and standardized them.
* **BMI Categorization (`Weight Status`):**

  | BMI Range | Weight Status |
  | :--- | :--- |
  | Below 18.5 | Underweight |
  | 18.5 – 24.9 | Normal Weight |
  | 25.0 – 29.9 | Overweight |
  | 30.0 and Above | Obesity |

* **HbA1C Categorization (`Diabetes Status`):**

  | HbA1C Range | Diabetes Status |
  | :--- | :--- |
  | Below 5.7 | Normal |
  | 5.7 – 6.4 | Prediabetes |
  | 6.5 and Above | Diabetes |

* **Date of Birth:** Merged `year`, `month`, and `date` in **Hospitalization Details** into a single `Date of Birth` column formatted as `DD-MMM-YYYY`.
* **Age Calculation:** Calculated each customer's `Age` from `Date of Birth` relative to **`8 June 2023`**.
* **Currency Formatting:** Formatted the `charges` column as US currency (`$`).

### 3. Data Integration, Analysis & Visualization
* **Unified Sheet (`Healthcare`):** Combined all three tables into a single sheet using **`Customer ID`** as the common key via **`VLOOKUP`**.
* **Retained Columns:** `Customer ID`, `First Name`, `BMI`, `HBA1C`, `Heart Issues`, `Any Transplants`, `Cancer history`, `NumberOfMajorSurgeries`, `smoker`, `Weight Status`, `Diabetes Status`, `Date of Birth`, `charges`, `Hospital tier`, `City tier`, `State ID`, `Age`.
* **Pivot Tables & Charts:**
  * **Pie / Donut Charts:**
    * Distribution of cancer history among smokers and non-smokers.
    * Total number of major surgeries and average HbA1C for patients with vs. without a history of transplants.
  * **Column / Bar Charts:**
    * Healthcare charges variation across different weight statuses and diabetes statuses.
    * Comparison of average charges for each hospital tier within different states.
  * **Line / Scatter Plots:**
    * Correlation between `Age` and both `BMI` and `HbA1C`.
    * Relationship between `Age` and healthcare `charges`.

---

## Interactive Dashboard

Consolidated all visualizations into a balanced, interactive **Dashboard** sheet featuring:
* **Slicers:** `Weight Status` and `Diabetes Status`, connected across all PivotTables to dynamically filter health outcomes and healthcare charges.
* **Layout:** Balanced grid layout with gridlines disabled, uniform chart sizing, and descriptive, insight-led titles.

  
> `![Healthcare Dashboard](assets/dashboard-preview.png)`

---


---

## Repository Structure

```text
healthcare-data-analysis/
├── data/                        # Raw/cleaned dataset (if included)
├── workbook/                    # Final Excel workbook (.xlsx)
├── assets/                      # Dashboard & chart screenshots (.png)
│   └── dashboard-preview.png
└── README.md

```

---

## Tools & Skills Used

* **Microsoft Excel** — `VLOOKUP`, PivotTables, PivotCharts, Slicers, Custom Date/Currency Formatting, Logical & Date Formulas
* **Data Analytics** — Data Cleaning, Imputation, Feature Engineering, Exploratory Data Analysis (EDA), Dashboard Design

---



```

