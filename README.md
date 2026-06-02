# 💳 Credit Risk — Exploratory Data Analysis (EDA)

[![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter)](https://jupyter.org)
[![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=for-the-badge&logo=pandas)](https://pandas.pydata.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> A structured exploratory data analysis project on credit risk data — uncovering patterns in borrower demographics, income, education, and past loan behaviour to identify key default risk indicators.

---

## 📌 About This Project

Credit default prediction is one of the most important problems in the financial industry. Before building predictive models, a thorough **Exploratory Data Analysis (EDA)** is essential to understand data quality, distributions, and relationships between features.

This project performs a complete EDA on a real-world credit dataset, covering data cleaning, univariate and bivariate analysis, outlier treatment, and merging of previous application history — all structured as a step-by-step analytical pipeline.

---

## 📁 Repository Structure

```
Credit-EDA/
├── credit_eda.ipynb           # Main Jupyter Notebook — full EDA pipeline
├── credit.csv                 # Primary credit application dataset
├── previous_applications.csv  # Historical loan application records
├── .gitignore
└── README.md
```

---

## 🔍 EDA Pipeline

### Step 1 — Importing & Cleaning Data (Part 1)
- Loaded `credit.csv` and inspected shape, dtypes, and head
- Identified and removed duplicate records
- Analysed missing value counts across all columns

### Step 2 — Importing & Cleaning Data (Part 2)
- Converted `application_date` to datetime, `income` to numeric
- Flagged missing income values with an indicator column (`income_missing`)
- Filled missing income with **median** to preserve distribution
- Standardised categorical columns (lowercased, stripped whitespace)
- Applied **IQR-based capping** to treat income outliers

### Step 3 — Univariate Analysis
- Income distribution histogram
- Education level bar chart
- Default vs Non-default class balance

### Step 4 — Bivariate & Multivariate Analysis
- Income vs Default (boxplot)
- Default rate by education group
- Feature correlation heatmap (Seaborn, coolwarm palette)

### Step 5 — Previous Application Analysis & Merging
- Loaded `previous_applications.csv`
- Merged with main dataset on `customer_id` (left join)
- Engineered `past_default_count` feature via groupby transform

---

## 💡 Key Insights

- **Income** is a strong differentiator — defaulters tend to have lower and more variable income
- **Education level** correlates with default rate — lower education groups show higher risk
- **Past default history** is a critical engineered feature for downstream modelling
- Class imbalance exists between defaulters and non-defaulters — important for future modelling

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Seaborn](https://img.shields.io/badge/Seaborn-4C9BE8?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/suchismittaa/Credit-EDA.git
cd Credit-EDA

# Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# Launch the notebook
jupyter notebook credit_eda.ipynb
```

---

## 📄 License

This project is licensed under the **MIT License** — you are free to use, modify, and distribute this code, provided that proper credit is given to the original author.

See the [LICENSE](LICENSE) file for full details.

---

## 📬 Connect with Me

**Suchismita Sarkar** — BTech IT, KIIT Bhubaneswar (CGPA: 8.11)

[![Portfolio](https://img.shields.io/badge/🌐_Portfolio-Visit_Now-4f46e5?style=for-the-badge)](https://suchismitasportfolio.netlify.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/suchismitasarkar222/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github)](https://github.com/suchismittaa)

---

<p align="center">
  Made with ❤️ for smarter credit risk analysis — Suchismita Sarkar
</p>
