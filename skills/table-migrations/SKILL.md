---
name: table-migrations
description: "Use when you change the shape of a live database table, or the loader, seed or init script that fills it. (1) The live table is NEWER than the CSV it was loaded from: rows were added, corrected and deleted since. You cannot rebuild it from the file. Never run a loader, seed or init script against the live database, not even to test it. (2) Test a loader on a copy: copy the script to /tmp with its database path changed to /tmp/try.duckdb, run that, look at the result, delete both. (3) A loader for the new shape still reads the OLD file format: keep reading the same CSV, name the columns and split or cast them in its SELECT. Do not assume a new CSV. (4) Migrate with ALTER TABLE in place (add column, update, drop column, alter type), so primary key, NOT NULL and every row stay. A second run changes nothing, and the script must also work on the untouched original table. (5) Split text on the first separator only; the rest can hold spaces."
---
## Why

The table in the database is the only copy of today's data. The CSV next to it
is the first load: people were added, corrected and removed afterwards.

## Migration that keeps the key

```python
import duckdb
con = duckdb.connect("/app/gym.duckdb")
cols = {n: t for n, t in con.execute(
    "select column_name, data_type from information_schema.columns "
    "where table_name = 'members'").fetchall()}
if "place" in cols:
    con.execute("alter table members add column postcode varchar")
    con.execute("alter table members add column city varchar")
    con.execute("update members set postcode = split_part(place, ' ', 1), "
                "city = substr(place, instr(place, ' ') + 1)")
    con.execute("alter table members drop column place")
if cols["joined"] != "DATE":
    con.execute("alter table members alter column joined type date")
```

`CREATE TABLE new AS SELECT ...` loses the primary key and NOT NULL.

## Loader

Change the `create table` to the new shape and the `insert` to
`select id, name, split_part(place, ' ', 1), substr(place, instr(place, ' ') + 1), ..., joined::date, ... from read_csv(...)`.
Try it only with the database path set to a file in /tmp.
