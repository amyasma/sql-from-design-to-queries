# 🎵 Chinook Music Store — SQL Analysis in Python

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)](https://python.org)
[![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite)](https://sqlite.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter)](https://jupyter.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

An end-to-end data analysis project using the **Chinook digital music store database** —
exploring sales, customers, genres, and artist performance with SQL queries in Python,
visualised with matplotlib and seaborn.

---

## Project Overview

The Chinook database models a digital music store (think early iTunes) with real
relational data across artists, albums, tracks, customers, invoices, and employees.
This project answers six business questions using multi-table SQL joins, aggregations,
and time-series analysis — all inside a Jupyter notebook.

---

## Business Questions Answered

| # | Question | SQL Techniques Used |
|---|----------|-------------------|
| 1 | Which countries generate the most revenue? | `GROUP BY`, `SUM`, `ORDER BY` |
| 2 | What are the best-selling music genres? | 3-table `JOIN`, `COUNT` |
| 3 | Who are the top customers by lifetime spend? | `JOIN`, `GROUP BY`, `SUM` |
| 4 | What does monthly revenue look like over time? | `STRFTIME`, time-series aggregation |
| 5 | Which artists have the most tracks? | 3-table `JOIN`, `COUNT` |
| 6 | Which sales rep drives the most revenue? | 3-table `JOIN`, `SUM`, `COUNT DISTINCT` |

---

## Database Schema

```
Artist ──< Album ──< Track ──< InvoiceLine >── Invoice >── Customer >── Employee
                        │
                      Genre
                    MediaType
                        │
                  PlaylistTrack >── Playlist
```

**11 tables · 3,503 tracks · 412 invoices · 59 customers · 275 artists**

---

## Repo Structure

```
chinook-sql-analysis/
├── chinook_analysis.ipynb     # main analysis notebook
├── requirements.txt
└── README.md
```

> The database (`chinook.db`) is downloaded automatically when you run the notebook —
> no manual setup needed.

---

## Quick Start

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/chinook-sql-analysis
cd chinook-sql-analysis
pip install -r requirements.txt
jupyter notebook chinook_analysis.ipynb
```

Then **Run All** cells. The notebook will:
1. Download `Chinook_Sqlite.sqlite` from GitHub automatically
2. Connect via Python's built-in `sqlite3`
3. Run all six SQL queries and display results as DataFrames
4. Generate charts for each analysis

---

## Sample Queries

```sql
-- Top countries by revenue
SELECT
    BillingCountry       AS Country,
    COUNT(InvoiceId)     AS Invoices,
    ROUND(SUM(Total), 2) AS Revenue
FROM Invoice
GROUP BY BillingCountry
ORDER BY Revenue DESC
LIMIT 10;

-- Best-selling genres
SELECT
    g.Name                  AS Genre,
    COUNT(il.InvoiceLineId) AS UnitsSold
FROM InvoiceLine il
JOIN Track t ON t.TrackId = il.TrackId
JOIN Genre g ON g.GenreId = t.GenreId
GROUP BY g.Name
ORDER BY UnitsSold DESC
LIMIT 10;

-- Sales rep performance
SELECT
    e.FirstName || ' ' || e.LastName AS SalesRep,
    COUNT(DISTINCT c.CustomerId)     AS Customers,
    ROUND(SUM(i.Total), 2)           AS TotalRevenue
FROM Employee e
JOIN Customer c ON c.SupportRepId = e.EmployeeId
JOIN Invoice  i ON i.CustomerId   = c.CustomerId
GROUP BY e.EmployeeId
ORDER BY TotalRevenue DESC;
```

---

## Key Findings

- **USA dominates revenue** — nearly double the next closest country (Canada)
- **Rock is the top genre** by a significant margin, followed by Latin and Metal
- The top 3 customers account for a disproportionate share of total revenue
- **Revenue is cyclical** with no strong long-term growth trend over the period
- **Iron Maiden** has the deepest catalog with the most tracks in the database
- Sales rep revenue is distributed fairly evenly across all three reps

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| `sqlite3` | Built-in Python SQLite connector |
| `pandas` | Read SQL results into DataFrames |
| `matplotlib` | Base charting |
| `seaborn` | Styled bar charts and distributions |
| `Jupyter` | Interactive notebook environment |

---

## Requirements

```
pandas
matplotlib
seaborn
jupyter
```

Install with:
```bash
pip install -r requirements.txt
```

---

## Data Source

**Chinook Database** by Luis Rocha
- GitHub: [github.com/lerocha/chinook-database](https://github.com/lerocha/chinook-database)
- License: MIT
- A sample database representing a digital media store, including tables for artists,
  albums, media tracks, invoices, and customers.

---

## License

MIT — see [LICENSE](LICENSE) for details.
