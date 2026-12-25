# Retail Purchase Pattern Analysis

## Overview

Retail Purchase Pattern Analysis is a data-driven analytics project that studies customer purchasing behavior across online and offline retail environments. It uses data mining, machine learning, and customer segmentation techniques to identify purchasing patterns, generate product recommendations, and develop personalized marketing strategies.

The project also integrates online and offline datasets through ETL workflows to support efficient data analysis and business decision-making.

## Problem Statement

Retail businesses generate large amounts of transactional data, but much of it remains underutilized. This project aims to extract meaningful insights by answering key business questions:

- Which products are frequently purchased together?
- What customer segments exist?
- Which factors influence purchasing decisions?
- How can product recommendations and discounts be personalized?
- Which customers should be targeted through marketing campaigns?

## Datasets

### 1. Online Retail Dataset
Approximately 50,000 transaction records containing:
- Invoice information
- Product details
- Purchase quantity
- Customer information
- Transaction dates
- Pricing information

### 2. Offline Shopping Trends Dataset
Approximately 3,500 customer records containing:
- Customer demographics
- Product categories
- Purchase amounts
- Seasonal information
- Customer loyalty data
- Payment preferences
- Purchase frequency

## Project Architecture

### Online Retail Workflow

Online Retail Data → Data Cleaning → Apriori Analysis → Association Rules → Product Recommendations → Advertisement Recommendations

### Offline Retail Workflow

Offline Retail Data → Data Preprocessing → EDA → Random Forest Classification → Feature Importance Analysis → Coupon and Product Recommendations

## Online Retail Analytics

### 1. Market Basket Analysis
Implemented the Apriori algorithm and Association Rule Mining to identify frequently purchased product combinations.

**Applications:**
- Cross-selling opportunities
- Product bundling
- Personalized product recommendations
- Store layout optimization

### 2. Product Recommendation System
Generated product recommendations based on purchasing patterns and association rules.

### 3. Advertisement Recommendation
Classified products into categories such as Kitchen, Home Decor, Gifts, Toys, Seasonal, and Stationery to support category-based advertisement recommendations.

### 4. Customer Segmentation
Applied RFM (Recency, Frequency, Monetary) Analysis followed by K-Means Clustering to group customers based on their purchasing behavior.

Customer segments include:
- Occasional Customers
- Regular Customers
- VIP Customers

## Offline Retail Analytics

### 1. Exploratory Data Analysis (EDA)
Analyzed customer purchasing behavior based on:
- Age groups
- Gender
- Seasons
- Spending levels
- Customer types
- Product categories

### Key Insights
- Clothing was the most purchased category.
- Seasonal trends influenced buying behavior.
- Loyal customers showed consistent purchasing patterns.
- Purchase frequency strongly correlated with spending.

### 2. Product Category Prediction
Developed a Random Forest Classifier to predict product categories using customer attributes such as age group, gender, spending level, season, subscription status, discount usage, purchase frequency, and customer type.

**Model Accuracy: 83–84%**

### 3. Feature Importance Analysis
Identified the major factors influencing purchasing behavior:

1. Purchase Frequency
2. Season
3. Age Group
4. Spending Level

The analysis indicated that behavioral and seasonal factors had a greater influence than promotional factors such as discounts and promo codes.

### 4. Personalized Recommendations
Developed personalized coupon and product recommendation strategies based on customer purchasing behavior.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-Learn |
| Data Mining | Mlxtend |
| Algorithms | Apriori, K-Means, Random Forest |
| Techniques | Association Rule Mining, RFM Analysis, EDA, Classification |

## Business Impact

- Identified frequently purchased product combinations for cross-selling opportunities.
- Segmented customers into actionable groups: Occasional, Regular, and VIP.
- Enabled personalized product, coupon, and advertisement recommendations.
- Improved understanding of customer purchasing patterns and preferences.
- Supported data-driven marketing and customer retention strategies.

## Future Enhancements

- Real-time recommendation engine.
- Collaborative filtering and hybrid recommendation systems.
- Deep learning-based customer behavior modeling.
- NLP-powered advertisement matching.
- Interactive analytics dashboard.
- Unified omnichannel recommendation platform.
- Live customer behavior tracking and dynamic segmentation.
