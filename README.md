# 📊 NexusStream: Strategic Retention Analytics
> **Senior Data Analyst Capstone Project | End-to-End Attrition Intelligence**

An end-to-end analytical framework designed for **NexusStream**, a subscription service identifying and mitigating customer churn using SQL, Machine Learning, and Interactive Business Intelligence.

---

## 📈 Executive Summary
Through rigorous behavioral analysis, this project identifies that **Service Friction** (at the 4th call threshold) and **Contract Friction** are the primary drivers of attrition. By implementing the provided **Random Forest Ensemble** model, the business can proactively identify high-risk segments representing over **$15K in Monthly Recurring Revenue (MRR)** before cancellation occurs.

---

## 🏗️ Project Architecture
```text
nexus_churn_analytics/
├── app/
│   ├── dashboard.py          # Premium Streamlit UI (v6.0)
│   └── churn_model.joblib    # Serialized Random Forest Model
├── data/
│   ├── raw/                  # Initial customer dataset
│   └── processed/            # Cleaned & Engineered datasets
├── notebooks/
│   ├── 01_cleaning_eda.ipynb # Analytical lifecycle documentation
│   └── plots/                # High-fidelity visual exports
├── scripts/
│   ├── analysis_engine.py    # Preprocessing, Tuning, and ML Pipeline
│   └── eda_visuals.py        # Univariate & Bivariate Auditing
├── sql/
│   ├── basic_queries.sql     # Baseline aggregate metrics
│   └── advanced_insights.sql # Window Functions & CTE Deep-Dives
└── requirements.txt          # Production environment manifest
```

---

## 🛠️ Performance & Methodology
- **Data Engine:** SQL (DuckDB) for high-performance vectorized aggregation.
- **Feature Engineering:** Developed custom metrics including `ServiceCallIntensity` and `MinsPerDollar` to capture usage efficiency.
- **Predictive Model:** Random Forest architecture optimized for interpretability (Max Depth 6), achieving **92% Global Accuracy**.
- **Decision Support:** Dashboard includes a **Real-Time Inference Tool** that prescribes human-readable retention strategies (Intervention Protocols).

---

## 📊 Business Insights (The "So What?")
1. **The 4th Call Wall**: Churn probability exceeds **50%** on the fourth support interaction. This is the "terminal state" for the customer relationship.
2. **Contract Lifecycle**: Active contracts reduce churn probability by **80%**. The most efficient ROI for marketing is proactive renewal incentives.
3. **Usage Paradox**: Our highest-usage "Power Users" are the most volatile; they require specialized account management to protect top-line revenue.

---

## 🚀 Deployment & Installation
1. **Environment Setup**:
   ```bash
   pip install -r requirements.txt
   ```
2. **Execute Analytical Pipeline**:
   ```bash
   python scripts/analysis_engine.py
   ```
3. **Launch Intelligence Dashboard**:
   ```bash
   streamlit run app/dashboard.py
   ```

---

## 🎤 Talking Points for Interviewers
- **"Business Maturity":** I translated technical model outputs into a **Revenue at Risk ($)** metric that stakeholders care about.
- **"Technical Depth":** I utilized **Advanced SQL (Window Functions)** to build behavior-based customer segments.
- **"Design Restraint":** The dashboard follows the **30-Second Clarity Test**, prioritizing immediate executive answers over complex "chart-spam."

---
*Created by [Your Portfolio Name] | Senior Data Analyst Candidate*
