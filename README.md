# Online Marketplace Query Optimization System

A large-scale MySQL database systems project focused on query optimization, indexing strategies, transaction management, concurrency analysis, and performance benchmarking.

Developed as part of CSE 535: Database Systems.

---

# Project Overview

This project extends a previously designed online marketplace relational database system by introducing advanced database optimization and performance engineering techniques.

The project focuses on:

- Query optimization
- Execution plan analysis
- Indexing strategies
- Transaction management
- Concurrency control
- Statistical benchmarking
- Performance visualization

The system evaluates how optimization techniques improve analytical query execution on a large-scale relational database containing over 1.43 million rows.

---

# Features

- Optimized analytical SQL queries
- EXPLAIN FORMAT=JSON query plan analysis
- B-tree indexing strategies
- Composite and partial indexing
- Benchmarking before and after indexing
- Statistical performance analysis
- Transaction management workflows
- Concurrency anomaly demonstrations
- Isolation level experiments
- Performance visualization

---

# Technologies Used

- MySQL
- Python
- Pandas
- NumPy
- SciPy
- Jupyter Notebook
- Matplotlib

---

# Database Scale

The database contains over 1.43 million rows across multiple relational tables.

Main entities include:

- Customer
- Product
- Category
- ProductCategory
- Order
- OrderItem
- Payment
- Review

---

# Query Optimization

Baseline analytical queries from Project 1 were rewritten and optimized using:

- Early aggregation
- Query restructuring
- Common Table Expressions (CTEs)
- Reduced join complexity
- Improved filtering logic

Execution plans were analyzed using:

```sql
EXPLAIN FORMAT=JSON
```

---

# Indexing Strategy

The project evaluates multiple indexing techniques including:

- Single-column B-tree indexes
- Composite indexes
- Partial indexes

Performance improvements before and after indexing were benchmarked and statistically analyzed.

---

# Transaction Handling and Concurrency

The project demonstrates:

- START TRANSACTION
- COMMIT
- ROLLBACK
- Concurrent transaction execution
- Isolation level behavior

Isolation levels explored:

- READ UNCOMMITTED
- READ COMMITTED
- REPEATABLE READ
- SERIALIZABLE

Concurrency anomalies analyzed include:

- Dirty reads
- Non-repeatable reads
- Phantom reads

---

# Benchmarking and Statistical Analysis

Benchmarking was performed across multiple repeated query executions.

Metrics collected include:

- Average runtime
- Standard deviation
- Performance comparison before and after indexing

Statistical analysis was performed using Python notebooks and CSV-based benchmarking outputs.

---

# Repository Structure

```text
online-marketplace-query-optimization-system/
│
├── README.md
├── .gitignore
├── requirements.txt
├── LICENSE
│
├── optimization/
│   └── optimized_queries_and_explain.sql
│
├── indexing/
│   └── indexing.sql
│
├── benchmarking/
│   ├── benchmarking-project2.ipynb
│   ├── project2_benchmark_results.csv
│   └── after_indexing_project2_benchmark_results.csv
│
├── transactions/
│   ├── project2_task3_single_session_transaction.sql
│   ├── session_a.sql
│   └── session_b.sql
│
├── statistical_analysis/
│   ├── statistical_analysis_project2.ipynb
│   ├── project2_stats_results.csv
│   └── after_indexing_project2_stats_results.csv
│
├── reports/
│   └── project2_final_report.pdf
│
├── docs/
│   └── figures/
│
└── screenshots/
```

---

# How to Run

## 1. Create Database Schema

Run the schema from Project 1.

## 2. Execute Optimized Queries

Run:

```text
optimization/optimized_queries_and_explain.sql
```

## 3. Apply Indexes

Run:

```text
indexing/indexing.sql
```

## 4. Run Benchmarking

Execute:

```text
benchmarking/benchmarking-project2.ipynb
```

## 5. Run Statistical Analysis

Execute:

```text
statistical_analysis/statistical_analysis_project2.ipynb
```

## 6. Execute Transaction Simulations

Run transaction scripts in separate MySQL sessions.

---

# Key Learning Outcomes

- Query optimization techniques
- Relational database performance engineering
- Index design trade-offs
- Concurrency control
- Transaction isolation behavior
- Statistical evaluation of performance improvements

---