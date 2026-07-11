<div align="center">

#  Tea Pot Database Management System
### A Relational Database Built the Right Way — From Problem Analysis to Stored Procedures

*Full database lifecycle for a tea shop: ER modeling → normalization → schema → SQL → queries → procedures.*

[![Type](https://img.shields.io/badge/type-relational%20database-blue)]()
[![Engine](https://img.shields.io/badge/engine-MySQL-orange)]()
[![Design](https://img.shields.io/badge/design-ER%20Modeling%20%2B%20Normalization-lightgrey)]()

</div>

---

##  Overview

Most database class projects skip straight to `CREATE TABLE` statements. This one doesn't. **Tea Pot** is a relational database designed for the daily operations of a tea shop — products, inventory, suppliers, employees, customer orders, transactions, and payments — built by walking the **full database development lifecycle**: problem analysis, conceptual design, logical design, normalization, SQL implementation, and query development, in that order.

The goal isn't just "a database that works" — it's a database that's structurally sound: normalized to cut redundancy, modeled through a proper ER diagram before a single table was created, and backed by real SQL (joins, updates, stored procedures) rather than a handful of flat inserts.

---

##  Project Objectives

- Design an efficient relational database for a tea shop's daily operations
- Reduce data redundancy through proper normalization
- Manage products, inventory, suppliers, employees, and customer orders in one coherent schema
- Support sales transactions and payment records
- Implement SQL queries and stored procedures for real data management, not just static lookups

---

##  Development Lifecycle

```
Problem Analysis
      │
      ▼
Information Identification
      │
      ▼
Entity Relationship (ER) Diagram
      │
      ▼
Database Normalization
      │
      ▼
Relational Schema Design
      │
      ▼
SQL Table Creation
      │
      ▼
Insert Statements
      │
      ▼
Queries · Joins · Updates · Stored Procedures
```

Each stage builds on the one before it — the ER diagram isn't decoration, it's what the relational schema is *derived from*, and the schema is what the SQL implementation is derived from. Nothing here is designed backward from the queries.

---

##  Database Entities

| Entity | Role |
|---|---|
| **Customer** | Buyer placing orders |
| **Employee** | Staff handling operations and transactions |
| **Product** | Tea shop items for sale |
| **Supplier** | Source of inventory stock |
| **Warehouse** | Physical storage location |
| **Inventory** | Stock levels tied to products and warehouses |
| **Orders** | Customer purchase requests |
| **Transactions** | Records of completed sales activity |
| **Payments** | Payment records tied to transactions |
| **Product Sales** | Sales-level detail per product |

---

##  Features

-  Structured problem analysis and information identification
-  Entity Relationship (ER) Diagram
-  Formal database normalization
-  Relational schema derived from the ER model
-  SQL table creation scripts
-  Insert statements for populated sample data
-  SQL queries covering standard retrieval needs
-  Join queries across related entities
-  Update queries for data maintenance
-  Stored procedures for reusable, parameterized operations

---

##  Tech Stack

| | |
|---|---|
| **Language** | SQL |
| **Database Engine** | MySQL |
| **Design Methodology** | Relational Database Design, ER Modeling, Normalization |

---

##  Repository Contents

```
.
├── Database Project      # Full write-up: analysis → design → implementation
└── README.md
```

---

##  Learning Outcomes

This project demonstrates practical, hands-on knowledge of:

- Relational database design from first principles
- Entity Relationship (ER) modeling
- Database normalization (reducing redundancy, eliminating anomalies)
- SQL programming — DDL, DML, and procedural SQL
- Relational database implementation end-to-end
- Query construction and optimization, including joins and updates

---

##  Future Improvements

- Add referential-integrity constraints documentation (foreign keys, cascade rules) as a standalone reference
- Extend stored procedures to cover common business logic (e.g., automatic inventory deduction on order placement)
- Add sample query outputs alongside the query scripts for easier grading/review
- Consider an ERD export in a common interchange format (e.g., `.mwb`, `.png`) for quick viewing without opening a modeling tool

---

<div align="center">

*A small project with a real point: get the ER diagram and normalization right first — the SQL takes care of itself after that.*

</div>
