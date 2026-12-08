# End-to-End E-commerce Sales & Customer Analysis

## Project Overview
This project analyzes the Olist Brazilian E-Commerce Public Dataset to understand sales performance, customer purchasing behavior, product performance, seller performance, payment patterns, and delivery operations.

The project uses Python and data analysis libraries to transform raw e-commerce data into meaningful business insights and recommendations.

## Objectives
- Analyze overall sales and revenue performance.
- Identify monthly sales trends and seasonal patterns.
- Understand customer purchasing and repeat-purchase behavior.
- Identify high-performing product categories and products.
- Analyze geographical customer distribution.
- Evaluate seller performance.
- Examine payment methods and installment patterns.
- Evaluate delivery performance and delays.

## Tools & Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- GitHub

## Key Business Findings

| Metric | Result |
|---|---:|
| Total Orders | 99,441 |
| Delivered Orders | 96,478 |
| Product Revenue | R$13.59 million |
| Total Freight | R$2.25 million |
| Average Order Value | R$137.75 |
| Delivery Rate | 97.02% |
| Repeat Customer Percentage | 3.12% |
| On-Time Delivery Percentage | 91.89% |

## Key Insights
1. Sales activity increased substantially throughout 2017, with November 2017 recording the highest monthly revenue.
2. São Paulo accounted for the largest share of customers and product revenue.
3. Repeat customers represented 3.12% of unique customers in the observed dataset period.
4. Health & Beauty was the highest-revenue product category.
5. Credit cards accounted for approximately 78.3% of total recorded payment value.
6. March 2018 recorded a comparatively high late-delivery rate of 21.36%.

## Business Recommendations
- Develop customer engagement strategies to encourage repeat purchases.
- Investigate delivery delays during months with higher late-delivery rates.
- Monitor high-revenue product categories and products.
- Evaluate seller performance using revenue, order volume, and item volume.
- Improve customer acquisition and business reach across geographical regions.

## Repository Structure
- `ecommerce_sales_customer_analysis.ipynb` — complete analysis notebook.
- `Project_Report.pdf` — project documentation and findings.
- `outputs/` — selected processed analysis datasets.
- `images/` — charts and visualizations.

## Dataset
Olist Brazilian E-Commerce Public Dataset.

The original dataset is publicly available through Kaggle. Refer to the original dataset page for access and licensing information.

## Conclusion
This project demonstrates an end-to-end data analysis workflow, including data cleaning, integration, exploratory data analysis, KPI development, visualization, business interpretation, and recommendations.
## 📊 Project Visualizations

This project includes six visualizations highlighting important business insights from the Olist Brazilian E-Commerce dataset.

### 1. Monthly Sales Revenue Trend

Shows how e-commerce revenue changes over time and identifies high-performing months.

![Monthly Sales Revenue](images/Monthly%20sales%20revenue%20trend.png)

### 2. Customer Distribution by State

Shows the top Brazilian states based on customer count.

![Customer Distribution by State](images/customer%20distribution%20by%20state.png)

### 3. Monthly Order Volume

Shows the monthly trend in the number of orders placed.

![Monthly Order Volume](images/monthly_order_volume.png)

### 4. Payment Method Distribution

Shows the distribution of customer payment methods.

![Payment Method Distribution](images/payment_method_distribution.png)

### 5. Top 15 Product Categories by Revenue

Highlights the product categories generating the highest revenue.

![Top 15 Product Categories](images/top_15_product_categories_by_revenue.png)

### 6. Monthly Late Delivery Percentage

Shows the percentage of late deliveries across different months.

![Monthly Late Delivery Percentage](images/delivery-performance.png)
## 🔍 Key Business Insights

1. **Sales Performance:** November 2017 recorded the highest monthly revenue, approximately R$1.01 million.

2. **Customer Behaviour:** Only 3.12% of customers made repeat purchases, indicating an opportunity to improve customer retention.

3. **Geographical Distribution:** São Paulo (SP) contributed the highest revenue, approximately R$5.20 million.

4. **Product Performance:** Health & Beauty generated the highest category revenue, approximately R$1.26 million.

5. **Payment Behaviour:** Credit cards were the most commonly used payment method.

6. **Delivery Performance:** Approximately 91.89% of delivered orders arrived on or before the estimated delivery date.

## 💡 Business Recommendations

- Develop customer loyalty programs to encourage repeat purchases.
- Focus marketing efforts on high-revenue states.
- Maintain inventory for high-performing product categories.
- Investigate causes of late deliveries and improve logistics.
- Evaluate payment preferences when designing checkout experiences.
