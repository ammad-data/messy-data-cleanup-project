# Messy Data Cleanup Project

Cleaning 5 messy, related tables with Python (pandas), documenting every decision, and turning the clean data into 5 business insights.

## Problem
Raw business data is often messy: duplicates, mixed formats, text in number columns, impossible values and broken links between tables. This project cleans a messy dataset step by step and records a before-and-after log for every table.

## Dataset
A **practice (synthetic) dataset** generated with Python. It has 5 related tables: `customers`, `products`, `orders`, `order_items` and `sales`. No real people or real business data.

## Tools
Python, pandas, matplotlib, Jupyter Notebook

## What I cleaned

| Table | Rows before | Rows after | Main problems fixed |
|---|---|---|---|
| customers | 1055 | 1015 | duplicates, mixed city and gender spellings, invalid emails, impossible ages, bad dates |
| products | 77 | 72 | duplicates, category spellings, text prices, negative stock |
| orders | 3060 | 3000 | duplicates, status typos, payment names, mixed dates, future dates |
| order_items | 7643 | 7415 | duplicates, text quantity and price, 3 discount formats, orphan rows |
| sales | 3050 | 2938 | duplicates, region spellings, text amounts, future dates, orphan rows |

**Rules I followed:** back up first, never overwrite the original files, do not invent values (leave them missing), and log every decision.

## Key insights
1. Central region has the highest sales; West is about 10% lower.
2. 38% of orders are Cancelled or Returned.
3. Yearly sales stayed almost flat from 2022 to 2026.
4. About 42% of sales are Unpaid or Partially paid.
5. One salesperson sells almost double the next best.

## Files
- `messy_data_cleanup.ipynb`: full notebook (cleaning log, charts, summary)
- `messy_data/`: original messy files and the `_clean.csv` files

## How to run
1. Install: `pip install pandas matplotlib jupyter`
2. Keep the notebook next to the `messy_data` folder.
3. Open the notebook and click Run All.
