# 🏥 Healthcare Claims Fraud, Waste & Abuse Detection

### Identifying High-Risk Providers & Recoverable Spend

This project focuses on detecting potential **Fraud, Waste, and Abuse (FWA)** in healthcare claims. It identifies high-risk providers, estimates recoverable spend, and helps prioritize investigation targets using statistical anomaly detection and risk scoring.

---

## 📌 Business Problem

Health insurers lose significant amounts every year due to overbilling, upcoding, unbundling, and fraud. A small number of providers typically drive most of the leakage. Without systematic detection, inflated or fabricated claims continue to be paid.

This project builds a data-driven system to flag abnormal provider billing behavior and quantify potential recoverable amount.

---

## 🎯 Project Objectives

- Detect providers with statistically abnormal billing patterns
- Estimate recoverable spend at the provider level
- Rank high-risk providers for investigation prioritization
- Deliver clear insights through an interactive Power BI dashboard

---

## 📂 Data Sources

- `Train.csv` (Provider + Potential Fraud label)
- `Train_Beneficiarydata.csv`
- `Train_Inpatientdata.csv`
- `Train_Outpatientdata.csv`

**Source:** Medicare Provider Fraud Detection Dataset (Mendeley Data)

> **Note:** Large files are excluded from this repository due to GitHub’s file size limit. Please download the original dataset from Mendeley.

---

## 🛠️ Tools & Technologies

- **Python** (Pandas, NumPy) → Data cleaning, feature engineering & risk scoring
- **Power BI** → Interactive dashboard and visualization
- **Excel / Power Query** → Supporting data preparation

---

## 🔍 Analysis Approach

1. Data cleaning and quality checks  
2. Merging Inpatient and Outpatient claims  
3. Feature engineering (High Claim Flag, Claims per Patient, Risk Score)  
4. Provider-level aggregation  
5. Anomaly detection using statistical thresholds (95th percentile)  
6. Estimation of Recoverable Spend  
7. Ranking of high-risk providers  
8. Dashboard development in Power BI  

---

## ❓ Key Business Questions

1. Which providers show statistically abnormal billing behavior?  
2. How much potential recoverable spend is associated with high-risk providers?  
3. What is the concentration of leakage among the top providers?  
4. Which providers should be prioritized for investigation first?  
5. Is there a meaningful difference between Fraud and Non-Fraud providers?  
6. How do Average Claim Amount and Claims per Patient relate to risk?  
7. Can a Risk Score help prioritize better than the binary Fraud label?  

---

## 📊 Key Findings

- Total Estimated Recoverable Spend: **$523.23 Million**
- High-Risk Providers Identified: **82**
- Fraud Rate: **9.4%**
- Top 10 providers account for approximately **6.3%** of total recoverable spend
- Although concentration is moderate, the top providers still represent the highest priority for investigation

---

## 📈 Dashboard

The Power BI dashboard contains three pages:

- **Executive Summary** → High-level KPIs + Top 10 High-Risk Providers  
- **Provider Investigation** → Detailed provider table + scatter analysis  
- **Recommendations** → Actionable investigation priorities  

---

## ✅ Recommendations

1. Immediately investigate the Top 10 providers by Estimated Recoverable Spend  
2. Prioritize providers with Risk Score ≥ 2  
3. Shift from random claim review to risk-based prioritization  
4. Continuously monitor providers entering the high-risk zone  

---

## 📁 Project Structure
## 📁 Project Structure

```text
Healthcare-Claims-Fraud-Detection/
│
├── README.md
│
├── Data/
│   ├── raw/
│   │   ├── Train.csv
│   │   ├── Train_Beneficiarydata.csv
│   │   └── Train_Inpatientdata.csv
│   │
│   └── processed/
│       ├── Fraud_vs_NonFraud_Comparison.csv
│       ├── Provider_Risk_Ranking_Full.csv
│       └── Top_30_High_Risk_Providers.csv
│
├── Notebooks/
│   ├── 01_Data_Cleaning.ipynb
│   └── 02_Provider_Risk_Analysis.ipynb
│
├── Dashboard/
│   ├── Healthcare_Claims_Fraud_Detection_Dashboard.pbix
│   └── Healthcare_Claims_Fraud_Detection_Dashboard.pdf
│
├── Reports/
│   └── Healthcare_Claims_FWA_Analysis_Report.pdf
│
└── Assets/
    └── Icons/

---
'''


## ⚠️ Limitations

- Limited control for provider specialty and case-mix  
- Recoverable Spend is an estimate based on peer benchmarks  
- Fraud labels may not capture all actual fraud cases  
- Limited time-based trend analysis  

---

## 🚀 Future Scope

- Add specialty and geographic peer grouping  
- Perform time-series analysis for sudden billing spikes  
- Build a simple machine learning model for fraud probability  
- Create automated alerts for high-risk providers  

---

## 🔁 How to Reproduce

1. Clone this repository  
2. Download the original dataset from Mendeley  
3. Run the notebooks in sequence (`01_Data_Cleaning.ipynb` → `02_Provider_Risk_Analysis.ipynb`)  
4. Open the Power BI file and refresh the data sources  

---

## 👩‍💻 Author

**Riya Singh**  
Aspiring Data Analyst | Healthcare Analytics  

🔗 [LinkedIn](https://www.linkedin.com/in/riya-singh-7667b23b5)
