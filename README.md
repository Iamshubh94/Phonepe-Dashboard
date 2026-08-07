# PhonePe UPI Transaction Dashboard

An interactive Power BI dashboard for analyzing UPI transaction data on the PhonePe platform, built using SQL for data processing and Power BI for visualization and reporting.

![Dashboard Preview](dashboard_screenshot.png)

## 📌 Overview

This project provides a real-time-style overview of UPI transactions, enabling stakeholders to explore payment behavior across states, cities, merchants, banks, categories, and devices. It surfaces key metrics such as transaction value, cashback, fees, and risk scores to support data-driven decision-making around digital payments.

## 🎯 Objective

- Analyze UPI transaction patterns across regions, merchants, and payment categories
- Track key financial metrics (transaction amount, cashback, fees)
- Identify device and platform usage trends among users
- Monitor risk scores to flag potentially anomalous transactions
- Enable filtering by merchant, bank, state, gender, UPI app, city, and month for granular analysis

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| SQL | Data extraction, cleaning, and aggregation |
| Power BI | Dashboard design, data modeling, and visualization |
| DAX | Custom measures for KPIs (Max, Average, Count aggregations) |
| Power Query | Data transformation and ETL |

## 📊 Dashboard Features

**Filters / Slicers**
- Merchant Name
- Bank Name
- State
- Gender
- UPI App
- City
- Month (Jan–Dec)

**KPI Cards**
- Max Transaction Amount (INR)
- Max Cashback (INR)
- Max Transaction Fee (INR)
- Average Risk Score

**Visualizations**
- **Category-wise Spend Treemap** – Transaction distribution across Utilities, Food & Dining, Recharge, Entertainment, Fuel, Travel, Financial Services, Shopping, Healthcare, Grocery, and Education
- **Daily Transaction Trend** – Line chart of max transaction amount over the month
- **Device OS Split** – Pie chart comparing Android vs iOS usage
- **UPI App Usage by State** – Bar chart comparing app adoption across states
- **Payment Mode by City** – Geo map visualization of payment mode distribution

## 📁 Project Structure

```
phonepe-upi-dashboard/
│
├── dataset/
│   └── phonepe_transactions.csv        # Raw/cleaned transaction data
│
├── sql/
│   └── data_cleaning_queries.sql       # SQL scripts for data prep
│
├── powerbi/
│   └── PhonePe_UPI_Dashboard.pbix      # Power BI dashboard file
│
├── images/
│   └── dashboard-screenshot.png        # Dashboard preview image
│
└── README.md
```

## 🔑 Key Insights

- Identified peak transaction days and monthly spending trends
- Highlighted the most-used payment categories and UPI apps by region
- Compared device platform preference (Android vs iOS) among users
- Flagged transactions with high risk scores for further review

## 🚀 How to Use

1. Clone this repository
   ```bash
   git clone https://github.com/<your-username>/phonepe-upi-dashboard.git
   ```
2. Open `PhonePe_UPI_Dashboard.pbix` in Power BI Desktop
3. Refresh the data source (update the connection if using your own dataset)
4. Explore the dashboard using the available filters and slicers

## 📂 Dataset

> *Add details here: source of the data (e.g., synthetic dataset, Kaggle, PhonePe Pulse open data), number of records, and time period covered.*

## 📈 Future Enhancements

- Add year-over-year (YoY) comparison view
- Integrate real-time data refresh via API
- Add fraud detection model output as a dedicated risk dashboard page

## 👤 Author

**Shubham Kumar**
📍 Raipur, Chhattisgarh
🔗 [LinkedIn]([#](https://www.linkedin.com/in/shubham-kumar-13a0b9225/)) | [GitHub](#)

---
*This project was built as part of a data analytics portfolio to demonstrate skills in SQL, data visualization, and business intelligence using Power BI.*
