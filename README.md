# 🍽️ Zomato Restaurant Market Analysis (Excel & Power BI)

An end-to-end two-phase data analytics project analysing **9,243 restaurants** across **141 cities** and **15 countries** (`1,824` unique cuisine combinations and `1,465,262` customer votes) to uncover how pricing tiers, cuisine popularity, online delivery, and table booking drive customer ratings and engagement.

---

## 🎯 Business Objective

Analyse restaurant distribution, pricing tiers, cuisine popularity, and service availability (`Has Online delivery` and `Has Table booking`) across global cities to identify key drivers of higher customer ratings.

---

## 📊 Executive KPIs & Baseline Metrics

| KPI Card | Reported Value | Business Meaning |
| :--- | :--- | :--- |
| **# Restaurants** | `9,243` | Total unique restaurant listings analysed |
| **# Cities** | `141` | Total cities represented across the dataset |
| **# Countries** | `15` | Total countries covered (India, USA, UK, UAE, Indonesia, Brazil, etc.) |
| **Average Rating** | `2.66` | Overall average aggregate rating across all listings (including unrated `0` entries) |
| **# Votes** | `1,465,262` | Total customer ratings/votes submitted, measuring overall user engagement |
| **# Cuisines** | `1,824` | Distinct cuisine combinations offered across all listed restaurants |

---

## 🛠️ Phase 1: Microsoft Excel (Data Cleaning & Exploratory Analysis)

### A. Data Cleaning & Preparation
* **Formatting & Standardization:** Standardized column headers with text wrap, bold styling, and header fill, and verified numeric/text data types.
* **Duplicate & Null Handling:** Checked for duplicates via *Data → Remove Duplicates* (`0` duplicates found) and replaced blank `Cuisines` cells with `"Unknown"` using Find & Replace (`Ctrl + H`).
* **Text & Currency Cleaning:** Fixed corrupted currency encoding (e.g., converting `Pounds(??)` to `Pounds(£)`) using `SUBSTITUTE`, `LEFT`, and `MID`.
* **Data Enrichment (Country Mapping):** Built a currency-to-country reference sheet and mapped a new `Country` column into the main table using `VLOOKUP`.

### B. Exploratory Analysis (PivotTables & PivotCharts)
1. **Top 10 Cities by Restaurant Supply & Engagement** *(Clustered Bar Chart)* — Ranked cities by `Count of Restaurant ID` and `Sum of Votes` using a Top 10 Value Filter.
2. **Rating Distribution Across the Market** *(Pie Chart)* — Grouped `Rating text` against `Count of Restaurant ID` to visualize overall customer sentiment spread.
3. **Average Rating Across Price Ranges** *(Line Chart)* — Analysed `Price range` (`1–4`) against `Average of Aggregate rating` (isolating currency averages by country to avoid multi-currency distortion).
4. **Table Booking Impact** *(Clustered Column Chart)* — Compared `Has Table booking` (`Yes`/`No`) against `Average of Aggregate rating` and `Count of Restaurant ID`.
5. **Online Delivery Impact** *(Doughnut Chart)* — Evaluated the share of outlets offering online delivery and its correlation with average customer ratings.

---

## 📈 Phase 2: Microsoft Power BI (Interactive Executive Dashboard)

Built in **Power BI Desktop** using Power Query, Data Modeling, DAX, and interactive Country slicers.

### Dashboard Preview

<img width="1211" height="692" alt="Zomato Dashbord Preview" src="https://github.com/user-attachments/assets/5ca4a0ab-c239-40c0-b065-c6dab7260fa9" />


### Dashboard & Visuals
* **City-Wise Restaurant Counts** *(Bubble Map)* — Maps `City` (`Latitude` & `Longitude`) sized by `Count of Restaurant ID`, highlighting heavy concentration in India alongside clusters across North America, Europe, Southeast Asia, South Africa, and Oceania.
* **Costly Cuisines** *(Clustered Bar Chart)* — Ranks `Cuisines` by `Sum of Average Cost for two`, led by **Italian, Continental** (`0.81M`), **Asian, Indonesian, Western** (`0.80M`), and **Sunda, Indonesian** (`0.60M`).
* **Popular Cuisines** *(Clustered Bar Chart)* — Ranks `Cuisines` by restaurant count, led by **North Indian** (`1,565`), **North Indian, Chinese** (`1,238`), **North Indian, Mughlai** (`965`), **Fast Food** (`750`), and **Chinese** (`723`).
* **Online Booking Adoption** *(Pie Chart)* — Shows **2,407** outlets (`26.04%`) offer online delivery vs. **6,836** outlets (`73.96%`) without it.
* **Table Booking Adoption** *(Donut Chart)* — Shows **1,152** outlets (`12.46%`) support advance table booking vs. **8,091** outlets (`87.54%`) without reservations.

---

## 💡 Business Recommendations:


Standardize Currency & Rated-Only KPIs in Reporting: Filter cost visuals by single country/currency and display a rated-only average score alongside 2.66 to give stakeholders distortion-free decision metrics.
Expand Online Delivery Onboarding: Target the 73.96% (6,836) of listed restaurants without online delivery—especially high-rated outlets in top cities—to unlock immediate order volume growth.
Promote Table Booking in High-Ticket Cuisiness: Pitch advance table reservations to the 87.54% (8,091) non-booking restaurants, focusing on costly cuisines like Italian, Continental, and Japanese where dine-in margins are highest.
Drive First-Time Reviews for Unrated Outlets: Launch in-app review prompts for 0-rated listings to lift the overall platform average rating above 2.66 and build stronger customer trust.

