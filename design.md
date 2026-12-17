\# HarvestIQ – Design Document



\*\*Project:\*\* Procurement and Price Analytics  

\*\*Client:\*\* Girna Valley Farmer Producer Company Ltd.  

\*\*Release:\*\* 1.0  

\*\*Status:\*\* Draft – Pending Client Approval



\## 1. Purpose



The purpose of HarvestIQ is to analyze procurement transactions, market prices, sales margins, member payment delays and onion storage profitability.



The solution will use Python, DuckDB, Pandas, Pandera, Parquet and Streamlit.



\## 2. Data Flow



1\. \*\*Input files:\*\* Twelve monthly purchase and sales CSV files (December 2025 to November 2026), along with daily onion market prices and arrivals from Agmarknet for Lasalgaon and Pimpalgaon.

2\. \*\*Cleaning steps:\*\* Load files without manually editing raw data; standardize dates, transaction types, varieties, grades and quantity units; identify duplicates, test rows, missing values and invalid records; validate and document corrections.

3\. \*\*Output tables:\*\* Clean transaction, member-code, village, centre, market, calendar and daily market-price tables. These will support procurement, sales, payment and storage analysis.



\## 3. Technology and Architecture



\- Python 3.11+

\- Pandas for data processing

\- DuckDB for analytical queries

\- Parquet for processed data storage

\- Pandera for data validation

\- Streamlit for the dashboard

\- GitHub for version control



\## 4. Data Cleaning and Business Rules



\- Convert all quantities into quintals.

\- Standard bags and Gonya are 50 kg; Deola Gonya is 45 kg.

\- Rates below ₹100 are treated as per-kg rates and converted to per-quintal rates.

\- Exact duplicates and test rows will be identified and set aside with reasons.

\- Member matching will use mobile number only when PARTY\_CODE is missing. Unmatched records will be listed separately.

\- Raw files will remain unchanged.

\- Farmer names and mobile numbers will not appear in outputs, reports, dashboard or GitHub.

\- April–June Rabi purchases with blank chawl numbers will be distributed proportionally across chawls and marked as unassigned chawl, following the client's clarification.



\## 5. Output Tables



| Table | Purpose |

|---|---|

| Transactions | Clean purchase and sales records |

| Members | Member codes without personal details |

| Villages | Village-level analysis |

| Centres | Centre-level procurement and payment analysis |

| Markets | Market reference information |

| Calendar | Date and month analysis |

| Daily Market Prices | Market-wise daily onion prices and arrivals |



\## 6. Key Measures



\- Average purchase price per quintal.

\- Purchase price difference against Lasalgaon market price.

\- Sales price compared with the market sold in.

\- Gross margin per quintal by month.

\- Payment days and percentage of payments completed within 7 calendar days.

\- Storage return after estimated weight loss and storage costs.



Grade comparison rules:

\- A grade: Lasalgaon maximum price.

\- B grade: Lasalgaon modal price.

\- C grade: Lasalgaon minimum price.

\- Direct export sales: Lasalgaon maximum price on the sale date.



\## 7. Data Validation Checks



\- Monthly input row counts must reconcile with loaded and set-aside records.

\- Transaction dates must be valid.

\- Quantities and rates must be checked for invalid values.

\- Duplicate and test records must be identified.

\- Quantity units must be converted consistently.

\- Market prices must be positive and minimum price must not exceed modal price or maximum price.

\- Missing market-price dates must be reported, not silently filled.

\- Missing or invalid payment dates must be flagged and excluded from payment-delay calculations.

\- Personal information must not appear outside protected raw files.



\## 8. Dashboard and Reporting



The Streamlit dashboard will present:

\- Procurement price comparison.

\- Sales and gross margins.

\- Member payment delays.

\- Storage profitability.

\- Monthly, variety, grade and centre-level summaries.



The findings report will contain traceable business findings, supported by the cleaned output tables. A data quality note will document data issues and their treatment.



\## 9. Acceptance and Reproducibility



\- Monthly row counts must reconcile.

\- Purchase comparisons must be matched to the relevant market price or reported as unmatched with a reason.

\- Payment calculations must be verifiable.

\- Storage calculations must be explainable.

\- The pipeline must produce consistent results when run again.

\- The dashboard should load in under five seconds on an ordinary laptop and work on mobile screens.

\- The project should support rebuilding the outputs through one documented command.



\## 10. Client Approval and Development Plan



This document is submitted for client review and written approval.



Development beyond the first data slice will remain paused until written approval or written permission to proceed is received.



\*\*Approval Status:\*\* Pending  

\*\*Client Contact:\*\* Swati Pawar  

\*\*Submission Date:\*\* To be recorded after sending  

\*\*Approval Date:\*\* Pending

