# HarvestIQ – Technical Design Document

## 1. Project Overview

## 2. Data Flow

### 2.1 Input Files

- **Client data:** Twelve monthly ledger exports from `SCGP_kapas_purchases_Dec25_Nov26.zip`, containing 4,235 records from December 2025 to November 2026.
- **Public market data:** Daily cotton (kapas) modal prices and arrivals from Agmarknet for Rajkot and Gondal APMCs, covering the same period.
- **Reference documents:** Business Requirements Document and existing daily purchase register and weekly rate sheet formats.

### 2.2 Cleaning Steps

- Preserve original raw files without manual modifications.
- Standardize transaction dates, transaction types, variety names, grades and column formats.
- Convert quantities into quintals (1 Man = 20 kg; 1 Quintal = 100 kg).
- Standardize purchase rates using the agreed rule: rates below ₹3,000 are per Man; otherwise, per Quintal.
- Normalize moisture readings and deduction values into consistent units.
- Identify exact duplicate records and test rows; set them aside with documented reasons.
- Validate every column and reconcile monthly row counts against the original files.
- Exclude farmer names and mobile numbers from processed outputs; use farmer codes instead.
- Report ambiguous values and unresolved business rules for client clarification.

### 2.3 Output Tables

The proposed analytical data model will contain:

1. **Purchases Table:** Cleaned purchase transaction records with standardized quantities, rates and moisture deductions.
2. **Farmers Table:** Farmer identification using anonymized codes.
3. **Brokers Table:** Broker identification using codes.
4. **Markets Table:** Market reference information for Rajkot and Gondal APMCs.
5. **Calendar Table:** Standardized date and time-period information.
6. **Daily Public Price Table:** Daily Agmarknet modal prices and arrivals by market.

These tables will support the analytical measures and Streamlit dashboard.

## 3. Data Architecture

### 3.1 Proposed Architecture

The solution will follow a modular data processing architecture using Python, Parquet, DuckDB and Streamlit.

The proposed workflow consists of:

1. **Data Ingestion:** Load the twelve monthly client ledger exports and public Agmarknet market data using Python.
2. **Data Processing:** Use Pandas or Polars to standardize dates, transaction types, quantities, rates and moisture-related fields.
3. **Data Validation:** Apply Pandera or Great Expectations to validate data types, business rules, duplicates and column-level constraints.
4. **Data Storage:** Store cleaned and validated datasets in Parquet format.
5. **Data Querying:** Use DuckDB to query Parquet datasets and generate analytical results.
6. **Dashboard:** Use Streamlit to present purchase analysis, market price comparisons, moisture deductions and payment delays.

### 3.2 Technology Components

| Component | Technology | Purpose |
|---|---|---|
| Programming | Python 3.11+ | Data processing and pipeline execution |
| Data Processing | Pandas / Polars | Data cleaning and transformation |
| Data Validation | Pandera / Great Expectations | Data quality checks |
| Storage | Parquet | Structured analytical data storage |
| Query Engine | DuckDB | Analytical SQL queries |
| Dashboard | Streamlit | Interactive business dashboard |
| Containerization | Docker | Reproducible execution environment |
| CI/CD | GitHub Actions | Automated checks and testing |

### 3.3 Reproducibility

- The complete pipeline must be executable using one command.
- Original raw files must remain unchanged.
- All data corrections must be implemented through documented code rules.
- Running the pipeline twice on a clean environment must produce consistent outputs.
- Automated tests must run on every pull request.

### 3.4 Performance and Accessibility

- The dashboard should open in under five seconds on an ordinary laptop.
- The dashboard must support mobile screen sizes.
- Data processing and analytical queries should be structured for efficient execution.

## 4. Business Measures

## 5. Data Quality Checks

## 6. Technology Stack

## 7. Open Questions

## 8. Client Approval
