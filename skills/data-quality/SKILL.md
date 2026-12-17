---
name: data-quality
description: "Use when cleaning, validating, deduplicating or migrating table data, writing data tests, or parsing messy dates and text columns. Checks and tests must catch MISSING data too (a day, key or file with no rows; fewer rows than the source), not only bad rows."
---
- Check: exact duplicates, duplicate keys with conflicting values, NULLs (also "N/A", "", "unknown"), whitespace, mixed casing, mixed date formats, orphaned keys.
- Dates: list every distinct pattern with counts; verify every row parses; never guess silently.
- Negative amounts may be legitimate (refunds): check related columns before changing anything.
- Compare row counts before and after every step. Never silently drop rows.
- Missing data: test for gaps too. Every expected day/key has rows, counts match the source, the newest date is as recent as expected.
- SQL: COUNT(col) vs COUNT(*); filters on the right table of a LEFT JOIN belong in ON; COALESCE sums that may be NULL.
