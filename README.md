<div align="center">

<img src="banner.jpeg" alt="BMW Sales Performance Power BI Dashboard" width="100%">

# BMW Sales Performance & Market Analysis

### An interactive Power BI project analysing 15 years of BMW sales (2010–2024)

<p>
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/DAX-1F3A5F?style=for-the-badge" alt="DAX">
  <img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Excel">
  <img src="https://img.shields.io/badge/Power%20Query-4A78AD?style=for-the-badge" alt="Power Query">
  <img src="https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge" alt="Status">
</p>

<p>
  <a href="#-project-overview">Overview</a> •
  <a href="#-dashboard-gallery">Dashboards</a> •
  <a href="#-key-insights">Insights</a> •
  <a href="#-dax-measures">DAX</a> •
  <a href="#-how-to-open">How to open</a> •
  <a href="#-author">Author</a>
</p>

</div>

---

## 📌 Project overview

This **BMW sales Power BI project** turns 50,000 sales records into a clean, interactive report. It has a **home page and 4 linked dashboards** with page navigation, slicers, KPI cards, charts and heatmap matrices, so anyone can explore how BMW sales vary by **model, region, fuel type and vehicle attributes**.

| | |
|---|---|
| **Dataset** | 50,000 records, 2010–2024, 11 columns |
| **Tools** | Power BI Desktop, DAX, Power Query, Excel |
| **Goal** | Find what drives BMW sales volume and how sales changed over time |
| **Output** | 1 home page + 4 dashboards |

### 🔢 At a glance

| 🚗 Total sales | 💲 Avg price | 🗂 Records | 📈 YoY (2024) |
|:---:|:---:|:---:|:---:|
| **253.4M** units | **$75.0K** | **50,000** | **+7.7%** |

---

## 🖼 Dashboard gallery

### Home
<img src="home.png" alt="Home page" width="100%">

### 1 · Executive Overview
Sales trend, year over year change, high sales share, sales by fuel type and top models.
<img src="executive -overview.png" alt="Executive Overview dashboard" width="100%">

### 2 · Model Performance
Top and lowest model, model family share, price vs volume and region by model.
<img src="model-performance.png" alt="Model Performance dashboard" width="100%">

### 3 · Regional Analysis
Share by region, sales trend by region, region by year and region by fuel type.
<img src="regional-analysis.png" alt="Regional Analysis dashboard" width="100%">

### 4 · Vehicle Attributes
Fuel type, transmission, color, engine size, price band and mileage band.
<img src="vehicle-attributes.png" alt="Vehicle Attributes dashboard" width="100%">

---

## 💡 Key insights

- 📊 **Steady demand:** yearly sales stay between **16.3M and 17.9M** units. They peaked in **2022 (17.9M)**, dipped in 2023 (16.3M) and recovered in **2024 (17.5M, +7.7%)**.
- 🏆 **Top model:** the **7 Series** leads with about **23.8M** units. The **M3** is lowest at about **22.3M**, a gap of only about 6%.
- 🌏 **Top region:** **Asia** leads with about **43.0M** units. South America and Africa are lowest at about **41.6M**.
- ⛽ **Fuel type:** **Hybrid** leads at about **64.5M**. Petrol, Electric and Diesel are all within about 3%.
- ⚙️ **Transmission and color:** almost a 50/50 split between automatic and manual. Red is the top color.
- 🔍 **Sales are very evenly spread.** Price, mileage and engine size show almost no relationship with sales volume, so no single factor strongly drives sales.

---

## 🧮 DAX measures

<details>
<summary>Click to view the main measures</summary>

```DAX
Total Sales    = SUM(Sales_Volume)
Avg Price      = AVERAGE(Price_USD)
Records        = COUNTROWS(table)
Avg Mileage    = AVERAGE(Mileage_KM)
Avg Engine Size = AVERAGE(Engine_Size_L)

Sales PY = CALCULATE([Total Sales], Year = MAX(Year) - 1)
YoY %    = DIVIDE([Total Sales] - [Sales PY], [Sales PY])
YoY Change = IF(ISBLANK([Sales PY]), BLANK(), [Total Sales] - [Sales PY])

Market Share % = DIVIDE([Total Sales], CALCULATE([Total Sales], ALL(table)))
High Sales %   = DIVIDE(CALCULATE([Total Sales], Sales_Classification = "High"), [Total Sales])
Manual Share % = DIVIDE(CALCULATE([Total Sales], Transmission = "Manual"), [Total Sales])
```
</details>

---

## 🗃 Dataset

<details>
<summary>Click to view the columns</summary>

| Column | Description |
|---|---|
| Model | BMW model (3 Series, 5 Series, 7 Series, M3, M5, X1, X3, X5, X6, i3, i8) |
| Year | Sales year, 2010–2024 |
| Region | Africa, Asia, Europe, Middle East, North America, South America |
| Color | Vehicle color |
| Fuel_Type | Petrol, Diesel, Hybrid, Electric |
| Transmission | Manual or Automatic |
| Engine_Size_L | Engine size in litres |
| Mileage_KM | Mileage in kilometres |
| Price_USD | Price in US dollars |
| Sales_Volume | Units sold |
| Sales_Classification | High or Low |

Extra columns created in Power Query: **Mileage Band, Price Band, Engine Band** (with sort-order columns).
</details>

---

## 🚀 How to open

1. Install **Power BI Desktop** (free from Microsoft).
2. Download the `.pbix` file from this repository.
3. Open it. If asked, point the data source to the Excel file in this repository.
4. Hold **Ctrl** and click a page button to move between dashboards.

---

## 🛠 Skills used

`Data cleaning` · `Data modelling` · `DAX` · `Power Query` · `KPI cards` · `Interactive slicers` · `Page navigation` · `Data storytelling` · `Dashboard design`

---

## 👨‍💻 Author

**Bhartesh Prakash Bhujaballi**
B.E. Information Science & Engineering · City Engineering College, Bengaluru

[![GitHub](https://img.shields.io/badge/GitHub-BharteshBhujaballi-181717?style=for-the-badge&logo=github)](https://github.com/BharteshBhujaballi)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/bhartesh-bhujaballi-92b7083b5)

<div align="center">

⭐ If you like this **BMW Power BI project**, please give it a star! ⭐

<sub>Keywords: BMW sales analysis · Power BI dashboard · DAX · data visualization · business intelligence · sales analytics · data analyst portfolio project</sub>

</div>
