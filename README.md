# Modern Data Warehouse Project (SQL Server)

An end-to-end data warehouse built in SQL Server using the **Medallion Architecture** (Bronze → Silver → Gold). The project consolidates sales data from two source systems (ERP and CRM) into a single, analytics-ready star schema for reporting and business intelligence.

---

## 📌 Project Objectives

- Consolidate data from multiple source systems into one trusted analytical model
- Apply a layered architecture that separates raw, cleaned, and business-ready data
- Clean and standardize data quality issues before reporting
- Deliver a star schema optimized for analytical queries and BI tools
- Document the architecture, data flow, and data model

---

## 🏗️ Architecture

The warehouse follows the **Medallion Architecture**, with each layer implemented as its own schema in the `DataWarehouse` database.

| Layer | Schema | Purpose | Load Pattern | Transformations |
|---|---|---|---|---|
| **Bronze** | `bronze` | Raw data, stored as-is from source systems | Full load (truncate & insert) | None |
| **Silver** | `silver` | Cleaned, standardized, conformed data | Full load (truncate & insert) | Cleansing, standardization, normalization, derived columns |
| **Gold** | `gold` | Business-ready data for reporting | Views (no load) | Integration, business logic, star schema modeling |

**Data flow:**

```
Sources (CSV)          Bronze               Silver                Gold
┌───────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
│ CRM       │ ──▶ │ Raw tables   │ ──▶ │ Clean tables │ ──▶ │ Dimensions       │ ──▶ BI / Reporting
│ ERP       │     │ (as-is)      │     │ (standardized)│    │ Fact tables      │     Ad-hoc SQL
└───────────┘     └──────────────┘     └──────────────┘     └──────────────────┘
```

Architecture and data flow diagrams are in the [`docs/`](docs/) folder.

---

## 🧰 Tech Stack

| Component | Tool |
|---|---|
| Database | SQL Server (Express / Developer) |
| Query & management | SQL Server Management Studio (SSMS) |
| Diagrams | draw.io |
| Version control | Git / GitHub |
| Project planning | Notion |

---

## 📂 Repository Structure

```
data-warehouse-project/
│
├── datasets/              # Source CSV files (CRM and ERP)
│   ├── source_crm/
│   └── source_erp/
│
├── docs/                  # Architecture diagrams, data flow, data model, data catalog
│
├── scripts/
│   ├── init_database.sql  # Creates the DataWarehouse database and schemas
│   ├── bronze/            # DDL and load procedures for the Bronze layer
│   ├── silver/            # DDL and transformation procedures for the Silver layer
│   └── gold/              # Views that define the star schema
│
├── tests/                 # Data quality checks
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- SQL Server (Express or Developer edition)
- SQL Server Management Studio (SSMS)

### Setup
1. Clone this repository.
2. Connect to your SQL Server instance in SSMS (e.g., `localhost`, Windows Authentication, *Trust server certificate* checked).
3. Run `scripts/init_database.sql` to create the `DataWarehouse` database and the `bronze`, `silver`, and `gold` schemas.
4. Run the Bronze scripts to create tables and load the source CSVs.
5. Run the Silver scripts to clean and transform the data.
6. Run the Gold scripts to create the star schema views.
7. Run the scripts in `tests/` to validate data quality.

> ⚠️ **Warning:** `init_database.sql` drops and recreates the `DataWarehouse` database if it already exists. All existing data in it will be permanently deleted.

---

## 🧹 Data Quality

Checks applied in the Silver layer and validated in `tests/` include:

- Duplicate and null primary keys
- Unwanted leading/trailing spaces
- Inconsistent codes and abbreviations (standardized to readable values)
- Invalid or out-of-range dates
- Business-rule consistency (e.g., sales = quantity × price)
- Referential integrity between fact and dimension tables

---

## 📊 Data Model (Gold Layer)

The Gold layer is modeled as a **star schema**:

- **Dimension tables** — descriptive context (e.g., customers, products)
- **Fact table** — measurable sales transactions, linked to dimensions via surrogate keys

See the data catalog in [`docs/`](docs/) for table and column definitions.

---

## 🔐 Security Model

Each Medallion layer is a separate schema, which allows access to be granted by layer:

| Layer | Intended access |
|---|---|
| Bronze | Data engineers only |
| Silver | Data engineers, data scientists |
| Gold | Analysts, BI tools, business users |

---

## 📚 Acknowledgments

Built as part of the Udemy course **"Building a Modern Data Warehouse – Data Engineering Bootcamp."**

---

## 👤 Author

**Shahid**
Technology executive — platform engineering, data, and AI-native development.
