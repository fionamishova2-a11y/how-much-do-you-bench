---
name: data-quality
description: "Use when cleaning, normalizing, deduplicating, aggregating, joining or migrating table data, and when writing data tests. Rules: (1) Totals must reconcile: after every join compare row count and sum with the base table; a join can duplicate or drop rows. (2) NULL: NOT IN with a NULL returns nothing (use NOT EXISTS); COUNT(col) and != skip NULLs. (3) Time: group by year and month together; take the version valid on the event date (the latest one that started on or before it) and do not trust end dates. (4) Normalizing: list every distinct format with counts first, handle all of them, never silently drop a row you cannot parse. (5) Data tests: one test per rule in the task and in every column and model description (unique, not null, allowed values, ranges, references, no missing day or key). A test must fail on bad data, including empty strings, and still pass for legal values not seen yet (zero, an unused status)."
---
- Check: exact duplicates, duplicate keys with conflicting values, NULLs (also "N/A", "", "unknown"), whitespace, mixed casing, mixed date formats, orphaned keys.
- Dates: list every distinct pattern with counts; verify every row parses; never guess silently.
- Negative amounts may be legitimate (refunds): check related columns before changing anything.
- Compare row counts before and after every step. Never silently drop rows.
- Missing data: test for gaps too. Every expected day/key has rows, counts match the source, the newest date is as recent as expected.
- SQL: COUNT(col) vs COUNT(*); filters on the right table of a LEFT JOIN belong in ON; COALESCE sums that may be NULL.
