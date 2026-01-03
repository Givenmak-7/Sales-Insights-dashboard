# 📊 Sales Insights Dashboard (Power BI)

## 📌 Project Overview
This project focuses on analyzing sales data to uncover trends, patterns, and key revenue drivers using **Python (pandas)** for data exploration and **Power BI** for visualization.

The goal of the project is to build a clear, executive-style dashboard that answers common business questions such as:
- How are sales performing over time?
- Which products and regions drive the most revenue?
- What causes spikes in daily sales?

---

## 🗂 Dataset
The dataset contains **30 sales transactions** with the following fields:

- `order_id` — Unique identifier for each order  
- `date` — Date of the transaction  
- `product` — Product sold  
- `region` — Sales region  
- `customer` — Customer name  
- `sales` — Sales value  
- `quantity` — Number of items sold  

The data was initially explored in **Excel**, then analyzed using **pandas**, and finally visualized in **Power BI**.

---

## 🧪 Data Exploration & Analysis
Data exploration was performed using Python:

- Verified data types and missing values
- Converted date column to datetime format
- Generated summary statistics (mean, median, standard deviation)
- Identified sales distribution patterns and outliers

### Key Statistical Insight
- The **mean sales value** is significantly higher than the **median**
- The **standard deviation is very high**, indicating large variability
- This suggests that **a small number of high-value transactions** (e.g. laptops) heavily influence total sales

---

## 📈 Power BI Dashboard
The Power BI dashboard includes:

### 🔹 KPI Cards
- **Total Sales**
- Aggregated using `SUM(total_value)`
- Formatted for clarity (thousands, no decimals)

### 🔹 Sales Over Time (Line Chart)
- X-axis: Date (continuous)
- Y-axis: Total Sales
- Used to identify trends and spikes

### 🔹 Key Insight
Sales spikes were identified on specific dates and traced back to **laptop sales**, which are significantly higher in value compared to other products.  
These transactions disproportionately increase daily total sales.

---

## 🧠 Key Insights
- Revenue is **not evenly distributed** across days
- **Laptop sales** are the primary drivers of sales spikes
- The business is partially dependent on **high-value, low-frequency transactions**
- Median sales provide a better representation of a typical order than the mean

---

## 🛠 Tools & Technologies
- **Python**
  - pandas
- **Excel**
  - Initial data inspection and CSV preparation
- **Power BI**
  - Data modeling
  - Dashboard creation
  - Visual analytics


---

## 🚀 What I Learned
- How to explore and validate data using pandas
- The importance of median vs mean in skewed datasets
- How high-value products impact sales trends
- Building clean, business-focused dashboards in Power BI
- Translating data into actionable insights

---

## 📬 Contact
If you have feedback or questions about this project, feel free to reach out or open an issue.



