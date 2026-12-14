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

## 4. Business Measures

## 5. Data Quality Checks

## 6. Technology Stack

## 7. Open Questions

## 8. Client Approval
