# 🍔 Food Delivery Analytics

## 📌 Project Overview

**Food Delivery Analytics** is a data analytics and dashboard project that analyzes food delivery order data to understand revenue performance, customer behavior, delivery operations, and order outcomes.

The project uses a cleaned dataset containing **15,000 orders and 30 attributes** and presents the results through an interactive dashboard.

## 🎯 Problem Statement

Food delivery platforms generate large volumes of transactional and operational data, but extracting meaningful insights from this data can be challenging. Revenue performance, customer satisfaction, delivery efficiency, traffic conditions, order outcomes, and customer segments need to be analyzed together to understand business performance. This project analyzes food delivery order data and presents the results through an interactive dashboard to support business and operational decision-making.

## 🎯 Objectives

- Analyze overall food delivery revenue and order performance.
- Measure average order value and customer satisfaction.
- Evaluate delivery time and delivery efficiency.
- Understand the effect of traffic and operating conditions on delivery performance.
- Compare revenue contribution across city tiers.
- Analyze premium-customer and order-status patterns.
- Present the findings through an interactive dashboard.

## 🛠️ Tools & Technologies

- Python / Pandas — data preparation and analysis
- Power BI / Interactive dashboard — visualization and KPI reporting
- CSV — cleaned analytical dataset
- GitHub — project version control and documentation

## 📊 Dataset

The cleaned dataset contains **15,000 records and 30 columns**.

Important fields include:

- Order ID
- City Tier
- Customer Age
- Customer Loyalty Score
- Order Hour / Day / Month
- Delivery Distance
- Preparation Time
- Delivery Time
- Estimated Delivery Time
- Traffic Level
- Weather Severity
- Restaurant Rating
- Delivery Partner Rating
- Customer Rating
- Order Value
- Delivery Fee
- Discount Amount
- Tip Amount
- Final Amount Paid
- Number of Items
- Cancellation / Delay / Refund flags
- Promo Code Used
- Premium Customer Flag
- Festival / Weekend Flag
- Delivery Partner Experience
- Delivery Efficiency Score

## 📈 Key KPIs

| KPI | Value |
|---|---:|
| Total Orders | 15,000 |
| Total Revenue | ₹17.86 lakh |
| Average Order Value | ₹119.08 |
| Average Delivery Time | 94.14 minutes |
| Average Customer Rating | 3.99 / 5 |
| Completed Orders | 11,380 |
| Cancelled Orders | 1,925 |
| Delayed Orders | 1,077 |
| Refunded Orders | 618 |

## 🔎 Key Insights

- The dataset contains 15,000 food delivery orders, providing a broad basis for operational and revenue analysis.
- City-tier analysis shows **Tier 3 contributing the highest revenue**, approximately **₹8.97 lakh**.
- Delivery performance is strongly associated with traffic conditions: average delivery time rises from approximately **87 minutes in low traffic to 101 minutes in high traffic**.
- Customer satisfaction is close to **4/5**, indicating generally positive but improvable service quality.
- Cancellations, delays, and refunds represent important operational areas for monitoring.
- Order size is available through the `number_of_items` field; the dashboard uses it as a proxy where a dedicated food-category field is unavailable.
- A dedicated payment-method field is not present in the dataset, so payment-method analysis is not claimed.

## 📊 Dashboard

The dashboard focuses on:

- Revenue and order KPIs
- Monthly revenue trends
- City-tier revenue comparison
- Traffic versus delivery performance
- Premium customer analysis
- Order status / outcome analysis
- Customer and delivery ratings

## 📁 Repository Structure

```text
Food-Delivery-Analytics/
│
├── README.md
│
├── Problem-Statement/
│   └── Problem-Statement.pdf
│
├── Report/
│   └── Food-Delivery-Analytics-Report.pdf
│
├── Dashboard/
│   └── food-delivery-analytics-dashboard.html
│
├── Dataset/
│   └── food_delivery_analytics_cleaned.csv
│
└── Screenshots/
    └── dashboard-preview.png
```

## 🚀 How to Use

1. Clone the repository.
2. Open the `Dataset` folder to inspect the cleaned data.
3. Open the dashboard file in a compatible environment/browser.
4. Review the KPI cards and interactive visualizations.
5. Refer to the project report for methodology, findings, and conclusions.

## ⚠️ Limitations

- The dataset does not provide a dedicated food-category field.
- The dataset does not provide a payment-method field.
- The dashboard therefore avoids presenting unsupported category/payment conclusions.
- The analysis is based on the available cleaned dataset and should not be interpreted as real-time platform performance.

## 👨‍💻 Author

**Project Author**

Food Delivery Analytics — Data Analytics & Visualization Project

## ⭐ Conclusion

The project demonstrates how food delivery transaction and operational data can be transformed into actionable business insights. The analysis highlights revenue performance, customer satisfaction, delivery efficiency, city-tier contribution, and operational issues such as cancellations, delays, and refunds.
