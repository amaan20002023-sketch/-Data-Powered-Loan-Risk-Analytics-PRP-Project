# -Data-Powered-Loan-Risk-Analytics-PRP-Project

🏦 Data-Powered Loan Risk Analytics — PRP Project


Identifying high-risk loan applicants using internal banking data and external CIBIL credit bureau information to help a leading Indian bank minimize financial losses and improve lending decisions.

📌 Project Overview

This end-to-end analytics project covers the full data analytics pipeline — from raw data ingestion and SQL-based EDA to Power BI dashboards, Python analysis, and a deployed predictive model — applied to a real-world loan risk scenario.

AttributeDetailsDomainBanking & Financial Risk AnalyticsDataset Size51,336 customer recordsData Sources2 tables (Internal Bank Data + External CIBIL Data)Total Features88 columnsTarget VariableApproved_Flag (P1 = lowest risk → P4 = highest risk)


🎯 Problem Statement

A leading Indian bank wants to reduce loan defaults by identifying high-risk customers before granting loans. Using descriptive, diagnostic, and predictive analytics on internal and CIBIL data, the goal is to build a risk scoring and classification system that helps the bank make smarter, data-driven lending decisions.


🗂️ Repository Structure

YourEmailID/
├── Data_and_Data_Dictionary/
│   ├── EXTERNAL_CIBIL_DATA.csv
│   ├── INTERNAL_BANK_DATA.csv
│   └── Data_Dictionary.xlsx
├── SQL_Codes/
│   ├── 01_data_import_schema.sql
│   ├── 02_data_checks_consistency.sql
│   ├── 03_eda_queries.sql
│   ├── 04_data_cleaning.sql
│   └── 05_kpi_definitions.sql
├── PowerBI_Dashboards_Links/
│   └── dashboard_links.md
├── Python_Codes_App/
│   ├── 01_descriptive_analysis.py
│   ├── 02_diagnostic_analysis.py
│   ├── 03_predictive_model.py
│   ├── app.py                    ← Streamlit web app
│   └── requirements.txt
├── Presentation/
│   └── Loan_Risk_Analytics_Final.pptx
└── README.md


Note: Raw data files are excluded from this repository. Please contact the project team or refer to the Google Drive link for data access.




🛠️ Technology Stack

ToolPurposeSQL ServerData import, schema creation, EDA, data cleaning, KPI definitionsPower BI DesktopInteractive dashboard developmentPower BI ServiceDashboard publishing & stakeholder accessPython (Pandas, NumPy, Scikit-learn)Descriptive, diagnostic & predictive analyticsStreamlit / GradioPython web application developmentRender / Streamlit CloudWeb app deploymentExcelReconciliation, data validation, chart creationPowerPointPresentation of findings and recommendations


📊 Data Description

External CIBIL Data (62 columns)

Contains credit bureau information including:


Delinquency History — DPD counts (30+ and 60+ days), delinquency timelines
Credit Classification — Standard, Sub-standard, Doubtful, and Loss account counts
Enquiry Data — Credit card and personal loan enquiries (lifetime, L6M, L12M)
Demographics — Age, Gender, Marital Status, Education
Income & Employment — Net monthly income, tenure with current employer
Credit Behaviour Ratios — CC/PL utilization, active trade line percentages
Loan Flags — CC, PL, Home Loan, Gold Loan presence (binary flags)
Target Variable — Credit_Score, Approved_Flag


Internal Bank Data (26 columns)

Contains core banking trade line information including:


Trade Line Totals — Total, active, and closed trade lines
Trade Line Activity — Opened/closed in L6M and L12M windows
Missed Payments — Tot_Missed_Pmnt across all accounts
Loan Type Breakdown — Auto, CC, Consumer, Gold, Home, PL, Secured, Unsecured
Trade Line Age — Oldest and newest trade line age (months)



🔗 Join Key

Both tables are linked via PROSPECTID (one-to-one relationship).

sqlCREATE VIEW Loan_Risk_Master AS
SELECT i.*, e.*
FROM INTERNAL_BANK_DATA i
JOIN EXTERNAL_CIBIL_DATA e ON i.PROSPECTID = e.PROSPECTID;


📈 Analytics Approach

1. Descriptive Analytics


Customer risk profile overview (average credit score, approval tier distribution)
Risk segmentation by age group, income bracket, and loan type
Missed payment frequency and DPD distribution


2. Diagnostic Analytics


Root cause analysis of high-risk flags
Correlation between delinquency history and credit score
Bad Account Ratio = (Sub-standard + Doubtful + Loss) / Total Accounts
High-risk customer identification using composite risk scoring


3. Predictive Analytics


Model: Logistic Regression (classifying Approved_Flag tiers)
Key Features: Credit Score, num_times_60p_dpd, Tot_Missed_Pmnt, Bad_Account_Ratio, NETMONTHLYINCOME, tot_enq
Evaluation Metrics: Accuracy, AUC-ROC, Precision, Recall, F1-Score
Deployment: Streamlit web app with user authentication



📉 Key KPIs Tracked

KPIDefinitionAverage Credit ScoreMean CIBIL score across all applicantsP1 Approval Rate% of customers classified as lowest risk (P1)High-Risk Rate% of customers in P3/P4 tierBad Account Ratio(num_sub + num_dbt + num_lss) / total accountsAvg Missed PaymentsMean of Tot_Missed_Pmnt per segment60+ DPD RateAverage num_times_60p_dpd per customerComposite Risk ScoreWeighted score = (0.4 × credit score gap) + (0.3 × missed payments) + (0.2 × 60DPD) + (0.1 × enquiries)


🚀 Deployed Applications

AppLinkCredentialsLoan Risk Web App(link to be added post deployment)user: demo / pwd: demo123Power BI Dashboard(link to be added post deployment)—


👤 Author

Mohammad Amaan

Data Analyst | MIS & Reporting

Delhi NCR, India

LinkedIn • GitHub


Project submitted as part of PRP Project — Analytics Team, 2026
