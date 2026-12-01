# 📦 DataCo Global Supply Chain — EDA, Data Cleaning & Power BI Analytics

End-to-end data analytics project analyzing **180,519 order line items** across **65,752 unique orders** and **20,652 customers** (`Jan 2015 – Jan 2018`). Using **Python (`NumPy`, `Pandas`, `Matplotlib`, `Seaborn`)** in Google Colab and a **6-page Power BI Dashboard**, this project uncovers revenue drivers, delivery SLA bottlenecks, discount margin erosion, and payment fraud signals.

---

## 📊 Executive KPIs

| Metric | Value |
| :--- | :--- |
| **Total Line Items** | `180,519` |
| **Unique Orders** | `65,752` |
| **Unique Customers** | `20,652` |
| **Unique Products / Categories** | `118` products across `50` categories |
| **Total Gross Sales** | `$36,784,735.01` (`$36.78M`) |
| **Total Net Sales** | `$33,054,402.38` (`$33.05M`) |
| **Total Discounts Given** | `$3,730,332.63` (`$3.73M`) |
| **Total Profit** | `$3,966,902.97` (`$3.97M`) |
| **Overall Gross Profit Margin** | `10.78%` |
| **Loss-Making Items (`Benefit < $0`)** | `33,784` (`18.71%`) |
| **Late Delivery Rate** | `54.83%` (`98,977` items) |
| **Suspected Fraud Items** | `4,062` (`100%` via `TRANSFER`) |

---

## 🛠️ Tech Stack

- **Data Cleaning & EDA:** Python, NumPy, Pandas (Google Colab)
- **Statistical Visualization:** Matplotlib, Seaborn
- **Executive BI Reporting:** Microsoft Power BI (6 interactive dashboard pages)
- **Presentation:** [DataCo_Supply_Chain_Analysis.pptx](DataCo_Supply_Chain_Analysis.pptx) (18-slide executive deck)

---

## 📁 Project Structure

```text
DataCo_Supply_Chain_eda/
├── DataCo.ipynb                         # Google Colab notebook (Data Understanding, Cleaning, EDA & Charts)
├── DataCo Charts.pbix                   # 6-page interactive Power BI report
├── DataCo_Supply_Chain_Analysis.pptx    # 18-slide presentation combining Python EDA + Power BI dashboards
├── colab_chart_01_cell13.png            # Monthly Sales & Profit Trend
├── colab_chart_02_cell17.png            # Distributions of Key Financial & Logistics Metrics
├── colab_chart_03_cell19.png            # Correlation Heatmap
├── colab_chart_04_cell22.png            # Market & Customer Segment Performance
├── colab_chart_05_cell25.png            # Top 10 Product Categories (Sales vs. Profit)
├── colab_chart_06_cell28.png            # Shipping Mode Paradox & Delay Boxplot
├── colab_chart_07_cell31.png            # Discount Margin Erosion & Loss-Making Split
├── colab_chart_08_cell34.png            # Order Status × Payment Type Fraud Heatmap
├── pbi_01_executive.png                 # Power BI: Executive Overview
├── pbi_02_finance.png                   # Power BI: Finance & Profitability
├── pbi_03_sales.png                     # Power BI: Sales Performance
├── pbi_04_logistics.png                 # Power BI: Supply Chain & Logistics
├── pbi_05_customer.png                  # Power BI: Customer Analytics
├── pbi_06_product.png                   # Power BI: Product & Catalog Performance
└── README.md
```

---

## 🧹 Data Understanding & Cleaning Pipeline

1. **Encoding & Granularity:** Loaded raw `DataCoSupplyChainDataset.csv` (`180,519 × 53`) using `encoding="latin1"` to preserve accented characters (e.g., `Rajastán`). Verified `0` exact duplicate rows and confirmed line-item granularity (`Order Item Id`).
2. **Dropped 7 Uninformative Columns:**
   - `Product Description` (`100%` missing) & `Order Zipcode` (`86.24%` missing)
   - Constant columns: `Customer Email` (`XXXXXXXXX`), `Customer Password` (`XXXXXXXXX`), `Product Status` (`0`)
   - Non-analytical fields: `Product Image`, `Customer Street`
3. **Removed 6 Exact Duplicate Columns:** Verified 100% row-level equality and dropped redundant pairs (`Order Profit Per Order`, `Sales per customer`, `Order Item Product Price`, `Order Customer Id`, `Product Category Id`, `Order Item Cardprod Id`).
4. **Standardized Text & Imputed Remaining Nulls:** Stripped trailing whitespace across 6 text columns (e.g., `Order Region` on `17,925` rows), standardized `"EE. UU."` → `"USA"`, and filled the remaining `11` missing values (`8` `Customer Lname`, `3` `Customer Zipcode`) → **`0` missing values left**.
5. **Feature Engineering:** Converted order/shipping dates to `datetime64` and engineered `Order_Year`, `Order_Month`, `Order_Quarter`, `Order_DayOfWeek`, `Shipping_Delay_Days`, `Profit_Margin_Pct`, and `Is_Loss_Order`.
6. **Data Caveats Documented:**
   - **2018 Partial Coverage:** 2018 contains **January only (`2,123` rows)**, so annual comparisons focus on 2015–2017.
   - **Dual Category ID:** `Electronics` maps to two `Category Id`s (`13` and `37`), so aggregations group by `Category Name`.

---

## 🔍 Key Analytical Findings

### 1. Market, Segment & Category Performance
- **Europe (`$10.87M`)** and **LATAM (`$10.28M`)** generate **57.5%** of global gross sales.
- **Consumer (`$19.10M`, ~51.9%)** is the largest customer segment, while margins hold steady around **10.6%–10.9%** across all segments.
- **Fishing (`$6.93M` sales, `$756K` profit)**, **Cleats (`$4.43M`)**, and **Camping & Hiking (`$4.12M`)** lead all 50 categories.

### 2. The Shipping Mode Paradox (`54.83%` Overall Late Rate)
- **First Class** fails **95.32%** of the time (avg `+1.00` day delay) because its 1-day SLA is routinely missed.
- **Second Class** fails **76.63%** of the time with the worst average slippage (**`+1.99` days**).
- **Standard Class** (~60% of volume) has the **lowest late rate (`38.07%`)** because its 4-day SLA aligns with actual fulfillment capacity.

### 3. Discount Margin Erosion & Loss-Making Orders
- Average profit per item falls from **`$26.67`** (`0%` discount) to **`$17.68`** (`20%` discount).
- **`33,784` line items (`18.71%`)** generate negative profit (down to `-$4,274.98`). Notably, ~`18.4%` lose money even at `0%` discount, indicating SKU cost/pricing structure issues beyond promotions.

### 4. Payment Fraud Concentration
- **100% of `SUSPECTED_FRAUD` cases (`4,062` / `4,062`) occur exclusively via `TRANSFER` payments** — zero suspected fraud appears in `DEBIT`, `PAYMENT`, or `CASH`.

---

## 📈 Visual Showcase

### Python EDA (Google Colab)
| Monthly Sales & Profit Trend | Shipping Mode Paradox |
| :---: | :---: |
| ![Monthly Trend](colab_chart_01_cell13.png) | ![Shipping Mode Paradox](colab_chart_06_cell28.png) |

| Discount vs. Profit & Loss Split | Order Status × Payment Fraud Heatmap |
| :---: | :---: |
| ![Discount Impact](colab_chart_07_cell31.png) | ![Fraud Heatmap](colab_chart_08_cell34.png) |

<details>
<summary>View remaining 4 Colab EDA charts (Distributions, Correlation Matrix, Markets & Segments, Top 10 Categories)</summary>

| Distributions | Correlation Matrix |
| :---: | :---: |
| ![Distributions](colab_chart_02_cell17.png) | ![Correlation Matrix](colab_chart_03_cell19.png) |

| Market & Segment Performance | Top 10 Categories |
| :---: | :---: |
| ![Market & Segment](colab_chart_04_cell22.png) | ![Top 10 Categories](colab_chart_05_cell25.png) |

</details>

### Power BI Dashboards (6 Pages)
| Executive Overview | Supply Chain & Logistics |
| :---: | :---: |
| ![Executive Overview](pbi_01_executive.png) | ![Supply Chain & Logistics](pbi_04_logistics.png) |

<details>
<summary>View remaining 4 Power BI dashboard pages (Finance, Sales, Customer, Product & Catalog)</summary>

| Finance & Profitability | Sales Performance |
| :---: | :---: |
| ![Finance & Profitability](pbi_02_finance.png) | ![Sales Performance](pbi_03_sales.png) |

| Customer Analytics | Product & Catalog Performance |
| :---: | :---: |
| ![Customer Analytics](pbi_05_customer.png) | ![Product & Catalog](pbi_06_product.png) |

</details>

---

## 💡 Business Recommendations

1. **Recalibrate Shipping SLAs:** Align `First Class` and `Second Class` promised delivery windows with actual carrier transit times and audit warehouses with `> +1.5` days average delay.
2. **Enforce Pre-Shipment Fraud Checks on `TRANSFER`:** Require automated risk scoring / payment verification before dispatching `TRANSFER` orders to eliminate fraud-related fulfillment waste.
3. **Audit Negative-Margin SKUs & Discount Caps:** Review items generating negative `Order Item Profit Ratio` at `0%` discount and cap `20%–25%` discounts on low-margin products.

---

## ▶️ How to Reproduce

### Option A — Google Colab
1. Open [DataCo.ipynb](DataCo.ipynb) in Google Colab.
2. Upload `DataCoSupplyChainDataset.csv` to `/content/`.
3. Run all cells sequentially.

### Option B — Power BI Report
Open [DataCo Charts.pbix](DataCo%20Charts.pbix) in Microsoft Power BI Desktop to explore all 6 interactive dashboard pages.
