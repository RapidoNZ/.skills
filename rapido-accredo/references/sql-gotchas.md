# SQL gotchas

Read this before your first `sql_query`. Each rule comes from a query that Accredo rejected or that ran too slowly. The full rules are in [SQL](sql.md).

## The short list

1. Header fields are on `INHEAD`. Line fields are on `INLINE`. Join them on `DocumentID`.
2. `INLINE` has `QuantitySupplied`. It has no `Quantity` column.
3. Names are on their own tables: `CustomerName` on `ARCUST`, `CreditorName` on `APCRED`, `AccountName` on `GLACCT`, `StockGroupName` on `ICGROUP`. `INHEAD`, `OEHEAD`, `POHEAD`, `ARTRAN`, `APTRAN` and `GLTRAN` hold the code only. Join on the code. For a customer name only, you can call `customer_get` instead.
4. Put `FIRST n` after `SELECT`. Test a new column with `FIRST 1` before a big query.
5. An aggregate over a long date range can join 2 tables at most. Narrow the dates before you add a third table.
6. Long queries are allowed and run to the end, but at most 2 SQL queries run at a time per company. Keep queries narrow, wait for the answer, and do not send another until it returns.
7. Find a tyre or wheel size in `ICPROD` with `LIKE` first, then use the product codes.
8. Write dates as `'YYYY-MM-DD'`. For one day, use `>=` that day and `<` the next day.
9. No `IN (SELECT ...)`, `EXISTS` or `FROM (SELECT ...)`: Accredo rejects a subquery anywhere but the `SELECT` list, so the server refuses it. Use a `LEFT OUTER JOIN` with `IS NULL`, or `GROUP BY` with `HAVING`.
10. Write `<>` for not equal (on Release 9 Accredo reads `!=` as `=`, so the server rewrites `!=` to `<>`). Write `FROM INHEAD h`, never `FROM INHEAD AS h`. Group by a column or a select alias, never by an expression or a number.
11. Text compares exactly, capitals included. Use `UPPER(col) LIKE '%WORD%'` when capitals may differ.
12. A date that was never set is NULL and counts as earlier than any date. Add `IS NOT NULL` to a `<` date test.
13. Sales are `DocumentClass IN ('I', 'C') AND PostStatus = 'P'` on `INHEAD`. Quotes (`Q`) are in `INHEAD` too. Credits are stored negative, so use a plain `SUM` and do not negate them. Sum `ExclusiveAmountBs` for totals: `ExclusiveAmount` is in the document's currency.
14. Work out totals, differences and percentages in the `SELECT`, with `100.0 * a / b`: whole numbers divide as whole numbers. To sort by a calculated column that is not an aggregate, repeat the calculation in brackets in `ORDER BY`: `ORDER BY (c.BalanceTotal - c.CreditLimit) DESC`. Its alias can sort wrongly or fail.
15. Group invoice, order and purchase lines by `ProductCode`, never by the line `Description`: it differs from line to line. Do not filter `LineType = 'P'`: kit and manufactured lines carry sales too.

## Header and line tables

`INHEAD` has one row per invoice, credit or quote. It holds `CustomerCode`, `DocumentDate`, `DocumentClass` and `PostStatus`. `INLINE` has one row per line. It holds `ProductCode`, `Description`, `QuantitySupplied` and `ExclusiveAmount`. Do not read header fields from `INLINE`. `OEHEAD` and `OELINE`, and `POHEAD` and `POLINE`, work the same way.

Wrong (Accredo rejects it):

```sql
SELECT FIRST 10 CustomerCode, DocumentClass, PostStatus, ProductCode, QuantitySupplied
FROM INLINE
WHERE DocumentDate >= '2026-10-01'
```

Right:

```sql
SELECT FIRST 10 h.CustomerCode, h.DocumentClass, h.PostStatus, l.ProductCode, l.QuantitySupplied
FROM INHEAD h
JOIN INLINE l ON h.DocumentID = l.DocumentID
WHERE h.DocumentDate >= '2026-10-01'
```

## Quantity on invoice lines

Wrong (Accredo rejects it):

```sql
SELECT FIRST 1 l.ProductCode, l.Quantity
FROM INLINE l
```

Right:

```sql
SELECT FIRST 1 l.ProductCode, l.QuantitySupplied
FROM INLINE l
```

## Customer names

`INHEAD` has `CustomerCode` but no `CustomerName`. The `invoices_search` tool shows a name, but the SQL table does not have one. The same holds for the other names: `CustomerName` is only on `ARCUST` (not on `OEHEAD` or `ARTRAN`), `CreditorName` only on `APCRED` (not on `POHEAD`, `APSHIP` or `APTRAN`), `AccountName` only on `GLACCT` (not on `GLTRAN`) and `StockGroupName` only on `ICGROUP` (not on `ICPROD`).

Wrong (Accredo rejects it):

```sql
SELECT FIRST 10 h.CustomerCode, h.CustomerName, SUM(l.QuantitySupplied) AS Qty
FROM INHEAD h
JOIN INLINE l ON h.DocumentID = l.DocumentID
WHERE h.DocumentDate >= '2026-01-01'
GROUP BY h.CustomerCode, h.CustomerName
```

Right, for a short list: aggregate by code, then call `customer_get` for each name. For many names, run a second query on `ARCUST`:

```sql
SELECT c.CustomerCode, c.CustomerName
FROM ARCUST c
WHERE c.CustomerCode IN ('SMITH', 'JONES')
```

Joining `ARCUST` into the aggregate makes 3 tables. Do that only over a short date range.

## Row limits

The server adds `FIRST 501` if you leave it out and returns at most 500 rows. Ask for what you need. Use `FIRST 1` to check that a column exists. A rejected `FIRST 1` costs almost nothing. A slow query holds the company's only SQL slot until it finishes, so no one else in the company can run SQL until then.

## Slow queries

There is no short time limit: the server waits for Accredo to finish the query. But at most 2 SQL queries run at a time per company. While 2 are running, another SQL query from anyone in the company waits up to a minute for one to finish and is then refused with `sql_busy`, so keep queries narrow and wait for the answer before you send the next one. The named tools keep working.

A query that gets no answer in 10 minutes is treated as stuck. It may still run in Accredo, so SQL pauses for the whole company for 5 minutes. The same pause follows when Accredo is unavailable (HTTP 502, 503 or 504) or the connection drops. Three such failures in 15 minutes pause SQL for 15 minutes.

Measured on one server. Fewer tables and a shorter date range keep a query fast:

- `INHEAD` + `INLINE`, 12 months, grouped by customer: about 9 seconds.
- `INHEAD` + `INLINE`, 3 weeks, with a `LIKE` on the line description: about 6 seconds.
- `ICPROD` alone, `FIRST 10` with a `LIKE`: under a second.
- `INHEAD` + `INLINE` + `ICPROD`, grouped over a date range: much slower than both, and it holds the slot the whole time.

Wrong (this shape is very slow):

```sql
SELECT h.DocumentClass, h.PostStatus, SUM(l.QuantitySupplied) AS Qty, COUNT(*) AS Lines
FROM INHEAD h
JOIN INLINE l ON h.DocumentID = l.DocumentID
JOIN ICPROD p ON l.ProductCode = p.ProductCode
WHERE h.DocumentDate >= '2026-01-01'
GROUP BY h.DocumentClass, h.PostStatus
```

Right: drop the third table and keep the date range tight.

```sql
SELECT h.DocumentClass, h.PostStatus, SUM(l.QuantitySupplied) AS Qty, COUNT(*) AS Lines
FROM INHEAD h
JOIN INLINE l ON h.DocumentID = l.DocumentID
WHERE h.DocumentDate >= '2026-10-01'
GROUP BY h.DocumentClass, h.PostStatus
```

If you need product details, look them up in a second, small query on `ICPROD`.

## Tyre and wheel sizes

Sizes are text in `Description`. `%` matches any run of characters. Look at a few products first to learn how this company writes sizes, then search.

```sql
SELECT FIRST 10 p.ProductCode, p.Description
FROM ICPROD p
WHERE p.Description LIKE '20%6/139.7%'
```

Then filter the lines by the codes you found:

```sql
SELECT FIRST 50 h.DocumentNo, h.DocumentDate, h.CustomerCode, l.ProductCode, l.QuantitySupplied
FROM INHEAD h
JOIN INLINE l ON h.DocumentID = l.DocumentID
WHERE l.ProductCode IN ('ABC123', 'ABC124')
  AND h.DocumentDate >= '2026-07-01'
```

## Dates

Dates are `'YYYY-MM-DD'` strings. For one day, use the next day as the end:

```sql
SELECT FIRST 100 h.DocumentNo, h.CustomerCode, h.DocumentClass, h.PostStatus, h.ExclusiveAmount
FROM INHEAD h
WHERE h.DocumentDate >= '2026-10-20'
  AND h.DocumentDate < '2026-10-21'
```

`current_date - 30` is 30 days ago. `DATEADD` and `DATEDIFF` fail in Accredo.

## Unknown columns

`sql_describe` lists the columns Rapido has seen on your server. A column that is not listed may not exist. The guard does not know every column, so Accredo rejects an unknown one with `accredo_rejected`. Remove the column, or test it alone with `FIRST 1`.

## Other tables

Rapido can open every Accredo table for a company. Then `sql_describe` lists the usual tables with columns, plus an `otherTables` note. Other tables have no column list, so test each new table with `SELECT FIRST 1 ...` and a few columns first. Use Accredo table names such as `ICTRAN` or `ICLOCN`, not entity names.

Each other table follows the tool group of its Accredo module (`AR` customers, `IC` products, `GL` ledger transactions...), and a table in no known module is withheld. System, security and bank tables (all `SY` tables, users, bank accounts, bank statements and payment lines), and change logs and settings tables (names ending `DTFLD`, `DELTA`, `CTRL` or `CTLOG`), are refused with `table_not_allowed`. Bank, credential, cost and margin columns are refused on every table, including tables that `sql_describe` does not list. Your company's `sql_describe` note says which of these protections apply to you.
