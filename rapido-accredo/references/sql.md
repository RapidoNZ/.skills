# SQL

`sql_query` runs one read-only `SELECT` against your company's Accredo database. Use it when the named tools cannot answer, for example totals, groupings or joins across tables. For a simple lookup, a named tool is faster and gentler on Accredo.

Read [SQL gotchas](sql-gotchas.md) before your first query: it lists the mistakes Accredo rejects most often. Then call `sql_describe`. It lists the tables and columns you can use, the row-limit keyword for your server and worked examples that pass the guard.

> Signed in through the connector, the `docs` tool shows here your server's row-limit keyword and the tables you can query.

## How a query is handled

1. The guard reads the query token by token. Anything outside the rules below is refused before it reaches Accredo, with a code such as `sql_star_not_allowed` and a sentence saying how to fix it.
2. The guard adds a row limit. You get at most 500 rows; if there were more, `meta.truncated` is true.
3. At most 2 queries run at a time per company. The server waits for the query to finish, so a long query is allowed, but while 2 are running the next query from anyone in the company waits up to a minute for a free slot, then is refused with `sql_busy`; one person may have at most 2 queries waiting at once: keep queries narrow. Cancelling a query in your AI client stops it while it waits. If the same connection is open in two chats at once, a cancel in one can, rarely, stop a waiting query from the other. A query with no answer after 10 minutes, or one that fails because Accredo is unavailable or the connection drops, pauses SQL for that company for 5 minutes. The named tools keep working.
4. Bank columns are removed from the result. Cost, margin and markup columns are removed too, unless they are switched on for your company and for you.

`meta.forwarded` in the result shows the exact SQL that was sent to Accredo.

## Dialect

Accredo's SQL is not SQL Server or MySQL. These rules come from testing against real Accredo servers.

- **Row limit.** Older Accredo servers (8.x) use `SELECT FIRST n`; Release 9 uses `SELECT TOP n`. Write either one; the server rewrites it to your company's keyword. `LIMIT`, `FETCH`, `OFFSET` and `ROWS` are refused.
- **Strings** use single quotes: `CustomerCode = 'SMITH'`. Text compares exactly, capitals included, in `=` and in `LIKE`: `CustomerCode = 'smith'` does not find `SMITH`, and `LIKE '%oak%'` does not find `Oak`. To ignore capitals write `UPPER(Description) LIKE '%OAK%'`. **Booleans** are `True` and `False`: `Inactive = False`. `Inactive = 0` fails.
- **Not equal is `<>`.** Write `<>`. On Release 9 Accredo itself reads `!=` as `=` and gives the wrong rows with no error, so the server rewrites a `!=` to `<>` before it sends the query. A `!=` joined to another operator, such as `!==`, is refused.
- **Table aliases have no `AS`:** `FROM INHEAD h`. `FROM INHEAD AS h` fails. Column aliases take `AS`. These alias names fail: `Count`, `Sum`, `First`, `Last`, `Out`, `Length`. Use names such as `N`, `Total`, `Qty`.
- **Dates** are `'YYYY-MM-DD'` strings: `DocumentDate >= '2026-04-01'`. `current_date` is today, and you can subtract days: `DocumentDate > current_date - 30`. One date minus another gives whole days: `current_date - DueDate`.
- **Date functions.** `YEAR()`, `MONTH()`, `DAY()` and `EXTRACT(YEAR FROM d)` work. `DATEADD`, `DATEDIFF`, `DATEPART`, `GETDATE`, `NOW`, `CURDATE`, `QUARTER` and `WEEK` do not exist in Accredo and are refused, so use `current_date - n`, date strings and `MONTH()` instead.
- **Empty dates are NULL and sort first.** A date that was never set, such as `DateOfLastSale` on a customer with no sales, is NULL, and NULL counts as earlier than every date. `DateOfLastSale < current_date - 180` also returns everyone who never bought. Add `AND DateOfLastSale IS NOT NULL`, or use `IS NULL` to find the never-set rows.
- **GROUP BY** must name the select-list alias of a computed column: `SELECT YEAR(DocumentDate) AS Yr ... GROUP BY Yr`. `GROUP BY YEAR(DocumentDate)` and `GROUP BY 1` fail.
- **Subqueries only in the SELECT list.** Accredo rejects `FROM (SELECT ...)`, `IN (SELECT ...)`, `NOT IN (SELECT ...)`, `EXISTS (...)`, `> (SELECT ...)` and a subquery in `HAVING` or `ORDER BY`, so the server refuses them (`subquery_not_supported`) and tells you what to write instead. For rows with a match use `JOIN`. To find rows with no match, use `LEFT OUTER JOIN ... WHERE b.Code IS NULL`, or group and test with `HAVING SUM(CASE WHEN ... THEN 1 ELSE 0 END) = 0`. A subquery in the SELECT list that returns one value works: `(SELECT COUNT(*) FROM INHEAD h WHERE h.CustomerCode = c.CustomerCode) AS Invoices`. `INTERSECT` and `EXCEPT` fail; `UNION` and `UNION ALL` work.
- **No aggregate inside CASE or COALESCE.** Put the CASE inside the aggregate: `SUM(CASE WHEN DocumentClass = 'C' THEN ExclusiveAmount ELSE 0 END)`. Write `SUM(COALESCE(x, 0))`, never `COALESCE(SUM(x), 0)`: Accredo rejects it in a query with a `GROUP BY` or another aggregate, and on its own it returns one row per record instead of a total.
- **COUNT(DISTINCT x)** cannot share a SELECT with other columns, not even a GROUP BY column. Run it alone, with its own WHERE.
- **SELECT DISTINCT works.** Write `SELECT DISTINCT CustomerCode ...`, with or without a row limit, and with the limit on either side of `DISTINCT`. Accredo wants the limit first (`SELECT FIRST 500 DISTINCT ...`), so the server puts it there.
- **HAVING** needs a `GROUP BY`. It takes the aggregate or its alias.
- **ORDER BY** takes a column, an aggregate or an aggregate's alias: `ORDER BY Sales DESC`. To sort by any other calculated column, repeat the calculation in brackets: `ORDER BY (c.BalanceTotal - c.CreditLimit) DESC`. Sorting by that column's alias or by its position number can fail (`List index out of bounds`) or return the rows in the wrong order with no error. Without the brackets, Accredo rejects a calculation on `alias.Column` names in `ORDER BY`.
  For permission-checked users, ordering by a `SELECT` alias is refused, so repeat the aggregate in `ORDER BY`, as in `ORDER BY COUNT(*) DESC`.
- **IS NULL** works on Release 9 for dates and for the missing side of a `LEFT OUTER JOIN`. Empty text is `''` and an unset number is `0`, so compare with those: a credit limit of 0 means no limit is set.
- **Calculate in the query.** Work out totals, differences, ratios and percentages in the `SELECT`, not by hand from the rows. Whole-number literals divide as whole numbers: `7 / 2` is 3. Write `100.0 * a / b` or `a * 100.0 / b`. A division by zero breaks the whole result, so guard it: `CASE WHEN b = 0 THEN 0 ELSE a / b END`.
- **Text and maths functions that work:** `UPPER`, `LOWER`, `TRIM`, `LEFT`, `RIGHT`, `LENGTH`, `a || b` to join text, `ROUND(x, 2)`, `ABS`, `FLOOR`, `COALESCE`, `NULLIF`, `CAST(x AS INTEGER)`, `SUBSTRING(x FROM 1 FOR 3)`, `POSITION('a' IN x)`. Accredo does not have `IIF`, `IFNULL`, `CONCAT`, `LOCATE`, `CEILING`, `MOD`, `POWER` or `SIGN`; the server refuses them and says what to write instead, such as `CASE WHEN` for `IIF`. `SUBSTRING(x, 1, 3)` with commas fails in Accredo: write `SUBSTRING(x FROM 1 FOR 3)`.
- **Reserved column names** need double quotes: `"Value"`, `"Length"`, `"Width"`, `"Height"`, `"Range"`, `"Options"`. Alias them to keep a plain name: `"Length" AS Len`.
- **UPPER and LOWER** change the letters A to Z only. A letter with a macron or an accent stays as it is, and some servers mangle it.
- **Stored codes are single letters.** In SQL you see the stored letter, not the word the named tools show:
  - `INHEAD.DocumentClass`: `I` invoice, `C` credit, `Q` quote. Quotes are in `INHEAD`, not in `OEHEAD`.
  - `INHEAD.PostStatus` and `OEHEAD.PostStatus`: `U` unposted or open, `P` posted or processed, `D` deleted. An open quote is `DocumentClass = 'Q' AND PostStatus = 'U'`.
  - `POHEAD.DocumentType`: `N` live, `H` history.
  - `GLACCT.AccountType`: `H` heading, `S` posting, `T` total, `N` non-posting.
  - `APTRAN.TransactionType`: `I` invoice, `C` credit, `J` journal, `P` payment.
  - `ICTRAN.SourceType`: `I` invoice, `C` credit, `S` shipment, `T` transfer, `K` stocktake, `A` adjustment, `R` receipt, `W` write off, `J` job, `M` manufacture.
- **Sales are posted invoices and credits.** Filter `DocumentClass IN ('I', 'C') AND PostStatus = 'P'`. `PostStatus <> 'D'` is not enough: it keeps unposted quotes.
- **Credits are stored negative.** Amounts and quantities on a credit are already below zero, on `INHEAD` and on `INLINE`. A plain `SUM` is net of credits. Do not negate credit rows.
- **Amounts come in pairs.** `ExclusiveAmount` is in the document's currency. `ExclusiveAmountBs` is the same amount in the company's own currency. Sum the `...Bs` column for any total, or foreign-currency documents are added at face value. Balances and totals have the pair too: `BalanceTotalBs`, `Balance1Bs` and `SalesYearToDateBs` on `ARCUST`, `BalanceTotalBs` and `PurchasesYearToDateBs` on `APCRED`, `OrderedAmountBs` and `OutstandingAmountReceiptBs` on `POHEAD`.
- **Sales orders have no DocumentNo.** On `OEHEAD`, `DocumentID` is the order number and `OrderNo` is the customer's reference.
- **Periods.** `PeriodID` is the year number times 100 plus the period: 305 is year 3, period 5.
- **Names live on their own table.** A document or transaction row holds the code only. Join for the name: `CustomerName` on `ARCUST`, `CreditorName` on `APCRED`, `AccountName` on `GLACCT`, `StockGroupName` on `ICGROUP`. The named tools show these names on invoices, orders and transactions, but the SQL tables do not have them.
- **Cost is on the document.** `INHEAD` and `INLINE` both have `ExclusiveCost` (and `ExclusiveCostBs`), the cost of what was sold. Costs on a credit are negative, like the amounts. Margin is `SUM(ExclusiveAmountBs) - SUM(ExclusiveCostBs)`, and margin percent is `(SUM(ExclusiveAmountBs) - SUM(ExclusiveCostBs)) * 100.0 / SUM(ExclusiveAmountBs)`; add `HAVING SUM(ExclusiveAmountBs) <> 0` when a group can have no sales. Do not rebuild cost from `ICPROD`. Cost columns are refused unless cost data is switched on for your company and for you.
- **Group lines by product code.** On `INLINE`, `OELINE` and `POLINE`, group by `ProductCode` only and take the description from `ICPROD`: the line's own `Description` can differ from line to line, so grouping by it splits one product into several rows. Do not filter `LineType = 'P'` to find product lines: kit and manufactured lines have other letters (`C`, `M`) and carry sales. Filter `ProductCode <> ''`, or join `ICPROD`.
- **Columns vary by company.** If a column is unknown, try a `FIRST 1` query with fewer columns.

## Joins

Write `JOIN ... ON a.Code = b.Code`. `LEFT OUTER JOIN` works. The `ON` clause may only hold equalities joined by `AND`. Comma joins (`FROM A, B`), `CROSS JOIN` and `NATURAL JOIN` are refused. A query can name at most 4 tables and hold at most 4 `SELECT`s, counting subqueries and `UNION` parts.

| From | To | On |
| --- | --- | --- |
| `INHEAD` invoice header | `INLINE` invoice lines | `DocumentID` |
| `OEHEAD` order header | `OELINE` order lines | `DocumentID` |
| `POHEAD` purchase order header | `POLINE` purchase order lines | `DocumentID` |
| `INLINE`, `OELINE`, `POLINE` | `ICPROD` products | `ProductCode` |
| `INHEAD`, `OEHEAD`, `ARTRAN` | `ARCUST` customers | `CustomerCode` |
| `POHEAD`, `APSHIP`, `APTRAN` | `APCRED` suppliers | `CreditorCode` |
| `GLTRAN` | `GLACCT` GL accounts | `AccountCode` |
| `ICPROD` | `ICGROUP` stock groups | `StockGroupCode` |
| `ICPROD` | `ICQTY` stock per location | `ProductCode` |
| `ICQTY` | `ICLOCN` locations | `LocationCode` |
| `ARCUST` | `ARGROUP` customer groups | `CustomerGroupCode` |
| `INHEAD`, `ARCUST` | `ARPERS` sales people | `SalesPersonCode` |
| `APCRED` | `APGROUP` supplier groups | `CreditorGroupCode` |
| `APSHIP` | `APLINE` shipment lines | `DocumentID` |

The last seven rows need tables that are open only when Rapido has added them, or opened all tables, for your company. `sql_describe` says which you have.

## Tables

You can only query the tables for the tool groups switched on for you. Someone who cannot use `customers_search` cannot read `ARCUST` through SQL either. Rapido can add lookup tables for a company. `sql_describe` gives the exact list, with columns.

Rapido can also open **all tables** for a company. Then you can query any Accredo table by its table name, for example `ICLOCN` (locations) or `ICQTY` (stock per location). Each table follows the tool group of its Accredo module: `AR` customers, `AP` creditors, `GL`, `CB`, `JC`, `FA` and `GS` ledger transactions, `IN` invoices, `OE` sales orders, `PO` and `PP` purchase orders, `IC` and `SP` products. `ICTRAN` also needs the Invoices or Customers group, because its rows carry customer codes and sales values. Shared `CO` contact tables need both Customers and Suppliers; `CO` reference lists (periods, currencies, GST rates, branches) need any data group. Tables in no known module are withheld. `sql_describe` has no columns for other tables, so test each one with `SELECT FIRST 1` and a few columns. See [SQL gotchas](sql-gotchas.md#other-tables).

These are refused even when all tables are open, unless Rapido has switched that protection off for your company:

- All `SY` system tables (users, passwords, sign-in tokens, sessions, audit log), the company user and role tables (`COUSER`, `COUSROLE`, `COBINDUS`), setting and bank-account change logs (`COCTLOG`, `COBNKCHG`), PO authorities (`POAUTHOR`), and the bank tables (`CBBANK`, `CBAUTO`, `CBAUDISS`, `CBSMITEM`, `CBSMDISS`, `CBSUM`, `CBSUMEXP`, `CBSTMT`, `CBSTMTLN`, `INBANKLN`, `OEBANKLN`).
- Every change log and settings table: names ending `DTFLD`, `DELTA`, `CTRL` or `CTLOG` (`APDTFLD`, `ARDELTA`, `APCTRL`, `COCTRL`). Their rows hold old and new values of any field, bank numbers and costs included.
- Bank columns, and password, secret, token, one-time-code and key columns, on every table.

Cost, margin and markup columns, cost values whose names do not say cost (`TransferredValue`, `TransferredToGL`, `Revaluation...`, `...WorkInProgress...`), and the cost tables `PPBREAK`, `ICBAL` and `ICCOST` are refused unless cost data is switched on for your company and for you. Switching the other protections off does not change that.

Some protections never switch off: one read-only `SELECT` per call, the 500-row limit, at most 2 queries at a time per company, and the audit record of every query.

| Table | Needs group | What it holds |
| --- | --- | --- |
| `ARCUST` | Customers | AR customers, one row per CustomerCode. CustomerName is here. |
| `ICPROD` | Products | Inventory products, one row per ProductCode. No StockGroupName: join ICGROUP on StockGroupCode. |
| `INHEAD` | Invoices | Invoice, credit and quote headers (DocumentClass I, C, Q), key DocumentID. Sales are DocumentClass IN ('I', 'C') AND PostStatus = 'P'. Credits are stored negative. No CustomerName: join ARCUST. |
| `INLINE` | Invoices | Invoice lines; join on DocumentID. Header fields are on INHEAD. |
| `OEHEAD` | Sales orders | Sales order headers, key DocumentID. No CustomerName: join ARCUST. |
| `OELINE` | Sales orders | Sales order lines; join on DocumentID. Header fields are on OEHEAD. |
| `POHEAD` | Purchase orders | Purchase order headers, key DocumentID. No CreditorName: join APCRED. |
| `POLINE` | Purchase orders | Purchase order lines; join on DocumentID. Header fields are on POHEAD. |
| `APSHIP` | Shipments | AP shipment headers, key DocumentID. No CreditorName: join APCRED. |
| `APCRED` | Suppliers | AP creditors (suppliers), one row per CreditorCode. CreditorName is here. |
| `ARTRAN` | Ledger transactions | AR ledger transactions, key TransactionID. No CustomerName: join ARCUST. |
| `APTRAN` | Ledger transactions | AP ledger transactions, key TransactionID. No CreditorName: join APCRED. |
| `GLTRAN` | Ledger transactions | GL transactions, key TransactionID. Always filter by TransactionDate. No AccountName: join GLACCT. |
| `GLACCT` | Ledger transactions | GL chart of accounts, one row per AccountCode. |
| `ICTRAN` | Products, and Invoices or Customers | Inventory movements, one row per TransactionID: product, location, date, type and quantity. SourceType: I invoice, C credit, S shipment, T transfer, K stocktake, A adjustment, R receipt. Always filter by ProductCode or TransactionDate. |

Useful columns, as found on most servers:

- `ARCUST`: CustomerCode, CustomerName, SalesPersonCode, CustomerGroupCode, CreditLimit, Inactive, BalanceCurrent, Balance1, Balance2, Balance3, BalanceTotal, BalanceTotalBs, SalesYearToDate, SalesYearToDateBs, SalesLastYear, DateOfLastSale.
- `ICPROD`: ProductCode, Description, StockGroupCode, SalesGroupCode, SellingPrice1, QuantityInStock, QuantityAvailable, QuantityOnOrder, Inactive.
- `INHEAD`: DocumentID, DocumentNo, DocumentClass, DocumentDate, CustomerCode, PostStatus, PeriodID, ExclusiveAmount, ExclusiveAmountBs, GstAmount, GrossAmount.
- `INLINE`: DocumentID, LineType, ProductCode, Description, SalesGroupCode, QuantitySupplied, SellingPrice, ExclusiveAmount, ExclusiveAmountBs, ExclusiveCost, ExclusiveCostBs.
- `OEHEAD`: DocumentID, OrderNo, DocumentDate, DeliveryDate, CustomerCode, PostStatus.
- `OELINE`: DocumentID, ProductCode, Description, QuantityOrdered, QuantitySupplied, QuantityBackOrdered, ExclusiveAmount, ExclusiveAmountBs.
- `POHEAD`: DocumentID, DocumentNo, DocumentType, DocumentDate, DateRequired, CreditorCode, PostStatus, QuantityOutstandingReceipt, OrderedAmount, OrderedAmountBs, ReceiptedAmount, InvoicedAmount, OutstandingAmountReceipt, OutstandingAmountReceiptBs.
- `POLINE`: DocumentID, ProductCode, Description, QuantityOrdered, QuantityReceipted, QuantityOutstandingReceipt, CostPrice, OrderedAmount, OrderedAmountBs, OutstandingAmountReceiptBs.
- `APCRED`: CreditorCode, CreditorName, CurrencyCode, BalanceTotal, BalanceTotalBs, PurchasesYearToDate.
- `GLTRAN`: TransactionID, AccountCode, TransactionDate, PeriodID, TransactionAmount, SourceModule, Reference.
- `GLACCT`: AccountCode, AccountName, AccountType.
- `ICTRAN`: TransactionID, ProductCode, LocationCode, TransactionDate, PeriodID, TransactionType, SourceType, TransactionQuantity, UOMCode, Reference, CustomerCode, CreditorCode.

## What is refused

| Query | Code | Why |
| --- | --- | --- |
| `SELECT * FROM ARCUST` | `star_not_allowed` | List the columns you need. `COUNT(*)` is fine. |
| `SELECT CustomerCode FROM ARCUST LIMIT 10` | `row_limit_syntax` | Use `SELECT FIRST 10` or `SELECT TOP 10`. |
| `SELECT H.DocumentNo FROM INHEAD H, INLINE L` | `comma_join` | Write `JOIN ... ON`. |
| `SELECT H.DocumentNo FROM INHEAD H JOIN INLINE L ON H.DocumentID > L.DocumentID` | `bad_join` | `ON` takes equalities only. |
| `WITH X AS (SELECT CustomerCode FROM ARCUST) SELECT CustomerCode FROM X` | `with_not_allowed` | No common table expressions. |
| `SELECT CustomerCode FROM ARCUST; SELECT ProductCode FROM ICPROD` | `multiple_statements` | One statement, no semicolon. |
| `UPDATE ARCUST SET CreditLimit = 0` | `not_select` | Only `SELECT`. Nothing can be changed. |
| `SELECT CustomerCode FROM ARCUST -- note` | `comment` | No comments. |
| `SELECT ProductCode, AverageCost FROM ICPROD` | `column_denied` | Cost, margin, markup, bank and credential columns are withheld. |
| `SELECT Code FROM SECRET` | `table_not_allowed` | Only the tables listed for you. |
| `SELECT UserCode FROM SYUSER` | `table_not_allowed` | System, security and bank tables are refused even when all tables are open. |
| `SELECT Name, NewValue FROM APDTFLD` | `table_not_allowed` | Change logs and settings tables are refused even when all tables are open. |
| `SELECT ApplicationSetting('X') FROM ARCUST` | `function_not_allowed` | Only common maths, text, date and aggregate functions. |
| `SELECT TRIM(SELECT FIRST 1 CustomerName FROM ARCUST) FROM ICPROD` | `bad_syntax` | A subquery cannot be a function argument. Put it in its own brackets or use a JOIN. |

The functions you can call are `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `ROUND`, `ABS`, `FLOOR`, `COALESCE`, `NULLIF`, `CAST`, `SUBSTRING(text FROM start FOR length)`, `POSITION(part IN text)`, `LEFT`, `RIGHT`, `LTRIM`, `RTRIM`, `TRIM`, `LENGTH`, `CHAR_LENGTH`, `UPPER`, `LOWER`, `YEAR`, `MONTH`, `DAY`, `DAYOFWEEK` and `EXTRACT(YEAR FROM date)`. These are the ones Accredo has; a function from another SQL dialect (`IIF`, `IFNULL`, `CONCAT`, `DATEADD`, `DATEDIFF`, `CURDATE`, `NOW`, `CEILING`, `MOD` and so on) is refused with what to write instead.

## Examples

Each example below passes the guard. Swap in your own codes and dates.

### Top 20 customers by sales this year

```sql
SELECT FIRST 20 CustomerCode, CustomerName, SalesYearToDateBs
FROM ARCUST
ORDER BY SalesYearToDateBs DESC
```

### Customers with balances three or more periods old

```sql
SELECT CustomerCode, CustomerName, Balance1, Balance2, Balance3, BalanceTotal
FROM ARCUST
WHERE Balance3 > 0
ORDER BY Balance3 DESC
```

### Active customers who bought before, but not in six months

```sql
SELECT CustomerCode, CustomerName, DateOfLastSale
FROM ARCUST
WHERE Inactive = False
  AND DateOfLastSale IS NOT NULL
  AND DateOfLastSale < current_date - 180
ORDER BY DateOfLastSale
```

### Sales by month since January, net of credits

```sql
SELECT YEAR(DocumentDate) AS Yr, MONTH(DocumentDate) AS Mo, SUM(ExclusiveAmountBs) AS Sales
FROM INHEAD
WHERE DocumentClass IN ('I', 'C')
  AND PostStatus = 'P'
  AND DocumentDate >= '2026-01-01'
GROUP BY Yr, Mo
ORDER BY Yr, Mo
```

### Invoiced and credited per customer this year

```sql
SELECT CustomerCode,
  SUM(CASE WHEN DocumentClass = 'I' THEN ExclusiveAmountBs ELSE 0 END) AS Invoiced,
  SUM(CASE WHEN DocumentClass = 'C' THEN ExclusiveAmountBs ELSE 0 END) AS Credited
FROM INHEAD
WHERE DocumentClass IN ('I', 'C')
  AND PostStatus = 'P'
  AND DocumentDate >= '2026-01-01'
GROUP BY CustomerCode
ORDER BY Credited
```

Credited comes back negative. Net sales is Invoiced plus Credited.

### Top customers in the last 30 days

```sql
SELECT FIRST 20 CustomerCode, COUNT(*) AS Documents, SUM(ExclusiveAmountBs) AS Sales
FROM INHEAD
WHERE DocumentClass IN ('I', 'C')
  AND PostStatus = 'P'
  AND DocumentDate > current_date - 30
GROUP BY CustomerCode
ORDER BY Sales DESC
```

### Customers with no posted invoice since a date

```sql
SELECT c.CustomerCode, c.CustomerName, MAX(h.DocumentDate) AS LastInvoice
FROM ARCUST c
LEFT OUTER JOIN INHEAD h ON c.CustomerCode = h.CustomerCode AND h.DocumentClass = 'I' AND h.PostStatus = 'P'
WHERE c.Inactive = False
GROUP BY c.CustomerCode, c.CustomerName
HAVING SUM(CASE WHEN h.DocumentDate >= '2026-07-01' THEN 1 ELSE 0 END) = 0
ORDER BY c.CustomerCode
```

The date test sits in the `HAVING`, because `ON` takes equalities only. A customer with no invoice at all has an empty `LastInvoice`.

### Active customers with no posted invoice at all

```sql
SELECT c.CustomerCode, c.CustomerName
FROM ARCUST c
LEFT OUTER JOIN INHEAD h ON c.CustomerCode = h.CustomerCode AND h.DocumentClass = 'I' AND h.PostStatus = 'P'
WHERE c.Inactive = False
  AND h.DocumentID IS NULL
ORDER BY c.CustomerCode
```

A customer with no match has NULL in every `INHEAD` column. Test it with `IS NULL`, never with `= 0` or `= ''`.

### Customers who bought last year but not this year

```sql
SELECT h.CustomerCode, c.CustomerName,
  SUM(CASE WHEN h.DocumentDate < '2026-01-01' THEN h.ExclusiveAmountBs ELSE 0 END) AS LastYearSales
FROM INHEAD h
JOIN ARCUST c ON h.CustomerCode = c.CustomerCode
WHERE h.DocumentClass IN ('I', 'C')
  AND h.PostStatus = 'P'
  AND h.DocumentDate >= '2025-01-01'
GROUP BY h.CustomerCode, c.CustomerName
HAVING SUM(CASE WHEN h.DocumentClass = 'I' AND h.DocumentDate < '2026-01-01' THEN 1 ELSE 0 END) > 0
  AND SUM(CASE WHEN h.DocumentClass = 'I' AND h.DocumentDate >= '2026-01-01' THEN 1 ELSE 0 END) = 0
ORDER BY LastYearSales DESC
```

### Customers over their credit limit, biggest excess first

```sql
SELECT c.CustomerCode, c.CustomerName, c.BalanceTotal, c.CreditLimit, c.BalanceTotal - c.CreditLimit AS OverBy
FROM ARCUST c
WHERE c.CreditLimit > 0
  AND c.BalanceTotal > c.CreditLimit
ORDER BY (c.BalanceTotal - c.CreditLimit) DESC
```

The calculation is repeated in brackets in the `ORDER BY`. `ORDER BY OverBy` can return the rows in the wrong order.

### Unposted invoices and credits

```sql
SELECT DocumentNo, DocumentDate, CustomerCode, ExclusiveAmount
FROM INHEAD
WHERE DocumentClass IN ('I', 'C')
  AND PostStatus = 'U'
ORDER BY DocumentDate
```

### What one customer bought in the last 12 months

```sql
SELECT L.ProductCode, P.Description, SUM(L.QuantitySupplied) AS Qty, MAX(H.DocumentDate) AS LastSold
FROM INHEAD H
JOIN INLINE L ON H.DocumentID = L.DocumentID
JOIN ICPROD P ON L.ProductCode = P.ProductCode
WHERE H.CustomerCode = 'SMITH'
  AND H.DocumentClass IN ('I', 'C')
  AND H.PostStatus = 'P'
  AND H.DocumentDate > current_date - 365
GROUP BY L.ProductCode, P.Description
ORDER BY Qty DESC
```

### Invoice lines for one product

```sql
SELECT FIRST 100 H.DocumentNo, H.DocumentDate, H.CustomerCode, L.QuantitySupplied, L.ExclusiveAmount
FROM INHEAD H
JOIN INLINE L ON H.DocumentID = L.DocumentID
WHERE L.ProductCode = 'ABC123'
  AND H.DocumentClass IN ('I', 'C')
  AND H.PostStatus = 'P'
ORDER BY H.DocumentDate DESC
```

### Products with fewer than 5 in stock

```sql
SELECT ProductCode, Description, QuantityInStock, QuantityOnOrder
FROM ICPROD
WHERE Inactive = False
  AND QuantityInStock < 5
ORDER BY QuantityInStock
```

### Products on back order

```sql
SELECT FIRST 50 ProductCode, SUM(QuantityBackOrdered) AS BackOrdered
FROM OELINE
WHERE QuantityBackOrdered > 0
GROUP BY ProductCode
ORDER BY BackOrdered DESC
```

### Purchase orders still to be received, by supplier

```sql
SELECT CreditorCode, COUNT(*) AS Orders
FROM POHEAD
WHERE DocumentType = 'N'
  AND QuantityOutstandingReceipt > 0
GROUP BY CreditorCode
ORDER BY Orders DESC
```

### Suppliers we owe the most

```sql
SELECT FIRST 20 CreditorCode, CreditorName, BalanceTotalBs
FROM APCRED
ORDER BY BalanceTotalBs DESC
```

### GL movement by account for one month

```sql
SELECT T.AccountCode, A.AccountName, SUM(T.TransactionAmount) AS Movement
FROM GLTRAN T
JOIN GLACCT A ON T.AccountCode = A.AccountCode
WHERE T.TransactionDate >= '2026-09-01'
  AND T.TransactionDate <= '2026-09-30'
GROUP BY T.AccountCode, A.AccountName
ORDER BY T.AccountCode
```
