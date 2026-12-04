# Hospital Revenue Cycle & Operations Command Center

An end-to-end healthcare financial analytics portfolio project built with Microsoft Excel 2021, Power Query, Power Pivot, DAX, PivotTables, PivotCharts and interactive dashboards.

## Project overview

This project models key hospital revenue-cycle processes: patient encounters, billing, insurance claims, payment collections and accounts receivable (AR). It consolidates these processes into an analytical workbook for monitoring financial performance, claim outcomes, collection effectiveness and outstanding receivables.

**All records are synthetic and artificially generated.** No real patient or hospital data is used.

## Reporting scope

| Parameter | Value |
|---|---|
| Reporting period | 01-Jan-2026 to 31-Oct-2026 |
| Reporting snapshot | 31-Oct-2026 |
| Currency | INR |
| Financial KPI scope | Completed encounters |

## Dataset overview

| Dataset | Records |
|---|---:|
| Encounters | 330 |
| Billing | 320 |
| Claims | 320 |
| Payments | 369 |
| Department reference map | 10 |
| Payer reference map | 6 |

## Technical stack

- Microsoft Excel 2021
- Power Query for extraction, cleaning, standardization and transformation
- Power Pivot Data Model with four related tables
- 47 DAX measures
- 12 PivotTables
- PivotCharts and interactive Department/Payer slicers
- Financial reconciliation and data-quality checks

## Data model

The Data Model contains four tables: `q_Encounters_Clean`, `q_Billing_Clean`, `q_Claims_Clean` and `q_Payments_Clean`.

Relationships:
- Encounters (1) to Billing (many)
- Encounters (1) to Claims (many)
- Claims (1) to Payments (many)

Department and Payer mapping data is maintained in separate reference worksheets. Standardized mapping values are merged into encounter data in Power Query; the reference maps are not separately loaded into the Data Model.

## Dashboards

1. **Executive Revenue Overview** — gross billing, allowed amount, collections, outstanding AR, collection ratios and payer collections.
2. **Claims & Denial Analytics** — claim status, denial reasons, resubmission distribution and claim resolution performance.
3. **AR Aging Analysis** — outstanding receivables by aging bucket, department and payer, including balances aged over 90 days.
4. **Department Performance** — department-level billing, allowed amounts, collections, outstanding AR, net collection ratio, collection efficiency and first-pass acceptance.

### Dashboard previews

#### Executive Revenue Overview

![Executive Revenue Overview](screenshots/executive_revenue_overview.png)

#### Claims & Denial Analytics

![Claims & Denial Analytics](screenshots/claims_denial_analytics.png)

#### AR Aging Analysis

![AR Aging Analysis](screenshots/ar_aging_analysis.png)

#### Department Performance

![Department Performance](screenshots/department_performance.png)

## Key financial results

| KPI | Result |
|---|---:|
| Gross Billing | ₹3,61,53,900.00 |
| Contractual Adjustments | ₹64,14,100.00 |
| Allowed Amount | ₹2,97,39,800.00 |
| Total Collections | ₹2,03,48,044.24 |
| Outstanding AR | ₹93,91,760.82 |
| Net Collection Ratio | 68.42% |
| Collection Efficiency vs Target | 73.39% |
| First-Pass Acceptance Rate | 79.38% |

## Data quality and reconciliation

The workbook includes checks for primary-key uniqueness, missing keys, referential integrity between operational tables, missing Department/Payer mappings, encounter status distribution, financial reconciliation and AR aging.

Outstanding AR is calculated at claim level as the sum of positive remaining claim balances, flooring negative individual claim balances at zero. Consequently, the ₹5.06 difference between Allowed Amount less Collections and Outstanding AR is expected under this defined business rule.

## Repository structure

```text
hospital-revenue-cycle-command-center/
├── README.md
├── Hospital_Revenue_Cycle_Command_Center_Portfolio.xlsx
├── Hospital_Revenue_Cycle_Portfolio.zip
└── screenshots/
    ├── executive_revenue_overview.png
    ├── claims_denial_analytics.png
    ├── ar_aging_analysis.png
    └── department_performance.png
```

## Refresh and portability

The workbook uses a Power Query text parameter named `p_RawDataRoot`. To refresh the project on another computer:

1. Download and extract `Hospital_Revenue_Cycle_Portfolio.zip`.
2. Locate the `01_raw_data/Hospital_Revenue_Cycle_Raw_Data` folder within the extracted package.
3. Open the workbook in Microsoft Excel 2021.
4. Set `p_RawDataRoot` to the extracted `Hospital_Revenue_Cycle_Raw_Data` folder path, including the trailing path separator.
5. Select **Data → Refresh All**.
6. Validate the four cleaned-table row counts and the financial control totals.

The workbook relies on Excel features including Power Query and the Power Pivot Data Model.

## Project files

The workbook, full synthetic portfolio ZIP package and four dashboard screenshots are the intended portfolio assets. The ZIP package contains the workbook and its raw-data folder for convenient local setup.

## Disclaimer

This is a synthetic portfolio project. It does not represent a real hospital or patient population and must not be used for clinical, financial or operational decisions.