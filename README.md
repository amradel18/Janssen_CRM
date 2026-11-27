# Janssen CRM — Analytics Dashboard

A multi-page **Streamlit** web application for Customer Relationship Management analytics, built on top of a MySQL database. The app provides comprehensive dashboards covering customer growth, call analytics, ticket management, action-item tracking, and user performance — all behind a secure login.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Tech Stack](#tech-stack)
3. [Project Structure](#project-structure)
4. [Database Schema](#database-schema)
5. [Data Relationships (ERD)](#data-relationships-erd)
6. [Module Architecture](#module-architecture)
7. [Pages & Features](#pages--features)
8. [KPIs Computed](#kpis-computed)
9. [Data Flow & File Linking](#data-flow--file-linking)
10. [Environment Setup](#environment-setup)
11. [Running the App](#running-the-app)
12. [Authentication](#authentication)
13. [Caching Strategy](#caching-strategy)
14. [License](#license)

---

## Project Overview

Janssen CRM is a business intelligence dashboard for a mattress/furniture company that tracks:
- Customer acquisition and geographic distribution
- Inbound/outbound call volume and categorisation
- Support ticket lifecycle (open → closed, resolution time)
- Product-level ticket items (maintenance, change-same, change-another)
- Agent/user performance benchmarking
- Automated flagging of problematic customer feedback via keyword analysis

The app is multi-company aware — all data is scoped by `company_id` so different brands (e.g., *Janssen*, *Englender*) share the same instance.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend / UI | Streamlit |
| Data Processing | Pandas, NumPy |
| Visualisations | Plotly Express |
| Database | MySQL (via SQLAlchemy + PyMySQL) |
| Authentication | Custom session-based (Streamlit session state) |
| Grid Component | streamlit-aggrid |
| Configuration | python-dotenv / Streamlit Secrets |
| Runtime | Python 3.12 |

---

## Project Structure

```
Janssen_CRM/
├── login.py                        # App entry point — login page
├── .env                            # DB credentials (not committed)
├── .env.example                    # Template for .env
├── requirements.txt                # Python dependencies
├── run.bat                         # Windows one-click launcher
├── run.ps1                         # PowerShell launcher script
├── janssencrm_database_schema.md   # DB schema reference
│
├── auth/                           # Authentication layer
│   ├── authentication.py           # check_authentication() guard
│   └── login.py                    # login_form(), logout_user()
│
├── process/                        # Data layer
│   ├── data_loader.py              # DB connection, load_all_data(), caching
│   ├── data_processor.py           # calculate_ticket_metrics(), join helpers
│   ├── session_manager.py          # ensure_data_loaded(), get_dataframes()
│   ├── table_query.py              # customers_with_geo(), enrich_customers()
│   └── error_handler.py            # Centralised error utilities
│
├── visualize/
│   └── chart_generator.py          # create_pie_chart(), create_multi_metric_row()
│
├── pages/                          # Streamlit multi-page routes
│   ├── 1_data_management.py        # Load / reload / cache management
│   ├── 3_Customer_Analysis.py      # Customer growth & geo distribution
│   ├── 4_Customer_Call_Analysis.py # Direct customer call analytics
│   ├── 5_Tickets_Analysis.py       # Ticket lifecycle analysis
│   ├── 6_Tickets_Calls_Analysis.py # Ticket-linked call analytics
│   ├── 7_Ticket_Items.py           # Product-level ticket items
│   ├── 8_Actions_items_Analysis.py # Action items (maintenance, change)
│   ├── 9_Descriptions_Analysis.py  # Problematic keyword detection
│   └── 10_Use_Performance_Analysis.py # User / agent performance
│
├── filter/                         # Reusable filter components
├── lode_data/                      # Utilities to upload data to Drive
├── .devcontainer/                  # VS Code Dev Container config
└── .streamlit/                     # Streamlit config / secrets (optional)
```

---

## Database Schema

The MySQL database (`janssencrm`) contains **18 tables** actively used by the app:

### Core Business Tables

#### `customers`
| Column | Type | Description |
|---|---|---|
| id | int PK | Customer ID |
| company_id | int FK | Linked company |
| name | varchar | Customer name |
| governorate_id | int FK | Geographic governorate |
| city_id | int FK | City within governorate |
| address | varchar | Physical address |
| notes | text | Free-text notes |
| created_by | int FK | User who created record |
| created_at | datetime | Creation timestamp |
| updated_at | datetime | Last update timestamp |

> **Note:** The column was originally named `governomate_id` in the schema doc; the live database uses `governorate_id`. The data layer auto-aliases both for compatibility.

#### `customercall`
| Column | Type | Description |
|---|---|---|
| id | int PK | Call ID |
| company_id | int FK | Linked company |
| customer_id | int FK | Linked customer |
| call_type | tinyint | 1 = Outbound, 2 = Inbound |
| category_id | int FK | Call category |
| description | text | Call notes / result |
| call_duration | varchar | Duration string (HH:MM) |
| created_by | int FK | Agent who made the call |
| created_at | datetime | Call timestamp |

#### `tickets`
| Column | Type | Description |
|---|---|---|
| id | int PK | Ticket ID |
| company_id | int FK | Linked company |
| customer_id | int FK | Linked customer |
| ticket_cat_id | int FK | Ticket category |
| status | tinyint | 0 = Closed, 1 = Open |
| priority | tinyint | Priority level |
| description | text | Problem description |
| created_by | int FK | Agent who opened ticket |
| created_at | datetime | Open timestamp |
| closed_at | datetime | Close timestamp (nullable) |
| closing_notes | text | Resolution notes |
| closed_by | int FK | Agent who closed |

#### `ticketcall`
| Column | Type | Description |
|---|---|---|
| id | int PK | Ticket call ID |
| ticket_id | int FK | Linked ticket |
| call_type | tinyint | Inbound / Outbound |
| call_cat_id | int FK | Call category |
| description | text | Call result / outcome |
| call_duration | varchar | Duration |
| created_by | int FK | Agent |
| created_at | datetime | Timestamp |

#### `ticket_items`
| Column | Type | Description |
|---|---|---|
| id | int PK | Item ID |
| ticket_id | int FK | Linked ticket |
| product_id | int FK | Linked product |
| product_size | varchar | Dimensions (e.g., 120×200×3) |
| quantity | int | Number of units |
| purchase_date | datetime | Date of purchase |
| purchase_location | varchar | Where purchased |
| request_reason_id | int FK | Root cause reason |
| request_reason_detail | text | Additional detail |
| inspected | tinyint | 0 = No visit, 1 = Visited |
| inspected_date | datetime | Inspection date |
| inspected_result | text | Result of inspection |
| client_approval | tinyint | 0 = Not approved, 1 = Approved |
| created_at | datetime | Creation timestamp |

#### `ticket_item_maintenance`
| Column | Type | Description |
|---|---|---|
| ticket_item_id | int FK | Linked ticket item |
| maintenance_steps | text | Steps performed |
| maintenance_cost | decimal | Cost of maintenance |
| client_approval | tinyint | Approval status |
| pulled | tinyint | Item pulled from customer |
| pull_date | datetime | Pull date |
| delivered | tinyint | Item returned |
| delivery_date | datetime | Delivery date |

#### `ticket_item_change_same`
Replacement with the **same product model**.

| Column | Type | Description |
|---|---|---|
| ticket_item_id | int FK | Linked ticket item |
| cost | decimal | Replacement cost |
| client_approval | tinyint | Approval status |
| pulled | tinyint | Old item collected |
| delivered | tinyint | New item delivered |

#### `ticket_item_change_another`
Replacement with a **different product model**.

| Column | Type | Description |
|---|---|---|
| ticket_item_id | int FK | Linked ticket item |
| product_id | int FK | New product |
| product_size | varchar | New product size |
| cost | decimal | Replacement cost |
| client_approval | tinyint | Approval status |
| refusal_reason | text | Reason if refused |
| pulled / delivered | tinyint | Logistics flags |

### Reference / Lookup Tables

| Table | Key Columns | Purpose |
|---|---|---|
| `companies` | id, name | Multi-company scoping |
| `users` | id, company_id, name, email | Agents / staff |
| `call_types` | id, name | Inbound / Outbound labels |
| `call_categories` | id, name, company_id | Call reason taxonomy |
| `ticket_categories` | id, name, company_id | Ticket type taxonomy |
| `request_reasons` | id, name, company_id | Root cause for ticket items |
| `product_info` | id, product_name, company_id | Product catalog |
| `governorates` | id, name | Egyptian governorates |
| `cities` | id, name, governorate_id | Cities within governorates |
| `customer_phones` | id, customer_id, phone | Multiple phones per customer |

---

## Data Relationships (ERD)

```
companies ──< customers ──< customercall
                │         ──< customer_phones
                │
                ├──< tickets ──< ticketcall
                │             ──< ticket_items ──< ticket_item_maintenance
                │                              ──< ticket_item_change_same
                │                              ──< ticket_item_change_another
                │
governorates ──< cities ──< customers
users ──< customers (created_by)
users ──< customercall (created_by)
users ──< tickets (created_by)
users ──< ticketcall (created_by)
call_categories ──< customercall (category_id)
call_categories ──< ticketcall (call_cat_id)
ticket_categories ──< tickets (ticket_cat_id)
ticket_categories ──< ticket_items (ticket_cat_id)
request_reasons ──< ticket_items (request_reason_id)
product_info ──< ticket_items (product_id)
```

---

## Module Architecture

### `process/data_loader.py`

The central data-access layer. All pages pull from here.

| Function | Description |
|---|---|
| `get_database_connection()` | Returns a SQLAlchemy engine using `.env` / Streamlit Secrets |
| `cached_table_query(table_name)` | Loads a full table with 10-min Streamlit cache |
| `load_data(table_name)` | Loads and date-converts a single table |
| `load_all_data(force_reload)` | Loads all 18 tables into session state dict |
| `process_dataframes(dataframes)` | Converts date columns, normalises `governorate_id` ↔ `governomate_id` |
| `get_company_mapping()` | Returns `{company_id: company_name}` dict |

### `process/session_manager.py`

| Function | Description |
|---|---|
| `ensure_data_loaded(force_reload)` | Triggers `load_all_data()` on first visit; skips if already loaded |
| `get_dataframes()` | Safe accessor — returns `{}` if not loaded |
| `reset_data()` | Clears session state to force fresh reload |

### `process/data_processor.py`

| Function | Description |
|---|---|
| `calculate_ticket_metrics(df)` | Returns dict: total/open/closed tickets + avg resolution time |
| `calculate_call_metrics(df)` | Returns call volume metrics |
| `join_ticket_and_call_data(...)` | Merges tickets with ticketcall + all dimension tables |

### `process/table_query.py`

| Function | Description |
|---|---|
| `customers_with_geo(customers_df, governorates_df, cities_df)` | Enriches customers with governorate and city names |
| `enrich_customers(customers_df, companies_df, users_df)` | Adds company and agent info |
| `filter_by_column(df, column, value)` | Generic column equality filter |
| `parse_dates(df, columns)` | Converts a list of columns to datetime |

### `auth/`

| File | Description |
|---|---|
| `auth/login.py` | `login_form()` renders credentials form; validates against `users` table |
| `auth/authentication.py` | `check_authentication()` redirects unauthenticated users to login page |

---

## Pages & Features

### Page 1 — Data Management (`1_data_management.py`)
**Purpose:** Control panel for loading and refreshing data.

- **Load Data** button — triggers `load_all_data()` and stores all 18 tables in `st.session_state`
- **Reload Data** — force-reloads without navigating away
- **Clear Cache & Reload** — clears Streamlit's `@st.cache_data` and session state, then reloads
- **Loaded Tables Info** — shows a table with each loaded table name, record count, load time, and user
- **Data Management Tips** — expandable best-practices guide

---

### Page 3 — Customer Analysis (`3_Customer_Analysis.py`)
**Purpose:** Customer growth trends and geographic distribution.

**Data Sources:** `customers`, `governorates`, `cities`, `companies`

**Sidebar Filters:**
- Date range (from / to `created_at`)
- Governorate (single select)
- Company (multi-select)

**Charts:**
| Chart | Type | Description |
|---|---|---|
| Weekly New Customers | Line | New customers registered per week |
| Monthly New Customers | Bar | New customers registered per month |
| Customer Distribution by Governorate & City | Treemap | Hierarchical geographic breakdown |
| % of Customers by Governorate | Horizontal Bar | Percentage share per governorate |

---

### Page 4 — Customer Call Analysis (`4_Customer_Call_Analysis.py`)
**Purpose:** Analytics on direct customer service calls.

**Data Sources:** `customercall`, `customers`, `users`, `call_types`, `call_categories`, `governorates`, `companies`

**Sidebar Filters:** Date range, Company, User (agent)

**Merge Logic:**
1. `customercall` ← `customers` (name, company, governorate)
2. `customercall` ← `users` (agent name)
3. `customercall` ← `call_types` (inbound/outbound label)
4. `customercall` ← `call_categories` (reason label)

**Charts:**
| Chart | Type | Description |
|---|---|---|
| Call Type Distribution | Pie | Inbound vs Outbound share |
| Call Category Distribution | Bar | Volume by call reason |
| Peak Call Hours | Bar | Calls by hour of day |
| Busiest Days | Bar | Calls by day of week |
| Weekly Call Volume | Line | Call trend over time |
| Call Reasons by Governorate | Treemap | Category × governorate breakdown |
| Monthly Call Statistics | Table | Total calls, avg daily, peak day per month |

---

### Page 5 — Tickets Analysis (`5_Tickets_Analysis.py`)
**Purpose:** Full ticket lifecycle analysis.

**Data Sources:** `tickets`, `ticketcall`, `customers`, `users`, `ticket_categories`, `call_types`, `call_categories`, `governorates`, `companies`

**Sidebar Filters:** Date range (ticket creation), Company

**Additional Filters (inline):** Ticket Status, Ticket Category

**Merge Logic:**
1. `ticketcall` ← `tickets` (customer_id, company_id, description)
2. ← `customers` (name, governorate_id)
3. ← `governorates` (governorate_name)
4. ← `users` (user_name)
5. ← `call_types` (call_type_name)
6. ← `call_categories` (call_category_name)
7. `tickets` ← `customers`, `users`, `ticket_categories`

**Charts:**
| Chart | Type | Description |
|---|---|---|
| Ticket Status Distribution | Pie | Open vs Closed |
| Ticket Category Distribution | Pie | Breakdown by type |
| Tickets Created Over Time | Line | Daily ticket volume trend |
| Top 10 Customers by Ticket Count | Bar + Table | Most frequent complainants |
| Per-customer Ticket Details | Expander | Tickets + linked calls per customer |
| Sample Tickets | Table | Last 10 tickets (ID, customer, status, category) |

---

### Page 6 — Ticket Calls Analysis (`6_Tickets_Calls_Analysis.py`)
**Purpose:** Analytics on calls made in the context of support tickets.

**Data Sources:** Same as Page 5

**Sidebar Filters:** Date range (call creation), Company

**Additional Filters (inline):** Call Category

**Charts:**
| Chart | Type | Description |
|---|---|---|
| Total Calls | Metric | Count of ticket-linked calls |
| Unique Tickets with Calls | Metric | Distinct ticket count |
| Avg Calls per Ticket | Metric | Calls ÷ unique tickets |
| Call Type Distribution | Donut | Inbound vs Outbound |
| Call Category Distribution | Pie | Breakdown by reason |
| Calls Over Time | Line | Daily call volume |
| Call Tree: Year → Month → Reason | Treemap | Hierarchical time + reason view |
| Top 10 Users by Call Count | Bar | Most active agents |
| Calls by Day of Week | Bar | Busiest weekdays |
| Top 10 Customers by Call Count | Bar + Table | Most-called customers |
| Sample Calls (Top 10) | Table | Call ID, customer, type, category, result |

---

### Page 7 — Ticket Items Analysis (`7_Ticket_Items.py`)
**Purpose:** Product-level analysis of items linked to service tickets.

**Data Sources:** `ticket_items`, `tickets`, `product_info`, `request_reasons`, `ticket_categories`, `users`, `customers`, `companies`, `ticketcall`

**Sidebar Filters:** Date range, Product, Request Reason, Ticket Category, Inspected (Yes/No), Company

**Charts:**
| Chart | Type | Description |
|---|---|---|
| Product Distribution | Pie | Ticket items by product |
| Ticket Category Distribution | Bar | Items by ticket type |
| Request Reason Distribution | Pie | Root cause breakdown |
| Items by Size | Bar | Normalised product dimensions |
| Purchase Year × Request Reason | Treemap | Purchase cohort analysis |
| Production Manager Decisions | Pie | Manager decision outcomes |
| Client Approval Status | Pie | Approved vs rejected |

**Tables:**
- Filtered Ticket Items (top 10 preview + CSV download)
- Visit Analysis — inspected items with time-to-inspection
- Top 10 Customers by Item Count (with ticket + call drilldown expandables)

---

### Page 8 — Action Items Analysis (`8_Actions_items_Analysis.py`)
**Purpose:** Deep-dive into the three resolution action types per ticket item.

**Data Sources:** `ticket_item_change_another`, `ticket_item_maintenance`, `ticket_item_change_same`, `ticket_items`, `tickets`, `customers`, `product_info`, `request_reasons`, `companies`

**Global Filter:** Company (top-of-page selectbox)
**Sidebar Filters:** Date range (Start / End)

**Tab Structure (3 tabs):**

#### Tab 1 — Change Another
#### Tab 2 — Maintenance
#### Tab 3 — Change Same

Each tab shows:
| Element | Description |
|---|---|
| KPI Row | Number of rows, Unique products, Unique customers, Total costs, Avg cost/customer, Customers with 0 cost, Avg days (creation → delivery) |
| Client Approval Donut | Approved vs Not Approved |
| Cost Distribution Donut | Paid (> 0) vs Cost = 0 |
| Quantity Treemap | Request Reason → Product → Quantity |
| Top 10 Customers by Paid Cost | Table with customer, product, quantity, cost |
| Data Preview (5 rows) + CSV Download | |

---

### Page 9 — Descriptions Analysis (`9_Descriptions_Analysis.py`)
**Purpose:** Scan call descriptions for problematic/complaint keywords.

**Data Sources:** `ticketcall`, `customercall`, `customers`, `customer_phones`

**Sidebar Filters:** Date range, Company (multi-select)

**Keyword Engine:**
- 100+ keywords covering Arabic dialects + English:
  - Consumer protection references (`حماية المستهلك`)
  - Quality complaints (`بايظ`, `تعبان`, `broken`, `bad quality`)
  - Anger/escalation terms (`شكوى`, `تصعيد`, `scam`, `fraud`)
  - Delivery problems (`تأخير`, `delayed`, `ماوصلتش`)
  - Comfort/hygiene issues (`وجع ضهر`, `بق الفراش`, `bed bugs`)

**Output Table:** Customer name, phone numbers, description text, timestamp, matched keywords

---

### Page 10 — User Performance Analysis (`10_Use_Performance_Analysis.py`)
**Purpose:** Agent-level productivity benchmarking.

**Data Sources:** `users`, `tickets`, `customercall`, `ticketcall`, `customers`

**Sidebar Filters:** Company, User (agent), Date range

**KPI Summary Row:**
| Metric | Description |
|---|---|
| Total Customer Calls | Count of `customercall` records |
| Total Ticket Calls | Count of `ticketcall` records |
| Total Customers Created | Count of `customers` registered in period |
| Total Tickets Created | Count of `tickets` opened in period |

**Charts (per agent):**
| Chart | Description |
|---|---|
| Customer Calls — Inbound vs Outbound (Donut) | Direction split for direct calls |
| Customer Calls by Hour (Bar) | Peak hours for direct calls |
| Ticket Calls — Inbound vs Outbound (Donut) | Direction split for ticket calls |
| Ticket Calls by Hour (Bar) | Peak hours for ticket calls |
| Customer Calls per User (Bar + Donut) | Agent call volume comparison |
| Ticket Calls per User (Bar + Donut) | Agent ticket call volume comparison |
| Customers Created per User (Bar + Donut) | Agent customer acquisition |
| Tickets Created per User (Bar + Donut) | Agent ticket creation load |

---

## KPIs Computed

| KPI | Page | Formula |
|---|---|---|
| **Total Customers** | 3 | `len(filtered_customers)` |
| **Avg Customers / Month** | 3 | `mean(monthly_counts)` |
| **Number of Cities** | 3 | `nunique(city_name)` |
| **Total Calls** | 4 | `len(filtered_calls)` |
| **Inbound Calls** | 4 | `count(call_type == 'وارد')` |
| **Outbound Calls** | 4 | `count(call_type == 'صادر')` |
| **Avg Call Duration (sec)** | 4 | `mean(call_duration)` |
| **Avg Calls per Customer** | 4 | `total_calls / nunique(customer_id)` |
| **Avg Monthly Max Calls** | 4 | `mean(calls grouped by month)` |
| **Peak Day per Month** | 4 | `argmax(daily_calls per month)` |
| **Total Tickets** | 5 | `nunique(id_ticket)` |
| **Open Tickets** | 5 | `count(status == 1)` |
| **Closed Tickets** | 5 | `count(status == 0)` |
| **Avg Resolution Time (days)** | 5 | `mean(closed_at - created_at)` |
| **Unique Tickets with Calls** | 6 | `nunique(ticket_id)` |
| **Avg Calls per Ticket** | 6 | `total_calls / unique_tickets` |
| **Total Ticket Items** | 7 | `len(filtered_df)` |
| **Avg Items per Ticket** | 7 | `total_items / unique_tickets` |
| **Total Costs** | 8 | `sum(cost / maintenance_cost)` |
| **Avg Cost per Customer** | 8 | `total_cost / unique_customers` |
| **Customers with 0 Cost** | 8 | `count(cost == 0)` |
| **Avg Days (Creation→Delivery)** | 8 | `mean(inspection_date - created_at)` |
| **Problematic Descriptions** | 9 | `count(keyword match > 0)` |

---

## Data Flow & File Linking

```
MySQL Database
      │
      ▼
process/data_loader.py
  ├─ get_database_connection()     ← reads .env / Streamlit Secrets
  ├─ cached_table_query()          ← @st.cache_data TTL=10 min
  ├─ load_all_data()               ← loads all 18 tables
  └─ process_dataframes()          ← date conversion + column aliasing
      │
      ▼
process/session_manager.py
  ├─ ensure_data_loaded()          ← called at top of every page
  └─ get_dataframes()              ← returns dict from session_state
      │
      ▼
pages/*.py  (each page independently)
  ├─ calls get_dataframes()
  ├─ applies page-specific merge logic (LEFT JOINs via pandas merge)
  ├─ applies sidebar / inline filters
  ├─ computes KPIs
  └─ renders charts via Plotly Express
      │
process/data_processor.py          ← shared metric helpers
process/table_query.py             ← shared geo-enrichment helpers
visualize/chart_generator.py       ← shared chart builders
```

**Inter-table joins performed at runtime (per page):**

| Page | Primary table | Joined tables |
|---|---|---|
| 3 | customers | governorates, cities, companies |
| 4 | customercall | customers, users, call_types, call_categories, governorates |
| 5 | ticketcall + tickets | customers, users, ticket_categories, call_types, call_categories, governorates |
| 6 | ticketcall | tickets, customers, users, call_types, call_categories, governorates |
| 7 | ticket_items | tickets, product_info, request_reasons, ticket_categories, users, customers, companies, ticketcall |
| 8 | ticket_item_* (3 tables) | ticket_items, tickets, customers, product_info, request_reasons, companies |
| 9 | ticketcall + customercall | customers, customer_phones |
| 10 | customercall + ticketcall + tickets + customers | users |

---

## Environment Setup

1. **Clone the repo:**
   ```bash
   git clone git@github.com:amradel18/Janssen_CRM.git
   cd Janssen_CRM
   ```

2. **Create a virtual environment:**
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # Linux / macOS
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**

   Copy `.env.example` to `.env` and fill in your database credentials:
   ```env
   DB_HOST=localhost
   DB_PORT=3306
   DB_USER=root
   DB_PASSWORD=your_password
   DB_DATABASE=janssencrm
   DB_AUTOCOMMIT=true
   ```

   Alternatively, use **Streamlit Secrets** (`.streamlit/secrets.toml`):
   ```toml
   [db]
   host = "localhost"
   port = 3306
   user = "root"
   password = "your_password"
   database = "janssencrm"
   autocommit = true
   ```

---

## Running the App

**Option A — PowerShell / Batch launcher (Windows):**
```bat
run.bat
```

**Option B — Manual:**
```bash
streamlit run login.py
```

The app starts at `http://localhost:8501`. Log in with credentials stored in the `users` table of the database.

---

## Authentication

- Entry point is `login.py` which calls `auth/login.py:login_form()`
- On successful login, `username` and `authenticated` are set in `st.session_state`
- Every page calls `auth/authentication.py:check_authentication()` at the top — unauthenticated users are redirected to `login.py`
- Logout clears session state via `logout_user()`

---

## Caching Strategy

| Layer | Mechanism | TTL |
|---|---|---|
| DB table reads | `@st.cache_data` on `cached_table_query()` | 10 minutes |
| Merged analysis data | `@st.cache_data` on page-level merge functions | Session lifetime |
| Session storage | `st.session_state['loaded_tables']` | Until reload / clear |
| Manual refresh | "Clear Cache and Reload Data" button | Immediate |

---

## License

MIT License
