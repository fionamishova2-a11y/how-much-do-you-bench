---
name: reports-spark-airflow
description: "Use for revenue, KPI and warehouse reports, PySpark jobs and Airflow DAGs. (1) A measure such as net revenue has a definition in the task, docs or column descriptions: apply every part of it (returns and refunds subtract, cancelled or test orders leave, discounts, tax, currency) and check one order by hand against the raw rows. (2) Joining orders to lines, payments, refunds or shipments repeats rows: first aggregate each table to one row per key, then join; totals must equal the base table. (3) PySpark skew: a hot key or NULL key fills one partition. Treat NULL keys apart, broadcast the small table or salt the hot key; the output must stay identical (same rows and sums), so compare with the old result. (4) Airflow: a DAG file must import fast, with no query, network call or heavy work at top level; declare what a task writes as outlets (Asset or Dataset) and schedule the reader on it. Airflow commands are slow: check with python DAGFILE first and run each airflow command once."
---
## Reports

- Write the definition of the measure as a comment first, from the docs.
- One row per key on each side before a join; compare the total with the base table.

## PySpark

- `df.groupBy(key).count().orderBy(desc("count")).show(5)` shows the hot key.
- `broadcast(small)` for a small dimension; salt only the hot key.
- Keep the same columns, rows and order of output as before.

## Airflow

- No database or network call at import time; keep top-level code to definitions.
- `python dags/the_dag.py` must finish in a second or two without errors.
