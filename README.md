# Retail Data Cleaning and Reconciliation Pipeline (Python)

A Python pipeline that cleans about 1 million retail transactions using explicit, logged rules, then proves that every row and every pound is accounted for.

## Why this project
Real transaction data is messy: duplicates, cancellations, fees mixed in with product sales, missing IDs. Before any analysis, someone has to decide what to remove and be able to justify it. This project shows that process, with a reconciliation check at the end.

## Data
UCI Online Retail II: transactions from a UK online retailer, Dec 2009 to Dec 2011, stored as two Excel sheets (525,461 and 541,910 rows). Combined: **1,067,371 rows**.
Source: https://archive.ics.uci.edu/dataset/502/online+retail+ii
The data files are not included here because of their size. Download them from the link above.

## Tools
Python, pandas, Google Colab

## What was found
| Problem | Rows | Share of raw data |
|---|---|---|
| Missing Customer ID | 243,007 | 22.8% |
| Exact duplicate rows | 34,335 | 3.2% |
| Quantity zero or negative | 22,950 | 2.1% |
| Cancelled invoices | 19,494 | 1.8% |
| Price zero or negative | 6,207 | 0.6% |
| Missing Description | 4,382 | 0.4% |

Before choosing any rule, the odd rows were inspected:
- Negative prices were all "Adjust bad debt" accounting entries.
- The very high prices were Manual entries, Bank Charges and Amazon Fees, not product sales.
- Quantity of zero or less on non-cancelled invoices was mostly stock write-offs ("damaged", "missing", blank).
- About 99% of the rows with no Customer ID were UK sales, so they are real revenue.
- Most duplicates (23,023 of 34,335) fall in December 2010, where the two Excel sheets overlap.

## Cleaning rules
Applied in order. Each row is counted once, in the first rule that catches it.

| # | Rule | Rows | Revenue | Destination |
|---|---|---|---|---|
| 1 | Exact duplicate rows | 34,335 | 431,716.87 | Removed |
| 2 | Fees and admin lines (explicit stock-code list) | 5,699 | -73,551.98 | Removed |
| 3 | Cancelled invoices (start with "C") | 17,916 | -716,532.13 | Returns table |
| 4 | Other quantity <= 0 (stock write-offs) | 3,393 | 0.00 | Removed |
| 5 | Price <= 0 | 2,594 | 0.00 | Removed |
| 6 | Missing Customer ID | 226,838 clean rows | n/a | **Kept**, flagged in `has_customer_id` |

## Reconciliation
| | Rows | Revenue |
|---|---|---|
| Raw data | 1,067,371 | 19,287,250.57 |
| Clean sales | 1,003,434 | 19,645,617.81 |
| Set aside by rules 1 to 5 | 63,937 | -358,367.24 |

Clean + set aside = raw, for both rows and revenue. The notebook stops with an error if this check fails.

Clean revenue (19.65M) is gross sales before returns. Net of returns it is about 18.93M.

## Decisions worth noting
- **Rule 2 is an explicit list.** An earlier version removed every stock code that was not a 5-digit number. That also removed real sales (gift sets, gift vouchers), so it was replaced with a list of known fee and admin codes.
- **Customer IDs are flagged, not removed.** Dropping 22.8% of rows would wrongly delete UK sales revenue. Customer-level analysis should filter on `has_customer_id`.
- **Cancellations are kept as a separate returns table**, not thrown away, so return rates can still be analysed.

## Limitations
- Some of the exact duplicates outside December 2010 may be genuine repeated lines on one invoice (the same item scanned twice). They were removed anyway, which is a judgement call.
- Cancelled invoices are set aside as a group. They are not matched to the original sale.
- Rows with price zero or less and positive quantity (2,594) could be free items or data errors. The data does not say which.
- Currency is assumed to be GBP, as the retailer is UK-based.

## How to run
1. Download the dataset and put `online_retail_II.xlsx` in a Google Drive folder called `Retail-cleaning-project`.
2. Open `Retail_Cleaning_Reconciliation.ipynb` in Google Colab and choose **Runtime, Run all**.
3. Outputs are saved to the same Drive folder: `clean_sales.csv`, `returns.csv` and `reconciliation_log.csv`.

## Author
Bhaveek Maini, MSc Business Analytics, University of Birmingham
