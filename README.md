# Private Equity & Venture Capital Data Management Simulation

A structured, auditable database of 20 leading Private Equity and Venture Capital firms and their 30+ funds — built entirely from public sources to simulate real-world data management workflows used by providers like Preqin, PitchBook, and Burgiss.

## Project Overview

This solo project demonstrates core skills required in alternative assets data management analyst roles:

- Structured data acquisition from public sources
- Financial data standardization and normalization
- Source verification and full audit logging
- Data quality validation and integrity checks
- Controlled taxonomy / vocabulary implementation
- Clear process documentation

**Focus areas** — NOT prediction, NOT machine learning — pure data governance, traceability, and reliability.

## Objectives

- Design a clean relational data model (Firms ↔ Funds)
- Collect accurate fund-level data from official public sources
- Standardize financial metrics (fund sizes normalized to USD millions)
- Implement source tracking, verification, and access-date logging
- Create and apply data validation rules
- Document assumptions, workflow, and limitations

## Data Model

### Firms Table
Core entity table containing firm-level metadata.

| Column              | Description                              | Notes                          |
|---------------------|------------------------------------------|--------------------------------|
| firm_id             | Unique identifier (Primary Key)          | e.g., F001                     |
| firm_name           | Standardized firm name                   | e.g., Blackstone               |
| headquarters_country| Country of headquarters                  | ISO-style country names        |
| founded_year        | Year firm was founded                    | Integer                        |
| firm_type           | PE / VC / Growth Equity / etc.           | Controlled list                |
| website             | Official website URL                     | Full URL                       |
| source_primary      | Main source URL(s)                       | e.g., firm site + ranking      |
| access_date         | Date data was accessed                   | YYYY-MM-DD                     |

### Funds Table
Fund-level details linked to Firms via foreign key.

| Column                | Description                                    | Notes                              |
|-----------------------|------------------------------------------------|------------------------------------|
| fund_id               | Unique identifier (Primary Key)                | e.g., 1, 2, ...                    |
| firm_id               | Foreign key to Firms table                     | Must match firm_id                 |
| fund_name             | Official fund name                             | e.g., Blackstone Capital Partners IX |
| vintage_year          | Fund vintage / commitment year                 | Integer, ≥1980 and ≤ current year  |
| fund_size_usd_mn      | Standardized fund size (million USD)           | Positive numeric                   |
| strategy              | Primary investment strategy                    | Controlled vocabulary (see below)  |
| primary_region        | Main geographic focus                          | Controlled vocabulary (see below)  |
| fund_status           | Current lifecycle stage                        | Raising / Closed / Fully Invested / etc. |
| original_reported_size| Original reported size (with currency)         | For traceability                   |
| source_primary        | Primary data source                            | URL or reference                   |
| source_secondary      | Verification / cross-check source              | When available                     |
| access_date           | Date this record was last verified             | YYYY-MM-DD                         |

## Data Standardization Rules

- **Fund sizes**: All converted to USD millions using approximate historical average exchange rates for the close/vintage year (source: xe.com historical data).
- **Strategy** controlled vocabulary:
  - Buyout
  - Growth Equity
  - Venture Capital
  - Infrastructure
  - Secondaries
  - Real Assets
  - Multi-Strategy
- **Primary Region** controlled vocabulary:
  - North America
  - Europe
  - Asia-Pacific
  - Global
  - Middle East
  - Latin America

## Data Validation Framework

Implemented checks (visible in Excel "Data Validation" sheet):

- Duplicate fund name detection
- Vintage year logical range (≥1980 and ≤ current year)
- Fund size must be numeric and positive
- Foreign key consistency (firm_id exists in Firms)
- Mandatory fields not blank
- Controlled vocabulary enforcement for strategy & region

## Process Workflow

1. Identify firm via official website
2. Extract fund-level data (vintage, size, strategy, region)
3. Verify using at least one secondary source when possible (press release, regulatory filing, reputable ranking)
4. Standardize financial attributes (currency, naming)
5. Enter structured data into relational tables
6. Log source references and access dates
7. Execute validation checks
8. Update documentation and change log as needed

## Key Learnings

- Controlled vocabularies dramatically improve consistency and queryability in financial datasets
- Full audit trails (sources + dates) are essential for traceability and trust
- Relational design eliminates redundancy and supports scalability
- Proactive validation frameworks catch errors early and reduce rework
- Governance mindset is critical — even in small-scale public-data projects

## How to Explore This Project

1. Download the Excel file: `Private_Equity_VC_Database_Builder.xlsx`
2. Review the sheets in this order:
   - **Firms** — firm metadata
   - **Funds** — fund details
   - **Data Validation** — quality checks
   - **Data Dictionary** — column definitions
   - **Process Documentation** — workflow steps

Built March 2026 | Public data only | Solo fresher project

Feedback, suggestions, or questions are very welcome!
