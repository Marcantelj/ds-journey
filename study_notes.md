# Study Notes: AI Engineer / Data Scientist Journey

Running notes, one section per week. Newest week goes at the bottom.
Each week: concepts, commands, mistakes and fixes, checkpoint result, and what to review next.

---

## Week 1: Data foundations and setup (2026-12-01)

### Concepts
- **Table:** rows are records (one customer, one order); columns are fields (name, price, date). Each column has a **type** (number, text, date).
- **Primary key (PK):** the unique ID for each row in its own table (`customer_id` in `customers`).
- **Foreign key (FK):** a column in another table that holds that PK value to link the two (`customer_id` in `orders`). Same value, two roles: PK in its home table, FK in the other.
- **Normalization:** store each fact once, split data into tables, join them back when needed.
- **One-to-many:** one customer has many orders.
- **Many-to-many:** an order has many products, and a product is in many orders. A single column can't hold this cleanly.
- **Bridge table:** a table with its own PK and two FKs (`order_id`, `product_id`) that turns one many-to-many into two one-to-many relationships. Extra columns describe the pairing (`quantity`, `unit_price`).

### My Nike store design
```
customers   customer_id (PK), name, city, zip, address
products    product_id (PK), name, price, stock_quantity, location
orders      order_id (PK), customer_id (FK), order_date, shipping_label, purchase_amount
order_items order_item_id (PK), order_id (FK), product_id (FK), quantity, unit_price
```
Notes:
- `stock_quantity` (on hand) is not the same as `quantity` in `order_items` (bought). Different names avoid confusion.
- `unit_price` is saved at purchase time, because prices change.
- `purchase_amount` can be calculated from order_items instead of stored.

### SQL I've seen
```sql
-- total pairs of product 7 sold
SELECT SUM(quantity)
FROM order_items
WHERE product_id = 7;

-- product names in order 101
SELECT p.name, oi.quantity
FROM order_items oi
JOIN products p
  ON oi.product_id = p.product_id
WHERE oi.order_id = 101;
```
- `WHERE` filters rows. `SUM` adds values. `JOIN ... ON` matches rows on a shared key.
- Habit: predict the row count before running a query.

### Git
Routine: `git status` -> `git add FILE` -> `git commit -m "message"` -> `git push`
- `git pull` downloads changes from GitHub to my computer.
- Branch = a safe copy off the trunk (`main`).
- Pull request = a proposal to merge a branch into `main`. Merge = the acceptance. `git pull` = a download. (Used from Week 46.)
- Flow: branch -> commit and push -> pull request -> merge -> `git pull`.

### Setup done
- GitHub repo `ds-journey` (kept old repos, set to private)
- Git installed and configured, VS Code, Google Colab
- First notebook saved to GitHub: `notebooks/week01_hello_python.ipynb`

### Mistakes and fixes (stuck log)
- Forgot to save the file before committing. Fix: Ctrl+S, `git status`, then add, commit, push again. Turn on Auto Save.
- Mixed up `git pull` and pull request. Fix: pull request = proposal on GitHub; `git pull` = download.
- Worded FK as "another primary key." Fix: FK is a column in another table holding that table's PK value.

### Checkpoint result
- PK vs FK: understood after one fix.
- Bridge table: understood.
- Git routine: correct from memory.

### Recall practice
- [ ] Redraw the store tables from memory (due 2026-12-02)
- [ ] Explain PK, FK, and bridge table out loud in two sentences each (due 2026-12-02)
- [ ] Repeat the above (due 2026-12-04)

### Next
Week 2: SQL basics (SELECT, WHERE, ORDER BY, LIMIT, DISTINCT, CASE WHEN, NULL). Practice: SQLBolt lessons 1-12.

---
