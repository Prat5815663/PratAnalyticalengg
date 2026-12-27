# Community library data pipeline (IB9SR0 individual assignment)

A reusable bronze / silver / gold data pipeline for a fictional community library dataset (calendar year 2025), built in Python (pandas) and DuckDB in one Google Colab notebook. The gold tables are exported as CSV files for a Tableau dashboard.

## How to run
1. Open `5815663 analytics.ipynb` in Google Colab.
2. Runtime → Restart session and run all.
3. When Step 2 asks for a student ID, enter the ID used to generate the data. The generator recreates the same files every time from the same ID.
4. The notebook builds all three layers, runs every check, exports the gold CSVs to `gold_exports/` and saves `test_log.csv` and `cleaning_log.csv`.

Generated data files, the DuckDB database and exported CSVs are not stored in this repository.

## Pipeline
| Layer | Tables | What happens |
|---|---|---|
| Bronze | `bronze.branches`, `bronze.items`, `bronze.loans`, `bronze.members` | Raw CSVs loaded unchanged as text, plus load information (`_source_file`, `_loaded_at`, `_source_row`) |
| Silver | `silver.branches`, `silver.items`, `silver.loans`, `silver.members` | Cleaned and deduplicated: trimmed text, upper-case IDs, standardised labels, three date formats converted, fine fixes, duplicates removed |
| Gold | `gold.loans_enriched`, `gold.branch_monthly_loans`, `gold.branch_returns_fines`, `gold.item_loans`, `gold.member_loans` | Business-ready tables, one per business question |

Raw row counts: branches 8, items 1,200, loans 6,060, members 832.
Silver row counts: branches 8, items 1,200, loans 6,000, members 800.

## Design choices
- **Settings separate from logic:** paths, table names, cleaning rules (label maps, date formats, fine rules) and gold table names each sit in their own settings cell.
- **Safe re-runs:** every table is written with `CREATE OR REPLACE`; each layer has a re-run check that confirms row counts do not change.
- **Checks at every layer:** `check()` records PASS/FAIL and `note()` records known issues kept on purpose (INFO). The full log is saved to `test_log.csv` (latest run: 52 PASS, 6 INFO, 0 FAIL).

## Business questions (gold)
1. How busy is each branch, month by month? (`branch_monthly_loans`)
2. How many loans come back late, and how much is fined, by branch? (`branch_returns_fines`)
3. Which item types and categories are borrowed most? (`item_loans`)
4. Who borrows, by age band and membership type? (`member_loans`)
