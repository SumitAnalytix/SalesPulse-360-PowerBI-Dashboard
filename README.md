# SalesPulse 360° — Sales & Operations Intelligence Dashboard

![SalesPulse 360° Dashboard Preview Page 1](assets/SALESPULSE_360_PAGE_1.png)

## Overview
**SalesPulse 360°** is a 2-page interactive **Microsoft Power BI** dashboard (`.pbix`, PBIR report format, `1920×1080` canvas) designed to track e-commerce sales performance, marketing channel attribution, regional revenue, and operational profitability across India.

---

## Key Features & Insights

### Page 1: Sales Overview (`🏠︎`)
- **Executive KPIs with MoM Comparison**:
  - **Total Sales**: ₹1.23 Crore (`+4.67%` vs. previous month ₹1.17 Crore)
  - **Total Order Count**: 7K (`+4.80%` vs. previous month 6K)
  - **Net Profit**: ₹60.23 Lakh (`+4.70%` vs. previous month ₹57.53 Lakhs)
- **Channel Performance (Donut Chart)**: Revenue attribution across *Shopify Store* (5M), *Meta Ads Campaign* (4M), *Google Shopping* (2M), *Direct Traffic* (1M), and *Organic Search* (1M).
- **Top 5 States by Sales (Column Chart)**: *Maharashtra* (11.97L), *Tamil Nadu* (10.59L), *Gujarat* (10.45L), *Telangana* (10.19L), and *Karnataka* (9.35L).
- **Dynamic Sales Trend**: Interactive line chart with **DAY / MONTH** bookmark toggle and top-performing product callout (*Phone Stand*).
- **Interactive Slicers & Controls**: Filter by *Month* (`JAN`–`DEC`), *Years*, and *Region* (`Central`, `East`, `North`, `South`, `West`), plus a one-click **RESET** bookmark button.

![SalesPulse 360° Dashboard Preview Page 2](assets/SALESPULSE_360_PAGE_2.png)

### Page 2: Operations & Profitability Intelligence (`📈`)
- **Operational KPIs with MoM Comparison**:
  - **Total Ad Spend**
  - **Total Delivered Orders**
  - **Return Rate**
- **Profitability & Logistics Visuals**:
  - **Net Profit by Product Category** (Column Chart)
  - **Order Status Breakdown** (Donut Chart)
  - **State-Wise Order Distribution** (Map)
  - **Ad Spend Funnel** (Funnel Chart)
  - **Product-Level Performance Matrix** (Pivot Table)
- **Additional Slicers**: *Payment Method*, *Years*, *Region*, and **RESET** button.

---

## Data Model & Architecture
- **Fact Table**: `Sales & Operations Data` (`Order ID`, `Product Name`, `Category`, `Sales Channel`, `State`, `Region`, `Order Status`, `Payment Method`, `Total Sales (₹)`, `Net Profit (₹)`, `Total COGS (₹)`, `Ad Spend (₹)`, `Shipping Cost (₹)`)
- **Date Dimension**: `Date Table` (`Short Month`, `day name`)
- **Dedicated Measure Tables**: `dashboard 1 measure`, `dashboard 2 measure`, `conditional formating`

For full technical details, see [`docs/PROJECT_ARCHITECTURE.md`](docs/PROJECT_ARCHITECTURE.md).

---

## Repository Structure
```text
SalesPulse-360-PowerBI-Dashboard/
├── assets/
│   └── salespulse-360-page-1.jpg        # Dashboard Page 1 preview
├── docs/
│   └── PROJECT_ARCHITECTURE.md          # Data model, measures & bookmarks documentation
├── .gitignore                           # Git ignore rules for Power BI & OS temp files
├── LICENSE                              # MIT License
├── README.md                            # Project overview & setup guide
└── SALESPULSE_360 sales dashboard.pbix  # Power BI Desktop project file
```

---

## How to Open & Use
1. Download or clone this repository:
   ```bash
   git clone https://github.com/SumitAnalytix/SalesPulse-360-PowerBI-Dashboard.git
   ```
2. Install **Microsoft Power BI Desktop** (Windows).
3. Open `SALESPULSE_360 sales dashboard.pbix`.
4. Use the left navigation rail to switch between **Page 1 (Sales Overview)** and **Page 2 (Operations Intelligence)**, and use the slicers or **RESET** button to explore the data.

---

## Author
- **Sumit Raikwar** — [GitHub](https://github.com/SumitAnalytix) | [LinkedIn](https://linkedin.com/in/SumitAnalytix)
