# Healthcare Claims Fraud, Waste & Abuse Detection

### Identifying High-Risk Providers & Recoverable Spend

This project focuses on detecting potential Fraud, Waste, and Abuse (FWA) in healthcare claims data. The goal is to identify high-risk providers, estimate recoverable spend, and help prioritize investigation efforts.

---

## Business Problem

Health insurers lose significant money every year due to overbilling, upcoding, unbundling, and fraud. A small number of providers usually drive most of the financial leakage. Without systematic detection, the company continues paying inflated or fabricated claims.

This project builds a data-driven system that flags abnormal billing behavior at the provider level and quantifies potential recoverable amount.

---

## Project Objective

- Detect providers with statistically abnormal billing patterns
- Estimate recoverable spend
- Rank high-risk providers for investigation prioritization
- Present insights through an interactive Power BI dashboard

---

## Data Sources

- Train.csv (Provider + Potential Fraud label)
- Beneficiarydata.csv
- Inpatientdata.csv
- Outpatientdata.csv

**Dataset Source:** Medicare Provider Fraud Detection Dataset (Mendeley)

---

## Tools Used

- **Python** (Pandas, NumPy) – Data cleaning, feature engineering & risk scoring
- **Power BI** – Interactive dashboard and visualization
- **Excel / Power Query** – Supporting data preparation

---

## Analysis Approach

1. Data cleaning and quality checks
2. Merging Inpatient and Outpatient claims
3. Feature engineering (High Claim Flag, Claims per Patient, Risk Score)
4. Provider-level aggregation
5. Anomaly detection using statistical thresholds (95th percentile)
6. Estimation of Recoverable Spend
7. Ranking of high-risk providers
8. Dashboard development in Power BI

---

## Key Business Questions

1. Which providers show statistically abnormal billing behavior?
2. How much potential recoverable spend is associated with high-risk providers?
3. What is the concentration of leakage among the top providers?
4. Which providers should be prioritized for investigation first?
5. Is there a meaningful difference between Fraud and Non-Fraud providers?
6. How do Average Claim Amount and Claims per Patient relate to risk?
7. Can a Risk Score help prioritize better than the binary Fraud label?

---

## Key Findings

- Total Estimated Recoverable Spend: **$523.23 Million**
- High-Risk Providers Identified: **82**
- Fraud Rate: **9.4%**
- Risk is highly concentrated among the top providers
- Focusing on the top 10–15 providers can improve recovery efficiency

---

## Dashboard

The Power BI dashboard contains three pages:

- **Executive Summary** → High-level KPIs and Top 10 High-Risk Providers
- **Provider Investigation** → Detailed provider table + scatter analysis
- **Recommendations** → Actionable investigation priorities

---

## Recommendations

1. Immediately investigate the Top 10 providers by Estimated Recoverable Spend
2. Prioritize providers with Risk Score ≥ 2
3. Shift from random claim review to risk-based prioritization
4. Continuously monitor providers entering the high-risk zone

---

## Limitations

- Limited control for provider specialty and case-mix
- Recoverable Spend is an estimate (not confirmed overpayment)
- Fraud labels may not capture all actual fraud cases
- Limited time-based trend analysis

---

## Future Scope

- Add specialty and geographic peer grouping
- Perform time-series analysis for sudden billing spikes
- Build a simple machine learning model for fraud probability
- Create automated alerts for high-risk providers

---

## Project Structure

```text
Healthcare-Claims-Fraud-Detection/
│
├── README.md
│
├── Data/
│   ├── raw/
│   │   ├── Train.csv
│   │   ├── Train_Beneficiarydata.csv
│   │   ├── Train_Inpatientdata.csv
│   │   └── Train_Outpatientdata.csv
│   │
│   └── processed/
│       ├── final_claims_data.csv
│       ├── Fraud_vs_NonFraud_Comparison.csv
│       ├── Provider_Risk_Ranking_Full.csv
│       └── Top_30_High_Risk_Providers.csv
│
├── Notebooks/
│   ├── Data_Cleaning.ipynb
│   └── Provider_Risk_Analysis.ipynb
│
├── Reports/
│   └── HealthCare_Claims_FWA_Analysis_Report.pdf
│
├── Icons/
│
├── Healthcare_FWA_dashboard.pbix
└── Healthcare_FWA_Dashboard.pdf

---

## How to Reproduce

1. Clone this repository
2. Download the dataset from Mendeley
3. Run the Python notebooks in sequence
4. Open the Power BI file and refresh the data

---

## Author

**Riya Singh**  
Aspiring Data Analyst | Healthcare Analytics  

🔗 [LinkedIn](https://www.linkedin.com/in/riya-singh-7667b23b5)