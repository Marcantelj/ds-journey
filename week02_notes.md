## Week 2: SQL basics (2026-12-07)

### Concepts
- A query is a question: `SELECT` = which columns, `FROM` = which table. `SELECT *` = all columns.
- `WHERE` filters rows. `ORDER BY` sorts (add `DESC` for highest first). `LIMIT` caps rows. `DISTINCT` removes duplicates.
- `AND` = both conditions true. `OR` = at least one true. Test each row one at a time.
- `>=` means greater than or equal to (Dunk at exactly 110 passes `>= 110`).
- `NULL` = missing or unknown, not zero and not an empty string. Zero means "we checked, none." NULL means "we don't know."
- Test NULL with `IS NULL` / `IS NOT NULL`. `= NULL` doesn't error, it silently returns zero rows.
- `CASE WHEN` is SQL's if/else. Each row is checked once, top to bottom, and stops at the first match. Put the `IS NULL` check first, or missing data lands in `ELSE`.
- SQL is declarative: I say what I want, the database decides how.

### SQL I wrote
```sql
SELECT name, price,
  CASE WHEN stock_quantity IS NULL THEN 'No data'
       WHEN stock_quantity = 0 THEN 'Out of stock'
       ELSE 'In stock'
  END AS status
FROM products
WHERE price >= 100
ORDER BY price DESC;
```

### Mistakes and fixes (stuck log)
- Thought `= NULL` throws an error. Fix: it runs and silently returns nothing; use `IS NULL`.
- Thought `CASE` marks all NULLs first, then all zeros. Fix: it checks one row at a time, top to bottom, stopping at the first match.
- Focus dips in long sessions. Fix: shorter sessions with a small goal, practice in chat first.

### Checkpoint result
- CASE WHEN with NULL handling, filter, and sort: correct.

### Recall practice
- [ ] Write the checkpoint query from memory (due 2026-12-08)
- [ ] Explain NULL vs 0 out loud in two sentences (due 2026-12-08)
- [ ] Repeat both (due 2026-12-10)

### Next
Week 3: Aggregation (COUNT, SUM, AVG, MIN, MAX, GROUP BY, HAVING).

---
