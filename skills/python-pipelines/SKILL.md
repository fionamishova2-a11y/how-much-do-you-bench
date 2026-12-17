---
name: python-pipelines
description: "Use for Python ETL, DuckDB pipelines, file exports, rerunnable jobs, database migrations, temporal transformations and pipeline performance. Key rules: publish files atomically (write a temp file in the same directory, then os.replace) so a failed run keeps the previous output; reruns create no duplicates; use explicit input dates, not the system date; transactions for related DB changes. Time is local: decide which time zone a day or hour belongs to before grouping, and remember that days are not always 24 hours."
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
