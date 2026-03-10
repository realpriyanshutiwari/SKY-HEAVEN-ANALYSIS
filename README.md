# SKY-HEAVEN-ANALYSIS
## Restaurant Sales and Customer Analytics

## Overview
This project focuses on analyzing restaurant transaction data to extract meaningful business insights related to sales performance, customer behavior, and product combinations. The analysis helps identify revenue trends, popular menu items, frequently ordered combinations, and customer segments.

The project applies data analysis, visualization, and machine learning techniques to support data-driven decision making for restaurant management.

## Objectives
- Analyze sales and order trends across multiple years
- Categorize menu items into meaningful food categories
- Identify frequently ordered food combinations using market basket analysis
- Understand customer purchasing patterns
- Segment customers using clustering techniques

## Dataset
The dataset consists of restaurant transaction data collected over multiple months and years. It includes:

- Invoice numbers
- Ordered menu items
- Quantity ordered
- Final order amount
- Service channel (restaurant, lounge, takeaway, delivery)
- Date information (month and year)

Multiple cleaned monthly datasets are combined into a single dataframe for analysis.

## Methodology

### 1. Data Loading and Preparation
- Monthly datasets are loaded and merged into a single dataframe.
- Additional columns such as month and year are created to enable time-based analysis.

### 2. Menu Categorization
A menu dictionary was created to classify food items into different categories such as:

- Soups
- Sizzlers
- Appetisers
- Indian Main Course
- Biryani
- Pizza
- Pasta
- Desserts
- Beverages
- Alcoholic drinks
- Special festival menus

The **FuzzyWuzzy** library was used to automatically categorize menu items based on text similarity. A similarity threshold was applied to ensure accurate classification.

### 3. Sales and Order Analysis
The project analyzes restaurant performance using various metrics:

- Total revenue by year
- Number of orders by year
- Average spending per order
- Monthly order trends
- Monthly sales trends

These insights help understand seasonal demand and overall business growth.

### 4. Market Basket Analysis
Market basket analysis is used to identify menu items that are frequently ordered together.

The analysis helps discover:
- Popular food combinations
- Beverage and appetizer pairings
- Main course and bread/rice combinations

Results are visualized using:
- Heatmaps
- Network graphs

### 5. Product Demand Analysis
The project compares demand between different menu categories such as:

- Appetisers
- Main course dishes

This helps understand customer ordering patterns and menu popularity.

### 6. Service Channel Analysis
Orders are analyzed across different service channels:

- Restaurant dining
- Lounge
- Online delivery
- Takeaway

This helps evaluate which channels generate the most orders.

### 7. Customer Segmentation
Customer segmentation is performed using **K-Means clustering**.

Steps:
1. Use the **Elbow Method** to determine optimal clusters
2. Apply K-Means clustering
3. Assign cluster labels to customers
4. Analyze characteristics of each segment

This helps identify different customer groups based on spending behavior.

## Technologies Used

- Python
- Pandas
- Matplotlib
- Seaborn
- NetworkX
- FuzzyWuzzy
- Scikit-learn

## Key Insights

- Identification of top-selling food categories
- Understanding seasonal sales patterns
- Discovery of popular food combinations
- Insights into customer spending behavior
- Segmentation of customers into meaningful groups

## Project Structure
