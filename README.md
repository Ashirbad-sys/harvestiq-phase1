# 🌾 HarvestIQ – Kapas Procurement Analytics

### Transforming Cotton Procurement Data into Actionable Business Insights

HarvestIQ is a data analytics initiative focused on improving cotton procurement visibility through structured data processing, market price benchmarking, moisture analysis, and business intelligence.

The project aims to help a cotton ginning and pressing business understand its procurement performance by transforming historical purchase records and public agricultural market data into reliable analytical datasets and actionable insights.

**Project:** HarvestIQ  
**Release:** 1.0  
**Domain:** Data Analytics & Data Engineering  
**Focus:** Kapas Procurement Analytics  
**Status:** Technical Design & Documentation

---

## 📌 Project Overview

Cotton procurement involves multiple operational factors, including purchase prices, quantities, moisture deductions, market rates, and payment cycles.

When these records are maintained in inconsistent formats and units, understanding actual procurement costs and evaluating purchasing performance becomes difficult.

HarvestIQ aims to address these challenges by establishing a structured and reproducible analytics workflow that consolidates historical procurement records, validates business data, integrates public market information, and generates meaningful procurement insights.

### 🎯 Project Objectives

- Consolidate twelve months of historical kapas purchase records.
- Standardize purchase quantities, rates, dates, grades, and moisture readings.
- Compare factory procurement prices against daily APMC market benchmarks.
- Analyze moisture-related weight deductions.
- Identify whether purchases were made above or below market benchmarks.
- Analyze procurement volumes across different periods and locations.
- Evaluate payment delays where reliable payment-date information is available.
- Develop an interactive dashboard for business decision-making.
- Establish automated data quality and reconciliation checks.

---

## 🏭 Business Context

The project is designed around the procurement operations of a cotton ginning and pressing business.

The existing procurement process involves purchasing raw cotton (kapas) from farmers and brokers, recording transaction details, applying moisture-related deductions, and maintaining monthly purchase ledgers.

The key business challenges include:

| Business Challenge | Analytics Objective |
|---|---|
| Inconsistent purchase records | Data standardization and validation |
| Different quantity and rate units | Common measurement standards |
| Disputed moisture deductions | Moisture deduction analysis |
| Uncertainty about market competitiveness | APMC price benchmarking |
| Limited procurement visibility | Weekly and grade-wise analytics |
| Payment delays | Payment cycle analysis |

---

## 📊 Project Scope – Release 1.0

### 1. Data Ingestion
- Load twelve monthly purchase ledger exports.
- Integrate public agricultural market data.
- Preserve original source files.
- Maintain traceability between source and processed records.

### 2. Data Cleaning & Standardization
- Standardize transaction dates and transaction types.
- Normalize cotton varieties and grades.
- Convert quantities into quintals.
- Standardize purchase rates.
- Normalize moisture readings and deductions.
- Identify duplicates and test records.

### 3. Market Price Benchmarking
- Integrate daily cotton market prices from Agmarknet.
- Analyze Rajkot and Gondal APMC market data.
- Compare procurement rates against applicable market benchmarks.
- Calculate price differences in rupees per quintal and total amounts.

### 4. Moisture Analytics
- Analyze moisture readings for individual purchases.
- Calculate expected deductions using the agreed moisture standard.
- Identify transactions with inconsistent deductions.
- Analyze weekly moisture trends.

### 5. Procurement Analytics
- Calculate total purchase quantities.
- Analyze average purchase rates.
- Examine daily and weekly procurement volumes.
- Analyze purchases by grade and village.
- Evaluate farmer and broker procurement patterns using anonymized codes.

### 6. Payment Analytics
- Calculate the number of days between purchase and payment.
- Identify longer payment cycles.
- Evaluate payment delays subject to source data availability.

### 7. Business Intelligence
- Develop an interactive Streamlit dashboard.
- Present procurement performance and market comparisons.
- Visualize moisture deductions and payment delays.
- Prepare a findings report and data quality note.

---

## 🏗️ Proposed Technical Architecture

The solution follows a modular data processing architecture.

```text
          SOURCE DATA
               |
       +-------+--------+
       |                |
  Client Ledger     Agmarknet
  (12 Monthly       Market Data
   Files)           (Daily Prices)
       |                |
       +-------+--------+
               |
        DATA INGESTION
            Python
               |
        DATA PROCESSING
       Pandas / Polars
               |
        DATA VALIDATION
       Pandera / GE
               |
        DATA STORAGE
          Parquet
               |
        QUERY ENGINE
           DuckDB
               |
       ANALYTICAL LAYER
       Business Measures
               |
       VISUALIZATION
          Streamlit
               |
       BUSINESS INSIGHTS
```

*Architecture represents the proposed Release 1.0 technical design.*

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.11+ | Core programming and data processing |
| Pandas | Data manipulation and transformation |
| Polars | Efficient data processing |
| DuckDB | Analytical SQL queries |
| Parquet | Structured analytical data storage |
| Pandera | Data validation |
| Great Expectations | Alternative data quality framework |
| Streamlit | Interactive dashboard |
| Docker | Reproducible execution environment |
| Git & GitHub | Version control and collaboration |
| GitHub Actions | Automated testing and CI/CD |

The specific data processing and validation libraries are subject to the project's technical decisions.

---

## 📈 Key Business Metrics

The analytics layer is designed around the following business measures.

| Category | Metrics |
|---|---|
| Procurement | Total purchase quantity, average purchase rate |
| Market Benchmarking | Price difference per quintal, total amount above/below market |
| Moisture | Average moisture, expected deduction, actual deduction variance |
| Volume Analysis | Daily and weekly purchase volume |
| Grade Analysis | Grade-wise purchase rates and quantities |
| Payment Analysis | Days between purchase and payment |
| Market Data | Daily modal prices and market arrivals |

### Important Business Rules

The following rules are defined in the Business Requirements Document:

| Rule | Standard |
|---|---|
| 1 Man | 20 kg |
| 1 Quintal | 100 kg |
| Man to Quintal | 0.2 Quintal |
| Purchase Rate | Below ₹3,000 = per Man; otherwise per Quintal |
| Standard Moisture | 8% |
| Moisture Deduction | 1% of weight for each full percentage point above 8% |

### Grade-wise Market Benchmarking

| Cotton Grade | Market Price Benchmark |
|---|---|
| Fine | Rajkot APMC Maximum Price |
| Medium | Rajkot APMC Modal Price |
| Kala | Rajkot APMC Minimum Price |

The final market comparison methodology must account for the clarification required between BRD requirement R13 and Business Rule 4.

---

## 🌐 Public Market Data

Public agricultural market data is sourced from Agmarknet, the Government of India's agricultural market information network.

The project uses daily cotton market prices and arrivals for Rajkot and Gondal APMCs.

### Reference Sources

- **Agmarknet:** Government agricultural market price and arrivals portal.
- **CEDA Agri Market Data:** Cleaned Agmarknet data provided by Ashoka University.
- **Open Government Data:** Variety-wise Daily Market Prices dataset.

### Data Collection Requirements

- Preserve downloaded source files without manual modifications.
- Record the source and download date.
- Maintain market-name mappings.
- Validate price ranges and units.
- Identify missing trading days.
- Document source differences and data quality issues.

Public market prices are expressed in rupees per quintal and must be standardized before comparison with procurement records.

---

## 🔍 Data Quality & Validation

Data reliability is a core requirement of HarvestIQ.

The proposed validation framework includes:

- Required column and data type validation.
- Date and transaction type validation.
- Quantity and rate consistency checks.
- Moisture and deduction validation.
- Duplicate and test-record identification.
- Monthly source-to-output reconciliation.
- Market price and arrivals validation.
- Missing market-day identification.
- Privacy and anonymization checks.

Every source record must be accounted for as:

1. Loaded without correction.
2. Loaded with a documented correction.
3. Set aside with a documented reason.

No source records should be silently discarded.

---

## 🔐 Data Privacy & Security

The project follows defined data privacy requirements:

- Farmer names and mobile numbers must not appear in processed outputs.
- Anonymized farmer codes are used for analytical identification.
- Raw client files must remain outside version control.
- Personal information must not appear in dashboards, reports, logs, or screenshots.
- Data corrections must be implemented through documented code rules.

---

## 🚀 Release Roadmap

| Release | Focus | Scope |
|---|---|---|
| Release 1.0 | Historical Procurement Analytics | Data processing, validation, market benchmarking, business measures and dashboard |
| Release 2.0 | Predictive Analytics | Cotton price and market arrival forecasting |

Forecasting is intentionally excluded from the current Release 1.0 scope.

---

## 📁 Repository Structure

```text
HarvestIQ-Kapas-Procurement-Analytics/
│
├── design.md
├── README.md
├── requirements.txt
└── .gitignore
```

### Documentation

| File | Description |
|---|---|
| `design.md` | Technical design, data flow, architecture, business measures, and validation strategy |
| `requirements.txt` | Python data processing and analytics dependencies |
| `.gitignore` | Files and directories excluded from version control |

---

## ⚙️ Environment Setup

The repository currently focuses on technical design and documentation.

To prepare the Python environment for the proposed analytics stack:

### Prerequisites

- Python 3.11 or later
- Git
- pip

### 1. Clone the Repository

```bash
git clone https://github.com/namdevgaikwad/HarvestIQ-Kapas-Procurement-Analytics.git
cd HarvestIQ-Kapas-Procurement-Analytics
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Environment

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

**Note:** These steps prepare the development environment. The repository does not yet provide a complete executable analytics pipeline or dashboard.

---

## 📚 Project Documentation

The technical design document provides detailed information about:

- Project background and objectives.
- Data ingestion and processing workflow.
- Proposed data architecture.
- Analytical tables and business measures.
- Data quality and validation checks.
- Technology selection.
- Open business questions.
- Client review and approval requirements.

Refer to **[design.md](design.md)** for the complete technical documentation.

---

## 🤝 Development & Collaboration

The project follows a collaborative development approach.

- Git and GitHub for version control.
- Individual contributions through reviewed pull requests.
- Automated tests for validation rules and business measures.
- Repository-based technical decision logging.
- Documented changes and reproducible processing workflows.

---

## 📌 Current Project Status

**Project:** HarvestIQ  
**Release:** 1.0  
**Current Stage:** Technical Design & Documentation  
**Design Approval:** Pending client review  
**Implementation:** Planned according to the approved technical design

The project will progress through data ingestion, validation, analytical development, dashboard implementation, testing, and client acceptance.

---

## 👨‍💻 Contributors

Developed collaboratively as part of the HarvestIQ internship project at LogicVeda Technologies.

---

⭐ If you find this project interesting, consider giving the repository a star!
