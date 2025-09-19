# Customer Segmentation Analysis

## Overview
This project performs an exploratory data analysis (EDA) on customer data to understand demographics, campaign responses, spending behavior, and customer segmentation. The analysis uses various visualizations and clustering techniques to extract insights.

## Exploratory Data Analysis

### 1. Demographic Analysis
- **Income Distribution** – Histogram showing the range and concentration of customer incomes.  
- **Education Level** – Count plot displaying customer education levels.  
- **Marital Status** – Count plot showing the distribution of customer marital status.  

### 2. Campaign Response
- **Overall Response Rates** – Bar plot showing positive vs. negative responses to the campaign.  
- **Demographics vs. Response** –  
  - Income vs. Response (Boxplot)  
  - Education vs. Response (Count plot with response as hue)  
  - Marital Status vs. Response (Count plot with response as hue)  

### 3. Product Spending Analysis
Boxplots comparing campaign response with spending on different product categories:  
- Wines  
- Fruits  
- Meat Products  
- Fish Products  

### 4. Previous Campaigns
- **AcceptedCmp1–5** – Bar plot comparing acceptance rates across five past campaigns.  

## Correlation Analysis

- **Heatmap** – Correlation matrix (with values > 0.8) after encoding categorical variables using LabelEncoder.  


## Segmentation

###  Dimensionality Reduction
- **t-SNE Visualization** – 2D scatter plot showing customer distribution and potential natural groupings.  

###  Clustering
- **Elbow Method** – Line plot of inertia values for 1–20 clusters to determine the optimal number of clusters.  
- **Customer Segments (K-Means, k=5)** – t-SNE scatter plot with customers segmented into 5 clusters.  
