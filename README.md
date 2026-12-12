
## Overview

Government budget analysis is the process of examining financial data to understand how public funds are allocated across agencies, fiscal years, and budget classifications. By evaluating budget trends and changes over time, financial analysis can provide insight into government spending priorities, funding distribution, and changes in agency-level allocations.

When used effectively, budget analysis supports informed financial review by identifying major funding areas, examining year-over-year changes, and highlighting significant financial entries. Comparing budget classifications and agency allocations also helps provide a clearer understanding of how state operating budgets change over time.

## Objective

The objective of this project is to transform Maryland state operating budget data into meaningful financial insights through data preparation, validation, agency standardization, exploratory analysis, and visualization.

Using Microsoft Excel and Power Query, the project evaluates operating budget allocations across fiscal years 2017–2024. The analysis examines agency-level budgets, compares Actual, Working, and Appropriation classifications, identifies significant year-over-year changes, and investigates negative budget entries by fiscal year, budget type, and funding source.

The prepared data and analytical outputs are also used to develop a Power BI dashboard for communicating key findings and financial trends.

The Maryland Operating Budget can be found [HERE](https://mtp.maryland.gov/#!/dashboard).


<img width="2005" height="1145" alt="Screenshot 2026-12-11 at 20-55-35 Maryland_Budget_Financial_Analysis pdf" src="https://github.com/user-attachments/assets/3a6b17ce-0b2b-413c-a71f-509049bed8f3" />
<img width="2005" height="1145" alt="Screenshot 2026-12-11 at 20-55-41 Maryland_Budget_Financial_Analysis pdf" src="https://github.com/user-attachments/assets/c0b0971f-b5ac-4d5c-b72a-84d9562d874b" />


### Exploratory Analysis

The Maryland State Government Operating Budget dataset provides financial information pertaining to state agency budgets and funding allocations. The analysis focuses on the following fields and measures:

- **Fiscal Year:** The fiscal year associated with each budget record.
- **Agency Code:** The identifying code assigned to a state agency.
- **Agency Name:** The agency name recorded in the original source data.
- **Agency Name Standardized:** The consolidated agency name used for consistent comparisons across fiscal years.
- **Type:** The budget classification, including Actual, Working, and Appropriation.
- **Annual Budget:** The budget amount associated with the agency, fiscal year, and budget classification.
- **Funding Source:** The funding category associated with a budget entry.
- **Prior Year Budget:** The previous fiscal year's budget amount used for comparison.
- **Dollar Change:** The difference between the current and prior fiscal year budget amounts.
- **Percentage Change:** The percentage change between the current and prior fiscal year budget amounts.

The analysis is limited to FY2017–FY2024 and includes three budget classifications: Actual, Working, and Appropriation.

### Data Preprocessing and Cleaning

The original Operating Budget dataset contained 741,957 records and 23 columns, covering fiscal years 2017–2027.

Excel and Power Query were used to inspect, filter, transform, and validate the dataset. The analysis period was restricted to FY2017–FY2024, resulting in 545,411 records.

|Dataset Measure|Result|
|--------------------|--------------------|
|Original Records|741,957|
|Original Columns|23|
|Fiscal Year Range|FY2017–FY2027|
|Analysis Period|FY2017–FY2024|
|Filtered Records|545,411|
|Fiscal Years Analyzed|8|
|Budget Classifications|3|

The filtering process established a consistent analysis period while excluding fiscal years outside the selected scope.

### Handling Data Quality and Validation

Power Query was used to examine the filtered dataset and evaluate the quality of the records.

The Column Quality and Column Profile tools were used to review valid values, errors, and empty records.

The final filtered dataset contained:

|Data Quality Measure|Count|
|--------------------|--------------------|
|Valid Records|545,411|
|Errors|0|
|Empty Records|0|
|Total Records|545,411|

All 545,411 records were retained for the analysis.

### Agency Name Standardization

The source data contained variations in agency names resulting from historical agency name changes. These variations could fragment agency-level analysis if they were treated as separate entities.

The initial review identified 80 distinct agency codes and 86 distinct historical agency names.

To address this, an agency mapping table was developed to consolidate historical agency names into standardized names.

|Agency Measure|Count|
|--------------------|--------------------|
|Distinct Agency Codes|80|
|Historical Agency Names|86|
|Standardized Agency Names|80|

The difference between the historical and standardized agency name counts reflects agency name changes over time. The mapping process consolidated these historical naming variations into 80 standardized agency names across the 80 agency codes.

This allowed agency budgets to be compared consistently across the eight-year analysis period.

### Negative Budget Analysis

Negative budget entries were identified and evaluated separately to better understand their frequency, financial value, and distribution.

Rather than automatically removing negative values or classifying them as errors, the entries were retained for analysis because they may represent meaningful financial activity within the source data.

The filtered dataset contained 14,029 negative budget entries, representing approximately 2.57% of the 545,411 records.

|Measure|Result|
|--------------------|--------------------|
|Negative Budget Records|14,029|
|Percentage of Filtered Records|2.57%|
|Combined Negative Amount|-$14,804,426,602|

#### Negative Budget Entries by Fiscal Year

|Fiscal Year|Records|Negative Amount|
|--------------------|----------|--------------------|
|FY2017|1,423|-$1,621,094,293|
|FY2018|1,321|-$1,853,459,324|
|FY2019|1,235|-$1,784,081,352|
|FY2020|2,268|-$1,472,706,850|
|FY2021|3,571|-$2,126,049,287|
|FY2022|1,178|-$2,111,438,931|
|FY2023|1,356|-$2,242,011,039|
|FY2024|1,677|-$1,593,585,526|
|Total|14,029|-$14,804,426,602|

FY2021 contained the largest number of negative budget records, with 3,571 entries. FY2023 recorded the largest combined negative amount at approximately $2.24 billion.

**Key finding:** Negative budget entries were present throughout the analysis period, with variations in both record counts and dollar amounts across fiscal years.

#### Negative Budget Entries by Type

|Budget Type|Records|Negative Amount|
|--------------------|----------|--------------------|
|Actual|9,280|-$10,566,938,384|
|Working|3,571|-$2,126,049,287|
|Appropriation|1,178|-$2,111,438,931|
|Total|14,029|-$14,804,426,602|

Actual budget entries accounted for the largest portion of negative records and dollar value. They represented 9,280 records and approximately $10.57 billion in negative amounts.

**Key finding:** Actual budget entries represented the largest category of negative budget activity, accounting for the majority of both negative records and their combined dollar value.

#### Negative Budget Entries by Funding Source

|Funding Source|Records|Negative Amount|
|--------------------|----------|--------------------|
|General Funds|6,881|-$9,127,361,271|
|Special Funds|3,339|-$575,521,570|
|Federal Funds|3,694|-$4,998,304,329|
|Federal Funds (ARRA)|1|-$1,149|
|Federal Funds (COVID)|17|-$22,673,228|
|CRRSA Act|28|-$8,594,091|
|CARES Act|36|-$4,456,322|
|American Rescue Plan Act of 2021|33|-$67,514,642|
|Total|14,029|-$14,804,426,602|

General Funds accounted for the largest negative amount, totaling approximately $9.13 billion. Federal Funds followed with approximately $5.00 billion.

**Key finding:** General Funds represented the largest funding-source category by negative dollar amount, followed by Federal Funds.

### Agency Budget Analysis

PivotTables and PivotCharts were developed to examine agency-level budget allocations across FY2017–FY2024.

The analysis consolidated agency names and compared budget amounts across Actual, Working, and Appropriation classifications.

The agency analysis included:

- Eight-year aggregate budget comparisons.
- Annual agency budget allocations.
- Budget classification comparisons.
- Prior-year budget comparisons.
- Year-over-year dollar changes.
- Year-over-year percentage changes.
- Identification of the largest agency-level increases and decreases.

#### Top 10 Agencies by Aggregate Budget

The following agencies recorded the largest aggregate budget amounts across FY2017–FY2024 and all three budget classifications.

|Agency|Aggregate Budget|
|--------------------|--------------------|
|Maryland Department of Health|$132,767,648,064|
|State Department of Education|$74,262,286,768|
|Department of Transportation|$41,948,001,251|
|Department of Human Services|$25,932,001,251|
|Support for State Operated Institutions of Higher Education|$15,108,993,592|
|Department of Public Safety and Correctional Services|$11,707,167,404|
|Public Debt|$10,566,017,507|
|State Reserve Fund|$7,186,555,090|
|Department of Housing and Community Development|$6,206,941,996|
|Maryland Higher Education Commission|$4,993,660,459|

The Maryland Department of Health recorded the largest aggregate budget at approximately $132.77 billion. The State Department of Education followed at approximately $74.26 billion, while the Department of Transportation ranked third at approximately $41.95 billion.

**Key finding:** Budget allocations were concentrated among several major state agencies, with the Maryland Department of Health, State Department of Education, and Department of Transportation representing the largest aggregate budget totals.

#### Largest Actual Budget Allocations

The following agencies recorded the largest aggregate Actual budget amounts across FY2017–FY2024.

|Agency|Actual Budget|
|--------------------|--------------------|
|Maryland Department of Health|$96,365,970,918|
|State Department of Education|$52,758,229,488|
|Department of Transportation|$31,270,827,751|
|Department of Human Services|$17,324,223,483|
|Support for State Operated Institutions of Higher Education|$11,381,251,300|

The Maryland Department of Health also ranked first in aggregate Actual budget allocations, followed by the State Department of Education and Department of Transportation.

**Key finding:** The largest Actual budget allocations were concentrated among the same major agencies that led the overall aggregate budget rankings.

#### Largest Year-over-Year Budget Increases

The agency-level comparison identified significant increases between consecutive fiscal years.

|Fiscal Year|Agency|Dollar Change|
|--------------------|--------------------|--------------------|
|FY2020|Maryland Department of Health|$1,248,403,522|
|FY2020|State Department of Education|$825,081,011|
|FY2024|State Department of Education|$820,405,314|
|FY2019|Maryland Department of Health|$595,357,133|
|FY2024|Department of Transportation|$536,679,710|

The largest identified increase occurred in FY2020 for the Maryland Department of Health, with a year-over-year increase of approximately $1.25 billion.

**Key finding:** The largest identified annual increases occurred primarily among major agencies, including Health, Education, and Transportation.

#### Largest Year-over-Year Budget Decreases

The analysis also identified significant decreases in agency budget amounts between consecutive fiscal years.

|Fiscal Year|Agency|Dollar Change|
|--------------------|--------------------|--------------------|
|FY2024|State Reserve Fund|-$2,811,485,050|
|FY2024|Department of Human Services|-$249,412,608|
|FY2018|Department of Housing and Community Development|-$230,252,532|
|FY2018|State Reserve Fund|-$150,376,558|
|FY2019|Executive Department—Boards, Commissions and Offices|-$146,361,322|

The largest identified decrease occurred in FY2024 for the State Reserve Fund, declining by approximately $2.81 billion compared with the prior fiscal year.

**Key finding:** The State Reserve Fund recorded the largest identified annual decrease, substantially exceeding the other decreases listed in the analysis.

### Power BI Dashboard

The analytical outputs are being used to develop an interactive Power BI dashboard that presents the operating budget findings in a more accessible format.

The dashboard is organized into two primary pages.

#### Operating Budget Overview

The overview page focuses on high-level financial measures and overall budget patterns.

Planned visualizations include:

- Key financial totals by budget classification.
- Largest agencies by aggregate budget.
- Negative budget trends by fiscal year.
- Negative budget entries by budget type.
- Negative budget entries by funding source.
- Fiscal year, agency, and budget type filters.

#### Agency Budget Analysis

The agency analysis page provides a more detailed comparison of agency-level budget allocations.

Planned visualizations include:

- Agency budget comparisons.
- Annual budget trends.
- Budget classification comparisons.
- Year-over-year dollar changes.
- Year-over-year percentage changes.
- Largest annual agency increases and decreases.
- Fiscal year, agency, and budget type filters.

The dashboard emphasizes financial measures and analytical findings rather than data preparation metrics such as source record counts or aggregated query row counts.

## Summary

The project transformed Maryland state operating budget data into a structured dataset suitable for financial analysis across FY2017–FY2024.

Excel and Power Query were used to filter and validate 545,411 records, standardize agency names, and prepare analytical outputs. The agency mapping process consolidated 86 historical agency names into 80 standardized agency names across 80 agency codes.

PivotTables and PivotCharts were developed to examine aggregate agency budgets, budget classifications, annual changes, and negative budget entries. The negative budget analysis identified 14,029 records totaling approximately $14.80 billion, with General Funds and Actual budget entries accounting for the largest portions of the negative amounts.

The analysis also identified the Maryland Department of Health as the largest agency by aggregate budget and the State Reserve Fund as having the largest identified annual decrease.

|KPI|Final Value|
|--------------------|--------------------|
|Records Analyzed|545,411|
|Fiscal Years|8|
|Agencies|80|
|Budget Classifications|3|
|Negative Budget Records|14,029|
|Negative Budget Amount|-$14,804,426,602|

- **Agency Budgets:** The Maryland Department of Health recorded the largest eight-year aggregate budget at approximately $132.77 billion.
- **Budget Classifications:** Actual, Working, and Appropriation budgets were evaluated separately and comparatively.
- **Negative Budget Entries:** Negative entries represented 2.57% of the filtered dataset and were retained for separate financial analysis.
- **Funding Sources:** General Funds accounted for the largest negative budget amount.
- **Year-over-Year Changes:** The largest identified increase was approximately $1.25 billion for the Maryland Department of Health in FY2020.
- **Largest Decrease:** The State Reserve Fund recorded the largest identified annual decrease at approximately $2.81 billion in FY2024.
- **Visualization:** Power BI is being used to present the analysis through an interactive, two-page operating budget dashboard.
