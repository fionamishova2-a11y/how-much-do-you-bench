---
name: data-quality
description: Use when cleaning, validating, deduplicating or migrating table data, or parsing messy dates and text columns.
---
- Check: exact duplicates, duplicate keys with conflicting values, NULLs (also "N/A", "", "unknown"), whitespace, mixed casing, mixed date formats, orphaned keys.
- Dates: list every distinct pattern with counts; verify every row parses; never guess silently.
- Negative amounts may be legitimate (refunds): check related columns before changing anything.
- Compare row counts before and after every step. Never silently drop rows.
- SQL: COUNT(col) vs COUNT(*); filters on the right table of a LEFT JOIN belong in ON; COALESCE sums that may be NULL.
