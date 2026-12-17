# 📊 Sales Profitability & Discount Effectiveness Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![ZoomCharts PRO](https://img.shields.io/badge/ZoomCharts-Drill%20Down%20PRO-1E293B?style=for-the-badge)
![FP20 Challenge 43](https://img.shields.io/badge/FP20%20Analytics-Challenge%2043-2563EB?style=for-the-badge)

> **Helping retail decision-makers look beyond top-line revenue to understand where holiday sales generate contribution profit, where deep discounts and returns erode margins, and how results differ across campaigns, products, European markets, channels, and customer segments.**

---

## 📑 Table of Contents

- [🎯 Project Overview & Business Problem](#-project-overview--business-problem)
- [📈 Executive KPI & Full P&L Bridge](#-executive-kpi--full-pl-bridge)
- [🖼️ Dashboard Preview & Page Breakdown](#️-dashboard-preview--page-breakdown)
- [💡 Deep-Dive Findings & Data Story](#-deep-dive-findings--data-story)
  - [1. The Laptop Discount Trap & Rival Brand Gaps](#1--the-laptop-discount-trap--rival-brand-gaps)
  - [2. Three-Season Trajectory & The 2025/26 Black Friday Turnaround](#2--three-season-trajectory--the-202526-black-friday-turnaround)
  - [3. The Discount Cliff & Hidden €28,969 All-In Return Cost](#3--the-discount-cliff--hidden-28969-all-in-return-cost)
  - [4. Product Mix vs. Logistics Multipliers Across 8 European Cities](#4--product-mix-vs-logistics-multipliers-across-8-european-cities)
  - [5. Channel × Customer Segment Gaps & Basket Economics](#5--channel--customer-segment-gaps--basket-economics)
- [🧱 Star Schema Data Model & Power Query Hygiene](#-star-schema-data-model--power-query-hygiene)
- [🧮 DAX Measure Library (Collapsible)](#-dax-measure-library-collapsible)
- [🚀 Actionable Retail Recommendations](#-actionable-retail-recommendations)
- [⚠️ Analytical Guardrails & Limitations](#️-analytical-guardrails--limitations)
- [📁 Repository Structure & Local Setup](#-repository-structure--local-setup)

---

## 🎯 Project Overview & Business Problem

Built for the **FP20 Analytics & ZoomCharts Power BI Challenge 43**, this interactive 3-page Power BI report puts the viewer in the seat of a **Retail Sales Analyst** evaluating three completed October–January holiday trading windows (**2023/24, 2024/25, and 2025/26**).

Promotional discounts drive holiday traffic, but **refunds, product costs, fulfilment, payment fees, return handling, and allocated campaign spending** all compress the bottom line. This report bridges the gap between gross revenue and true contribution profit so leadership can pinpoint where high sales fail to translate into profit.

| Dataset Dimension | Coverage |
| :--- | :--- |
| **Transactions & Volume** | `7,735` sales lines \| `5,406` unique orders \| `9,659` units sold \| `1,198` units returned |
| **Time Window** | `3` holiday seasons (`2023/24`, `2024/25`, `2025/26`) \| `369` active trading days (Oct 1–Jan 31) |
| **Product Assortment** | `16` products \| `8` subcategories \| `8` rival brand pairs \| `4` categories (`Electronics`, `Apparel`, `Home & Living`, `Beauty`) |
| **Geography** | `8` European city markets across `4` regions (`Northern`, `Western`, `Central`, `Southern Europe`) |
| **Promotions & Channels** | `4` holiday campaigns (`Black Friday`, `Cyber Monday`, `Christmas`, `New Year`) + regular trading \| `Online` & `In-store` \| `4` customer segments |

---

## 📈 Executive KPI & Full P&L Bridge

Every figure below reconciles to the exact cent against the raw Excel dataset (`FactSales`) with all slicers unfiltered:

| P&L Step | Amount (EUR) | % of Gross / Net Sales | Analytical Note |
| :--- | ---: | ---: | :--- |
| **Gross Sales** | **€1,653,838.06** | 100.0% of Gross | List price × units sold across 7,735 lines |
| Less: Discounts | -€266,601.31 | 16.12% Weighted Disc. | Concentrated in New Year (38.1%) & Black Friday (27.6%) |
| **Sales After Discount** | **€1,387,236.75** | 83.88% of Gross | Realized pre-return checkout value |
| Less: Refunds | -€162,833.31 | 11.74% of Disc. Sales | 1,198 returned units (12.40% unit return rate) |
| **Net Sales** | **€1,224,403.44** | **100.0% of Net** | Top-line net revenue across 5,406 orders (€226.49 Net AOV) |
| Less: Net COGS | -€890,687.61 | 72.74% of Net | €993,401.08 Gross COGS less €102,713.47 Recovered COGS |
| **Gross Profit** | **€333,715.83** | **27.26% Gross Margin** | Margin before variable selling & campaign costs |
| Less: Fulfilment Cost | -€21,387.14 | 1.75% of Net | Online €5.65/order vs. In-store €1.38/order |
| Less: Payment Fees | -€26,806.05 | 2.19% of Net | Non-refundable on returned items (€3,256 sunk) |
| Less: Return Handling | -€6,475.99 | 0.53% of Net | Visible fee only (all-in return drag is €28,969) |
| Less: Allocated Campaign Spend | -€81,528.00 | 6.66% of Net | Reconciles 100% to `DimCampaign[ActualCampaignSpendEUR]` |
| **Contribution Profit** | **€197,518.65** | **16.13% CM %** | **€36.54 Contribution Profit per order** |

---

## 🖼️ Dashboard Preview & Page Breakdown

> 💡 *Export your three Power BI pages as PNGs into an `assets/` folder (or drag-and-drop them directly into GitHub's README editor) to render the live previews below.*

### 1️⃣ Page 1: Executive P&L & Holiday Campaign Effectiveness
<img width="672" height="379" alt="Executive P L   Campaigns" src="https://github.com/user-attachments/assets/33ec6bf4-c5d4-4ef0-80a5-ff187b911276" />

* **Visuals & Interactivity:**
  * **Profit Bridge (Native Waterfall):** Visualizes the full €1.65M → €197.5K compression across all 8 cost deductions.
  * **Campaign Daily Pace vs. CM% (ZoomCharts Drill Down Combo PRO):** Normalizes 3-day sprints (`Black Friday`, `Cyber Monday`) against multi-week events (`Christmas`, `New Year`, `No campaign`) with click-to-drill from `CampaignType → CampaignName`.
  * **Three-Season Profitability & Discount Discipline (ZoomCharts Drill Down Combo PRO):** Multi-level drill (`HolidaySeason → Month → CampaignType`) tracking Net Sales, Contribution Profit, CM%, and Weighted Discount %.
  * **Campaign Objective Alignment Scorecard (Native Matrix):** Expandable `+` hierarchy verifying whether each campaign achieved its stated `DimCampaign[Objective]` and exposing the 2025/26 Black Friday turnaround.

### 2️⃣ Page 2: Discounts, Returns & Products
<img width="673" height="380" alt="Discounts, Returns   Products" src="https://github.com/user-attachments/assets/57ba9fce-1115-4bbd-adf7-34b44f588f1a" />

* **Visuals & Interactivity:**
  * **The Discount Cliff (ZoomCharts Drill Down Combo PRO):** Maps Net Sales, Contribution Profit (teal positive / crimson negative via `0`-threshold conditional formatting), and Unit Return Rate % across all 6 discount bands.
  * **Product Hierarchy (ZoomCharts Drill Down Combo Bar PRO):** 4-level drill (`Category → Subcategory → Brand → Product`) pairing Net Sales and Contribution Profit against top-axis CM% markers.
  * **True All-In Cost of Returns (ZoomCharts Drill Down Combo Bar PRO):** Stacked decomposition of Unrecovered COGS, Return Handling, Sunk Payment Fees, and Sunk Fulfilment alongside top-axis Drag per Returned Unit (€).
  * **Subcategory & Rival Brand Break-Even Scorecard (Native Matrix):** Expandable `+` scorecard comparing rival brands inside each subcategory and showing `Min Kept-Loss Discount %` (the exact discount where kept items turn unprofitable).

### 3️⃣ Page 3: European Markets, Channels & Baskets
<img width="673" height="379" alt="Markets, Channels   Baskets" src="https://github.com/user-attachments/assets/0a0ce0f6-4a81-4486-b58c-362280ef2e86" />

* **Visuals & Interactivity:**
  * **European City Profitability Map (ZoomCharts Drill Down Map PRO):** Dynamic pixel-scaled bubbles (`Net Sales`) and hex-coded margin colors (`CM%`: Red `<15%`, Amber `15%–20%`, Teal `20%+`) across all 8 EU cities.
  * **Market Profit Split (ZoomCharts Drill Down Combo Bar PRO):** Drillable `Region → City` stacked split separating `Contribution Profit (Excl. Laptops)` from `Laptop CP` alongside top-axis `Logistics Cost % of Net Sales` markers.
  * **Channel & Customer Segment Gap (ZoomCharts Drill Down Combo PRO):** Drillable `SalesChannel → CustomerSegment` comparison of Contribution Margin % vs. Unit Return Rate %.
  * **Basket Size Economics (Native Matrix):** Shows how multi-item Online baskets (`1-Line → 2-Line → 3+ Line`) cut fulfilment drag 3× from `3.35%` to `1.12%`.

---

## 💡 Deep-Dive Findings & Data Story

### 1. 💻 The Laptop Discount Trap & Rival Brand Gaps

- **1,429 sales lines (18.5%)** generate negative contribution profit, destroying **-€88,360** in total.
- **-€52,776 (59.7% of all losses)** occurs on **491 kept-item lines with zero returns**—**98.2% of which are Laptops**.
- **Break-Even Thresholds:** **Air Notebook** turns unprofitable at just a **6% discount** (-€24,777 total; -10.9% CM%) and **Pro Notebook** at **10%** (+0.8% CM%). Together, Laptops generate **47.5% of Net Sales (€582,134)** yet deliver **-€21,832 in Contribution Profit**. By contrast, Apparel outerwear doesn't lose money on kept items until **39%–41%**, and Beauty never loses money on kept items at any observed discount.
- **Rival Brand Spreads:** Inside identical subcategories, **PureKind** consistently outperforms **GlowLab** in Beauty (Skincare `52.8%` vs. `48.7%` CM%; Gift Sets `50.4%` vs. `43.1%`), and **Nova** outperforms **Vertex** in Electronics (Accessories `45.4%` vs. `41.1%`; Laptops `+0.8%` vs. `-10.9%`).

### 2. 📅 Three-Season Trajectory & The 2025/26 Black Friday Turnaround

| Holiday Season | Net Sales | Contribution Profit | CM % | Weighted Disc % | Unit Return Rate % |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **2023/24** | €366,496 | €58,554 | 16.0% | 15.8% | 13.1% |
| **2024/25** | €421,526 | €56,209 | 13.3% | 17.8% | 12.1% |
| **2025/26** | €436,381 | €82,756 | 19.0% | 14.6% | 12.1% |

- **Price vs. Cost Drift:** List prices stepped up evenly across all categories (`0.930 → 0.953 → 0.977` vs. reference), while supplier unit costs rose `+3.5%` in 2024/25 and another `+3.4%` in 2025/26—**except Electronics Accessories**, where unit costs **fell -7.0%** in 2025/26.
- **Black Friday Turnaround:** In 2024/25, Black Friday discounts hit **35.1%**, crashing profit to **-€17,792** (-32.3% CM%). In 2025/26, dialing discounts back to **19.8%** lifted Net Sales **+45%** (to €79,860) while cutting losses **92%** (to -€1,392; -1.7% CM%), and Cyber Monday 2025/26 turned positive (+€327).

| Campaign Type | Stated Objective | Days | Daily Net Sales | Daily CP | Total CP | CM % | Weighted Disc % |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Black Friday** | Acquire demand | 9 | €20,428 | -€3,201 | -€28,807 | -15.7% | 27.6% |
| **Cyber Monday** | Grow online sales | 9 | €18,471 | -€265 | -€2,381 | -1.4% | 18.2% |
| **Christmas** | Capture gift demand | 51 | €3,984 | +€971 | +€49,521 | +24.4% | 11.1% |
| **New Year** | Clear seasonal stock | 45 | €3,222 | +€62 | +€2,769 | +1.9% | 38.1% |
| **No campaign** | Regular trading | 255 | €2,064 | +€692 | +€176,417 | +33.5% | 1.3% |

### 3. 📦 The Discount Cliff & Hidden €28,969 All-In Return Cost

| Discount Band | Net Sales | Contribution Profit | CM % | Unit Return Rate % | Neg. Profit Line % |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **No discount** | €455,371 | +€151,206 | +33.2% | 11.3% | 9.0% |
| **1–9%** | €194,867 | +€63,119 | +32.4% | 9.0% | 7.5% |
| **10–19%** | €248,928 | +€23,478 | +9.4% | 9.5% | 16.7% |
| **20–29%** | €140,200 | -€12,131 | -8.7% | 7.3% | 26.8% |
| **30–39%** | €89,421 | -€18,875 | -21.1% | 20.2% | 31.4% |
| **40%+** | €95,617 | -€9,278 | -9.7% | 19.6% | 44.8% |

- **Hidden Return Drag:** Visible `ReturnHandlingCostEUR` is only **€6,476**, but adding **Unrecovered COGS (€16,537)**, **sunk Payment Fees (€3,256)**, and **sunk Fulfilment (€2,700)** reveals **€28,969** in direct return drag (**4.5×** visible handling)—and **727 fully returned lines** alone destroy **-€26,663** on €0 Net Sales.
- **Category Return Economics:** **Apparel** drives 64% of total return drag (**€18,501**; €23.45/unit across 789 returned units), while **Electronics** carries the highest per-unit penalty (**€44.58/unit**; €7,267 total across 163 units).

### 4. 🌍 Product Mix vs. Logistics Multipliers Across 8 European Cities

| City | Region | Online % | Laptop Share % | Logistics Drag % | Total CP | CM % | CP Excl. Laptops |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Madrid** | Southern EU | 39.8% | 27.2% | 2.18% | €26,602 | **26.8%** | €25,745 |
| **Lisbon** | Southern EU | 45.0% | 32.5% | 2.15% | €23,777 | **21.6%** | €23,994 |
| **Paris** | Western EU | 55.3% | 34.0% | 3.14% | €30,002 | **20.8%** | €34,499 |
| **Riga** | Northern EU | 47.0% | 29.5% | 1.89% | €15,995 | **19.7%** | €17,621 |
| **Stockholm** | Northern EU | 79.8% | 31.9% | **3.79%** | €23,478 | **19.4%** | €23,752 |
| **Warsaw** | Central EU | 55.5% | 40.1% | 1.94% | €34,132 | **18.2%** | €35,154 |
| **Amsterdam** | Western EU | 93.8% | **61.4%** | 2.36% | €14,847 | **9.6%** | €21,051 |
| **Berlin** | Central EU | 65.9% | **66.0%** | 1.66% | €28,685 | **8.8%** | **€37,535** |

- **Key Takeaway:** High-cost **Stockholm** (1.48× fulfilment multiplier; 3.79% logistics drag) still earns **19.4% CM%**, while **Berlin (8.8%)** and **Amsterdam (9.6%)** lag purely because Laptops make up >61% of their gross sales. Excluding Laptops, **Berlin is Europe's #1 profit market (€37,535)**.

### 5. 🛒 Channel × Customer Segment Gaps & Basket Economics

- **Channel & Segment Spread:** **In-store (24.9% CM%)** more than doubles **Online (11.1% CM%)**. **Deal Seekers Online** (1,013 orders) combine **20.6% discounts** with a **17.6% return rate**, leaving just **7.0% CM%**—whereas **Loyal Members In-store** deliver **29.6% CM%** with only **7.6% returns**.
- **Basket Dilution:** Multi-item Online baskets cut fulfilment drag **3×**—from **3.35%** on 1-line orders down to **1.75%** (2-line) and **1.12%** (3+ lines). However, cross-selling does *not* rescue Laptop profitability: bundled Laptop orders still average **-1.8% CM%** (60.2% loss-making).
- **Weekend Dip:** Online weekend orders carry deeper discounts (`19.3%` vs. `16.2%` weekday), pulling Online weekend CM% down to **8.2%** (vs. `12.3%` Online weekday and `26.3%` In-store weekday).

---

## 🧱 Star Schema Data Model & Power Query Hygiene

Modeled as a clean **1-to-many (`1:*`), single-direction Star Schema** with `DimDate` marked as the Date Table, Auto Date/Time disabled, surrogate keys hidden, and a disconnected `Profit Steps` table driving the P&L Waterfall.

```mermaid
erDiagram
    DimDate ||--o{ FactSales : "Date -> SaleDate"
    DimProduct ||--o{ FactSales : "ProductKey"
    DimCampaign ||--o{ FactSales : "CampaignKey"
    DimLocation ||--o{ FactSales : "LocationKey"

    FactSales {
        int SaleLineKey PK
        string OrderID
        date SaleDate FK
        int ProductKey FK
        int CampaignKey FK
        int LocationKey FK
        string SalesChannel
        string CustomerSegment
        decimal GrossSalesEUR
        decimal NetSalesEUR
        decimal ContributionProfitEUR
        decimal AllocatedCampaignSpendEUR
    }
    DimProduct {
        int ProductKey PK
        string Category
        string Subcategory
        string Brand
        string Product
    }
    DimCampaign {
        int CampaignKey PK
        string CampaignType
        string CampaignName
        string Objective
    }
    DimLocation {
        int LocationKey PK
        string Region
        string Country
        string City
        decimal Latitude
        decimal Longitude
    }
    DimDate {
        date Date PK
        string HolidaySeason
        string Month
        int IsWeekend
    }
```

### Critical Power Query & Modeling Guardrails Applied
- **Preventing Silent Integer Rounding:** Because early October non-campaign rows contain whole-euro values (`0`), Power Query's auto-detect initially typed `AllocatedCampaignSpendEUR`, `UnitCostEUR`, and `GrossCOGSEUR` as `Int64.Type`—causing a €98.00 reconciliation gap on Campaign Spend (`€81,626` vs. `€81,528`). All monetary columns were explicitly cast to `type number` inside the initial `Changed Type` step in M code so the Waterfall reconciles to **€197,518.65** to the exact cent.
- **Proper Sorting & Geospatial Hygiene:** `DiscountBand` sorted by `DiscountBandSort`, `Month` by `MonthNo`, `HolidaySeason` by `HolidaySeasonSort`; `Latitude` and `Longitude` categorized geographically with `Don't Summarize`.
- **No Campaign Double-Counting:** Visuals always aggregate line-level `FactSales[AllocatedCampaignSpendEUR]` rather than `DimCampaign[ActualCampaignSpendEUR]`.

---

## 🧮 DAX Measure Library (Collapsible)

<details>
<summary><strong>📌 Click to expand: Core P&L Waterfall, Daily Pacing & Campaign Objective Measures</strong></summary>

```dax
// --- WEIGHTED RATES & DAILY PACING ---
Weighted Discount %       = DIVIDE(SUM(FactSales[DiscountAmountEUR]), SUM(FactSales[GrossSalesEUR]), BLANK())
Unit Return Rate %        = DIVIDE(SUM(FactSales[ReturnedUnits]), SUM(FactSales[UnitsSold]), BLANK())
Contribution Margin %     = DIVIDE(SUM(FactSales[ContributionProfitEUR]), SUM(FactSales[NetSalesEUR]), BLANK())
Active Trading Days       = DISTINCTCOUNT(FactSales[SaleDate])
Daily Net Sales           = DIVIDE(SUM(FactSales[NetSalesEUR]), [Active Trading Days], BLANK())
Daily Contribution Profit = DIVIDE(SUM(FactSales[ContributionProfitEUR]), [Active Trading Days], BLANK())

// --- P&L WATERFALL BRIDGE ---
Profit Step Value =
SWITCH(
    SELECTEDVALUE('Profit Steps'[Step]),
    "Gross Sales", [Gross Sales],
    "Discounts", -[Discount Amount],
    "Refunds", -[Refunds],
    "Net COGS", -[Net COGS],
    "Fulfilment", -[Fulfilment Cost],
    "Payment Fees", -[Payment Fees],
    "Return Handling", -[Return Handling Cost],
    "Campaign Spend", -[Campaign Spend],
    "Contribution Profit", [Contribution Profit]
)

// --- CLEAN MATRIX TOTAL ROW ---
Campaign Objective =
IF(ISINSCOPE(DimCampaign[CampaignType]), MAX(DimCampaign[Objective]), BLANK())
```
</details>

<details>
<summary><strong>📌 Click to expand: Loss Anatomy, Break-Even Threshold & Hidden Return Cost Drag</strong></summary>

```dax
// --- LOSS ANATOMY ---
Kept-Item Loss =
CALCULATE([Contribution Profit], FactSales[ReturnedUnits] = 0, FactSales[ContributionProfitEUR] < 0)

Full-Return Line Loss =
CALCULATE([Contribution Profit], FILTER(FactSales, FactSales[ReturnedUnits] = FactSales[UnitsSold]))

Min Kept-Loss Discount % =
CALCULATE(MIN(FactSales[DiscountRate]), FactSales[ReturnedUnits] = 0, FactSales[ContributionProfitEUR] < 0)

// --- ALL-IN DIRECT RETURN COST DRAG ---
Unrecovered COGS on Returns =
SUMX(FactSales, (FactSales[ReturnedUnits] * FactSales[UnitCostEUR]) - FactSales[RecoveredCOGSEUR])

Sunk Payment Fees on Returns =
SUMX(FactSales, FactSales[PaymentFeesEUR] * DIVIDE(FactSales[ReturnedUnits], FactSales[UnitsSold], 0))

Sunk Fulfilment on Returns =
SUMX(FactSales, FactSales[FulfilmentCostEUR] * DIVIDE(FactSales[ReturnedUnits], FactSales[UnitsSold], 0))

All-In Direct Return Cost Drag =
[Unrecovered COGS on Returns] + [Return Handling Cost] + [Sunk Payment Fees on Returns] + [Sunk Fulfilment on Returns]

Return Drag per Returned Unit =
DIVIDE([All-In Direct Return Cost Drag], [Returned Units], BLANK())
```
</details>

<details>
<summary><strong>📌 Click to expand: Market Mix, Basket Dilution & Dynamic ZoomCharts Map Measures</strong></summary>

```dax
// --- MARKET & MIX DIAGNOSTICS ---
Contribution Profit (Excl. Laptops) = CALCULATE([Contribution Profit], DimProduct[Subcategory] <> "Laptops")
Contribution Profit (Laptops Only)  = CALCULATE([Contribution Profit], DimProduct[Subcategory] = "Laptops")
Online Order Share %                = DIVIDE(CALCULATE([Orders], FactSales[SalesChannel] = "Online"), [Orders], BLANK())
Laptop Gross Sales Share %          = DIVIDE(CALCULATE([Gross Sales], DimProduct[Subcategory] = "Laptops"), [Gross Sales], BLANK())
Fulfilment % of Net Sales           = DIVIDE([Fulfilment Cost], [Net Sales], BLANK())
Avg Fulfilment per Order            = DIVIDE([Fulfilment Cost], [Orders], BLANK())

// --- DYNAMIC ZOOMCHARTS MAP PRO STYLING ---
Map Node Color =
VAR CM = [Contribution Margin %]
RETURN
SWITCH(
    TRUE(),
    ISBLANK(CM), BLANK(),
    CM < 0.15, "#DC2626",
    CM < 0.20, "#F59E0B",
    "#0F766E"
)

Map Bubble Radius (px) =
VAR CurrentSales = [Net Sales]
VAR MinSales = MINX(ALLSELECTED(DimLocation[City]), [Net Sales])
VAR MaxSales = MAXX(ALLSELECTED(DimLocation[City]), [Net Sales])
VAR Ratio = DIVIDE(CurrentSales - MinSales, MaxSales - MinSales, 0.5)
RETURN
IF(ISBLANK(CurrentSales), BLANK(), 14 + Ratio * 20)
```
</details>

---

## 🚀 Actionable Retail Recommendations

1. **Enforce Product-Level Discount Caps:** Cap **Air Notebook** discounts at `5%` and **Pro Notebook** at `8%–9%` (or offer value-added perks rather than price cuts) to eliminate the `€51.8K` kept-item Laptop loss pool.
2. **Institutionalize 2025/26 Black Friday Discipline:** Maintain the `~20%` weighted discount guardrail from 2025/26 instead of 2024/25's 35% blitz, and shift promotional focus toward high-margin **Christmas Gift Sets (+24.4% CM%)** and **Beauty (+47.1% CM%)**.
3. **Target the 30%+ Return Cliff & Apparel Sizing Friction:** Because return rates double to `20%–24%` at 30%+ discounts and **Apparel** drives `€18,501` (64%) of all-in return drag, improve sizing guidance and evaluate exchange-first incentives on New Year clearance.
4. **Drive Multi-Item Online Baskets & Broaden Mix in Berlin/Amsterdam:** Introduce multi-item free-shipping thresholds online (cutting fulfilment drag from `3.35%` to `1.12%`) and diversify non-Laptop promotions in Berlin (66% Laptop mix) and Amsterdam (61% Laptop mix, 93.8% Online).
5. **Rebalance Deal-Seeker Online Weekend Promos:** Shift deep Online weekend promos (`8.2% CM%`) and Deal Seeker Online offers (`7.0% CM%`, `17.6%` return rate) toward high-margin Accessories (where 2025/26 unit costs dropped 7%), Beauty (`PureKind` 50%–53% CM%), and Home & Living.

---

## ⚠️ Analytical Guardrails & Limitations

- **Synthetic Holiday Windows Only:** Data covers October–January trading windows (`2023/24–2025/26`) and should not be extrapolated to full-year seasonality.
- **Descriptive, Non-Causal Comparisons:** No untreated control group, ad-exposure log, or counterfactual demand exists—campaign comparisons do not establish causal uplift, price elasticity, or incremental marketing ROI.
- **Contribution Profit Scope:** Includes product, fulfilment, payment, return handling, and allocated campaign costs, but excludes corporate fixed overhead, interest, and tax.
- **No Return Dates or Customer IDs:** Return lag (30-day policy is a generation assumption) and repeat-buyer LTV cannot be calculated from this schema.

---

## 📁 Repository Structure & Local Setup

```text
├── assets/
│   ├── page1_executive_pnl.png
│   ├── page2_discounts_returns.png
│   └── page3_markets_channels.png
├── data/
│   └── Sales_Profitability_Discount_Effectiveness_Challenge_Dataset.xlsx
├── Sales Profitability & Discount Effectiveness.pbix
└── README.md
```

**How to Run Locally:**
1. Clone this repository and open `Sales Profitability & Discount Effectiveness.pbix` in **Power BI Desktop**.
2. Ensure **ZoomCharts Drill Down Combo PRO**, **Drill Down Combo Bar PRO**, and **Drill Down Map PRO** are enabled from Microsoft AppSource if refreshing custom visuals.
3. Left-click any bar, city bubble, or `+` matrix icon to explore multi-level drill-downs, hover over the blue **`i`** button for page guidance, and click the blue **Reset** button to restore all synced slicers.
