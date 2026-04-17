# Research & Development: Unified Database Indexing Architecture

> **Topic:** Advanced Optimization across RDBMS and ODBMS  
> **Status:** Final Technical Resource  
> **Scope:** Performance Engineering & Data Retrieval  

---

## 1. Executive Summary

Indexing is the primary mechanism for reducing computational complexity from **O(n)** to **O(log n)**.

While traditional RDBMS focus on flat tabular data, modern ODBMS handle complex object hierarchies, inheritance, and nested relationships.

This document provides a unified indexing strategy for high-scale systems.

---

## 2. Fundamentals: What is Indexing?

An index is a secondary data structure—commonly a **B-Tree**—that stores sorted references to data.

### Problem
Without an index, databases perform a **Sequential Scan**, reading every row/object.

### Solution
Indexes enable **Index Scan**, reducing lookup from **O(n)** to **O(log n)**.

---

## 3. Comparative Analysis: RDBMS vs ODBMS

| Feature | RDBMS | ODBMS |
|--------|------|------|
| Data Structure | Tables (Rows/Columns) | Objects & Classes |
| Target | Column values | Object attributes |
| Relationship | Foreign Keys | Object Identity (OID) |
| Query Style | SQL | Object Navigation |

---

## 4. ODBMS Indexing Types

### A. Attribute Indexing
- Indexes object fields like `User.age`
- Maps values → Object IDs (OID)

---

### B. Path Indexing (Deep Indexing)
Example:
`Order.Customer.Address.ZipCode`

- Direct mapping from nested field → root object
- Avoids loading intermediate objects

---

### C. Class (Inheritance) Indexing
- Used for polymorphic queries
- Example: `Vehicle → Car / Truck`
- Maintains mapping across inheritance tree

---

## 5. RDBMS Index Types

- **B-Tree** → Default for equality & range queries  
- **GIN** → JSONB and array data  
- **GiST** → Geospatial and overlap queries  
- **BRIN** → Large, time-ordered datasets  

---

## 6. Implementation Lab: Benchmarking Performance (Postgres SQL)

### Step 1: Create Table & Load Data

```psql
CREATE TABLE customers (
    id SERIAL PRIMARY KEY,
    email VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

INSERT INTO customers (email)
SELECT 'user' || gs || '@example.com'
FROM generate_series(1, 500000) AS gs;
```

Result:
	•	Sequential Scan (O(n))
	•	~90ms execution time


### Step 2: Query Without Index

```psql
EXPLAIN ANALYZE
SELECT * FROM customers
WHERE email = 'user250000@example.com';
```

Result:
	•	Index Scan (O(log n))
	•	~0.05ms execution time

## 7. Best Practices

✔ Leftmost Prefix Rule

Composite indexes only work when the first column is used in queries.

✔ Avoid Index Bloat

Too many indexes slow down INSERT and UPDATE operations.

✔ Use Partial Indexes

Index only relevant subsets of data:
```psql
CREATE INDEX idx_active_users
ON users(status)
WHERE status = 'active';
```

✔ Always Verify Performance
```psql
EXPLAIN ANALYZE
```
to confirm the database optimizer is using the index.


