# KPI and DAX Documentation

This document explains the business meaning of the headline KPIs shown in the Insurance Performance & Claims Analysis Dashboard.

> **Important:** The PBIX file is the source of truth for the actual DAX expressions and model column names. The Power BI model has not been programmatically inspected as part of this repository documentation update, so this page deliberately does not invent column names or claim unverified formulas.

## Headline KPIs

| KPI | Business meaning | Validation |
|---|---|---|
| Total Premium | Aggregate premium value represented in the report | Compare with the Total Premium card in Power BI |
| Total Coverage | Aggregate coverage value represented in the report | Compare with the Total Coverage card in Power BI |
| Total Claim | Aggregate claim value represented in the report | Compare with the Total Claim card in Power BI |
| Records analysed | Number of records represented by the report | Confirm the counting grain (rows, policies, or customers) in the model |

## Additional analysis

The report also explores policy activity, claim status, customer age/risk segments, and policy categories. Confirm the exact filter context and business definitions in the PBIX before reusing these metrics in another report.

## How to document an existing measure

For each measure in Power BI Desktop:

1. Open the **Model** or **Data** pane and select the measure.
2. Copy its exact DAX expression from the formula bar.
3. Record the measure name, business definition, format, and any assumptions.
4. Validate the result against the report visual and a filtered sample.
5. Add the exact expression below.

### Measure reference

| Measure name | DAX expression | Format | Business definition |
|---|---|---|---|
| Add exact measure name | Paste exact expression from PBIX | Currency / decimal / whole number | Describe what the measure calculates |

## Row-level security

The project includes **Health** and **Travel** roles. Review **Modeling → Manage roles** in Power BI Desktop to document the exact table filters and confirm which records each role can access. Test each role with **Modeling → View as** before publishing the report.

## Data validation checklist

- Confirm whether monetary values have a currency and document it.
- Confirm whether the record count refers to rows, policies, or unique customers.
- Check that totals reconcile with the source workbook.
- Test KPI values under relevant slicers and RLS roles.
- Document blank, duplicate, or excluded records if applicable.
