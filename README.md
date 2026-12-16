# Mobile Sales Analytics Dashboard (Power BI)

An interactive Power BI dashboard built to analyze mobile retail sales performance, customer purchasing behavior, product demand, and payment preferences using the `Day - 30 - Mobile Sales Data.xlsx` dataset.

---

## Dashboard Overview

![Mobile Sales Analytics Dashboard](dashboard.png)

*(Tip: Upload your dashboard screenshot to the repository as `dashboard.png`—or update the filename above—so it renders directly here.)*

---

## Key Performance Indicators (KPIs)

| Metric | Value | Description |
| :--- | :--- | :--- |
| **Total Sales** | **769M** | Total revenue generated across all mobile sales |
| **Total Quantity** | **19K** | Total number of mobile units sold |
| **Total Transactions** | **4K** | Total completed customer transactions |
| **Average Unit Price** | **40.11K** | Average selling price per mobile unit |

---

## Key Insights & Findings

- **Top-Performing Brands:** **Apple** leads overall performance with **161.62M** in sales (`3,932` units across `783` transactions), closely followed by **Samsung** (**160.04M**) and **OnePlus** (**153.72M**).
- **Top Revenue-Generating Models:** **iPhone SE** (`60M`), **OnePlus Nord** (`58M`), and **Galaxy Note 20** (`56M`) drive the highest revenue among individual models.
- **Monthly Demand Trends:** Product demand peaks in **July** (`1,700` units) and **March** (`1,696` units), while **February** records the lowest volume (`1,451` units).
- **Day-of-Week Sales Pattern:** **Saturday** generates the highest sales (**115M**), followed by **Monday** (**114M**), whereas **Wednesday** records the lowest (**105M**).
- **Payment Method Preferences:** Transactions are evenly distributed across digital and cash channels, with **UPI** leading slightly at **26.36%**, followed by **Debit Card** (`24.72%`), **Credit Card** (`24.69%`), and **Cash** (`24.22%`).
- **Customer Satisfaction:** Customer ratings skew positive, with **5-star ratings** accounting for the largest share (`1.49K` transactions) compared to **1-star ratings** (`0.31K`).

---

## Dashboard Visuals & Features

- **KPI Cards:** High-level summary of Total Sales, Total Quantity, Total Transactions, and Average Unit Price.
- **Total Sales by Customer Age (Scatter Chart):** Examines revenue distribution across customer ages (`18–59`).
- **Total Quantity by Month (Line Chart):** Tracks monthly unit demand fluctuations across the year.
- **Customer Rating (Funnel Chart):** Displays transaction volume across 1-to-5 star ratings.
- **Total Transactions by Payment Method (Pie Chart):** Breaks down transaction share across UPI, Debit Card, Credit Card, and Cash.
- **Brand Performance Table:** Compares Total Sales, Total Quantity, and Total Transactions across mobile brands.
- **Total Sales by Mobile Model (Horizontal Bar Chart):** Highlights top revenue-generating smartphone models.
- **Total Sales by Day Name (Area Chart):** Visualizes daily sales performance from Saturday to Wednesday.
- **Interactive Slicers:** Filter the entire report dynamically by **Month**, **Mobile Model**, **Payment Method**, **Brand**, and **Day Name**.

---

## Repository Structure

```text
PowerBI_Project/
├── Business_Requirements.md          # Project scope, KPIs, and analytical requirements
├── Day - 30 - Mobile Sales Data.xlsx # Raw dataset used for analysis
├── README.md                         # Project documentation and key findings
└── dashboard.png                     # Power BI dashboard preview (optional)
