# Customer Churn Analysis — ABC Communications Ltd.

**AnalystLab Africa Consulting | Data Analytics Internship Program — Week 1**

## 📌 Project Overview

This project analyzes customer churn for ABC Communications Ltd., a telecommunications provider, using the [Telco Customer Churn Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) from Kaggle (7,043 customers, 21 attributes).

As a Junior Data Analyst at AnalystLab Africa Consulting, the objective was to investigate why customers churn, identify the highest-risk segments, and deliver actionable, data-backed recommendations to support ABC Communications' customer retention strategy.

## ❓ Business Questions Answered

1. What does the customer base look like?
2. Which segments have the highest churn?
3. Does contract type influence retention?
4. Does tenure affect loyalty?
5. Which services influence churn?
6. Which payment methods have higher churn?
7. What actions should management take?

## 🗂️ Repository Structure

```
├── Customer_Churn_Analysis.ipynb    # Full analysis notebook (Python: pandas, matplotlib, seaborn)
├── Business_Analytics_Report.docx   # Full business report (understanding, analysis, insights, recommendations)
├── Dataset_Inspection_Report.docx   # Detailed technical data inspection report
├── Business_Presentation.pptx       # Executive summary slide deck
├── images/                          # Exported chart images used in the report and deck
└── README.md
```

## 🔍 Methodology

1. **Data Loading & Inspection** — checked dimensions, data types, missing values, and duplicates; cleaned the `TotalCharges` column (11 blank entries for new customers with zero tenure, converted to numeric).
2. **Exploratory & Business Data Analysis** — produced 9 visualizations (3 bar charts, 2 pie charts, 2 histograms, 1 box plot, 1 correlation heatmap), each tied to a specific business question.
3. **Insight Generation** — translated statistical patterns into five business insights, three business risks, and three business opportunities.
4. **Recommendations** — delivered six actionable, prioritized recommendations for management.

## 📊 Key Findings

| Metric | Value |
|---|---|
| Overall churn rate | **26.5%** (1,869 of 7,043 customers) |
| Churn — Month-to-month contracts | ~42-43% |
| Churn — One-year contracts | ~11% |
| Churn — Two-year contracts | ~3% |
| Median tenure — churned customers | ~10 months |
| Median tenure — retained customers | ~38 months |
| Churn — Electronic check payers | ~45% (highest of all payment methods) |

**Top insight:** Contract type is the single strongest churn driver identified — customers on flexible month-to-month plans are over 10x more likely to churn than those on two-year contracts.

## ✅ Recommendations (Summary)

1. Incentivize longer contract commitments (tiered discounts/perks).
2. Migrate electronic check users to automatic payment methods.
3. Launch a structured onboarding program for the first 6 months.
4. Review pricing/value proposition for Fiber optic customers.
5. Build an early-warning churn risk score.
6. Introduce a tenure-based loyalty program.

Full details, charts, and interpretation are available in `Business_Analytics_Report.docx` and `Business_Presentation.pptx`.

## 🛠️ Tools & Libraries

- Python 3
- pandas, numpy
- matplotlib, seaborn
- Jupyter Notebook

## ▶️ How to Run

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Customer_Churn_Analysis.ipynb
```

Download the dataset from [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) and place the CSV file in the project root before running.

## 👤 Author

Data Analytics Intern, AnalystLab Africa Consulting
*Week 1 — Business Analytics Case Study*

---

*This project was completed as part of the AnalystLab Africa Data Analytics Internship Program.*
#AnalystLabAfrica
