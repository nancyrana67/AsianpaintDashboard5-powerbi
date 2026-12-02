# 🎨 Asian Paints — Enterprise Sales & Performance Analytics Dashboard

## 📌 Overview
This project presents an end-to-end Business Intelligence solution developed in **Microsoft Power BI** (utilizing the modern **Power BI Project `.pbip`** developer architecture) for **Asian Paints**. By transforming raw, unorganized operational and retail data into a structured Star Schema data model, this dashboard provides executive stakeholders with real-time visibility into revenue streams, product category performance, regional distribution, and actionable business insights.

> **📸 Dashboard Preview:**
> 
> *(Action Required: Export a high-resolution screenshot of your final `asisnpaintsD55.Report` view in Power BI Desktop and save it to `./assets/dashboard_overview.png`)*
> 
> `![Asian Paints Executive Dashboard Preview](./assets/dashboard_overview.png)`

---

## 🎯 Problem Statement
In a large-scale decorative and industrial coatings enterprise like **Asian Paints**, tracking performance across thousands of SKUs, dealer networks, and regional territories presents significant analytical challenges:
* Decision-makers often rely on fragmented spreadsheets across sales, supply chain, and regional zones.
* Key performance indicators (KPIs) lack real-time context, seasonal tracking (e.g., festive/monsoon demand shifts), and Year-over-Year (YoY) comparisons.
* Granular insights—such as high-margin decorative emulsions vs. low-margin industrial coatings, or underperforming regional depots—remain hidden beneath raw transactional records.

**Objective:** Build an automated, version-controlled (`.pbip`), and visually intuitive Power BI dashboard to bridge the gap between raw retail/distributor data and executive decision-making.

---

## ✨ Key Features
* **Modern `.pbip` Project Architecture:** Structured using Power BI Project files (`asisnpaintsD55.Report` and `.SemanticModel`) for clean Git version control and collaborative development.
* **Automated ETL Pipeline:** Cleaned, transformed, and standardized raw tables using Power Query (M Language).
* **Robust Data Modeling:** Implemented a Star Schema architecture linking transactional Fact tables with Product, Region/Depot, Dealer, and Date Dimension tables.
* **Dynamic DAX Measures:** Engineered custom time-intelligence and financial aggregation formulas (e.g., YTD Revenue, YoY Growth %, Gross Profit Margins, Moving Averages).
* **Executive Storytelling:** Designed with a clean visual hierarchy, Asian Paints-inspired brand color harmony, conditional formatting, and custom hover tooltips.
* **Cross-Filtering & Drill-Through:** Seamless interactivity allowing executives to slice data dynamically from National levels down to specific States, Cities, and Product SKUs.

---

## 📂 Project Structure
This repository follows the official **Power BI Project (`.pbip`)** folder structure, separating the report definition from the semantic data model for optimal version control:

```text
├── 📁 asisnpaintsD55.Report/          # Report layout, pages, visuals, and theme metadata
│   ├── 📁 definition/                # JSON definitions for report pages and visuals
│   ├── 📁 StaticResources/           # Custom themes, color palettes, and brand logos
│   └── 📄 report.json                # Core report configuration
├── 📁 asisnpaintsD55.SemanticModel/   # Data model, relationships, Power Query, and DAX
│   └── 📁 definition/                # TMDL/BIM model definitions
├── 📁 assets/                        # Documentation screenshots for GitHub
│   ├── dashboard_overview.png        # Full report view screenshot
│   ├── data_model.png                # Star schema relationship view
│   └── kpi_cards.png                 # Close-up of executive KPIs & slicers
├── 📄 asisnpaintsD55.pbip            # Main Power BI Project pointer file (Open this in PBI)
├── 📄 LICENSE                        # MIT License documentation
└── 📄 README.md                      # Project documentation
```

---

## 🔄 Project Workflow
1. **Data Extraction & Ingestion:** Imported raw Asian Paints sales, product catalog, and regional depot datasets into Power BI Desktop.
2. **Data Cleaning & Transformation (Power Query):** Handled null values, standardized SKU codes and currency formats, removed duplicate transactions, and created calculated columns.
3. **Data Modeling (Star Schema):** Established `1-to-Many` relationships between Dimension tables (`Dim_Product`, `Dim_Region`, `Dim_Date`) and the central `Fact_Sales` table.
4. **DAX Calculations:** Authored explicit measures for core financial and volume metrics to ensure accurate dynamic filtering.
5. **UI/UX & Report Design (`asisnpaintsD55.Report`):** Built the report canvas focusing on clear typography, alignment, and intuitive navigation.
6. **Validation & Testing:** Cross-checked dashboard totals against raw source data to ensure 100% numerical accuracy.

---

## 🗄️ Dataset Details
The semantic model is structured in a **Star Schema** comprising **1 Central Fact Table** and **4 Dimension Tables**:

| Table Name | Table Type | Description | Key Fields |
| :--- | :--- | :--- | :--- |
| **`Fact_Sales`** | Fact | Contains transactional sales records, revenue, discounts, and volume metrics. | `Order_ID`, `Date_Key`, `Product_ID`, `Region_ID`, `Sales_Amount`, `Profit`, `Quantity_Liters` |
| **`Dim_Product`** | Dimension | Descriptive product catalog (Interior/Exterior Emulsions, Enamels, Wood Finishes, Waterproofing). | `Product_ID`, `Product_Name`, `Category`, `Sub_Category`, `Finish_Type`, `Unit_Price` |
| **`Dim_Region`** | Dimension | Geographical and sales territory hierarchy across India (North, South, East, West). | `Region_ID`, `Zone`, `State`, `City`, `Depot_Name` |
| **`Dim_Dealer`** | Dimension | Distribution channel and dealer tier classifications. | `Dealer_ID`, `Dealer_Name`, `Channel_Type` (Retail/Institutional), `Tier` |
| **`Dim_Date`** | Dimension | Dedicated calendar table enabling Time Intelligence calculations. | `Date`, `Year`, `Fiscal_Quarter`, `Month`, `Day_of_Week` |

> **📸 Data Model View:**
> 
> *(Action Required: Take a screenshot of your Model View in Power BI showing table relationships and save to `./assets/data_model.png`)*
> 
> `![Data Model](./assets/data_model.png)`

---

## 📈 Executive Dashboard Breakdown

### 1. Dashboard Architecture
The `asisnpaintsD55.Report` canvas is structured using a **Z-Pattern visual hierarchy** to guide executives naturally from high-level summaries to granular operational breakdowns:
* **Top Banner:** Asian Paints dashboard header, report navigation tabs, and global KPI cards.
* **Left / Top Control Panel:** Interactive slicers for rapid data slicing by Fiscal Year, Zone, and Product Category.
* **Center Canvas:** Primary revenue trend charts (Line/Area charts) and category-wise performance comparisons (Clustered Bar/Column charts).
* **Bottom / Right Panel:** Detailed regional performance matrix tables, geospatial maps, and top-performing SKU breakdowns.

### 2. Core Dashboard KPI Cards
At the top of the report, high-impact KPI cards display real-time performance alongside comparative indicators (vs. Previous Year):
* **Total Revenue (Net Sales):** `₹[Insert Value]` *(+X% YoY)*
* **Total Gross Profit:** `₹[Insert Value]` *(X% Margin)*
* **Total Volume Sold:** `[Insert Value] Liters`
* **Average Order Value (AOV):** `₹[Insert Value]`

### 3. Interactive Slicers & Controls
To empower self-service business analytics, the dashboard includes dynamic slicers:
* **Timeline / Fiscal Period Slicer:** Filter dynamically by Year, Quarter, or Month (to analyze pre-Diwali/festive surges).
* **Geographical Slicer:** Filter by Zone (`North`, `South`, `East`, `West`) and State.
* **Product Category Slicer:** Filter by `Interior Walls`, `Exterior Walls`, `Waterproofing`, `Wood & Metal Finishes`.
* **Reset Filters Button:** Custom bookmark action to clear all active selections in one click.

> **📸 Visual Highlights (KPIs & Slicers):**
> 
> *(Action Required: Add a cropped screenshot highlighting your KPI cards and slicer panel to `./assets/kpi_cards.png`)*
> 
> `![KPIs and Slicers](./assets/kpi_cards.png)`

---

## 🛠️ Tech Stack
* **Business Intelligence Tool:** Microsoft Power BI Desktop (`.pbip` Project Format)
* **Data Transformation (ETL):** Power Query (M Language)
* **Data Modeling & Analytics:** DAX (Data Analysis Expressions)
* **Version Control:** Git & GitHub (tracking `.Report` & `.SemanticModel` JSON/TMDL metadata)
* **Design & Prototyping:** Power BI Custom JSON Themes & PowerPoint Canvas Backgrounds

---

## 💡 Results and Insights
*(Action Required: Replace the bracketed placeholders below with the actual numbers from your `asisnpaintsD55` dashboard)*
* **Top Performing Category:** **Interior & Exterior Decorative Emulsions** generated the highest revenue, contributing **[X]%** to overall sales volume.
* **Seasonal Demand Surge:** Peak sales performance was observed during **[Q3 / Festive Months]**, showing a **[X]%** surge compared to the annual monthly average.
* **Regional Dominance:** The **[West / South] Zone** led total revenue generation, driven by high dealer density in metropolitan hubs.
* **Margin Optimization Opportunity:** While **[Sub-Category/Product]** achieved high unit volume, promotional dealer discounts compressed its net profit margin to **[X]%**, highlighting an area for pricing optimization.

---

## 🚀 Advantages
* **Version-Controlled BI (`.pbip`):** Unlike traditional binary `.pbix` files, the `.Report` folder structure enables transparent code reviews, diff tracking, and seamless GitHub collaboration.
* **Single Source of Truth:** Consolidates scattered sales, product, and territory records into one unified, reliable analytical model.
* **Time Efficiency:** Eliminates manual Excel reporting through automated Power Query ETL pipelines.
* **Actionable Intelligence:** Empowers regional managers and executives to spot underperforming territories and high-margin product opportunities instantly.

---

## 📜 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for full details.

---

## ✍️ Author
**Nancy Rana**
> *"Data transformed into structure becomes insights; insights transformed into strategy becomes growth."*

* **LinkedIn:** [Your LinkedIn Profile Link]
* **GitHub:** [Your GitHub Profile Link]
* **Portfolio:** [Your Portfolio Link]

---

## 🙏 Acknowledgements
* Special thanks to mentors, professors, and the Power BI developer community for guidance on `.pbip` project structuring, Star Schema data modeling, and visual storytelling.
* Dataset inspired by **Asian Paints** enterprise retail and distribution operations.