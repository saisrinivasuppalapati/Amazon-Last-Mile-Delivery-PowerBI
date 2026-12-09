# Amazon Last-Mile Delivery | Executive Control Tower (Power BI)

An end-to-end Business Intelligence and root-cause analytics solution analyzing **44,000+ last-mile delivery orders** from the Kaggle Amazon Delivery Dataset to diagnose SLA breaches, fleet efficiency, and operational bottlenecks.

**Author:** Sai Srinivas Uppalapati  
**Tools:** Power BI Desktop, Power Query (M), DAX, Star Schema Data Modeling

---

# Amazon Last-Mile Delivery | Executive Control Tower (Power BI)

An end-to-end Business Intelligence and root-cause analytics solution analyzing **44,000+ last-mile delivery orders** from the Kaggle Amazon Delivery Dataset to diagnose SLA breaches, fleet efficiency, and operational bottlenecks.

**Author:** Sai Srinivas Uppalapati  
**Tools:** Power BI Desktop, Power Query (M), DAX, Star Schema Data Modeling

---

## 1. Repository Structure
```text
Amazon-Last-Mile-Delivery-PowerBI/
├── Assets/
│   ├── page1.png
│   ├── page2.png
│   └── modelview.png
├── Data/
│   └── amazon_delivery.csv
├── Amazon_LastMile_Control_Tower.pbix
└── README.md
---

## 2. Business Problem
Last-mile logistics operations experienced an overall **SLA Breach Rate of 51.20%** and an **On-Time Delivery (OTD) rate of 48.80%**, with an average delivery duration of **124.91 minutes** and **10 minutes** average pickup wait time. Leadership needed an executive control tower to monitor daily performance and isolate whether delays were driven by product categories, geographic zones, weather/traffic conditions, fleet types, or delivery agent performance.

---

## 3. Data Architecture & Modeling
* **Data Source:** Public Amazon Last-Mile Delivery Dataset (`Data/amazon_delivery.csv`, sourced via Kaggle), containing order timestamps, pickup times, geographic coordinates, area classifications, weather/traffic states, vehicle types, and agent ratings.
* **ETL & Cleaning (Power Query):** Standardized date and timestamp fields, converted text-formatted wait durations (`Pickup_Wait_Mins`) into numeric types, derived delivery hour and day-type attributes, and classified SLA compliance statuses.
* **Star Schema Design:** Modeled `Fact_deliveries` at the center of five dimension tables (`Dim_Date`, `Dim_area`, `Dim_category`, `Dim_condition`, `Dim_vehicle`) using single-direction `1:*` relationships, supported by a dedicated `_Measures` table for DAX calculations.

![Star Schema Data Model](Assets/star_schema_model.png)

---

## 4. Dashboard Overview

### Page 1: Executive Control Tower
Tracks high-level KPIs alongside daily volume vs. OTD trends, geographic OTD breakdown, hourly SLA breach spikes, and category-level delivery times.

![Executive Control Tower](Assets/executive_control_tower.png)

### Page 2: Delay Root-Cause Analysis
Drills into operational drivers using a Weather × Traffic SLA breach heatmap, traffic delay impact, vehicle fleet OTD comparison, and agent rating performance curves.

![Delay Root-Cause Analysis](Assets/delay_root_cause.png)

---

## 5. Key Analytical Findings
1. **External Factors Outweigh Product Category:** Average delivery time remains virtually flat (~134 mins) across all product categories (Cosmetics, Kitchen, Sports, Skincare, Apparel, Snacks, Pet Supplies), proving delays are driven by external logistics conditions rather than item type.
2. **Geographic & Peak-Hour Bottlenecks:** Semi-Urban zones suffer severe fulfillment lag (~6% OTD compared to ~63% in Urban areas), while SLA breaches surge during lunch hours (`11:00–14:00` at ~60%) and peak during evening rush (`19:00–21:00` at ~70%).
3. **Compounding Weather & Traffic Risk:** Severe traffic jams push average delivery time from ~100 mins (Low traffic) to ~148 mins (Jam). Combined with poor visibility—specifically **Cloudy + Jam (88.93% breach)** and **Fog + Jam (87.27% breach)**—SLA failures nearly triple compared to Sunny conditions (**26.80% breach**).
4. **The 4.5 Agent Rating Cliff & Fleet Gap:** Delivery agents rated below `4.5` average `165–180` minutes per order, whereas agents rated `4.5+` average `~115` minutes—a ~50-minute efficiency gap. Additionally, motorcycles lag at `~45%` OTD compared to scooters (`~54%`) and vans (`~54%`).

---

## 6. Actionable Recommendations
* **Dynamic SLA Buffers:** Adjust customer ETA commitments dynamically during `11:00–14:00` and `19:00–21:00` peak windows and high-risk weather/traffic combinations.
* **Semi-Urban Micro-Hubs:** Rebalance rider allocation and evaluate localized staging points for Semi-Urban routes to lift OTD closer to Urban benchmarks.
* **Agent Coaching & Fleet Reassignment:** Pair sub-4.5 rated agents with targeted route-navigation coaching and prioritize scooters/vans for congested high-density corridors.

---

## 7. How to Use
1. Clone this repository or download `Amazon_LastMile_Control_Tower.pbix`.
2. Open the file in **Power BI Desktop** (free).
3. Use the top header slicers (**Month**, **Area**, **Day Type**) or click any visual element to cross-filter metrics dynamically across both report pages.
