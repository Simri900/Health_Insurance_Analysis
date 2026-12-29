# Health Insurance Analysis | Microsoft Fabric & Power BI

## Project Overview

An end-to-end health insurance analytics project built using Microsoft Fabric and Power BI to analyse policy performance, insurance claims, customer demographics, premium distribution, and broker performance.

The project uses a relational semantic model and interactive dashboards to transform insurance data into business insights and support data-driven decision-making.

## Project Highlights

| Metric | Value |
|---|---:|
| Total Policies | 10,000 |
| Total Clients | 7,000 |
| Total Claims | 1,000 |
| Active Brokers | 100 |
| Earned Premium | $136.7M |
| Total Plan Paid | $54.7M |
| Loss Ratio | 40.0% |
| Combined Ratio | 53.4% |
| Power BI Report Pages | 5 |

## Semantic Data Model

Designed a relational semantic model connecting insurance datasets across policy, plan, client, geography, claims, diagnosis, broker, agency and date dimensions.

The model establishes relationships between business entities to support integrated reporting, cross-filtering and analytical calculations.

![Health Insurance Semantic Model](images/HI_Semantic_Model.png)

## Power BI Dashboards

The project consists of five interactive report pages, each designed to address a different business analysis area.

### 1. Executive Overview

Provides a consolidated view of insurance portfolio performance, including earned premiums, claims paid, loss ratio, combined ratio, underwriting profit and regional performance.

![Executive Overview](images/HI_PowerBI_Executive_Overview.png)

### 2. Policy & Premium Portfolio

Analyses policy distribution, active and terminated policies, premium contribution by metal tier, plan type, payment frequency and policy performance.

![Policy and Premium Portfolio](images/HI_PowerBI_Policy&Premium_Portfolio.png)

### 3. Client & Geography

Explores customer demographics, age distribution, gender, income bands, geographical distribution and regional performance.

![Client and Geography](images/HI_PowerBI_Client&Geography.png)

### 4. Claims Analysis

Examines claims trends, diagnosis categories, denial reasons and claim processing patterns using Pareto analysis and Key Influencers.

![Claims Analysis](images/HI_PowerBI_Claims_Analysis.png)

### 5. Broker & Agency Performance

Evaluates broker productivity, written premiums, commission expenses, loss ratios and agency-level contributions through broker leaderboards and performance comparisons.

![Broker and Agency Performance](images/HI_PowerBI_Broker&Agency_Performance.png)

## Key Features

- **Semantic Modelling:** Relational data model with interconnected business dimensions.
- **DAX Analytics:** KPI calculations and financial performance measures.
- **Interactive Reporting:** Slicers, drill-downs and dynamic breakdowns.
- **Advanced Analytics:** Key Influencers, Pareto analysis and broker performance comparisons.
- **Dynamic Reporting:** User-selectable columns for the broker leaderboard.
- **Data Security:** Row-Level Security (RLS) implementation to control data access.

## Technology Stack

- Microsoft Fabric
- Power BI
- DAX
- SQL

## Business Analysis Areas

- Insurance portfolio and underwriting performance
- Policy and premium distribution
- Customer demographics and regional segmentation
- Claims trends and denial analysis
- Broker productivity and agency performance

## Project Outcome

Developed a multi-page interactive insurance analytics solution covering **10,000 policies, 7,000 clients, 1,000 claims and 100 brokers**, enabling analysis of premium performance, claims expenditure, portfolio risk and operational efficiency through a unified Power BI reporting environment.

## Live Power BI App

Explore the interactive Health Insurance Analytics report:

[**Open Health Insurance Analytics Dashboard ↗**](https://app.fabric.microsoft.com/Redirect?action=OpenApp&appId=e3383eec-5cac-4cba-90cd-96e6155c208a&ctid=12b4fbf9-dea8-4490-bede-9cc40309ad61&experience=fabric-developer)

Note: Access may require signing in with an authorised Microsoft account.
