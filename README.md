[README.md](https://github.com/user-attachments/files/36323650/README.md)
# EV Charging Network Dashboard – Power BI

Business intelligence report for **ChargeFlow Portugal**, a fictional electric-vehicle charging network. The report tracks network growth, service quality and 2026 targets.

Group project for **Fundamentals of Business Analytics**, MSc in Data Science, ISCTE – University Institute of Lisbon (2026/27).
Authors: Inês Batista, João Martins.

## Business questions

Each report page answers one question:

| Question | Report page |
|---|---|
| How did sessions, energy and revenue evolve? | Time & Commercial Evolution |
| Which regions, stations, plans and connectors perform best? | Overview by Region |
| Where are the demand peaks and the under-used capacity? | Demand Peaks & Capacity |
| What is the availability, and which stations fail most? | Availability & Incidents (+ Station Detail) |
| What % of incidents meet the SLA, by severity? | SLA Compliance |
| Which customer segments are worth the most? | Customer Segments |
| Are the targets met by region and quarter? | Targets by Region & Quarter |

Scope: 36 stations, January 2025 – September 2026, 2,770 charging sessions and 374 incidents after cleaning.

## What was built

- **ETL in Power Query** from three source types: a folder of monthly CSV files that are combined automatically, an Excel workbook (stations, customers, incidents) and a PDF (tariffs, targets and SLA deadlines) read with the PDF connector.
- **Data cleaning**, including duplicate removal and unidentified customers.
- **Star-schema data model**:
  - 3 fact tables: sessions, incidents, targets.
  - 8 dimension tables: calendar, hour, station, region, customer, connector, tariff, severity.
- **45 DAX measures**: revenue per kWh, utilisation rate, availability rate, SLA compliance, targets vs actuals and deviations, year-over-year growth, year-to-date revenue, average resolution time, CO₂ avoided, and more.
- **Report design**: custom tooltips, drill-through to station detail, bookmarks and page navigation.

## Files

- `FBA-Grupo-14.pbix`: the report, ready to open in Power BI Desktop.
- `FBA-Grupo-14.SemanticModel/`: the data model in text format (TMDL), so the tables, relationships and DAX measures (`definition/tables/MEDIDAS.tmdl`) can be read directly on GitHub.

> The report labels are in Portuguese.
