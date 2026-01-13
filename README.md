📊 Business Sales Analysis & Decision Support System
📌 Project Overview

This project focuses on enhancing sales performance and inventory decision-making using advanced data analytics techniques. The analysis was conducted in collaboration with Essem, leveraging real transactional data to uncover meaningful business insights.

The project applies the CRISP-DM methodology and integrates three complementary analytical approaches:

Market Basket Analysis (Association Rule Mining)

Seasonal Sales Analysis

Replenishment Cadence Analysis

All workflows were implemented using the KNIME Analytics Platform, and the results are delivered through interactive dashboards to support business decision-making.

🎯 Objectives

Understand Essem’s business challenges related to sales and inventory

Clean and preprocess real-world transactional data

Identify frequently co-purchased products using Association Rule Mining

Detect seasonal demand patterns across months and years

Analyze replenishment frequency for critical products

Provide actionable recommendations through dashboards

Enable reusable and deployable analytics solutions

🧠 Methodology

The project follows the CRISP-DM framework:

Business Understanding
Translating Essem’s business goals into data mining objectives

Data Understanding
Exploring transactional data, identifying relevant variables, and understanding data limitations

Data Preparation

Filtering relevant transactions (outgoing goods only)

Handling missing, negative, and duplicate values

Structuring data into transaction baskets

Modeling

Apriori algorithm for Association Rule Mining

Temporal aggregation for seasonal analysis

Time-difference analysis for replenishment cadence

Evaluation

Metrics: Support, Confidence, Lift

Validation using train–test split

Stability and generalization checks

Deployment

Interactive KNIME dashboards

Business-ready insights and recommendations

🔍 Analytical Techniques Used
1️⃣ Market Basket Analysis

Algorithm: Apriori

Key Metrics: Support, Confidence, Lift

Output:

9 high-value association rules

Average test confidence: 76.94%

Strong cross-selling and bundling opportunities

2️⃣ Seasonal Sales Analysis

Identified peak demand periods (notably October)

Detected low-activity periods (July & December)

Enabled demand forecasting and production planning

3️⃣ Replenishment Cadence Analysis

Calculated mean and median gaps between transactions

Identified operationally critical products with near-daily usage

Supported inventory risk reduction and stock optimization

📈 Key Results

9 actionable association rules validated on test data

High-confidence product bundles for promotions

Clear seasonal demand trends

Identification of high-frequency replenishment items

Robust, generalizable models with minimal overfitting

💡 Business Impact

📈 Increased revenue through cross-selling and bundling

📦 Reduced stockouts and excess inventory

🕒 Improved production and capacity planning

🎯 Enhanced customer experience with relevant recommendations

🏆 Competitive advantage through data-driven decisions

🛠 Tools & Technologies

KNIME Analytics Platform

Association Rule Mining (Apriori)

CRISP-DM Methodology

Interactive Dashboards

Transactional Sales Data

📂 Repository Structure
├── data/                # Raw and processed datasets
├── workflows/           # KNIME workflows
├── dashboards/          # KNIME dashboard exports
├── reports/             # Project documentation
├── figures/             # Visualizations and charts
└── README.md            # Project overview

🚀 Future Enhancements

Integration with real-time sales data

Automated recommendation engine

Customer segmentation-based association rules

Deployment using BI tools or web dashboards
