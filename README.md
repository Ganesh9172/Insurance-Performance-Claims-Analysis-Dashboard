# Insurance Performance & Claims Analysis Dashboard

An interactive **Power BI** project for exploring insurance portfolio performance, premium and coverage values, claims, customer risk, and policy activity. The dashboard turns insurance records into management-friendly KPIs and interactive views to support data-driven review.

## Dashboard preview

![Insurance Performance Dashboard](Screenshot%202026-01-28%20230302.png)

## Business overview

The report brings together key insurance metrics and views across policies, customers, and claims.

| KPI | Reported value |
|---|---:|
| Total Premium | **5.98M** |
| Total Coverage | **600.55M** |
| Total Claim | **16.91M** |
| Records analysed | **10,000+** |

*Values are reproduced from the project dashboard. The source project does not specify a currency, so no currency symbol is assumed.*

## Questions explored

- What are the overall premium, coverage, and claim values?
- How are policies distributed between active and inactive status?
- What is the distribution of claims by claim status?
- How do customer age groups relate to insurance risk?
- How does performance vary across policy categories?
- Which customer and policy segments should be explored in more detail?

## Dashboard capabilities

- **KPI monitoring:** consolidated premium, coverage, and claim indicators.
- **Policy analysis:** active/inactive policy views and policy-level comparisons.
- **Claims analysis:** claim-status breakdown and claim-value monitoring.
- **Customer analysis:** demographic and age-wise risk exploration.
- **Interactive reporting:** filter and explore the report to investigate segments.
- **Row-level security (RLS):** configured Health and Travel roles to demonstrate role-based report access.

## Tools and techniques

- **Power BI Desktop** — report design and interactive visualisation
- **DAX** — measures and KPI calculations
- **Power Query** — data import and transformation
- **Microsoft Excel** — source data

## Repository files

| File | Description |
|---|---|
| [Project 2.pbix](Project%202.pbix) | Power BI report file |
| [Insurance+Customer+Feedback.xlsx](Insurance%2BCustomer%2BFeedback.xlsx) | Excel source dataset |
| [Dashboard screenshot](Screenshot%202026-01-28%20230302.png) | Dashboard preview |

## Explore the report

1. Clone or download this repository.
2. Open `Project 2.pbix` in Power BI Desktop.
3. If prompted, update the data source path to the downloaded Excel file.
4. Refresh the data if required, then explore the report using its filters and visuals.
5. To test row-level security, use **Modeling → View as** and select the configured **Health** or **Travel** role.

> The RLS roles are included in the Power BI model. Their exact row filters depend on the model configuration in the PBIX file.

## Skills demonstrated

Power BI reporting · DAX · Power Query · KPI design · Data analysis · Claims analysis · Customer segmentation · Data modelling concepts · Row-level security

## Author

**Ganesh Bhosale**

- GitHub: [Ganesh9172](https://github.com/Ganesh9172)
- LinkedIn: [Ganesh Bhosale](https://www.linkedin.com/in/ganesh-bhosale-040b00318/)

---

If you find this project useful, feel free to star the repository.
