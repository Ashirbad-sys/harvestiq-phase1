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

## Data Architecture and Processing Layers

HarvestIQ follows a layered data-processing architecture to maintain source-data integrity, ensure traceability, and separate original records from transformed analytical data.

### 1. Raw Data Layer

The Raw Layer stores the original monthly purchase files exactly as received from the client.

Key principles:
- Original files are preserved without modifying source values.
- Each file is identified by its original filename.
- Source row numbers are retained for traceability.
- File-level metadata, including filename, reporting month, upload date, and record count, is maintained.
- Original records remain available for audit and reconciliation.

### 2. Staging Layer

The Staging Layer handles data standardization, validation, and transformation.

Activities include:
- Standardizing column names.
- Normalizing date formats.
- Converting numeric fields into consistent data types.
- Standardizing quantity and rate units.
- Identifying missing and invalid values.
- Detecting potential duplicate transactions.
- Applying approved business rules.
- Recording corrections and validation failures.

Original values must remain traceable alongside transformed values.

### 3. Analytical Layer

The Analytical Layer contains structured tables prepared for reporting and business analysis.

It includes:
- Purchases
- Farmers
- Brokers
- Markets
- Calendar
- Daily_Public_Price

Only records that satisfy the applicable processing and validation rules are included in the relevant analytical datasets. Records requiring review or exclusion remain documented in the processing audit.

### Processing Workflow

```text
12 Monthly Purchase Files
          |
          v
     Raw Data Layer
          |
          v
    Staging Layer
          |
          v
  Standardization
          |
          v
 Data Validation Checks
          |
          v
 Approved Transformations
          |
          v
   Analytical Layer
          |
          v
 Business Measures & Reports
```

### Data Integrity Principle

No original source record will be silently discarded or overwritten. Every source row must have a documented processing outcome, and all corrections or exclusions must be traceable to the original file and row number.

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

## Database Schema and Data Dictionary

The proposed analytical database uses a relational structure to organize purchase transactions, business entities, market information, and time-based reporting.

### 2.1 Purchases Table

**Purpose:** Stores individual cotton procurement transactions.

| Column | Data Type | Description |
|---|---|---|
| purchase_id | VARCHAR | Unique purchase record identifier |
| source_file_id | VARCHAR | Reference to original source file |
| source_row_number | INTEGER | Original Excel row number |
| purchase_date | DATE | Transaction date |
| farmer_id | VARCHAR | Farmer reference |
| broker_id | VARCHAR | Broker reference |
| market_id | INTEGER | Market reference, where available |
| original_quantity | DECIMAL | Original recorded quantity |
| original_quantity_unit | VARCHAR | Original quantity unit |
| quantity_kg | DECIMAL | Standardized quantity in kilograms |
| quantity_quintal | DECIMAL | Standardized quantity in quintals |
| original_rate | DECIMAL | Original recorded purchase rate |
| original_rate_unit | VARCHAR | Original rate unit |
| standardized_rate | DECIMAL | Standardized rate per quintal |
| moisture_percentage | DECIMAL | Recorded moisture percentage |
| deduction_kg | DECIMAL | Calculated moisture deduction |
| net_quantity_kg | DECIMAL | Quantity after applicable deductions |
| grade | VARCHAR | Cotton grade or classification |
| processing_status | VARCHAR | Loaded, Corrected, or Excluded |

### 2.2 Farmers Table

**Purpose:** Stores farmer-related reference information.

| Column | Data Type | Description |
|---|---|---|
| farmer_id | VARCHAR | Unique farmer identifier |
| farmer_name | VARCHAR | Farmer name, subject to privacy controls |
| village | VARCHAR | Farmer village |
| taluka | VARCHAR | Taluka |
| district | VARCHAR | District |
| created_at | TIMESTAMP | Record creation timestamp |

### 2.3 Brokers Table

**Purpose:** Maintains broker reference information.

| Column | Data Type | Description |
|---|---|---|
| broker_id | VARCHAR | Unique broker identifier |
| broker_name | VARCHAR | Broker name |
| village | VARCHAR | Associated village, where available |
| created_at | TIMESTAMP | Record creation timestamp |

### 2.4 Markets Table

**Purpose:** Maintains standardized market information and external market identifiers.

| Column | Data Type | Description |
|---|---|---|
| market_id | INTEGER | Internal market identifier |
| market_name | VARCHAR | Market name |
| district | VARCHAR | District |
| state | VARCHAR | State |
| external_market_id | VARCHAR | Public-data provider market identifier |
| data_source | VARCHAR | External data provider |
| mapping_status | VARCHAR | Verified, Pending, or Unverified |

### 2.5 Calendar Table

**Purpose:** Supports date-based analysis and reporting.

| Column | Data Type | Description |
|---|---|---|
| date_id | DATE | Calendar date |
| day | INTEGER | Day of month |
| month | INTEGER | Month number |
| month_name | VARCHAR | Month name |
| quarter | INTEGER | Financial/calendar quarter, as defined |
| year | INTEGER | Calendar year |
| financial_year | VARCHAR | Financial year |

### 2.6 Daily_Public_Price Table

**Purpose:** Stores public market price information for comparison with factory procurement prices.

| Column | Data Type | Description |
|---|---|---|
| public_price_id | VARCHAR | Unique public price record identifier |
| market_id | INTEGER | Internal market reference |
| commodity | VARCHAR | Commodity name |
| price_date | DATE | Market price date |
| minimum_price | DECIMAL | Minimum reported price |
| maximum_price | DECIMAL | Maximum reported price |
| modal_price | DECIMAL | Modal reported price |
| arrival_quantity | DECIMAL | Reported arrivals, where available |
| arrival_unit | VARCHAR | Arrival measurement unit |
| source_name | VARCHAR | Public data provider |
| extraction_date | TIMESTAMP | Data extraction timestamp |

### 2.7 Proposed Table Relationships

The proposed relationships are:

- Farmers (1) → Purchases (Many)
- Brokers (1) → Purchases (Many)
- Markets (1) → Purchases (Many), where market mapping is available.
- Calendar (1) → Purchases (Many)
- Markets (1) → Daily_Public_Price (Many)
- Calendar (1) → Daily_Public_Price (Many)

### 2.8 Key Constraints

- Every purchase must have a unique internal purchase identifier.
- Foreign-key references must point to valid master records where applicable.
- Original source identifiers must be retained.
- Date fields must use standardized date formats.
- Quantity and rate values must use consistent units in analytical calculations.
- Public market records must retain their original source and extraction metadata.

The final physical schema, constraints, and nullable-field definitions will be confirmed against the actual source files before implementation.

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

## Business Measures and Calculation Logic

This section defines the proposed calculation methodology for the primary procurement and market comparison measures.

### 4.1 Total Purchase Quantity

Total Purchase Quantity = SUM(Standardized Purchase Quantity)

Reported in kilograms or quintals, with the selected unit clearly identified.

### 4.2 Total Purchase Value

Total Purchase Value = SUM(Comparable Purchase Quantity × Standardized Purchase Rate)

The quantity and rate must use compatible units.

### 4.3 Weighted Average Purchase Rate

Weighted Average Purchase Rate =

SUM(Purchase Quantity × Purchase Rate) / SUM(Purchase Quantity)

The calculation must use a consistent quantity basis across all included transactions.

### 4.4 Farmer-Wise Purchase Analysis

Measures include:
- Total quantity purchased per farmer.
- Total purchase value per farmer.
- Average purchase rate per farmer.
- Number of purchase transactions per farmer.

### 4.5 Broker-Wise Purchase Analysis

Measures include:
- Total purchase quantity per broker.
- Total purchase value per broker.
- Average purchase rate per broker.
- Transaction count per broker.

### 4.6 Moisture-Based Weight Deduction

Proposed business rule:

- Standard moisture baseline: 8%.
- Deduction: 1% of gross weight for each full percentage point above the baseline.

Proposed calculation:

Deduction Percentage = MAX(0, FLOOR(Moisture Percentage - 8))

Deduction Quantity = Gross Quantity × Deduction Percentage / 100

Net Quantity = Gross Quantity - Deduction Quantity

**Pending Client Confirmation:**
- Treatment of fractional moisture values.
- Rounding methodology.
- Whether other deductions are applied before or after moisture deduction.
- Whether the rule applies uniformly to all grades.

### 4.7 Market Price Comparison

Price Difference = Factory Purchase Rate - Market Benchmark Rate

Financial Difference = Price Difference × Comparable Purchase Quantity

Positive values indicate procurement above the selected benchmark. Negative values indicate procurement below the benchmark.

Market benchmark selection must follow the approved grade-to-price mapping.

### 4.8 Payment Analysis

Subject to availability and validation of payment dates:

Payment Delay = Actual Payment Date - Purchase Date

Potential measures:
- Average payment delay.
- Median payment delay.
- Outstanding payment value.
- Pending payment count.
- Farmer-wise payment status.

These measures will only be included where the source data supports reliable calculation.

### 4.9 Calculation Consistency

All financial measures must:
- Use standardized units.
- Exclude records that are not eligible for the relevant calculation.
- Retain documented treatment of missing values.
- Use consistent aggregation logic.
- Be traceable to the underlying purchase transactions.

Final business calculations remain subject to client approval.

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


## Row-Level Reconciliation and Audit Trail

HarvestIQ maintains a source-to-output reconciliation mechanism to ensure that every row from the twelve monthly purchase files is accounted for.

## Public Market Data Integration

### 5.1 Data Source

HarvestIQ proposes using publicly available agricultural market data from Agmarknet, accessed through the applicable CEDA data interface where available.

The objective is to compare factory procurement prices against publicly reported market prices.

### 5.2 Market Identification

Market records will be mapped using:
- Commodity identifier.
- State identifier.
- District identifier.
- Market identifier.
- Reporting date.

The initial market scope includes Rajkot and Gondal markets in Gujarat, subject to verification of external market identifiers.

### 5.3 Data Fields

The following information is expected to be collected where available:

| Field | Description |
|---|---|
| Commodity | Reported agricultural commodity |
| State | State name |
| District | District name |
| Market | APMC market name |
| Date | Market reporting date |
| Minimum Price | Minimum reported price |
| Maximum Price | Maximum reported price |
| Modal Price | Modal reported price |
| Arrivals | Reported commodity arrivals |

### 5.4 Extraction Process

The proposed extraction workflow:

1. Identify the required commodity.
2. Verify state, district and market identifiers.
3. Define the requested historical date range.
4. Submit the API request.
5. Validate the response status and structure.
6. Check for missing or incomplete records.
7. Standardize the returned fields.
8. Store the data with source and extraction metadata.
9. Reconcile the extracted records against the requested market and date coverage.

### 5.5 Market Data Availability

Public market data availability is dependent on the reporting practices and historical coverage of the external provider.

HarvestIQ will not assume that every market reports prices on every calendar date.

Missing market dates will be identified and reported separately.

No missing prices will be silently replaced with zero or an unrelated market's price.

### 5.6 Extraction Failure Handling

| Condition | Handling |
|---|---|
| HTTP 404 | Verify endpoint, identifiers and request parameters |
| Empty response | Record the requested market and date range as having no returned data |
| Request timeout | Retry according to the configured retry policy |
| Invalid response structure | Log the error and flag the extraction |
| Missing market dates | Record coverage gaps |
| Incorrect market mapping | Hold the affected records pending verification |

### 5.7 Data Provenance

Every public market record should retain:
- Original source name.
- External market identifier.
- Commodity identifier.
- Original reported date.
- Extraction timestamp.
- Original response or source reference, where retention is permitted.

### 5.8 Current Limitations

Public market extraction and historical coverage are still subject to verification.

Rajkot market-data extraction issues have been encountered during development.

The availability of the required historical records, correctness of market identifiers, and completeness of returned responses must be verified before market comparisons are treated as complete.

### 3.1 Reconciliation Categories

Each source row receives one of the following processing statuses:

| Status | Description |
|---|---|
| Loaded | Record successfully processed without modification |
| Corrected | Record processed after a documented correction |
| Excluded | Record not included in analytical output, with a documented reason |

### 3.2 Reconciliation Formula

For each monthly file:

Source Row Count = Loaded Rows + Corrected Rows + Excluded Rows

The reconciliation difference must equal zero.

### 3.3 Row-Level Audit Fields

The processing audit will maintain the following information:

| Field | Description |
|---|---|
| source_file_id | Unique source file reference |
| source_filename | Original filename |
| source_row_number | Original row position |
| source_record_id | Original transaction identifier, if available |
| processing_status | Loaded, Corrected, or Excluded |
| original_values | Relevant original field values |
| corrected_values | Values after transformation |
| correction_reason | Explanation of correction |
| exclusion_reason | Explanation of exclusion |
| processed_record_id | Corresponding analytical record identifier |
| processed_at | Processing timestamp |

### 3.4 Duplicate Handling

Potential duplicates will be identified using available transaction identifiers and relevant business fields.

Duplicate detection does not automatically imply exclusion.

Records will be reviewed to distinguish:
- Exact duplicate entries.
- Repeated legitimate purchases.
- Records with similar attributes but different transaction identifiers.

Any exclusion must have a documented reason.

### 3.5 Reconciliation Reporting

Actual record counts will be populated after reconciliation against the received files.

No estimated values will be used in the final reconciliation report.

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

## First-Slice Acceptance Criteria

The first implementation slice will be used to validate the proposed data architecture, processing methodology, reconciliation logic and public market integration.

### Acceptance Criteria

| ID | Acceptance Criteria | Expected Result |
|---|---|---|
| AC01 | Source file inventory | All 12 monthly files identified |
| AC02 | Source row counting | Actual source row counts recorded |
| AC03 | Row-level traceability | Every source row has a processing status |
| AC04 | Reconciliation | Source and processing counts reconcile |
| AC05 | Data validation | Validation results documented |
| AC06 | Business transformations | Approved calculations applied consistently |
| AC07 | Market data integration | One agreed market-data slice processed and coverage reported |
| AC08 | Error handling | Failed and incomplete records documented |
| AC09 | Auditability | Corrections and exclusions traceable to source records |
| AC10 | Client review | First-slice output submitted for review |

### Approval Gate

Development beyond the first agreed slice will remain on hold until the client reviews and approves the submitted design and first-slice scope.

Any changes to the approved business rules, data structure or processing methodology will be documented before implementation.
