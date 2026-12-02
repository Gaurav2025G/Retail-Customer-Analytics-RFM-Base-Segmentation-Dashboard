# IKEA Customer Analytics & RFM Segmentation

> **Independent portfolio case study** \| Customer analytics, revenue
> analysis, RFM segmentation and retention prioritisation\
> **Prepared by:** Gaurav Raipurkar\
> **Tools:** Python, Pandas, Jupyter Notebook, Excel, Power BI

------------------------------------------------------------------------

## 1. Project Overview

This project analyses historical online retail transactions to
understand customer value, purchasing behaviour and inactivity. It
combines transaction-level data preparation, customer-level
Recency--Frequency--Monetary (RFM) segmentation and an interactive Power
BI dashboard.

The analysis is designed to answer: - How much revenue is represented in
the prepared dataset? - How is customer value distributed across RFM
segments? - Which customers are flagged as inactive under the project's
90-day rule? - How do customer and revenue trends vary over time? -
Which customer groups may warrant different retention strategies?

**Data-context disclaimer:** This is an independent portfolio case study
using the public UCI Online Retail II dataset and a
tutorial/course-provided intermediate data export. It does **not** use
IKEA-owned customer data and was not commissioned by IKEA. The IKEA name
identifies the case-study theme in the supplied project materials; it
does not imply a business relationship.

## 2. Business Problem

Aggregate revenue reporting alone does not explain which customers
generate the most value, how concentrated that value is, or where
retention effort should be focused. This project uses RFM analysis to
create customer-level segments and quantify their historical
contribution.

### Project objectives

1.  Inspect and prepare transaction data for customer-level analysis.
2.  Calculate Recency, Frequency and Monetary metrics for each
    identified customer.
3.  Assign RFM scores and classify customers into six segments.
4.  Quantify segment size, customer share and historical monetary
    contribution.
5.  Analyse inactivity using a fixed 90-day threshold.
6.  Present business performance and RFM findings in Power BI.
7.  Communicate insights, limitations and proposed actions in an
    executive presentation.

## 3. Dataset & Scope

**Source:** [UCI Online Retail
II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) --- public
transaction dataset covering 1 December 2009 to 9 December 2011.

The reported analysis uses `EcommerceDashboardData.xlsx`, a prepared
export. The retained notebook also references an intermediate CSV
supplied with the tutorial/course materials.

### Prepared dataset profile

  Measure                                           Value
  ---------------------------- --------------------------
  Prepared transaction rows                       779,495
  Unique customers                                  5,881
  Distinct invoices                                36,975
  Countries represented                                41
  Date range                     1 Dec 2009 -- 9 Dec 2011
  Total historical revenue                 £17,374,804.25
  Average customer value\*                      £2,954.39
  Customers flagged inactive                        2,991
  Inactivity rate                                  50.86%

\*Average customer value is total prepared revenue divided by distinct
customers. It is a simple historical average, not customer lifetime
value (CLV).

### Data preparation lineage

  ------------------------------------------------------------------------
  Stage                                         Rows Notes
  --------------------- ---------------------------- ---------------------
  UCI reference count                      1,067,371 Published dataset
                                                     reference

  Notebook input                           1,033,036 Intermediate
                                                     tutorial/course CSV

  Customer ID present                        797,885 235,151 rows had
                                                     missing `Customer_ID`

  Final prepared export                      779,495 `Customer_ID` present
                                                     and `Quantity > 0`
  ------------------------------------------------------------------------

The 34,335-row difference between the UCI reference count and notebook
input is unexplained in the retained materials. The final export
contains 18,390 fewer rows than the Customer-ID-present stage; the
notebook's positive-quantity filter accounts for this reduction.

## 4. Methodology

### Data preparation

The analysis uses the prepared workbook for reported metrics. The
retained notebook documents filtering to records with a populated
`Customer_ID` and positive `Quantity`.

``` text
Revenue = Quantity × Price
```

The monetary values are in pounds sterling (GBP).

### Customer-level RFM calculation

-   **Recency (R):** Days between the customer's latest invoice date and
    the fixed analysis snapshot date.
-   **Frequency (F):** Number of distinct invoices per customer.
-   **Monetary (M):** Sum of `Quantity × Price` for the customer.

The notebook uses **10 December 2011** as the snapshot date.

### RFM scoring

-   R, F and M receive quintile scores from 1 to 5.
-   Recency scoring is reversed so a more recent purchase receives a
    higher score.
-   Frequency is ranked using `rank(method='first')` before quintile
    assignment.
-   Segment conditions are applied in sequence.

### Segment definitions

  Segment           Rule documented in notebook
  ----------------- ---------------------------------
  Champions         R ≥ 4, F ≥ 4, M ≥ 4
  Loyal             R ≥ 3, F ≥ 3, after prior rules
  At Risk           R ≤ 2, F ≥ 3, after prior rules
  New               R ≥ 4, F ≤ 2, after prior rules
  Needs Attention   R = 3, F ≤ 2, after prior rules
  Lost              Remaining customers

### Inactivity definition

``` text
IsChurned = Recency > 90 days
```

This is a fixed-threshold inactivity indicator at the 10 December 2011
snapshot. It is not a predictive churn model or a probability of future
churn.

## 5. Key Findings

### Segment performance

  Segment             Customers   Customer share   Monetary value   Value share
  ----------------- ----------- ---------------- ---------------- -------------
  Champions               1,291           21.95%          £11.84M         68.1%
  Loyal                   1,416           24.08%           £2.70M         15.6%
  At Risk                   821           13.96%           £1.59M          9.1%
  New                       442            7.52%           £0.39M          2.3%
  Needs Attention           387            6.58%           £0.20M          1.2%
  Lost                    1,524           25.91%           £0.65M          3.8%
  **Total**           **5,881**       **100.0%**      **£17.37M**    **100.0%**

### Business interpretation

-   **Champions:** 21.95% of customers contribute approximately 68.1% of
    recorded monetary value. Protect repeat-purchase behaviour in this
    segment.
-   **At Risk:** 821 customers represent a potential win-back audience.
    Prioritise using previous monetary value and expected campaign
    economics.
-   **Lost:** 1,524 customers are classified as Lost by the rule-based
    RFM logic. Test low-cost reactivation before expensive offers.
-   **New:** 442 customers create an opportunity to improve
    second-purchase conversion.
-   **At Risk + Lost:** 2,345 customers, approximately 39.9% of the
    customer base.
-   **Inactive flag:** 2,991 customers (50.86%) have Recency greater
    than 90 days at the fixed snapshot date.

These findings describe the prepared historical dataset. They do not
establish causality or prove that a proposed campaign will generate
incremental revenue.

## 6. Power BI Dashboard

The supplied report has three navigation areas:

### Home

Landing page linking to Business Overview and RFM Analysis, with a
glossary of key measures.

### Business Overview

-   KPI cards: Total Customers, Total Revenue, Churned % and Average
    Customer Value.
-   Slicers: Month, Quarter, Year, Country, Segment and IsChurned.
-   Revenue by segment and revenue trends by month, quarter and year.
-   Customer counts by segment and customer trends over time.
-   Revenue/customer view toggle and segment retention visual.

### RFM Analysis

-   Segment performance summary.
-   Customer counts, total revenue and average R/F/M scores.
-   Average customer value by segment and country.
-   Monthly, quarterly and yearly inactivity trends.
-   Segment/country view toggle and report slicers.

The Power BI screenshots included in the executive presentation are the
original screenshots supplied for this project.

## 7. Recommended Business Actions

  -----------------------------------------------------------------------
  Segment                             Suggested action
  ----------------------------------- -----------------------------------
  Champions                           Protect service quality and repeat
                                      behaviour; avoid unnecessary
                                      blanket discounts.

  Loyal                               Test relevant cross-sell and
                                      loyalty benefits while monitoring
                                      margin.

  At Risk                             Pilot targeted win-back outreach
                                      using previous value and product
                                      relevance.

  New                                 Build a second-purchase journey
                                      with timely, relevant
                                      recommendations.

  Needs Attention                     Test reminders and relevant product
                                      communication.

  Lost                                Use low-cost reactivation channels
                                      first; stop when incremental
                                      economics are weak.
  -----------------------------------------------------------------------

These are recommendations for future testing. No campaigns were executed
and no uplift was measured in this case study.

## 8. Tools & Technologies

-   **Python / Pandas** --- transaction processing and customer-level
    aggregation.
-   **Jupyter Notebook** --- documented analysis and RFM segmentation
    logic.
-   **Microsoft Excel** --- prepared dataset review and export.
-   **Microsoft Power BI** --- interactive dashboard and business
    reporting.

## 9. Suggested Repository Structure

``` text
ikea-customer-analytics-rfm/
├── README.md
├── notebooks/
│   └── IKEA RFM Segmentation.ipynb
├── power-bi/
│   └── Project_Complete.pbix
├── data/
│   └── EcommerceDashboardData.xlsx
├── presentation/
│   └── IKEA_Customer_Analytics_Advanced_Client_Deck.pptx
├── screenshots/
│   ├── home.png
│   ├── business-overview-revenue.png
│   ├── business-overview-customers.png
│   ├── rfm-segment-analysis.png
│   └── rfm-country-analysis.png
└── docs/
    └── IKEA Gifting BRD.docx
```

This is a suggested structure, not a claim that your local folder
already has these subfolders. Keep only files you are permitted to
redistribute. If the course-provided workbook or intermediate CSV has
redistribution restrictions, do not upload it publicly; link to the
public UCI dataset and document your preparation steps instead.

## 10. Reproducing the Analysis

1.  Download Online Retail II from the UCI source linked above.
2.  Review the notebook's expected input path and column names.
3.  Run notebook cells in order to reproduce the documented preparation
    and RFM workflow.
4.  Compare row counts and customer-level metrics with the prepared
    export.
5.  Open the `.pbix` file in Power BI Desktop.
6.  If prompted, update the data-source path to the workbook location in
    your local repository.
7.  Refresh the model and validate measures, slicers, currency
    formatting and visual labels.

The intermediate CSV is referenced in the supplied materials. Check its
availability and redistribution rights before publishing it.

## 11. Limitations & Validation Notes

1.  **Not IKEA data:** The dataset is public Online Retail II data, not
    IKEA-owned customer information.
2.  **Row-count reconciliation:** The 34,335-row difference between UCI
    reference count and notebook input is unexplained in the retained
    materials.
3.  **Currency formatting:** Prepared source values are GBP, while
    supplied Power BI screenshots display `$` in some KPI/chart labels.
    Confirm formatting before external presentation.
4.  **Customer-retention labels:** The supplied customer-retention
    visual displays `0.0M` labels despite a customer-count axis. Review
    data-label formatting.
5.  **Country average-value outlier:** The dashboard shows a very high
    EIRE average customer value with only 22 customers. Validate the
    measure and interpret small-country samples cautiously.
6.  **DAX verification:** PBIX DAX measure definitions were not
    independently extracted and audited for this analysis.
7.  **SQL verification:** SQL cleaning scripts were not available for
    independent verification.
8.  **Revenue is not profit:** Costs, margin, returns, discounts and
    campaign costs are not included.
9.  **Descriptive, not predictive:** The 90-day inactivity flag and RFM
    segments are historical rule-based classifications, not
    machine-learning predictions.
10. **No campaign experiment:** Recommendations have not been
    implemented or tested; no incremental uplift is claimed.

## 12. Presentation

The executive PowerPoint in the `presentation/` folder explains the
business problem, objectives, dataset, methodology, RFM results,
original Power BI screenshots, recommendations and validation
requirements.

## 13. Author

**Gaurav Raipurkar**\
B.Tech --- Information Technology\
Skills demonstrated: Python, Pandas, Excel, Power BI, customer analytics
and RFM segmentation.

------------------------------------------------------------------------

## Disclaimer

This repository is an independent educational and portfolio project. It
is not affiliated with, endorsed by, sponsored by, or commissioned by
IKEA. IKEA trademarks and visual identity belong to their respective
owner. The analysis uses public retail transaction data and project
materials supplied for learning purposes. Verify the source dataset and
any course-provided files' licence and redistribution terms before
public distribution.
