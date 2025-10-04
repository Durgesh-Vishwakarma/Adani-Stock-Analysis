# Adani Enterprises Stock Analysis Dashboard

## Quick Links

- [Dataset](#dataset)
- [Tools Used](#tools-used)
- [Workflow](#workflow)
- [Dashboard Highlights](#dashboard-highlights)
- [Key Insights](#key-insights)
- [How to Reproduce](#how-to-reproduce)
- [Future Enhancements](#future-enhancements)
- [Author](#author)

## Dataset

- `ADANI ENTERPRISES LIMITED.csv` contains 251 trading-day records from **12-May-2023 to 09-May-2024**.
- Source: Downloaded from the National Stock Exchange (NSE) and augmented in Excel.
- Derived columns created in Excel:
  - `Day`, `Month`, `Quarter`, `Year` using `TEXT()` transformations.
  - Cleaned for duplicate rows and empty cells to maintain accuracy.
- Columns include price levels (`OPEN`, `HIGH`, `LOW`, `close`), rolling 52-week stats (`52W H`, `52W L`), and liquidity metrics (`VOLUME`, `No of trades`).

## Tools Used

- Microsoft Excel for data cleansing and column derivations.
- Microsoft Power BI for modeling, visuals, and interactive reporting.
- Power Query for shaping and loading the processed dataset into Power BI.

## Workflow

1. **Raw Data Preparation**
    - Imported the NSE CSV into Excel, standardized date formats, trimmed headers, and removed duplicates.
2. **Feature Engineering**
    - Added calendar attributes (day, month, quarter, year) to enable time-based aggregation.
3. **Power BI Modeling**
    - Loaded the curated CSV via Power Query, verified data types, and created necessary measures.
4. **Dashboard Build**
    - Designed KPI cards, charts, and slicers that surface trends across time granularities.

## Dashboard Highlights

- **KPI Cards** displaying:
  - Average 52-week high: **3.91K**
  - Average 52-week low: **1.14K**
  - Total close price: **667.66K**
  - Total open price: **669.55K**
  - Total traded volume: **876M**
- **Quarterly Trend view** spotlighting Q4 as the strongest quarter by 52-week high levels.
- **Daily and Monthly Slicers** enabling drill-down into price fluctuations and volume surges.
- **Day-of-Week Distribution** confirming minimal weekend activity because of market closure.

## Key Insights

- **Volume Spikes:** Trading activity peaked in May and August, aligned with broader market news cycles.
- **Quarterly Strength:** Q4 delivered the highest aggregate highs, suggesting seasonality or investor sentiment shifts.
- **Price Stability:** Narrow spreads between open and close totals highlight consistent market confidence.
- **Market Schedule Effects:** Weekday-only trades confirm expected NSE trading cadence.

## How to Reproduce

1. Open `ADANI ENTERPRISES LIMITED.csv` in Excel and confirm the data types and derived columns are intact.
2. Launch Power BI Desktop and use `Get Data > Text/CSV` to load the dataset.
3. In Power Query, promote headers (or trim trailing spaces) if needed, then close and apply.
4. Recreate the following visuals or import the `.pbix` file if available:
   - KPI card visuals for price and volume metrics.
   - Line or area charts for daily close vs. open performance.
   - Column charts segmented by month and quarter for volume and 52-week ranges.
5. Publish to the Power BI Service or export as PDF for stakeholders.

## Future Enhancements

- Automate data refresh via scheduled NSE data pulls or APIs.
- Introduce technical indicators such as moving averages or RSI for richer analytics.
- Benchmark Adani Enterprises against sector peers to add context.
- Add alerting workflows for unusual price or volume swings.

## Author

Durgesh Vishwakarma

