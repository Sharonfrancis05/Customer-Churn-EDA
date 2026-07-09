# 📊 Customer Churn Exploratory Data Analysis (EDA)

**Telco Customer Churn Dataset | Data Analytics Internship Project**

A complete, professional exploratory data analysis of customer churn for a
telecommunications company. This project identifies *who* churns, *why* they churn,
and provides *data-backed recommendations* to reduce churn — built for internship
submission, GitHub portfolio, and viva/interview walkthroughs.

---

## 📌 Project Overview

Customer churn — when a customer stops doing business with a company — is one of the
costliest problems for subscription-based businesses. This project analyzes the
**IBM Telco Customer Churn dataset** (7,043 customers, 21 attributes) to uncover the
key factors driving churn and translate those findings into actionable business
recommendations.

**Headline result:** 26.6% of customers in this dataset have churned, and churn is
strongly concentrated among customers with **month-to-month contracts**, **short
tenure**, **electronic check payments**, and **no tech support / online security
add-ons**.

## 🎯 Objectives

- Load, clean, and preprocess real-world customer data
- Compute descriptive statistics (mean, median, mode, std dev, quartiles) for key metrics
- Perform univariate and bivariate analysis
- Compare churn rates across customer segments (contract type, payment method, services, demographics)
- Detect outliers using box plots and the IQR method
- Visualize findings with histograms, count plots, box plots, bar charts, and a correlation heatmap
- Derive 8–10 concrete, data-backed business insights
- Provide practical recommendations to reduce churn

## 🗂️ Dataset

| | |
|---|---|
| **Source** | [IBM Telco Customer Churn Dataset](https://github.com/IBM/telco-customer-churn-on-icp4d) |
| **Records** | 7,043 customers (7,032 after cleaning) |
| **Features** | 21 columns — demographics, account info, subscribed services, billing, and churn label |
| **Target variable** | `Churn` (Yes / No) |

Key columns include `gender`, `SeniorCitizen`, `Partner`, `Dependents`, `tenure`,
`Contract`, `InternetService`, `OnlineSecurity`, `TechSupport`, `PaymentMethod`,
`MonthlyCharges`, `TotalCharges`, and `Churn`.

## 🧰 Tools & Libraries

- **Python 3**
- **Pandas** — data manipulation and cleaning
- **NumPy** — numerical computation
- **Matplotlib** — static plotting
- **Seaborn** — statistical visualization
- **Jupyter Notebook** — analysis environment

## 📁 Project Structure
```text
customer-churn-eda/
│
├── data/
│   └── Telco-Customer-Churn.csv        # Raw dataset
│
├── notebooks/
│   └── Customer_Churn_EDA.ipynb        # Main analysis notebook (fully executed)
│
├── images/                             # (optional) exported chart images for README/reports
│
├── reports/                            # (optional) exported PDF/HTML summary reports
│
├── requirements.txt                    # Python dependencies
└── README.md                           # Project documentation (this file)
```

## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd customer-churn-eda
   ```

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate      # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook notebooks/Customer_Churn_EDA.ipynb
   ```

5. **Run all cells** (`Kernel → Restart & Run All`) to reproduce the full analysis.

## 🔍 Analysis Workflow

1. **Dataset Loading & Understanding** — shape, data types, initial structure
2. **Data Cleaning & Preprocessing** — fixed `TotalCharges` (text → numeric), removed
   11 blank-charge rows (new customers with 0 tenure), checked duplicates, relabeled
   `SeniorCitizen`, dropped the non-informative `customerID` column
3. **Descriptive Statistics** — mean, median, mode, std dev, min, max, quartiles for
   `tenure`, `MonthlyCharges`, `TotalCharges`
4. **Univariate Analysis** — churn distribution, numeric histograms, categorical count plots
5. **Bivariate Analysis** — numeric features vs churn (box plots), categorical features vs churn (count plots)
6. **Comparative Churn Analysis** — churn *rate* (%) across contract type, internet
   service, payment method, add-on services, and demographics
7. **Outlier Detection** — box plots + formal IQR method
8. **Correlation Analysis** — heatmap of numeric features vs churn
9. **Business Insights** — 10 data-backed findings
10. **Recommendations & Conclusion**

## 💡 Key Findings (Summary)

| Factor | Finding |
|---|---|
| Overall churn rate | **26.6%** of customers |
| Contract type | Month-to-month: **42.7%** churn vs Two-year: **2.8%** churn |
| Tenure | Churned customers average **~18 months** vs **~38 months** for retained customers |
| Internet service | Fiber optic churns at **41.9%**, nearly double DSL (**19.0%**) |
| Payment method | Electronic check churns at **45.3%**, ~3x higher than automatic payments (~15-17%) |
| Support add-ons | No TechSupport/OnlineSecurity → **~41-42%** churn vs **~15%** with these services |
| Senior citizens | **41.7%** churn vs **23.7%** for non-seniors |
| Household status | No partner/dependents → higher churn than customers with partner/dependents |
| Outliers | **None detected** (IQR method) — churn is behavioral/contractual, not driven by anomalies |

*(Full interpretation of every chart and statistic is included directly inside the notebook.)*

## ✅ Recommendations Snapshot

- Incentivize migration from month-to-month to annual contracts
- Strengthen onboarding and engagement in the first 12–18 months
- Investigate fiber optic pricing/service quality
- Promote automatic payment methods over electronic check
- Bundle or promote TechSupport and OnlineSecurity add-ons
- Build a targeted senior-citizen retention program
- Develop a simple churn early-warning scoring system using the top identified drivers

*(Full explanations for each recommendation are in the notebook's Recommendations section.)*

## 📈 Possible Next Steps

- Build a predictive churn model (Logistic Regression, Random Forest, XGBoost)
- Perform feature engineering (e.g., tenure buckets, service-count features)
- A/B test retention interventions on high-risk segments identified here
- Deploy an interactive dashboard (Power BI / Tableau / Streamlit) for ongoing monitoring

## 👤 Author Notes

This project was built as an internship-level EDA deliverable, structured so every
visualization is followed by a clear, plain-language interpretation — suitable for
non-technical stakeholders, GitHub portfolio review, and viva/interview explanation.

## 📄 License

This project uses the publicly available IBM Telco Customer Churn dataset for
educational and portfolio purposes.
