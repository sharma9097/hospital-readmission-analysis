 # Reducing Readmissions: A Data Analytics Case Study for Improved Patient Care

An Excel-based case study analyzing hospital readmission patterns to help hospital administration 
reduce unnecessary readmissions, improve patient care, and optimize resource allocation.

## 📌 Problem Statement
A hospital has seen a spike in readmission rates, increasing healthcare costs and raising concerns 
about quality of care. This project analyzes patient encounter data to identify patterns and factors 
associated with high readmission rates, and translates those findings into actionable recommendations.

## 📂 Files in this repo
| File | Description |
|---|---|
| [`Case_Study_Doc.pdf`](./Case_Study_Doc.pdf) | Original case study brief with problem statement, stakeholders, data dictionary, and questions |
| [`HA_Data.csv`](./HA_Data.csv) | Raw dataset — 66,587 patient encounters, 49 columns |
| [`Hospital_Readmissions_Analysis.xlsx`](./Hospital_Readmissions_Analysis.xlsx) | Fully solved Excel workbook — formulas, tables, and Python-based models |
| `1_cover.png` – `4_advanced.png` | Screenshots of the solved workbook |

## 🧰 Tools & Methods Used
- Microsoft Excel — AVERAGEIFS, COUNTIFS, CORREL, pivot-style summary tables
- Python (scikit-learn) — logistic regression and K-means clustering for the Advanced section, 
  since these techniques go beyond native Excel formulas

## 📊 Workbook structure
- **Cover** – project summary, dataset overview, sheet index
- **Data** – 66,587 raw patient encounter records
- **Basic** – 10 basic-level questions (age-group readmission rates, length of stay by specialty, 
  diabetes readmission, etc.)
- **Medium** – 10 medium-level questions (comorbidity impact, demographic patterns, medication 
  prescribing patterns, etc.) — including honest notes on which questions the dataset can't fully 
  answer (e.g. no admission dates, no discharge disposition field) and the best available proxy analysis
- **Advanced** – 5 advanced questions: predictive readmission-risk model, patient segmentation via 
  clustering, financial impact estimate, social determinants analysis, and a post-discharge follow-up 
  program design

Excel-native answers use **live formulas** that recalculate automatically if the data changes. 
Advanced-section models (logistic regression, clustering) were built in Python and reported as 
static output tables.

## 🔍 Key Insights
- Overall 30-day readmission rate: **46.2%**
- Readmission risk rises steadily with age, peaking at **~48%** for the 70–90 age group
- Predictive model achieves an AUC of **0.657** — prior hospital utilization (inpatient/ER visit 
  history) is the strongest actionable predictor of future readmission risk
- Patient segmentation identified a high-risk "Frequent ER Users" segment with a **78% readmission rate**, 
  ideal for dedicated case management
- Longest average hospital stays: Physical Medicine & Rehabilitation (~8.9 days); shortest: 
  Obstetrics/Gynecology (~3.1 days)

## 🖼️ Preview

**Cover Sheet**
![Cover](screenshots/1_cover.png)

**Basic-Level Questions**
![Basic](screenshots/2_basic.png)

**Medium-Level Questions**
![Medium](screenshots/3_medium.png)

**Advanced-Level Questions**
![Advanced](screenshots/4_advanced.png)

 
