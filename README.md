# Customer Complaint Analysis: Poultry Processing Plant

**An end-to-end analysis of 149 customer complaints (Jan to Mar 2025) to find out where quality problems come from and what they cost.**

Excel → PostgreSQL → Python (EDA) → Power BI

![Dashboard overview](Dashboards/dashboard_overview.png)

---

## Why this project
Complaints are easy to count but harder to prioritise. A quality team needs to know *which* problems are frequent, *which* are expensive, and *where* in the process they start. This project answers those questions using the same workflow I would follow as an analyst: build a relational database, query it, clean and explore the data in Python, then present the findings in a dashboard.

The project is inspired by my experience as a Quality Assurance Technologist Intern in a food manufacturing environment. **The dataset is simulated** (built by me to reflect that environment), so it contains no real company data.

## Key findings

| # | Finding | Evidence |
|---|---|---|
| 1 | **Frequency and cost are different problems.** | Missing portions is 62% of complaints and 45% of the rands claimed, but each claim is small (average R55). Off product is only 19% of complaints but has the highest average claim (R126). |
| 2 | **A few complaints drive the cost.** | Escalated complaints are 7% of the total but about 25% of the rands claimed (R2,762). |
| 3 | **Off product is what gets escalated.** | 10 of 29 Off product complaints (34%) were escalated, against 1 of 92 missing portions complaints. |
| 4 | **Night shift has two thirds of complaints.** | 100 vs 49, with the same complaint mix on both shifts. |
| 5 | **Three lines generate most complaints.** | Lines 5, 1 and 3 account for 82% of complaints. Line 3 is mostly missing portions (78% of its complaints); Line 1 has the most Off product. |
| 6 | **Hens Farm stands out for small pieces.** | 31% of its complaints, against 5 to 20% for the other larger suppliers. |
| 7 | **Total volume is flat, but the mix is shifting.** | Complaints per month: 53, 47, 49. Missing portions fell (39 → 28 → 25) while small pieces (6 → 9 → 13) and escalations (2 → 2 → 7) rose. |
| 8 | **March had a cluster of serious incidents.** | Five whole-pack Off product complaints, all escalated, all in March (R1,936). This explains why March claims (R5,478) were far higher than January (R3,288) or February (R2,482) with similar complaint numbers. |

### Where I would look next
These are leads for a quality team to investigate, not conclusions:
- **Line 3:** review portioning and packing controls (missing portions dominate).
- **Off product:** review handling and storage for the March incidents, which involve mostly one supplier (Savannah's, 4 of 5, a small sample).
- **Hens Farm:** review the product specification for piece size.
- **Reporting:** add production volume so complaint *rates* can be tracked, not just counts.

## Business questions
1. Which shift has the most complaints?
2. Which production lines generate the most complaints?
3. Which product types have the most complaints?
4. Which complaint types are most frequent?
5. Which suppliers are associated with small pieces complaints?
6. How do complaints trend over time (weekly and monthly)?
7. What do complaints cost, and which ones get escalated?

## Dashboard
Built in Power BI from the `complaints_dashboard` SQL view. It includes slicers for shift, supplier, complaint type, month and production line, plus cost and escalation views.

*A PDF export is in the [`dashboards/`](Dashboards/Complaints_dashboard.pdf) folder.*

## How the project is built

| Step | Tool | What I did |
|---|---|---|
| 1. Data creation | Excel | Built four related tables from my knowledge of the process |
| 2. Database | PostgreSQL (pgAdmin) | Designed the schema with primary and foreign keys, loaded the data and wrote queries for each business question |
| 3. Cleaning and EDA | Python (pandas, matplotlib) in Google Colab | Checked data quality, merged the tables, explored patterns and cost |
| 4. Dashboard | Power BI | Built an interactive dashboard from a SQL view that joins the four tables |

### Data model
| Table | Rows | Description |
|---|---|---|
| `complaints` | 149 | One row per complaint: date, type, units affected, amount claimed, status |
| `products` | 149 | Batch details: product type, production date, line, shift, supplier |
| `customers` | 6 | Customer names and type (fast food chain or supermarket) |
| `suppliers` | 5 | Supplier names and IDs |

### Data quality checks (in the notebook)
- No missing values or duplicate rows in any table.
- All foreign keys match (no orphan batches, customers or suppliers).
- Claim amounts follow *units affected × a fixed value per product type*, so they are not an independent measure of severity.
- Two records do not follow their product's usual unit value; they are flagged and left unchanged.
- One batch number has an un-padded hour (`8:43`); it is left unchanged because it is the table key.

## Limitations
- **Counts, not rates.** The data only contains batches that received a complaint, so production volumes are unknown. For example, the night shift may have more complaints because it produces more. Conclusions about which shift, line or supplier is *worse* need production totals.
- **Simulated data.** Patterns reflect how the dataset was built and are not findings about a real plant.
- **Short period, small numbers.** Three months and 149 complaints; some groups (such as White Poultry with 4 complaints) are too small to compare.
- **No root-cause data.** The data shows where complaints occur, not why.

## Repository structure
```
Customer-complaint-analysis/
├── data/        Source CSV files and the cleaned dataset
├── sql/         Table creation, business-question queries and the dashboard view
├── results/     Query result exports (CSV)
├── notebook/    Python cleaning and EDA notebook (.ipynb)
├── dashboards/   Dashboard screenshot and PDF export
└── README.md
```

## How to reproduce
1. **Database:** create a PostgreSQL database, then run the table scripts in `sql/` and import the CSVs from `data/` in this order: suppliers, customers, products, complaints.
2. **Queries:** run the business-question queries in `sql/` and compare with the files in `results/`.
3. **Notebook:** open the notebook in `notebook/` in Google Colab, upload the four source CSVs and run all cells.
4. **Dashboard:** run `SELECT * FROM complaints_dashboard;`, export the result to CSV and load it into Power BI.

## Tools
PostgreSQL · SQL · Python (pandas, matplotlib, seaborn) · Google Colab · Power BI · Excel

## About me
I'm a data analytics postgraduate student with a background in quality management, procurement and operations, building towards a career in data analysis and business intelligence.

**Nosipho Lyanah Sibanda** · [LinkedIn](https://www.linkedin.com/in/nosipho-lyanah-sibanda-da/) · [GitHub](https://github.com/nosipholyanah) · [Portfolio]([https://github.com/nosipholyanah]





