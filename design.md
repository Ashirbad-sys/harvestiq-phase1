# HarvestIQ – Technical Design Document

## 1. Project Overview

### 1.1 Project Background

HarvestIQ is a Kapas Procurement Analytics solution developed for Saurashtra Cotton Ginning and Pressing Pvt. Ltd., located in Gondal, Rajkot, Gujarat.

The factory purchases raw cotton (kapas) from farmers and brokers during the cotton season. Currently, purchase records are maintained in monthly ledger files, while purchase rates, quantities and moisture deductions are recorded using different formats and units.

The client wants better visibility into procurement costs, market price differences, moisture-related deductions and payment delays.

### 1.2 Project Objectives

The primary objective of HarvestIQ Release 1.0 is to develop a reliable data analytics solution that will:

- Consolidate and validate twelve months of historical kapas purchase records.
- Compare factory purchase prices against Rajkot APMC daily market prices on a standardized moisture basis.
- Measure moisture-related weight deductions consistently.
- Identify whether the factory pays above or below market prices and calculate the total difference.
- Analyze weekly purchase volumes and payment delays.
- Present actionable procurement insights through an interactive dashboard.

### 1.3 Project Scope

**Included in Release 1.0:**

- Loading and validation of twelve monthly purchase ledger files.
- Collection of Agmarknet daily cotton prices and arrivals for Rajkot and Gondal APMCs.
- Data cleaning, standardization and transformation.
- Development of analytical tables and business measures.
- Moisture and market price analysis.
- Streamlit dashboard development.
- Findings report and data quality documentation.

**Excluded from Release 1.0:**

- Cotton price and market arrival forecasting.
- Bale stock analysis.
- Batch-level ginning out-turn calculations.

Forecasting is planned for Release 2.0.

### 1.4 Expected Deliverables

The expected Release 1.0 deliverables include:

- Cleaned and validated analytical datasets.
- Reproducible data processing pipeline.
- Interactive Streamlit dashboard.
- Data quality note.
- Findings report.
- Technical design document.
- Release documentation and demonstration video.

### 1.5 Project Information

| Attribute | Details |
|---|---|
| Project Name | HarvestIQ |
| Project Code | HarvestIQ |
| Client | Saurashtra Cotton Ginning and Pressing Pvt. Ltd. |
| Location | Gondal, Rajkot, Gujarat |
| Project Type | Kapas Procurement Analytics |
| Release | 1.0 |
| Data Period | December 2025 – November 2026 |
| Total Source Records | 4,235 |
| Primary Users | Managing Director, Finance, Accountant and Purchase Supervisor |
| Dashboard Technology | Streamlit |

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

The project team will select the specific data processing and validation libraries before implementation. 
The selected tools must comply with the technology requirements in BRD Annexure A.1.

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

The system will calculate business measures using standardized and validated purchase records.

### 4.1 Purchase Measures

| Measure | Definition |
|---|---|
| Total Purchase Quantity | Total kapas purchased, standardized in quintals. |
| Average Purchase Rate | Average purchase rate expressed in rupees per quintal. |
| Daily Purchase Volume | Total purchase quantity grouped by transaction date. |
| Weekly Purchase Volume | Total purchase quantity grouped by week. |
| Grade-wise Purchase Rate | Purchase rate grouped by Fine, Medium and Kala grades. |

### 4.2 Market Price Comparison

- Compare each purchase with the corresponding Rajkot APMC daily modal price.
- Fine grade purchases will be compared with the Rajkot maximum price.
- Medium grade purchases will be compared with the Rajkot modal price.
- Kala grade purchases will be compared with the Rajkot minimum price.
- Calculate the price difference in rupees per quintal.
- Calculate the total amount paid above or below the market benchmark.
- Perform comparisons using the agreed moisture-adjusted weight basis.

**Requirement clarification:** BRD R13 refers to the Rajkot modal price, while Business Rule 4 specifies grade-wise benchmark prices (Fine: maximum, Medium: modal, Kala: minimum).
The project team must confirm the intended interpretation before finalizing the comparison logic.

### 4.3 Moisture Analysis

- Record moisture readings for every purchase.
- Calculate expected weight deductions using the agreed 8% standard moisture rule.
- Compare recorded deductions against expected deductions.
- Identify transactions where actual deductions are higher or lower than the expected deductions.
- Calculate average moisture by week.
- Where suitable rainfall data is available, compare weekly moisture levels with rain days (optional).

### 4.4 Payment Analysis

- Calculate the number of days between purchase and payment.
-Payment delay calculations depend on the availability of a reliable payment-date field.
-The source schema must be verified before implementation.
-If payment dates are unavailable, clarification must be requested from the client.
- Identify transactions with longer payment periods.

### 4.5 Additional Measures

- Purchase volume by village and week.
- Farmer-wise and broker-wise purchase analysis using identification codes.
- Lint and cottonseed sales displayed for business context only.

### 4.6 Calculation Standards

The following business rules will be applied:

| Rule | Calculation |
|---|---|
| Man to Kg | 1 Man = 20 kg |
| Quintal to Kg | 1 Quintal = 100 kg |
| Man to Quintal | 1 Man = 0.2 Quintal |
| Rate conversion | Rate below ₹3,000 is treated as per Man and multiplied by 5; otherwise, treated as per Quintal. |
| Standard moisture | 8% |
| Moisture deduction | 1% of weight for each full percentage point above 8%. |

All measures will be defined once and calculated in a centralized location to maintain consistency across reports and dashboards.

Calculations involving unresolved business rules will remain pending client clarification.

## 5. Data Quality Checks

The system will implement automated data quality checks to ensure the accuracy, consistency and reliability of client and public market data.

### 5.1 Input Data Validation

- Verify that all twelve monthly ledger files are available.
- Check that required columns are present in each file.
- Validate transaction date formats.
- Validate transaction types and identify unsupported values.
- Check quantity and unit consistency.
- Validate purchase rates and their corresponding units.
- Identify missing and invalid moisture readings.
- Identify missing or inconsistent deduction values.

### 5.2 Duplicate and Test Record Checks

- Identify exact duplicate transaction records.
- Identify test records that should not be included in analysis.
- Set aside identified records with documented reasons.
- Maintain a record of all excluded transactions.

### 5.3 Business Rule Validation

- Verify quantity conversions into quintals.
- Validate rate conversion using the agreed ₹3,000 threshold.
- Check moisture deductions against the agreed 8% standard.
- Verify grade-wise market benchmark selection.
- Identify records that do not follow the agreed business rules.

### 5.4 Data Reconciliation

- Compare the number of records in each monthly source file against the processed records.
- Account for every source row as one of the following:
  1. Loaded without correction.
  2. Loaded with a documented correction.
  3. Set aside with a documented reason.
- Generate monthly reconciliation summaries.
- Ensure that no source records are silently dropped.
- Generate a row-level reconciliation report containing source file, transaction identifier, processing status and correction or exclusion reason.


### 5.5 Public Market Data Validation

- Verify market names and commodity information.
- Validate daily modal prices and arrivals.
- Record the source and download date of public data.
- Identify missing dates separately for Rajkot and Gondal APMCs.
- Do not silently fill missing market prices.

### 5.6 Privacy and Security Checks

- Ensure farmer names and mobile numbers do not appear in processed outputs.
- Use anonymized farmer codes.
- Keep original raw files outside version control.
- Prevent personal information from appearing in dashboards, reports, logs and screenshots.

### 5.7 Validation Failure Handling

- Run automated validation checks during every pipeline execution.
- Stop processing when a mandatory validation check fails.
- Display clear error messages identifying the failed check.
- Maintain logs of validation failures and corrective actions.
- Run automated tests for validation rules and business measures during pull requests.

### 5.8 Data Quality Reporting

A data quality note will document:

- Every data quality issue identified.
- The handling or correction applied.
- The number of records affected.
- Records excluded from analytical processing and their reasons.
- Monthly reconciliation results.

## 6. Technology Stack

The HarvestIQ Release 1.0 solution will use the technology stack specified by LogicVeda Technologies.

### 6.1 Core Technologies

| Technology | Purpose |
|---|---|
| Python 3.11+ | Core programming and pipeline execution |
| Pandas / Polars | Data cleaning, transformation and processing |
| DuckDB | SQL-based analytical queries |
| Parquet | Storage of cleaned analytical datasets |
| Pandera / Great Expectations | Automated data quality validation |
| Streamlit | Interactive business dashboard |
| Docker | Reproducible application environment |
| GitHub Actions | Continuous integration and automated testing |

### 6.2 Development Tools

- Git and GitHub for version control.
- Reviewed pull requests for code integration.
- Automated tests for every validation rule and business measure.
- A repository-based decision log to document important technical and business decisions.

### 6.3 Release 1.0 Technology Scope

Release 1.0 focuses on historical data processing, validation, analytical measures and dashboard development.

Forecasting technologies including scikit-learn, Statsmodels, LightGBM and MLflow are reserved for Release 2.0 and are outside the current implementation scope.

### 6.4 Reproducible Execution

The complete application must be reproducible using Docker and a documented execution command.

GitHub Actions will execute automated tests whenever changes are submitted through pull requests.

## 7. Open Questions

The following business and data interpretation questions remain unresolved in the Business Requirements Document.

These questions must be clarified with the client before implementing the corresponding business rules.

### 7.1 Pending Client Clarifications

| No. | Open Question | Responsible Person | Due Date | Status |
|---|---|---|---|---|
| 1 | What value should be assigned to moisture recorded as "High" without a numerical value? | GA – Purchase Supervisor | Before loading | Pending |
| 2 | Should broker purchases be compared using the same methodology as farmer purchases? | MV – Managing Director | 19 December 2026 | Pending |
| 3 | Does a deduction recorded as "1%" represent a percentage of weight or one percentage point of moisture? | GA – Purchase Supervisor | Before loading | Pending |
| 4 | Which APMC should be considered the market benchmark for purchases at the Gondal yard? | HP – Finance Head | 19 December 2026 | Pending |

### 7.2 Clarification and Communication Process

- The project team is responsible for following up on all open questions.
- Questions must be submitted to Hetal Patel through the Team Workspace.
- Client responses will be documented and treated as part of the project requirements.
- No unresolved business rule will be implemented using an unsupported assumption.
- Decisions affecting calculations must be documented in the repository decision log.

### 7.3 Handling Overdue Questions

Any open question that remains unresolved after its due date must be included in the Friday project status report.

The report will identify the pending question, responsible person and its impact on project progress.

### 7.4 Implementation Dependency

Data loading and analytical calculations affected by unresolved business rules must follow the agreed clarification process.

The project team will update this document when written client responses are received.

### 7.5 Additional Technical Clarifications

| No. | Clarification Required | Reason | Status |
|---|---|---|---|
| 1 | Confirm whether payment dates are available in the source data. | Required for payment delay calculations. | Pending verification |
| 2 | Confirm the intended market benchmark interpretation under R13 and Business Rule 4. | Avoid inconsistent market price comparisons. | Pending clarification |

## 8. Client Approval

### 8.1 Design Document Submission

The completed technical design document will be submitted to the client for review and approval.

| Item | Details |
|---|---|
| Client | Saurashtra Cotton Ginning and Pressing Pvt. Ltd. |
| Client Contact | Hetal Patel – Finance Head |
| Submission Channel | Team Workspace |
| Target Submission Date | 19 December 2026 |
| Document Status | Draft – Pending Submission |
| Approval Status | Pending |

### 8.2 Client Review and Approval

The client will review the proposed design, including:

- Data ingestion and processing methodology.
- Data cleaning and validation rules.
- Proposed analytical tables.
- Business measures and calculation standards.
- Technology architecture.
- Data privacy and security requirements.
- Handling of unresolved business questions.

Any requested changes will be documented and incorporated into the design where agreed.

### 8.3 Approval Tracking

| Activity | Status |
|---|---|
| Technical design document preparation | In Progress |
| Submission to client | Pending |
| Client review | Pending |
| Written client approval | Pending |
| Approval date recorded | Pending |

The actual submission date and written approval date will be recorded when received.

### 8.4 Development Control

- Load all twelve monthly files.
- Reconcile their record counts.
- Join one month of public market prices.
  
Development beyond the first data slice must remain paused until written approval is received from the client.

The first working data slice is scheduled for 22 December 2026 and includes loading all twelve monthly files with reconciled record counts and joining one month of public market prices.

No further development beyond the permitted first slice will proceed without documented client approval.

### 8.5 Change Management

Any changes requested by the client will be documented with their estimated impact, effort and risk.

The project team must respond to a change request within two working days, as specified in the BRD.

All approved decisions and changes will be maintained in the repository decision log.


## Project Ownership Matrix — Saurashtra Cotton Ginning

| Project Area | Owner | Key Responsibilities & Deliverables |
| :--- | :--- | :--- |
| **Loading** | **Namdev Dharmaraj Gaikwad** | Source file inspection, data ingestion of all 12 monthly files into DuckDB, preprocessing, standardization, and integration with exact row-count reconciliation (`source == loaded + corrected + quarantined`). |
| **Validation** | **Garv** | Enforce Pandera / Great Expectations schema & business rules; standardize weight units (maund/khandi vs. quintal) and log written `correction_note` or `rejection_reason` flags. |
| **Market Data** | **Ashirbad** | Download and store immutable 12-month Rajkot APMC daily cotton prices from Agmarknet; build automated Python/SQL normalization scripts with zero manual edits. |
| **Dashboard** | **Kunal Tiwari** | Build documented SQL reconciliation tables comparing Gondal paid prices against Rajkot APMC benchmarks and deliver the final reporting dashboard / farmer view. |
