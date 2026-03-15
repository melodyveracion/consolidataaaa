# Entity Relationship Diagram (ERD) — ConsoliData

This document lists all database tables, their attributes, relationships, and cardinality as used in the ConsoliData system. The structure is derived from Laravel migrations and Eloquent models.

---

## 1. Table List and Attributes

### 1.1 users
| Attribute | Type | Notes |
|----------|------|-------|
| id | bigint unsigned PK | Auto-increment |
| name | string | |
| email | string | Unique |
| email_verified_at | timestamp nullable | |
| password | string | Hashed |
| remember_token | string nullable | |
| role | string | Default: 'unit' (admin, unit, bac) |
| status | string | Default: 'active' (active, inactive) |
| must_change_password | boolean | Default: false |
| contact_number | string nullable | |
| department_unit_id | bigint unsigned nullable FK | → department_units.id |
| fund_source_id | bigint unsigned nullable FK | → fund_sources.id |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### 1.2 department_units
| Attribute | Type | Notes |
|----------|------|-------|
| id | bigint unsigned PK | Auto-increment |
| name | string | |
| budget | decimal nullable | |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### 1.3 fund_sources
| Attribute | Type | Notes |
|----------|------|-------|
| id | bigint unsigned PK | Auto-increment |
| name | string | |
| department_unit_id | bigint unsigned nullable FK | → department_units.id |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### 1.4 categories
| Attribute | Type | Notes |
|----------|------|-------|
| id | bigint unsigned PK | Auto-increment |
| name | string | |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### 1.5 preset_items
| Attribute | Type | Notes |
|----------|------|-------|
| id | bigint unsigned PK | Auto-increment |
| category_id | bigint unsigned nullable FK | → categories.id |
| part_label | string nullable | |
| item_name | string | |
| unit | string nullable | |
| price | decimal nullable | |
| deleted_at | timestamp nullable | Soft deletes |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### 1.6 ppmps
| Attribute | Type | Notes |
|----------|------|-------|
| id | bigint unsigned PK | Auto-increment |
| user_id | bigint unsigned FK | → users.id, CASCADE on delete |
| department_unit_id | bigint unsigned nullable | Denormalized / from user context |
| fund_source_id | bigint unsigned FK | → fund_sources.id, CASCADE on delete |
| fiscal_year | smallint unsigned nullable | |
| description | string nullable | |
| quantity | integer nullable | |
| estimated_cost | decimal(12,2) nullable | |
| quarter | enum nullable | Q1, Q2, Q3, Q4 |
| status | enum | Draft, Submitted, Approved, Disapproved; default Draft |
| submitted_at | timestamp nullable | |
| review_remarks | text nullable | |
| reviewed_by | bigint unsigned nullable | → users.id |
| reviewed_at | timestamp nullable | |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### 1.7 ppmp_items
| Attribute | Type | Notes |
|----------|------|-------|
| id | bigint unsigned PK | Auto-increment |
| ppmp_id | bigint unsigned FK | → ppmps.id, CASCADE on delete |
| category_id | bigint unsigned nullable FK | → categories.id |
| uacs_code | string nullable | |
| description | text | |
| item_name | string nullable | |
| specifications | text nullable | |
| quantity | integer | |
| unit | string nullable | |
| unit_cost | decimal(12,2) | |
| estimated_budget | decimal(15,2) | |
| mode_of_procurement | string nullable | |
| quantity_q1, quantity_q2, quantity_q3, quantity_q4 | integer | Default 0 |
| q1_total_cost, q2_total_cost, q3_total_cost, q4_total_cost | decimal(15,2) | Default 0 |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### 1.8 purchase_requests
| Attribute | Type | Notes |
|----------|------|-------|
| id | bigint unsigned PK | Auto-increment |
| user_id | bigint unsigned FK | → users.id, CASCADE on delete |
| department_unit_id | bigint unsigned nullable | |
| fund_source_id | bigint unsigned nullable | |
| ppmp_id | bigint unsigned nullable FK | → ppmps.id |
| purpose | text nullable | |
| status | string | Draft, Submitted, Approved, Disapproved, Confirmed, Completed; default varies |
| submitted_at | timestamp nullable | |
| confirmed_at | timestamp nullable | |
| review_remarks | text nullable | |
| reviewed_by | bigint unsigned nullable | → users.id |
| reviewed_at | timestamp nullable | |
| award_notice_path | string nullable | BAC award notice file path |
| failure_notice_path | string nullable | BAC failure notice file path |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### 1.9 purchase_request_items
| Attribute | Type | Notes |
|----------|------|-------|
| id | bigint unsigned PK | Auto-increment |
| purchase_request_id | bigint unsigned FK | → purchase_requests.id |
| ppmp_item_id | bigint unsigned nullable FK | → ppmp_items.id |
| category_id | bigint unsigned nullable | |
| item_name | string nullable | |
| specifications | text nullable | |
| unit | string nullable | |
| quantity | integer nullable | |
| unit_price | decimal nullable | |
| q1_total_cost … q4_total_cost | decimal nullable | |
| mode_of_procurement | string nullable | |
| estimated_budget | decimal nullable | |
| jan … dec | integer nullable | Monthly breakdown if used |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### 1.10 consolidated_items
| Attribute | Type | Notes |
|----------|------|-------|
| id | bigint unsigned PK | Auto-increment |
| category_id | bigint unsigned nullable | → categories.id |
| item_name | string | |
| specifications | text nullable | |
| unit | string nullable | |
| total_quantity | integer | Default 0 |
| unit_price | decimal(15,2) | Default 0 |
| estimated_budget | decimal(15,2) | Default 0 |
| status | string | Draft, Consolidated, Awarded, Delivered; default Draft |
| created_by | bigint unsigned nullable | → users.id |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### 1.11 consolidated_item_sources
| Attribute | Type | Notes |
|----------|------|-------|
| id | bigint unsigned PK | Auto-increment |
| consolidated_item_id | bigint unsigned | → consolidated_items.id |
| purchase_request_id | bigint unsigned nullable | → purchase_requests.id |
| purchase_request_item_id | bigint unsigned nullable | → purchase_request_items.id |
| source_quantity | integer | Default 0 |
| source_amount | decimal(15,2) | Default 0 |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### 1.12 biddings
| Attribute | Type | Notes |
|----------|------|-------|
| id | bigint unsigned PK | Auto-increment |
| consolidated_item_id | bigint unsigned nullable FK | → consolidated_items.id |
| supplier_name | string | |
| bid_amount | decimal(15,2) | Default 0 |
| status | string | Pending, Won, Lost; default Pending |
| remarks | text nullable | |
| bid_submitted_at | timestamp nullable | |
| awarded_at | timestamp nullable | |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### 1.13 deliveries
| Attribute | Type | Notes |
|----------|------|-------|
| id | bigint unsigned PK | Auto-increment |
| purchase_request_id | bigint unsigned nullable FK | → purchase_requests.id |
| consolidated_item_id | bigint unsigned nullable FK | → consolidated_items.id |
| supplier_name | string nullable | |
| delivery_date | date nullable | |
| received_by | string nullable | |
| quantity_delivered | integer | Default 0 |
| status | string | Default Pending |
| remarks | text nullable | |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### 1.14 inventories
| Attribute | Type | Notes |
|----------|------|-------|
| id | bigint unsigned PK | Auto-increment |
| category_id | bigint unsigned nullable FK | → categories.id |
| item_name | string | |
| unit | string nullable | |
| quantity_on_hand | integer | Default 0 |
| last_delivery_id | bigint unsigned nullable | → deliveries.id |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### 1.15 notifications
| Attribute | Type | Notes |
|----------|------|-------|
| id | bigint unsigned PK | Auto-increment |
| user_id | bigint unsigned FK | → users.id |
| type | string | Notification type/category |
| reference_id | bigint unsigned nullable | Related entity ID |
| status | string nullable | |
| title | string nullable | |
| message | text nullable | |
| is_read | boolean | Default false |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### 1.16 Laravel system tables (summary)
- **password_reset_tokens**: email (PK), token, created_at  
- **sessions**: id (PK), user_id (FK → users), ip_address, user_agent, payload, last_activity  
- **cache**: key (PK), value, expiration  
- **cache_locks**: key (PK), owner, expiration  
- **jobs**: id, queue, payload, attempts, reserved_at, available_at, created_at  
- **job_batches**: id (PK), name, total_jobs, pending_jobs, failed_jobs, failed_job_ids, options, cancelled_at, created_at, finished_at  
- **failed_jobs**: id, uuid, connection, queue, payload, exception, failed_at  

---

## 2. Relationships and Cardinality

### 2.1 Diagram (Mermaid ER)

```mermaid
erDiagram
    users ||--o{ ppmps : "creates"
    users ||--o{ purchase_requests : "creates"
    users ||--o{ notifications : "receives"
    department_units ||--o{ fund_sources : "has"
    department_units ||--o{ users : "assigned to"
    fund_sources ||--o{ users : "assigned to"
    fund_sources ||--o{ ppmps : "used in"
    categories ||--o{ ppmp_items : "categorizes"
    categories ||--o{ preset_items : "categorizes"
    categories ||--o{ consolidated_items : "categorizes"
    categories ||--o{ inventories : "categorizes"
    ppmps ||--o{ ppmp_items : "contains"
    ppmps ||--o{ purchase_requests : "source"
    ppmp_items ||--o{ purchase_request_items : "sources"
    purchase_requests ||--o{ purchase_request_items : "contains"
    purchase_requests ||--o{ consolidated_item_sources : "sources"
    purchase_request_items ||--o{ consolidated_item_sources : "sources"
    consolidated_items ||--o{ consolidated_item_sources : "has sources"
    consolidated_items ||--o{ biddings : "has bids"
    consolidated_items ||--o{ deliveries : "delivered"
    consolidated_items ||--o{ inventories : "updates"
    deliveries ||--o| inventories : "last_delivery"

    users { bigint id PK }
    department_units { bigint id PK }
    fund_sources { bigint id PK, bigint department_unit_id FK }
    categories { bigint id PK }
    preset_items { bigint id PK, bigint category_id FK }
    ppmps { bigint id PK, bigint user_id FK, bigint fund_source_id FK }
    ppmp_items { bigint id PK, bigint ppmp_id FK, bigint category_id FK }
    purchase_requests { bigint id PK, bigint user_id FK, bigint ppmp_id FK }
    purchase_request_items { bigint id PK, bigint purchase_request_id FK, bigint ppmp_item_id FK }
    consolidated_items { bigint id PK, bigint category_id FK }
    consolidated_item_sources { bigint id PK, bigint consolidated_item_id FK, bigint purchase_request_id FK, bigint purchase_request_item_id FK }
    biddings { bigint id PK, bigint consolidated_item_id FK }
    deliveries { bigint id PK, bigint consolidated_item_id FK, bigint purchase_request_id FK }
    inventories { bigint id PK, bigint category_id FK, bigint last_delivery_id FK }
    notifications { bigint id PK, bigint user_id FK }
```

---

### 2.2 Relationship List (Table-to-Table, Cardinality)

| From Table | To Table | Relationship | Cardinality | FK / Notes |
|------------|----------|--------------|-------------|------------|
| users | ppmps | User creates PPMPs | 1 : N | ppmps.user_id |
| users | purchase_requests | User creates PRs | 1 : N | purchase_requests.user_id |
| users | notifications | User receives notifications | 1 : N | notifications.user_id |
| users | department_units | User assigned to one unit | N : 1 | users.department_unit_id |
| users | fund_sources | User assigned to one fund source | N : 1 | users.fund_source_id |
| department_units | fund_sources | Unit has many fund sources | 1 : N | fund_sources.department_unit_id |
| fund_sources | ppmps | PPMP uses one fund source | 1 : N | ppmps.fund_source_id |
| categories | ppmp_items | Category groups PPMP items | 1 : N | ppmp_items.category_id |
| categories | preset_items | Category groups preset items | 1 : N | preset_items.category_id |
| categories | consolidated_items | Category for consolidated item | 1 : N | consolidated_items.category_id |
| categories | inventories | Category for inventory line | 1 : N | inventories.category_id |
| ppmps | ppmp_items | PPMP has many items | 1 : N | ppmp_items.ppmp_id |
| ppmps | purchase_requests | PPMP can have many PRs | 1 : N | purchase_requests.ppmp_id |
| ppmp_items | purchase_request_items | PR item traces to PPMP item | 1 : N | purchase_request_items.ppmp_item_id |
| purchase_requests | purchase_request_items | PR has many items | 1 : N | purchase_request_items.purchase_request_id |
| purchase_requests | consolidated_item_sources | PR contributes to consolidation | 1 : N | consolidated_item_sources.purchase_request_id |
| purchase_request_items | consolidated_item_sources | PR item contributes to consolidated item | 1 : N | consolidated_item_sources.purchase_request_item_id |
| consolidated_items | consolidated_item_sources | Consolidated item has many sources | 1 : N | consolidated_item_sources.consolidated_item_id |
| consolidated_items | biddings | Consolidated item has many bids | 1 : N | biddings.consolidated_item_id |
| consolidated_items | deliveries | Consolidated item has deliveries | 1 : N | deliveries.consolidated_item_id |
| consolidated_items | inventories | Delivery updates inventory (logical) | 1 : N | inventories updated by delivery |
| purchase_requests | deliveries | PR can have many deliveries | 1 : N | deliveries.purchase_request_id |
| deliveries | inventories | Inventory row may reference last delivery | N : 1 | inventories.last_delivery_id |
| users | ppmps (reviewed_by) | Admin reviews PPMP | N : 1 | ppmps.reviewed_by |
| users | purchase_requests (reviewed_by) | Admin reviews PR | N : 1 | purchase_requests.reviewed_by |
| users | consolidated_items (created_by) | BAC user creates consolidation | N : 1 | consolidated_items.created_by |

---

### 2.3 Cardinality Legend

- **1 : 1** — One-to-one (e.g. inventory last_delivery_id → one delivery).  
- **1 : N** — One-to-many (e.g. one user many ppmps).  
- **N : 1** — Many-to-one (e.g. many ppmp_items one ppmp).  
- **N : M** — Many-to-many is represented via **consolidated_item_sources** (consolidated_items ↔ purchase_requests / purchase_request_items).

---

## 3. Notes

- **department_units**, **fund_sources**, **categories**, **preset_items**, **purchase_requests**, **purchase_request_items**, and **notifications** are used by the application and by migrations (e.g. foreign keys). Their create migrations may live in another branch or have been applied separately; attributes above are taken from models and migration references.
- **consolidated_item_sources** is the link table between BAC consolidation (consolidated_items) and unit-level PR/PR items (purchase_requests, purchase_request_items), supporting many-to-many style relationships with quantity and amount.
- Status enums and defaults are as in the codebase; exact enum values may differ slightly per migration (e.g. PPMP status includes Draft; PR status includes Confirmed, Completed).
