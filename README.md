# Supply Chain & Logistics Bottleneck Analysis (SQL)

### Project Overview
An end-to-end operational SQL analysis evaluating fleet delivery performance, root-cause logistics bottlenecks, and inventory stockout risks using **Google BigQuery**. Designed to identify high-delay assets and protect high-value customer orders from supply chain disruptions.

### Technical Skills & SQL Methods
* **Database Environment:** Google BigQuery
* **SQL Techniques:** Common Table Expressions (`WITH` / CTEs), Window Functions (`RANK() OVER()`), Conditional Logic (`CASE WHEN`), Multi-Dimensional Aggregations (`GROUP BY`, `ROUND`), and Filtering (`WHERE`).

### Key Analytical Findings
* **Fleet Delay Bottlenecks:** **Truck_4** ranked #1 in operational bottlenecks with **41 delayed shipments** out of 107 trips (**38.32% delay rate**), followed closely by **Truck_10** at **38.10%** (40 delays out of 105 trips)[cite: 12, 14].
* **Wait-Time Exposure:** **Truck_3** (36.9 mins) and **Truck_7** (36.7 mins) experienced the highest average wait times across the fleet, indicating route or loading-dock congestion[cite: 12].
* **Inventory Risk & Revenue Exposure:** In the **Critical Low (<150 units)** inventory tier, **52 shipments** were delayed with an average transaction value of **$329.46**—the highest average order value of any inventory segment[cite: 13].

### Operational Recommendations
1. **Preventative Fleet Maintenance & Route Auditing:** Audit **Truck_4** and **Truck_10** for mechanical reliability and dispatch scheduling to reduce their >38% delay rates[cite: 12, 14].
2. **Priority Dispatch for Low-Stock SKUs:** Flag orders tied to inventory levels under 150 units for expedited carrier routing to protect high-value ($329+ AOV) transactions[cite: 13].# Supply-chain-sql-analysis
SQL-driven supply chain &amp; Logistics bottleneck analysis using Google BigQuery
