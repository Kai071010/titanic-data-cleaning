# 🚢 Titanic: End-to-End Data Cleaning & Feature Engineering

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Manipulation-150458.svg)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243.svg)

## 📌 Project Overview & Business Value
Raw real-world datasets rarely arrive ready for modeling—they often contain missing records, inconsistent formatting, extreme outliers, and inefficient data types that degrade analytical accuracy and inflate computational costs. 

In this project, I executed a structured preprocessing and feature engineering pipeline on the classic **Titanic dataset (891 passenger records)**. By systematically resolving data quality issues, engineering domain-specific features, and optimizing memory footprint, this workflow transforms noisy raw logs into a reliable, production-ready dataset suitable for downstream exploratory data analysis (EDA) and machine learning classification.

---

## 🛠️ Tech Stack
* **Core Language:** Python
* **Data Manipulation & Analysis:** `pandas`, `NumPy`
* **Text Parsing:** Regular Expressions (`regex`)

---

## ⚙️ Data Preprocessing & Feature Engineering Pipeline

### 1. Data Integrity & Missing Value Imputation
* **Audit & Pruning:** Conducted a comprehensive null-value assessment using `.isna()`. Removed the `Cabin` feature due to excessive sparsity (>77% missing values) to prevent introducing noise.
* **Statistical Imputation:** Preserved sample size by imputing missing `Age` values (177 records) with the **median** (robust against skewed distributions) and filling missing `Embarked` entries with the **mode**.
* **Deduplication:** Verified record uniqueness and eliminated redundant rows via `.drop_duplicates()`.

### 2. Feature Engineering & Text Extraction
* **Regex Title Parsing:** Extracted social titles (`Mr`, `Mrs`, `Miss`, `Master`, etc.) from unstructured `Name` strings using regular expressions, capturing demographic and socioeconomic signals hidden in raw text.
* **Discretization & Binning:** 
  * Segmented continuous `Age` data into interpretable demographic cohorts using `pd.cut()`.
  * Partitioned `Fare` into equal-sized quantile tiers via `pd.qcut()` to capture ticket class pricing dynamics.

### 3. Data Standardization & Encoding
* **Schema & Value Mapping:** Standardized column labels with `.rename()` and mapped categorical values (`map`, `replace`) to ensure readable, consistent representations (e.g., binary gender encoding and full port names).
* **One-Hot Encoding:** Applied `pd.get_dummies()` to the port of embarkation, converting nominal categories into machine-learning-ready binary features.

### 4. Outlier Treatment & Memory Optimization
* **Outlier Capping (Winsorization):** Addressed extreme skewness in `Fare` by capping values at $\mu + 3\sigma$ (`mean + 3 * std`) rather than discarding valid passenger records—retaining full dataset volume while neutralizing distortion.
* **Memory Footprint Reduction:** Cast low-cardinality string columns to `category` dtypes and benchmarked RAM consumption before and after conversion to improve pipeline scalability.

---

## 📊 Key Results & Impact
* **100% Analysis-Ready Schema:** Delivered a clean, zero-null, numerically encoded dataset across all **891 passenger records** without losing valuable observations to row deletion.
* **Imputation & Retention:** Successfully recovered **177 missing `Age` records** via median imputation and preserved high-fare outliers through statistical capping.
* **Performance Efficiency:** Reduced DataFrame memory usage by **[Insert % or KB saved from Task 16]** through categorical type optimization.

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/titanic-data-cleaning.git](https://github.com/your-username/titanic-data-cleaning.git)
