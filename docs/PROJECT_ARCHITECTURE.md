# Project Architecture — SalesPulse 360°

## 1. Report Metadata
- **Format**: Power BI Enhanced Report Format (PBIR) inside `.pbix`
- **Canvas Resolution**: `1920 × 1080` (16:9 widescreen)
- **Base Theme**: `Fluent2-CY26SU08.json` with custom dark neon glassmorphic background & icon assets

## 2. Pages & Bookmarks
| Page ID | Display Name | Purpose |
| :--- | :--- | :--- |
| `5e8bfa21e2257a5ea702` | `🏠︎` (Home / Sales Overview) | Executive sales KPIs, channel split, top states, and daily/monthly sales trend |
| `2166e609a9c80c244079` | `📈` (Operations & Profitability) | Ad spend, delivery & return rate KPIs, category profit, order status, geo map, and product matrix |

### Bookmarks
- `DAY` (`6315d36b61952ad7465c`): Switches the Page 1 Sales Trend visual to daily granularity.
- `MONTH ` (`e103e3d252b9272adbf4`): Switches the Page 1 Sales Trend visual to monthly granularity.

## 3. Data Model Tables & Fields
### `Sales & Operations Data`
- **Identifiers & Attributes**: `Order ID`, `Product Name`, `Category`, `Sales Channel`, `Order Status`, `Payment Method`, `State`, `Region`
- **Financial & Operational Metrics**: `Total Sales (₹)`, `Net Profit (₹)`, `Total COGS (₹)`, `Ad Spend (₹)`, `Shipping Cost (₹)`

### `Date Table`
- `Short Month`, `day name`

## 4. Measure Groups
- **`dashboard 1 measure`**: `S Total Sales`, `S total sales 1`, `S PRIVIOUS MONTH`, `S COMPARISION SALES`, `O TOTAL ORDER COUNT`, `O PRIVIOUS MONTH ORDER`, `O COMPARISON ORDERS`, `P NET PROFIT`, `P PRIVIOUS MONTH PROFIT`, `P COMPIRISION NET PROFIT`, `TOP PRODUCT`, `maxy`
- **`dashboard 2 measure`**: `A Total ads spend`, `A PRIVIOUS ADS`, `A COMPERISION`, `D total delevered`, `D privious month total delevered`, `D Comparision`, `R Returned Rate`, `R PRIVIOUS MONTH`, `R COMPARISON`
- **`conditional formating`**: `green and red`, `ligh blue and pink`, `lighest blue and pink`, `light blue ligh pink`, `privious month cd`
