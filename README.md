# Sales Analysis Dashboard — Year 2023 FNP Data Set

![Sales Analysis Dashboard](Dashboard_Preview.png)

An interactive business intelligence dashboard built in **Microsoft Excel** using **Power Query**, **Power Pivot (Data Model)**, and **Pivot Charts** to analyze retail gifting sales, delivery performance, customer spending, and seasonal trends.

---

## Project Objective
To consolidate raw relational tables (`Customer`, `Orders`, and `Products`) into a clean data model and provide a single-screen interactive dashboard that tracks revenue drivers, top-performing products, hourly ordering behavior, and regional order volume.

---

## Repository Structure

```text
FNP-Sales-Analysis-Excel-Dashboard/
├── Raw_Data/
│   ├── Customer.xlsx
│   ├── Orders.xlsx
│   └── Products.xlsx
├── FNP_Sales_Dashboard_2023.xlsx
├── Dashboard_Preview.png
└── README.md
```

---

## Key Performance Indicators (KPIs)

| Metric | Value |
| :--- | :--- |
| **Total Orders** | 1,000 |
| **Total Revenue** | ₹3,520,984.00 |
| **Avg. Delivery Time** | 5.53 Days |
| **Avg. Customer Spend** | ₹3,520.98 |

---

## Workflow & Technical Implementation

### 1. Data Extraction & Cleaning (Power Query)
- Imported three raw tables from the `Raw_Data/` directory: **Customer** (demographics and city details), **Orders** (timestamps, order quantities, delivery duration, and revenue), and **Products** (product names, categories, prices, and occasions).
- Standardized data types, cleaned column headers, and created derived fields (`Month`, `Order Hour`, `Delivery Duration`, and `Day Name`).
- Applied **Left Joins** in Power Query to merge transactional order records with customer and product attributes.

### 2. Relational Data Modeling (Power Pivot)
- Loaded the transformed queries into the **Excel Data Model**.
- Configured table relationships in **Diagram View** (`Orders` connected to `Customer` via `Customer_ID` and `Products` via `Product_ID`) to support accurate cross-table filtering.

### 3. Analytical Views & Visualizations
- **Revenue By Occasion:** Compares revenue across *Anniversary* (`₹674,634`), *Raksha Bandhan* (`₹631,585`), *All Occasions* (`₹586,176`), *Holi* (`₹574,662`), *Birthday* (`₹408,184`), *Valentine's Day* (`₹331,930`), and *Diwali* (`₹313,783`).
- **Revenue By Category:** Share of revenue across product categories (*Colors* `29%`, *Cake* `21%`, *Soft Toys* `21%`, *Sweets* `9%`, *Plants* `8%`, *Mugs* `6%`).
- **Revenue By Hour (Order Time):** Hourly trend line showing customer ordering activity across 24 hours.
- **Revenue By Months:** Monthly revenue trajectory highlighting seasonal spikes in **August** and **February**.
- **Top 5 Products by Revenue:** Highlights best-selling items (*Magnum Set*, *Qux Gift*, *Dolores Gift*, *Harum Pack*, *Deserunt Box*).
- **Top 7 Cities by Order Count:** Tracks highest order volumes across key cities (*Imphal*, *Dhanbad*, *Korba*, *Haridwar*, *Bhavnagar*, *Dibrugarh*, *Guntakal*).

### 4. Interactive Slicers
- Connected **Category**, **Month**, and **Occasion** slicers across Pivot Tables via **Report Connections** for dynamic drill-down analysis.

---

## Key Business Insights
- **Occasion-Driven Revenue:** *Anniversary* (`₹674.6K`) and *Raksha Bandhan* (`₹631.6K`) generated the highest revenue, followed by *All Occasions* (`₹586.2K`) and *Holi* (`₹574.7K`).
- **Seasonal Peaks:** Revenue peaked sharply in **August** (~`₹737K`) and **February** (~`₹704K`), aligning with major festive and gifting periods.
- **Top Cities & Products:** *Imphal*, *Dhanbad*, and *Korba* led order volume, while *Magnum Set* and *Qux Gift* generated the highest product-level revenue.

---

## How to Use
1. Click the **Code** button at the top of this repository and select **Download ZIP** (or download `FNP_Sales_Dashboard_2023.xlsx` directly).
2. Open `FNP_Sales_Dashboard_2023.xlsx` in **Microsoft Excel (2016 or later / Microsoft 365)** with Power Pivot enabled.
3. Use the **Category**, **Month**, or **Occasion** slicers on the right panel to filter all KPI cards and charts dynamically.
