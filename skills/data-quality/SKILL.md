---
name: data-quality
description: "Use for cleaning, normalizing, deduplicating, aggregating or joining table data and for data tests. Rules: (1) Totals must reconcile: after every join compare row count and sum with the base table; joins duplicate or drop rows. (2) NULL: NOT IN with a NULL returns nothing (use NOT EXISTS); COUNT(col) and != skip NULLs. (3) Time: group by year and month together; take the version valid on the event date (latest start on or before it) and do not trust end dates. (4) Normalizing: list every distinct format with counts and handle all; never drop a row silently. (5) Data tests: one test per rule in the task and in every column description (unique, not null, allowed values, ranges, references). accepted_values and relationships let empty values pass: add not_null beside them. Tests must still pass for legal values not seen yet (zero, an unused status). (6) A sentence about the data in a MODEL description (sells every day, full history) is a rule too, not a comment: write a test that fails when a day has no rows."
---
- Check: exact duplicates, duplicate keys with conflicting values, NULLs (also "N/A", "", "unknown"), whitespace, mixed casing, mixed date formats, orphaned keys.
- Dates: list every distinct pattern with counts; verify every row parses; never guess silently.
- Negative amounts may be legitimate (refunds): check related columns before changing anything.
- Compare row counts before and after every step. Never silently drop rows.
- Missing data: test for gaps too. Every expected day/key has rows, counts match the source, the newest date is as recent as expected.
- SQL: COUNT(col) vs COUNT(*); filters on the right table of a LEFT JOIN belong in ON; COALESCE sums that may be NULL.
