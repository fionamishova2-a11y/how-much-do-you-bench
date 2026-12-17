---
name: python-pipelines
description: "Use for Python ETL, DuckDB pipelines, exports, reruns, migrations, time zones, daily reports and speed. Rules: (1) Publish files atomically (temp file with another suffix, then os.replace) so a failed run keeps the previous output; a rerun overwrites, never appends. (2) Use the date or month given as input for the rows too, not the system date. (3) Time zones: a timestamp without zone that holds UTC must be marked UTC first, then converted to each location's own named zone: ts AT TIME ZONE 'UTC' AT TIME ZONE 'Europe/Brussels' (one AT TIME ZONE alone shifts the wrong way; a fixed +1 or +2 is wrong half the year). A local day runs from local midnight to the next: filter and group on the converted local time, never on the UTC date. (4) Migrations: ALTER the live table in place in a transaction; keep primary key, NOT NULL and every row; a second run changes nothing. Never run a loader that drops the live table. (5) Speed: read only the partition you need; a missing day still writes a valid, empty result."
---

## Pipeline contracts
- Inspect input parameters, source schemas and output contracts.
- Preserve required column order, types, records and ordering.
- Use explicit input parameters, not implicit system dates.
- Preserve unrelated data and artifacts.

## Reliability
- Distinguish idempotency from atomicity.
- Rerunning a job must not create unintended duplicates.
- Publish file outputs atomically: write to a temporary file
  in the destination directory, close it successfully,
  then replace the destination with os.replace().
- On failure, clean up temporary files when possible.
- A failed export must preserve any previous valid output.
- A failed first export must not expose a partial final file.
- Use transactions for related database modifications.

## Verification
- Run the pipeline with representative input parameters.
- Check output records against the source, not only row counts.
- Verify repeated runs where idempotency is required.
- When crash safety is required, test failure during writing.
- Verify both existing and previously absent destinations.
- Check that unrelated files and data remain unchanged.
- Repair failures before declaring success.



## Migrations and isolated testing
- The live database is the source of truth; historical CSV
  files may contain stale or deleted records.
- Never execute destructive loaders or initialization
  scripts against a database that must be preserved.
- Inspect scripts for DROP, DELETE, TRUNCATE,
  CREATE OR REPLACE and full reloads before execution.
- Test loaders against isolated databases and inputs.
  Do not temporarily redirect production code for testing.
- Inspect source headers and destination schema.
- Use explicit INSERT columns and SELECT expressions.
  Do not assume source and destination schemas match.
- Preserve unaffected records, values, column order,
  types, defaults and constraints.
- Verify key sets and values, not just row counts.
- Use transactions and verify migration idempotency.

<!-- ## Performance and empty inputs
- Apply partition pruning, predicate pushdown and column
  projection before loading large datasets.
- Avoid scanning unrelated partitions and files.
- Preserve output values, schema, ordering and semantics
  when optimizing existing pipelines.
- Handle missing partitions, empty files, zero matching
  records and valid periods without activity.
- Empty DataFrames must retain the expected columns
  and appropriate data types.
- Produce the required valid empty or zero-valued report
  rather than raising missing-column errors.
- Compare optimized outputs against original outputs
  for populated, empty and boundary cases.
- Measure performance after verifying correctness.
 -->
## Performance and empty inputs
- Construct requested partition paths directly when known.
- Avoid recursive discovery and unrelated file scans.
- Push filters and column projections into Parquet scans.
- Use Hive partition predicates or PyArrow dataset filters.
- Aggregate before materializing large intermediate results.
- Handle absent partitions and zero matching rows with
  correctly typed empty results.
- Preserve output values, schema, ordering and semantics.
- Do not silently hide corrupted files or permission errors.
- Compare populated, empty and boundary outputs against
  the original implementation.
- Measure performance after verifying correctness.