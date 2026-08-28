Churn Analysis and Customer Intelligence

An end-to-end churn analytics pipeline for an OTT subscription dataset — engineering 20+ KPIs to quantify churn, revenue leakage, and customer lifetime value (CLTV) impact, and to guide a targeted retention strategy.

🎯 Objective

Understand why and how much customers are churning, quantify the financial impact, and identify the highest-priority segments for retention action.

🛠️ Tech Stack

Python · Pandas · NumPy · Matplotlib · Seaborn · SQL (queried in Python)

🔍 Project Workflow
Import Data — load raw subscription, complaint, and support-escalation tables
Data Cleaning
Renamed columns for consistency
Dropped irrelevant columns
Fixed data types
Standardised categorical values
Handled missing values
Feature Engineering & Data Analysis
Created new derived columns (tenure, revenue metrics, risk flags)
Merged multiple relational tables using JOINs
Exported the cleaned, merged dataset for downstream analysis
Data Analysis — computed churn KPIs, cohort comparisons, and revenue-impact metrics
Visualization — built charts using Matplotlib and Seaborn, plus pivot tables for multi-dimensional summaries
SQL in Python — ran SQL queries directly against the dataframes for cross-checking and additional slicing
📈 Key Insights
Churn Rate: 28.6% | Retention Rate: 71.4%
Most churn comes from the Basic subscription plan — limited major revenue impact
Highest churn occurred in September 2024, most affected state: Karnataka
Average Tenure: 1,451 days | ARPU: ₹18.8
Total Revenue: ₹395 | Revenue Lost to Churn: ₹74 (18% revenue loss) | CLTV Lost: ₹2,047
Monthly vs. Annual churn: 55.6% vs. 8.3% — monthly-contract subscribers churn 6.7x more than annual-contract subscribers
✅ Action Items Identified
Investigate what happened in Karnataka (pricing changes, complaints, tech issues)
Review whether Basic plan pricing changed around September
Benchmark against competitor moves (evidence of user migration to a competitor)
Prioritise "High" and "Med" churn-risk customers by LTV for proactive outreach (email, SMS, calls)
📝 Portfolio Summary

Churn & Revenue Impact: Engineered an end-to-end churn analytics pipeline (20+ KPIs), identifying a 28.6% overall churn rate and surfacing that monthly-contract subscribers churn at 6.7x the annual-contract rate — directly attributing ~$74/mo in MRR leakage and $2,047 in CLTV erosion to at-risk customers, enabling a targeted contract-migration retention strategy.

Risk Scoring & Segmentation: Developed a multi-dimensional churn risk scoring model by synthesising subscription tenure, plan type, and support-escalation signals across three relational tables, segmenting customers into risk tiers and exposing a significant lifetime-value gap between churned and retained cohorts.

Support Intelligence & Cancellation Analysis: Performed cross-functional support–churn correlation analysis by joining complaint, escalation, and CSAT data with subscription records, decomposing cancellation drivers into competitor switching, pricing sensitivity, and content dissatisfaction.
