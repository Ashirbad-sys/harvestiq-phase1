# HarvestIQ — Technical Design Document

**Project:** Cotton Procurement Analytics  
**Client:** Saurashtra Cotton Ginning and Pressing Pvt. Ltd.  
**Location:** Gondal, Rajkot, Gujarat  
**Release:** 1.0  
**Document status:** Draft — Pending Client Approval  
**Data period:** December 2025 – November 2026  
**Reconciliation basis:** 12 monthly CSV files supplied in `SCGP_kapas_purchases_Dec25_Nov26.zip`  
**Last updated:** 17 December 2026

---

## Document Control

| Attribute | Details |
|---|---|
| Document | HarvestIQ Technical Design Document |
| Repository | `HarvestIQ-Cotton-Procurement-Analytics` |
| Primary source dataset | `SCGP_kapas_purchases_Dec25_Nov26.zip` |
| Source format | Monthly CSV exports |
| Source files reviewed | 12 of 12 |
| Source records reviewed | 4,235 |
| Approval status | Pending client review |


## 1. Project Overview

### 1.1 Background

HarvestIQ is a cotton procurement analytics solution designed to help Saurashtra Cotton Ginning and Pressing Pvt. Ltd. understand and monitor its kapas procurement operations. The factory's monthly transaction exports contain purchase and sales activity, party references, quantities, rates, grades, moisture readings, deductions and payment information.

The solution will consolidate these records, preserve source traceability, validate data quality and provide reliable procurement and market insights through an interactive dashboard.

### 1.2 Objectives

- Consolidate the twelve monthly source files for the period December 2025 to November 2026.
- Standardize transaction dates, transaction types, quantity units, rates, grades and moisture fields.
- Reconcile source records against processed records at monthly and row level.
- Analyze procurement quantity, value, rates, grade mix and purchasing trends.
- Assess recorded moisture and deduction values against approved business rules.
- Compare factory purchase rates with suitable public market benchmarks.
- Analyze payment delays where reliable payment dates are available.
- Present validated business measures through a Streamlit dashboard.

### 1.3 Scope

**Included in Release 1.0**

- Source-file inventory, ingestion and preservation.
- Data cleaning, standardization and validation.
- Row-level and monthly reconciliation reporting.
- Public market data integration, subject to source and market mapping verification.
- Procurement, moisture and payment analysis, subject to data availability and approved rules.
- Streamlit dashboard and data-quality documentation.

**Excluded from Release 1.0**

- Cotton price and market-arrival forecasting.
- Bale stock analysis.
- Batch-level ginning out-turn calculations.

Forecasting may be considered in a future release.

### 1.4 Expected Deliverables

| Deliverable | Description |
|---|---|
| Raw source archive | Original monthly files preserved unchanged |
| Standardized dataset | Validated and standardized analytical records |
| Reconciliation report | Monthly totals, transaction-ID duplication and row-level processing audit |
| Data quality report | Missing values, invalid values, exceptions and corrective actions |
| Analytical data model | Purchase, party, market, calendar and public-price tables |
| Streamlit dashboard | Interactive procurement and market analysis |
| Technical documentation | Processing rules, assumptions, limitations and execution instructions |

## 2. Data Sources and Source Inventory

### 2.1 Client Transaction Data

The supplied archive contains twelve monthly CSV files. All twelve were readable during this review.

| Source month | File name | Source rows |
|---|---|---:|
| Dec 2025 | `SCGP_kapas_2025_12.csv` | 563 |
| Jan 2026 | `SCGP_kapas_2026_01.csv` | 685 |
| Feb 2026 | `SCGP_kapas_2026_02.csv` | 532 |
| Mar 2026 | `SCGP_kapas_2026_03.csv` | 326 |
| Apr 2026 | `SCGP_kapas_2026_04.csv` | 195 |
| May 2026 | `SCGP_kapas_2026_05.csv` | 131 |
| Jun 2026 | `SCGP_kapas_2026_06.csv` | 86 |
| Jul 2026 | `SCGP_kapas_2026_07.csv` | 124 |
| Aug 2026 | `SCGP_kapas_2026_08.csv` | 228 |
| Sep 2026 | `SCGP_kapas_2026_09.csv` | 321 |
| Oct 2026 | `SCGP_kapas_2026_10.csv` | 461 |
| Nov 2026 | `SCGP_kapas_2026_11.csv` | 583 |
| **Total** | **12 files** | **4,235** |

### 2.2 Source Schema

The monthly exports share the following 18-column schema:

| Column | Description / intended use |
|---|---|
| `TXN_NO` | Source transaction identifier |
| `TXN_DATE` | Transaction date |
| `TYPE` | Transaction type / activity |
| `PARTY_CODE` | Party identifier |
| `PARTY_NAME` | Party name; restricted from analytical outputs |
| `MOBILE` | Mobile number; personal information |
| `VILLAGE` | Party village |
| `VARIETY` | Cotton variety |
| `GRADE` | Recorded grade |
| `QTY` | Transaction quantity |
| `UNIT` | Quantity unit (`Kg`, `Man` or `Qtl`) |
| `RATE` | Recorded transaction rate |
| `AMOUNT` | Recorded transaction amount |
| `MARKET` | Recorded market / procurement location |
| `PAY_DATE` | Payment date, where recorded |
| `REMARKS` | Free-text transaction remarks |
| `MOISTURE` | Recorded moisture value or text |
| `DEDUCTION_KG` | Recorded deduction value; unit/meaning requires validation |

### 2.3 Public Market Data

| Attribute | Planned source / treatment |
|---|---|
| Public data source | Agmarknet |
| Access interface | CEDA, where available |
| Commodity | Cotton / Kapas, subject to source mapping |
| State | Gujarat |
| Initial market scope | Rajkot and Gondal APMCs |
| Expected fields | Minimum, maximum and modal prices; arrivals |
| Current status | Availability, historical coverage and market identifiers require verification |

Missing market observations must not be replaced with zero or values from unrelated markets. Market-to-purchase comparisons must only be performed after the benchmark market and price-selection rules are approved.

## 3. Data Processing Architecture

### 3.1 Processing Layers

| Layer | Responsibilities | Required controls |
|---|---|---|
| Raw | Preserve the original monthly files and metadata | Read-only source archive; original filenames and row positions retained |
| Staging | Normalize fields, parse dates and numeric values, identify missing data and duplicates | Original values retained; validation issues logged |
| Analytical | Publish approved, standardized datasets for reporting | Documented business rules; privacy controls; reproducible outputs |

### 3.2 Processing Workflow

```text
12 Monthly Source CSV Files
          |
          v
     Raw Data Layer
          |
          v
      File Inventory
          |
          v
     Staging / Parsing
          |
          v
  Standardization & Validation
          |
          v
 Duplicate and Exception Review
          |
          v
  Row-Level Reconciliation
          |
          v
  Approved Analytical Tables
          |
          v
 Business Measures / DuckDB
          |
          v
    Streamlit Dashboard