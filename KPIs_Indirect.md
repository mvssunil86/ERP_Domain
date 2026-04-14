# Indirect Spend KPI × Dimension Buzz Matrix

This repository documents the **Indirect Spend KPI × Dimension Buzz Matrix**, which describes how key procurement and finance KPIs can be analyzed across different business dimensions.

---

## 📊 Overview

Each KPI can be sliced or filtered by one or more dimensions.  
The matrix indicates whether a dimension is:

- **P** — Primary slice  
- **S** — Secondary slice  
- **–** — Not applicable  

This helps analytics, BI, and procurement teams design dashboards, reports, and data models consistently.

---

## 🧩 KPI × Dimension Matrix

| # | KPI Measure | Spend Category | Supplier | Plant | Fiscal Period | Contract | Payment Terms |
|---|-------------|----------------|----------|-------|---------------|----------|---------------|
| 1 | Total indirect spend | P | P | P | P | S | S |
| 2 | Budget vs actual variance | P | S | P | P | – | – |
| 3 | Supplier concentration (top N %) | P | P | P | P | S | – |
| 4 | Preferred supplier usage rate | P | P | P | P | S | – |
| 5 | Maverick spend % | P | P | P | P | P | – |
| 6 | Tail spend % (80/20 Pareto) | P | P | P | P | S | – |
| 7 | Average days to pay (DPO) | P | P | P | P | S | P |
| 8 | Early pay discount capture rate | S | P | P | P | P | P |
| 9 | Realized cost savings | P | P | P | P | P | – |
|10 | Indirect spend per revenue $ | P | S | P | P | – | – |
|11 | On-time payment rate | P | P | P | P | P | P |
|12 | Year-over-year spend variance | P | S | P | P | – | – |

---

## 📝 Notes

- KPI definitions and dimension applicability may vary by organization.
- Availability of dimensions depends on **data quality, source systems, and integration maturity**.
- The matrix should be reviewed periodically as new data sources or KPIs are introduced.

---

## ✅ Intended Use

This matrix is useful for:

- BI architects designing semantic models
- Procurement analytics & spend visibility dashboards
- Finance reporting and KPI standardization
- Defining slicers and filters in Power BI / Tableau / Looker

---

## 📌 Disclaimer

*KPI applicability is subject to change based on data availability and business rules.*

---
