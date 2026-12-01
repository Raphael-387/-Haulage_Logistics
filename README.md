# -Haulage_Logistics
# Logistics Haulage Operations & Performance Dashboard

## Project Overview

This project analyses haulage operations using **Microsoft Excel 2021, Power Query, Power Pivot, DAX, PivotTables, PivotCharts and interactive slicers**.

The objective is to transform raw logistics data into an interactive management dashboard that provides insights into job volumes, haulage expenditure, delivery performance, provider performance, delivery turnaround time and empty-container returns.

The analysis is presented across two dashboard pages:

1. **Logistics Operations Overview** – analyses job volumes, job status, haulage costs, providers and delivery locations.
2. **Delivery & Empty Return Performance** – analyses on-time and late deliveries, provider performance, delivery turnaround and empty-container returns.

*Note: The results presented in this project are based on a fictional practice dataset and are intended for portfolio demonstration.*

## Tools & Technologies

- Microsoft Excel 2021
- Power Query – Data cleaning, transformation and combining monthly reports.
- Power Pivot – Data modelling and relationships.
- DAX – Calculated columns and KPI measures.
- PivotTables and PivotCharts – Data analysis and visualisation.
- Slicers – Interactive dashboard filtering.

## Dashboard 1: Logistics Operations Overview

### Key Performance Indicators (KPIs)

| KPI | Result |
|---|---:|
| Total Jobs | 1,000 |
| Jobs with Actual Delivery Date | 728 |
| Delayed Status Jobs | 195 |
| Total Haulage Cost | ₦690,023,750 |

### Key Findings and Insights

**1. Job Status Distribution**

The dashboard recorded:

- Delivered: 444 jobs
- Delayed: 195 jobs
- In Transit: 143 jobs
- Completed: 89 jobs
- At Port: 74 jobs
- Awaiting Truck: 55 jobs

**Insight:** A significant number of jobs remain in different operational stages before a recorded delivery outcome. Jobs awaiting trucks, at port or in transit require continuous monitoring to minimise operational delays.

**2. Haulage Cost by Provider**

| Haulage Provider | Total Haulage Cost |
|---|---:|
| Swift Haulage Ltd | ₦150,099,729 |
| Westlink Transport | ₦141,803,759 |
| Prime Movers Nigeria | ₦137,337,083 |
| Reliable Trucks Ltd | ₦136,198,971 |
| Atlantic Logistics | ₦124,584,208 |

**Insight:** Swift Haulage Ltd recorded the highest total haulage expenditure, while Atlantic Logistics recorded the lowest among the five providers.

However, total expenditure alone does not determine provider efficiency. Cost should also be compared against job volume, distance travelled and delivery performance.

**3. Jobs by Delivery Location**

| Delivery Location | Total Jobs |
|---|---:|
| Ikorodu | 132 |
| Ota | 120 |
| Benin City | 112 |
| Ibadan | 106 |
| Enugu | 105 |
| Warri | 97 |
| Port Harcourt | 88 |
| Kano | 83 |
| Abeokuta | 82 |
| Ikeja | 75 |

**Insight:** Ikorodu recorded the highest job volume, followed by Ota and Benin City. These locations may require closer monitoring of truck allocation and operational capacity.

**4. Monthly Job Volume**

| Month | Total Jobs |
|---|---:|
| January | 250 |
| February | 250 |
| March | 500 |

**Insight:** March recorded twice the job volume of January and February.

This figure requires validation because a duplicate March workbook was previously created during the folder-refresh test. If that duplicate remains in the source folder, it could inflate the March figures.

## Dashboard 2: Delivery & Empty Return Performance

### Key Performance Indicators (KPIs)

| KPI | Result |
|---|---:|
| Average Delivery Days | 4.77 days |
| On-Time Delivery Rate | 28.71% |
| Late Delivery Rate | 71.29% |
| Containers Returned | 409 |
| On-Time Returns | 170 |
| Pending Returns | 319 |

### Key Findings and Insights

**1. Delivery Performance**

The dashboard recorded:

- On-time deliveries: 209
- Late deliveries: 519
- On-time delivery rate: 28.71%
- Late delivery rate: 71.29%

**Insight:** Late deliveries account for the majority of recorded delivery outcomes. This indicates a significant delivery reliability challenge that requires management attention.

**2. Delivery Performance by Haulage Provider**

| Provider | Late Deliveries | On-Time Deliveries |
|---|---:|---:|
| Prime Movers Nigeria | 94 | 46 |
| Atlantic Logistics | 95 | 47 |
| Westlink Transport | 106 | 36 |
| Reliable Trucks Ltd | 107 | 37 |
| Swift Haulage Ltd | 117 | 43 |

**Insight:** Swift Haulage Ltd recorded the highest number of late deliveries, followed by Reliable Trucks Ltd and Westlink Transport.

These figures represent counts rather than provider-specific late-delivery rates. A fair provider performance comparison should consider each provider's total delivery outcomes.

**3. Average Delivery Turnaround by Location**

| Delivery Location | Average Delivery Days |
|---|---:|
| Benin City | 5.48 |
| Warri | 5.10 |
| Ota | 5.00 |
| Port Harcourt | 4.92 |
| Enugu | 4.83 |
| Ibadan | 4.68 |
| Abeokuta | 4.52 |
| Ikorodu | 4.48 |
| Ikeja | 4.38 |
| Kano | 4.25 |

**Insight:** Benin City recorded the highest average delivery turnaround at 5.48 days, followed by Warri at 5.10 days. Kano recorded the shortest average turnaround at 4.25 days.

The locations with longer turnaround times should be investigated to identify possible route, scheduling, traffic or truck-availability challenges.

**4. Empty-Container Return Performance**

The dashboard recorded:

- Containers returned: 409
- On-time returns: 170
- Late returns: 239
- Pending returns: 319
- Not applicable: 272

Among the 409 returned containers:

- On-time return rate: 41.56%
- Late return rate: 58.44%

**Insight:** More than half of the containers with recorded return dates were returned late. This could affect container availability and potentially increase detention exposure.

Pending returns should be checked against their due dates before classifying them as overdue.

## Overall Business Insights

1. **Delivery reliability needs improvement:** The on-time delivery rate of 28.71% indicates that late deliveries represent a significant operational challenge.
2. **Container return performance requires attention:** 58.44% of containers with recorded returns were returned late.
3. **Provider performance varies:** Swift Haulage Ltd recorded the highest haulage expenditure and the highest late-delivery count in the displayed comparisons.
4. **Location-level turnaround differs:** Benin City and Warri recorded the longest average delivery turnaround.
5. **Operational monitoring is important:** Jobs awaiting trucks, at port and in transit should be monitored to reduce avoidable delays.
6. **Data quality affects reporting accuracy:** The March job volume should be validated against the source files before being interpreted as business growth.

## Business Recommendations

### 1. Improve Delivery Planning and Monitoring

- Investigate the causes of late deliveries.
- Monitor jobs approaching their planned delivery dates.
- Introduce an exception report for overdue deliveries.
- Monitor jobs awaiting truck allocation and those delayed at port.

### 2. Strengthen Haulage Provider Performance Management

- Develop monthly provider performance scorecards.
- Compare on-time delivery rates and late-delivery rates.
- Evaluate cost per job and cost per kilometre.
- Review providers with high late-delivery counts and investigate the underlying causes.
- Consider both cost and service quality when allocating future jobs.

### 3. Investigate High-Turnaround Locations

- Review operational processes affecting Benin City and Warri deliveries.
- Compare turnaround times by provider, route and truck type.
- Investigate possible scheduling, traffic and truck-availability challenges.

### 4. Improve Empty-Container Return Compliance

- Introduce a container return tracking system.
- Monitor containers approaching their return due dates.
- Escalate genuinely overdue returns to the responsible provider.
- Track detention charges separately where financial data is available.

### 5. Strengthen Data Quality and Reporting

- Remove duplicate source files before refreshing the dashboard.
- Check for duplicate Job References.
- Standardise job status and provider names.
- Investigate missing pickup, delivery and empty-return dates.
- Ensure KPI definitions are consistent across the dashboard.

## KPI Definitions

| KPI | Calculation |
|---|---|
| On-Time Delivery Rate | On-Time Deliveries / (On-Time Deliveries + Late Deliveries) |
| Late Delivery Rate | Late Deliveries / (On-Time Deliveries + Late Deliveries) |
| On-Time Return Rate | On-Time Returns / (On-Time Returns + Late Returns) |
| Average Delivery Days | Average days between pickup date and actual delivery date |
| Total Haulage Cost | Sum of all haulage costs |
| Average Haulage Cost | Total haulage cost divided by the number of jobs with a recorded haulage cost |

## Data Validation Notes

- The dashboard reports 1,000 total jobs and monthly volumes of 250, 250 and 500. The March figure should be validated because a duplicate March workbook was previously created for testing.
- The Jobs with Actual Delivery Date KPI is 728, while the Job Status Distribution chart shows 444 jobs under Delivered. These are different definitions and should remain clearly labelled.
- The 195 Delayed Status Jobs and 519 Late Deliveries are also different measures. One is based on job status, while the other compares actual delivery dates with planned delivery dates.
- Pending returns should not automatically be classified as overdue without checking their due dates.
- Provider late-delivery counts should be converted into percentages for fair performance comparisons.
- The 4.77-day average delivery KPI is displayed with a March 2026 filter. Its filter context should be confirmed before presenting it as an overall average.

## Conclusion

This project demonstrates how Microsoft Excel 2021, Power Query, Power Pivot and DAX can be used to transform operational haulage data into an interactive management dashboard.

The analysis identifies key operational challenges relating to delivery delays, empty-container returns, provider expenditure and location-level delivery turnaround.

It also demonstrates the importance of data cleaning, data modelling, KPI development and business-focused reporting in supporting operational decision-making.

---

**Project Category:** Logistics & Supply Chain Analytics  
**Platform:** Microsoft Excel 2021  
**Core Skills:** Data Cleaning | Power Query | Power Pivot | DAX | Data Modelling | KPI Development | PivotTables | PivotCharts | Dashboard Design | Business Insights
