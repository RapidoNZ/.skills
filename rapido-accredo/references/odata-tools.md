# Accredo tools

Each group below is one area of Accredo. A group has a `_search` tool that lists rows and a `_get` tool that returns one record in full. Rapido switches groups on per company, so you may not have all of them. `whoami` lists the ones you have.

The fields listed are the most the tool asks for. Your Accredo server may not have every field, and fields it does not return are left out. Bank details are never returned. Cost, margin and markup fields appear only if they are switched on for your company and for you.

Every `_search` tool also takes `limit` and `cursor`. See [Getting started](getting-started.md) for paging, dates and limits.

> Signed in through the connector, the `docs` tool shows here which of these groups are switched on for you.

## Customers

Accounts Receivable (AR) customers, also called debtors: contact details, credit limit, aged balances and sales to date. `Balance1`, `Balance2` and `Balance3` are amounts one, two and three or more periods old.

Example prompts:

- "Which customers are over their credit limit?"
- "Show customers in sales person JB's patch with overdue balances."
- "Get customer SMITH's contacts and delivery addresses."

### `customers_search`

List AR customers (debtors) with balances, credit limit and sales to date. Filter by `query` (starts-with on code or name), sales person, customer group, or overdue balances. Inactive customers are left out unless includeInactive is true. Use customer_get for one customer's contacts and delivery addresses.

| Input | Value | Notes |
| --- | --- | --- |
| `query` | text | Starts-with match on the code or the name (case as stored in Accredo). |
| `salesPerson` | text | SalesPersonCode. |
| `group` | text | CustomerGroupCode. |
| `includeInactive` | true or false | Include customers marked Inactive. Default false. |
| `overdueOnly` | true or false | Only customers with a balance 1, 2 or 3 periods old. |

Fields: CustomerCode, CustomerName, TradingName, PhoneNo, EmailAddress, Address1, Address2, Address3, Address4, PostCode, SalesPersonCode, CustomerGroupCode, PriceCode, CreditLimit, StopCredit, Inactive, BalanceCurrent, Balance1, Balance2, Balance3, BalanceFuture, BalanceTotal, SalesYearToDate, SalesLastYear, DateOfLastSale, DateOfLastReceipt, Category1, Category2.

### `customer_get`

One AR customer by CustomerCode, with contacts and delivery addresses when the server provides them. Bank details are never returned.

| Input | Value | Notes |
| --- | --- | --- |
| `customerCode` | text | Exact CustomerCode, e.g. from customers_search. Required. |

## Products

Inventory Control (IC) products: selling prices, stock in hand, allocated, on order and back ordered, sales to date, Information notes, Suppliers (cost fields only when enabled), BarCodes, OtherUOM, Links, Image path/type, and company-specific custom `Z_` fields (`product_get` also returns `meta.customFields` listing the company's custom `Z_` fields, types and max lengths). Mercury sites have no stock locations, so `product_get` returns no location rows there.

Example prompts:

- "Which products from supplier BOLTS are in stock?"
- "What are the price breaks for product WIDGET-10?"
- "List discontinued products that still have stock."

### `products_search`

List inventory products with selling prices and stock quantities. Filter by `query` (starts-with on code or description), stock group, supplier (CreditorCode) or in-stock only. Inactive products are left out unless includeInactive is true. Cost fields appear only if the company has enabled them.

| Input | Value | Notes |
| --- | --- | --- |
| `query` | text | Starts-with match on the code or the name (case as stored in Accredo). |
| `stockGroup` | text | StockGroupCode. |
| `supplier` | text | Main supplier's CreditorCode. |
| `inStockOnly` | true or false | Only products with QuantityInStock above zero. |
| `includeInactive` | true or false |  |

Fields: ProductCode, Description, AlternateCode, BarCode, Unit, StockGroupCode, SalesGroupCode, CreditorCode, Inactive, Discontinued, SellingPrice1, SellingPrice2, SellingPrice3, QuantityInStock, QuantityAvailable, QuantityAllocated, QuantityOnOrder, QuantityOnBackOrder, DateOfLastSale, SalesQuantityYearToDate, SalesValueYearToDate, Category1, Category2.

With cost fields switched on, also: AverageCost, LatestCost.

### `product_get`

One product by ProductCode, with all tabs the server provides: header fields, sell prices, stock by location (Saturn only), Information notes, Suppliers (cost fields only when enabled), BarCodes, OtherUOM, Links, and custom Z_ fields (with meta.customFields listing the company's custom Z_ field schema).

| Input | Value | Notes |
| --- | --- | --- |
| `productCode` | text | Exact ProductCode. Required. |

### Changing sell prices

`product_price_update` changes sell prices for one or more products, one or more price codes at a time. Rapido switches it on per company (group `products_price_write`, opt-in per user); it is off otherwise. Every call passes `rows: [...]` (an array of 1 for a single product, or more where `products_price_batch` is also switched on; pass `batchId` to append more rows before confirming). Call 1 (no `confirmToken`) previews every row against Accredo (before and after, flags big moves) and writes nothing; Call 2 with `batchId` and `confirmToken` writes only after you have said yes.

- A price of 0 or less is refused, and so is a price code Accredo does not have.
- A move bigger than the company's flag level (25% by default) is flagged in the preview.
- A drop bigger than the company's refuse level (90% by default) is refused unless you confirm that one price on its own (`acknowledgeDrop`).
- Before-values are kept so changes can be undone with `batch_revert` (any product changed again since is skipped, never overwritten).

Single-row price updates count against the company's single-edit hourly limit (30 by default).

### Creating products

`product_create` adds one or more new products across every writable Accredo tab. Rapido switches it on per company (group `products_create`, opt-in per user); it is off otherwise. Pass `rows: [...]` (1 row for a single product, or more where `products_create_batch` is also switched on). Call 1 previews every row (checks that each product code is free and 1-28 uppercase letters, digits or `.`, description fits, price codes exist, lookup codes like groups/categories/suppliers/UOM/locations are checked, and `customFields` match the company's `Z_` metadata) and writes nothing; Call 2 with `batchId` and `confirmToken` creates them only after you have said yes.

- **Required:** `productCode`, `description`.
- **Product header:** `details`, `alternateCode`, `unit`, `baseUOMCode`, `saleUOMCode`, `purchaseUOMCode`, `manufactureUOMCode`, `stockGroup`, `salesGroup`, `gstCode`, `discountScheduleCode` (0-9), `creditorCode`, `leadTime`, `backOrder`, `commissionPercentage`, `nonDiminishing`, `manuallyCosted`, `componentMode` (`None`, `Automatic Kitset`, `Manual Kitset`, `Manufacture`), `weight`, `volume`, `comment`, `barCode`, `inactive`, `allowInactive`, `discontinued`, `category1`, `category2`, `duty`, `minimumQuantity`, `maximumQuantity`, `expenseCode`, `serialTracked` (`None`, `Sale`, `Purchase`), `lotTracked`.
- **Information tab:** `information: { text, contentType?: "Text" | "Markdown" | "Html" }`.
- **Supplemental tab:** `jcTransactionType`, `costCentreCode`, `componentCode`, `suppliers` (`[{ creditorCode, vendorsCode?, leadTime?, leadTimeUnit?, minimumOrderQuantity?, comment?, ...cost fields }]`), `barCodes` (`[{ barCode, creditorCode?, customerCode?, uomCode?, comment? }]`).
- **Image & Links tabs:** `imagePath`, `imageType` (`File` or `Web`), and `links` (`[{ linkType, filePath, reference?, comment?, category1?, category2?, inactive? }]`).
- **Prices, UOMs & Locations:** `prices` (`[{ priceCode, price }]`), `otherUOM` (`[{ uomCode, multiplier?, comment? }]`), and `locations` (`[{ locationCode, binCode?, minimumQuantity?, maximumQuantity? }]`, Saturn only).
- **Custom tab (`Z_` fields):** `customFields: { "Z_Field": value }` — discovered dynamically per company from Accredo `$metadata` and sample products; call `product_get` first to see valid `Z_` fields, types and max lengths.
- **Cost fields (gated):** `standardCost`, `latestCost`, `averageCost`, and supplier cost/discount fields (`supplierCost`, `supplierDiscount`, `additionalCostBs`, `supplierStandardCost`, `supplierStandardDiscount`, `supplierCostDate`, `supplierStandardCostDate`) are only accepted when cost fields are switched on for the company (`exposeCost`) and for the user (`costEnabled`).
- Single-row creates count against the company's single-create hourly limit (20 by default).

### Updating products

`product_update` edits existing products across every writable Accredo tab — all Product header fields, `information`, `imagePath`/`imageType`, `links`, Supplemental (`jcTransactionType`, `costCentreCode`, `componentCode`, `suppliers`, `barCodes`), `otherUOM`, `locations` (Saturn only), sell `prices`, company-specific `customFields` (`Z_*`), and cost fields (`standardCost`, `latestCost`, `averageCost`, supplier costs — only when `exposeCost` is on for the company and cost is on for the user). Off by default (`products_update` for 1 row; `products_update_batch` + batch limits for >1 row; opt-in per user). Call 1 previews before and after for every changed field (listing any explicit removals separately) and writes nothing; Call 2 with `batchId` and `confirmToken` PATCHes changed fields with `If-Match` etag. All child lists merge by key (`prices` by `priceCode`, `locations` by `locationCode`, `suppliers` by `creditorCode`, `barCodes` by `barCode`, `otherUOM` by `uomCode`, `links` by `linkId`): **omitted = kept; `[]` = no change; removals only via `remove`** (`remove: { suppliers?, barCodes?, otherUOM?, links? }`). Removals are bound to the previewed row values so a row changed in Accredo before confirm is never removed. Old values (including removed child rows, unmodelled supplier fields, and custom fields) are stored so updates can be undone with `batch_revert` (records changed again externally since are skipped). Note: dependent tracking sub-fields (`ExpiryDateTracked`, `GenerateLotNos`, `SerialNoLength`, `LotNoLength`, etc.) are read-only in Accredo OData and cannot be modified via the API.

### Deleting products

`product_delete` permanently deletes unused products from Accredo. Off by default (`products_delete` for 1 row; `products_delete_batch` + batch limits for >1 row; opt-in per user). Call 1 pre-checks `CanDelete` on every product — products with transactions are refused with a clear message suggesting `inactive: true` via `product_update` instead — and warns plainly that deletion is permanent and **cannot be reverted**. Call 2 with `batchId` and `confirmToken` deletes them.

### Multi-row batches, status and revert

Every array-input write tool uses the same batch engine underneath:

- Sending 1 row needs only the tool's single group (`products_create`, `products_price_write`, etc.). Sending more than 1 row (or appending rows with `batchId`) also needs the matching `*_batch` group and a company plan with batch limits (500 rows a batch and 2,000 rows a day by default on Batch tier).
- Small confirmed runs (up to 100 rows) finish inside the confirm call and return every row's result immediately. Bigger runs execute in the background in chunks of 50 (via MCP Tasks where the client supports it, or `batch_status` otherwise); a row that fails is reported with the reason and the rest carry on.
- One batch runs at a time per company. If Rapido restarts mid-batch, the batch carries on; rows already written are never written twice.
- Before writing, Rapido checks that the Accredo user still has the right. If it cannot tell, the batch stops before writing anything and you can resume it later with the same `confirmToken`.
- `batch_revert` prepares a revert preview for a finished revertable batch (price updates, etc.), then writes on Call 2 with the revert `batchId` and `confirmToken`. Any record changed again since is skipped, never overwritten.
- Batches and their rows are kept 30 days. Admins can see recent batches in the Hub, under Activity.

No write tool emails or prints anything in Accredo, and there is no file upload: rows come from the chat. No write tool posts anything either, with three exceptions (all off by default): `ap_invoice_create` and `ap_credit_create` put supplier invoices and credit notes straight into the live AP ledger, because Accredo has no draft for them; `ar_credit_create` does the same with customer credit notes in the AR ledger; and `remittance_allocate` makes live AR allocations.

### Creating and updating customers

- `customer_create` adds one or more new customers (`ARCustomer`). Off by default (`customers_create` for 1 row; `customers_create_batch` + batch limits for >1 row; opt-in per user). Call 1 previews every row and checks codes are free; Call 2 writes with `batchId` and `confirmToken`. When the person also has `customers_search` (customer reads), Call 1 searches Accredo for likely duplicates by name, email and phone on previews of up to 20 rows; without it the duplicate search is skipped and the preview says so.
- `customer_update` edits existing customers (`PATCH ARCustomer` + `If-Match` etag). Off by default (`customers_update` / `customers_update_batch`, opt-in per user). Call 1 shows before and after for every changed field; Call 2 writes. Old values are stored so changes can be undone with `batch_revert`.
- Credit limit (`creditLimit`), price list (`priceList`), and payment terms (`paymentTerms`) are each behind their own company switch (`customerFields`, all OFF by default).

### Creating sales orders, quotes and draft invoices

- `sales_order_create` (`sales_orders_write`): creates a sales order (`OEOrder`), 1 per call via `rows: [...]`. **Allocates stock at once.**
- `quote_create` (`quotes_write`): creates a sales quote (`INInvoice` with `DocumentClass: "Quote"`), 1 per call via `rows: [...]`. Gets its quote number immediately and **does not allocate stock**.
- `invoice_create` (`invoices_write`): creates an **unposted draft invoice** (`INInvoice`), 1 per call via `rows: [...]`. **Allocates stock at once.** Rapido never posts invoices — a person posts the draft in Accredo.
- Branch, department and line location default from the company's sales defaults (`salesDefaults`) when omitted.
- `documentDate` defaults to today (NZ time) when omitted, fixed at preview: confirming after midnight still uses the preview's date.
- Each document is stamped with an `InternalReference` tied to its batch row. If Accredo does not answer the create clearly (a 5xx or timeout), Rapido looks the document up by that reference instead of sending it again: found means created, not found means failed and safe to try again.
- If that lookup also fails, the row fails with an unclear outcome: the document may or may not be in Accredo. Until it is checked, the same tool refuses the same document (same customer, lines and details, codes compared in any case, whatever its document date) with `outcome_unknown`, at preview and at confirm, including another preview already waiting. Check `orders_search` (sales orders) or `invoices_search` (quotes and invoices) first; only if it is not there, preview again with `checkedNotCreated: true` on the row. A row still marked as sending, as a crash mid-write leaves it, blocks the same way.

### Creating supplier invoices and credit notes

- `ap_invoice_create` (`ap_invoices_write`) and `ap_credit_create` (`ap_credits_write`) enter one supplier bill or credit note per call as an AP transaction (`APTransaction`, `TransactionType` `Invoice` or `Credit`). Both are off by default and opt-in per person.
- Unlike sales invoices, **an AP transaction is live in the AP ledger as soon as it is created**: Accredo has no draft. A person can still change or delete it in Accredo.
- A row is `{ creditor, reference, totalAmount, lines: [{ analysisCode, amount, gstCode?, narration?, branch?, department? }], transactionDate?, dueDate?, branch?, department?, comment?, narration? }`. `reference` is the supplier's own document number; `totalAmount` is the total including GST as printed; line `amount`s exclude GST. Leave `gstCode` out to use the analysis code's own GST code. Branch and department default from the creditor.
- Credit notes take **positive** amounts, as printed. Accredo records them as credits (shown negative in transaction lists). A credit is left unallocated unless `allocateTo` is given; otherwise a person allocates it to invoices in Accredo.
- `ap_credit_create` takes an optional `allocateTo`: `{ "transactionId": 972 }` or `{ "reference": "<supplier invoice no>" }`, naming one supplier invoice. Call 1 checks that it is an invoice (not a credit), of the same creditor, in the same currency, that the creditor is in the company's own currency (a foreign-currency credit is refused with `allocateTo` until foreign-currency allocation is proven; leave `allocateTo` out and allocate it in Accredo), and that its outstanding balance covers the **whole** credit; partial allocation is refused (allocate in Accredo instead). By reference it must match exactly one invoice of that creditor. The preview shows the plan under `transaction.allocation` (invoice, amount, date, outstanding before and after). The allocation is dated on the later of the credit's and the invoice's dates, which must be in an open AP period.
- On Call 2 Rapido checks the invoice again, creates the credit, then makes one `APAllocateTransactions` call (`CreditID` = the new credit, `DebitID` = the invoice). If the invoice no longer has enough outstanding at that point, the credit is not created. `after.allocation.status` is `allocated` (with `allocationId`), `failed` (with `reason`), `unknown`, or `not_attempted`. In every case but `allocated` the row is still `created` and its message says the credit is in Accredo **unallocated**: allocate it in Accredo and do not create it again. Rapido never re-sends an allocation: an unclear answer is checked in `APAllocation`, and if that check fails too the outcome is `unknown`. Previewing the same credit again shows it as skipped, with how much of it is still unallocated, and writes nothing. If the create itself got an unclear answer and was found afterwards, Rapido does not allocate it (`not_attempted`).
- Amounts must be in exact cents (a plain number with at most 2 decimal places); anything else, such as `0.30000000000000004` or `5e-324`, is refused rather than rounded.
- Call 1 checks the creditor, the analysis codes, the GST rates on the date, that the date is in an open AP period, and that the lines plus GST add up to the total. If Accredo cannot say which AP periods are open, the row is refused rather than the check skipped. Accredo rounds GST on each GST code's total, not per line, to the cent with an exact half cent going up (so 0.045 is 0.05 and -0.045 is -0.04, as checked on Rapido's test company), and Rapido works in whole cents the same way. A gap of up to 0.02 gets a GST-exempt (`E`) rounding line on the biggest line's analysis code, flagged in the preview; a bigger gap is refused with both totals.
- When the creditor's currency is not the company's own, the preview warns plainly: the amounts are taken in the creditor's currency and Accredo converts them.
- Zero-width and bidi control characters (U+200B to U+200F, U+202A to U+202E, U+2060 to U+2069 and U+FEFF) are removed from `reference` and `allocateTo.reference` before anything is checked or sent: they are invisible, so a reference carrying one would look like another in Accredo. A reference that is nothing but those characters is refused.
- The same creditor and reference is never created twice. References are compared ignoring letter case, spacing (including non-breaking spaces), zero-width characters and Unicode width; apart from the invisible characters above, the reference sent is kept exactly as given. Call 1 shows an existing one with the same total as skipped (with its `TransactionID`); one with the same reference but another total is refused as unclear, never treated as already created. Rapido checks again right before it writes and the Call 2 write is refused if the document it would send now differs from the preview (GST codes, rates, rounding line, period) or, with `allocateTo`, if the invoice or the allocation date or amount would differ (for example the reference now names another invoice). The same reference on the other type (an invoice and a credit note) is refused.
- Call 1 also flags a **possible duplicate**: a transaction of the same creditor and type, for the same total, within 7 days of the date, under another reference.
- Before sending, Rapido records a claim on the creditor, reference and type, unique per company, so two batches (even from different people) can never both send the same supplier document.
- `transactionDate` defaults to today (NZ time), fixed at preview. If Accredo does not answer the create clearly, Rapido looks it up by creditor and reference instead of sending it again. Only a match with the same type and total counts as created. If the lookup finds nothing, finds another total, or fails, the outcome is unclear (Accredo may still be finishing it), and the same document is refused until it is checked with `transactions_search` and previewed again with `checkedNotCreated: true`.
- On success the row's `after` has the `transactionId` Accredo gave, with the creditor, reference, date, period, total, GST and lines, so a client can show what went in.

### Creating customer credit notes

- `ar_credit_create` (`ar_credits_write`, off by default, opt-in per person) enters one customer credit note per call as an AR transaction (`ARTransaction`, `TransactionType` `Credit`). It runs on the same engine as `ap_credit_create`, so everything in the section above holds, with the customer in place of the creditor and the AR ledger, AR periods (`FirstUserPeriod`/`LastUserPeriod` for module `AR`) and AR rights in place of AP ones.
- **It is live in the AR ledger as soon as it is created**: Accredo has no draft. A person can still change or delete it in Accredo.
- A row is `{ customer, reference, totalAmount, lines: [{ analysisCode, amount, gstCode?, narration?, branch?, department? }], transactionDate?, dueDate?, branch?, department?, comment?, narration?, allocateTo?, checkedNotCreated? }`. `analysisCode` is an AR sales group (`ARSalesGroup`, for example `FURN`); leave `gstCode` out to use that code's own GST code. Amounts are **positive**; Accredo records a credit (shown negative in transaction lists). Branch and department default from the customer.
- Optional `allocateTo` (`{ "transactionId": 847 }` or `{ "reference": "<invoice no>" }`) names one open invoice of the same customer. As with supplier credits: the whole credit only, never more than the invoice's outstanding, the company's own currency only (a foreign-currency customer is refused with `allocateTo`), dated on the later of the two dates in an open AR period. After the create Rapido makes one `ARAllocateTransactions` call (`CreditID` = the new credit, `DebitID` = the invoice). A failed allocation leaves the credit created and unallocated, and the row says so; Rapido never creates it again.
- Rapido never reads `ARAllocation` (on the test company a filtered read of it crashed the Accredo worker). After an unclear allocation answer it reads both transactions' unallocated amounts instead: the credit at 0 and the invoice down by exactly the amount means it was made; both unchanged means it was not; anything else is `unknown`. It never sends the allocation again.
- A customer whose Accredo record has `AutoAllocate` set may have the new credit allocated by Accredo itself. If that happens before Rapido's own allocation, Accredo refuses Rapido's (the credit no longer has the amount unallocated), and the row says the credit is not allocated by Rapido: check it in Accredo.
- The same customer and reference is never created twice (checked at preview, again right before the write, and held by a claim unique per company that never collides with a supplier document of the same code and reference).

### Matching and allocating customer remittances

- `remittance_match` (`remittances`, read only) and `remittance_allocate` (`remittances_write`, opt-in per person) take a customer's remittance advice as Claude reads it from a PDF or an email: `{ customer, paymentDate, total, lines: [{ reference, amount, transactionId? }], credits?: [{ reference, amount, transactionId? }] }`. `customer` is the CustomerCode or the name on the remittance. Amounts are positive and in exact cents, credit notes too.
- The customer is found by code first, then by name (ignoring case, punctuation and Ltd/Limited). If the name gives several customers or none, the invoice numbers decide: the one customer that owns the most of them, and only if no other owns as many. The result says how the customer was found; `remittance_allocate` needs one clear customer.
- Each line is matched to the customer's AR transactions by reference, ignoring case, spacing and invisible characters. Failing that, loosely: letters and digits only, with a document prefix (INV, Invoice No, CN, CR, ...) and leading zeros taken off when digits follow, so `INV-0100414` matches `100414`. A loose match says so. Lines naming the same invoice are added together. Of two invoices with the same reference, the one still open is used; if both are open the line is `ambiguous` (pass `transactionId`).
- Each line gets a status: `exact` (pays what is outstanding), `short` (pays less: the rest stays owing), `over` (pays more: only what is outstanding is allocated), `already_paid`, `not_found`, `ambiguous`, `wrong_type` (the reference is a credit note or receipt) or `other_customer` (the reference belongs to someone else). Credit notes get the same, with `already_allocated`. `issues` lists every mismatch in plain words, including when the lines less credits do not add up to the total.
- `receipts` lists the customer's unallocated bank receipts (AR Receipts), best fit first: `exact` is the same amount as the total, untouched, dated within 7 days of the payment date; then same amount, then near the date. Rapido never picks the receipt itself: the user does, and passes its `receiptId` to `remittance_allocate`.
- `remittance_allocate` plans one `ARAllocateTransactions` call per pair (`CreditID` = the receipt or credit note, `DebitID` = the invoice, as on Rapido's test company): credit notes first, in remittance order, then the receipt pays what is left of each line. An invoice never gets more than the line pays or more than it owes. If the receipt does not have enough unallocated for everything asked of it, nothing is allocated. Lines not found or already paid are left out. Allocations are dated on the later of their two transactions (or `allocationDate`, which may not be earlier), in an open AR period. At most 100 allocations; only in the company's own currency (a foreign-currency customer or receipt is refused until proven).
- Call 1 writes nothing and shows every allocation with each invoice's outstanding before and after. Call 2 reads every balance again and refuses if anything changed since the preview. Before the first allocation it records a claim on every pair, unique per company: a pair Rapido has allocated is never sent again, so running the same remittance twice allocates nothing more, and two people confirming at once cannot both allocate.
- Allocations go one at a time and stop at the first problem. The row lists each allocation as `allocated` (with `allocationId`), `failed` (with `reason`), `unknown` or `not_sent`, and the message says exactly which were made (`PARTLY DONE: 2 of 4 ...`). Those stay in Accredo; run `remittance_match` again and preview the rest. When Accredo does not answer clearly, Rapido reads both transactions' unallocated amounts instead of sending again: both lower by exactly the amount means it was made; both unchanged after an error answer means it was not; anything else is `unknown`, and that pair is refused until the user checks Accredo and previews again with `checkedNotAllocated: true`. Rapido does not read `ARAllocation`: on the test company a filtered read of it crashed the Accredo worker.

### Accredo rights for these tools

The Accredo API user needs:
- **Create products:** Control, not Write, on Inventory Control > Products. Write lets the user edit products but not add them.
- **Update products:** Write on Inventory Control > Products (plus Write on Sell Prices or Cost Prices if changing prices or costs).
- **Delete products:** Control, not Write, on Inventory Control > Products.
- **Change sell prices:** Write on Inventory Control > Products and on Inventory Control > Products > Sell Prices.
- **Create customers:** Control, not Write, on Accounts Receivable > Customers (required, though not sufficient alone on our test system; further permission not yet isolated).
- **Update customers:** Write on Accounts Receivable > Customers (plus Write on Credit Limits, Price Lists or Payment Terms if enabled).
- **Create sales orders:** Write on Order Entry > Orders.
- **Create quotes:** Write on Invoicing > Quotes.
- **Create draft invoices:** Write on Invoicing > Invoices (never posts).
- **Create supplier invoices or credit notes:** Write on Accounts Payable > Transactions. Allocating a credit with `allocateTo` uses Accredo's `APAllocateTransactions`; which right Accredo checks for it is not yet confirmed. If the API user lacks it, the credit is still created and Rapido says it is unallocated.
- **Create customer credit notes:** Write on Accounts Receivable > Transactions (the probe sends a credit for a customer that cannot exist; the read-only refusal text is assumed from the other modules, as the test company's API user has full rights).
- **Allocate customer remittances:** Write on Accounts Receivable > Transactions (assumed from the other modules; the test company's API user has full rights). Matching needs read access to AR transactions and customers only.
- **Create, update or delete special pricing rules:** Special Prices access.

Rapido checks the right before the first write with a record Accredo refuses, so nothing is created. If the right is missing, the tool says so in plain words.

## Invoices

Invoicing System (IN) sales invoices and credits. `DocumentNo` is the printed number; `DocumentID` is the key that `invoice_get` takes. Posted invoices are in the AR ledger; unposted ones can still change.

Example prompts:

- "List invoices to SMITH since 1 July."
- "Show unposted invoices from this week."
- "Get the lines on the invoice for customer order PO-4471."

### `invoices_search`

List AR sales invoices and credits by date. Defaults to the last 90 days and to Invoice and Credit documents; the range can be at most 366 days. Filter by customer, document class, post status, order number or sales person. Deleted documents are left out unless includeDeleted is true (on servers with named statuses). Use invoice_get with the DocumentID for the lines.

| Input | Value | Notes |
| --- | --- | --- |
| `customer` | text | CustomerCode. |
| `from` | date, YYYY-MM-DD | First date, inclusive, YYYY-MM-DD. |
| `to` | date, YYYY-MM-DD | Last date, inclusive, YYYY-MM-DD. |
| `documentClass` | list of `Invoice`, `Credit`, `Quote`, `Standing Invoice` | Default Invoice and Credit. |
| `postStatus` | one of `Unposted`, `Open`, `Posted` |  |
| `includeDeleted` | true or false | Include documents marked Deleted. Default false. |
| `orderNo` | text | The customer's order number on the invoice. |
| `salesPerson` | text |  |

Fields: DocumentID, DocumentNo, DocumentClass, DocumentDate, DueDate, CustomerCode, CustomerName, OrderNo, InternalReference, PostStatus, ExclusiveAmount, GstAmount, GrossAmount, CurrencyCode, SalesPersonCode, PeriodName.

### `invoice_get`

One AR invoice or credit by DocumentID, with its lines, and actions: what the invoice viewer offers this user (PDF).

| Input | Value | Notes |
| --- | --- | --- |
| `documentId` | number | Accredo DocumentID (an integer, not the printed document number). Required. |

## Sales orders

Order Entry (OE) sales orders, packing slips and back orders. By default the list leaves out orders that are fully processed. `OrderNo` is the customer's own reference; `DocumentID` is the order's key.

Example prompts:

- "Which open orders are due for delivery this week?"
- "Show back orders for customer SMITH."
- "What lines are on order 10234?"

### `orders_search`

List sales orders (OE) by date. Defaults to the last 90 days and to orders that are not Processed; the range can be at most 366 days. Filter by customer, status, document class or order number. Use order_get with the DocumentID for the lines.

| Input | Value | Notes |
| --- | --- | --- |
| `customer` | text |  |
| `from` | date, YYYY-MM-DD | First date, inclusive, YYYY-MM-DD. |
| `to` | date, YYYY-MM-DD | Last date, inclusive, YYYY-MM-DD. |
| `status` | list of `Unprocessed`, `Open`, `Processed` | Default Unprocessed and Open. |
| `documentClass` | list of `Order`, `Packing Slip`, `Back Order`, `Standing Order` |  |
| `orderNo` | text |  |

Fields: DocumentID, OrderNo, DocumentClass, DocumentDate, DeliveryDate, CustomerCode, CustomerName, PostStatus, GrossAmountOrdered, ExclusiveAmountOrdered, ExclusiveAmountInvoiced, InternalReference, SalesPersonCode, InvoiceID.

### `order_get`

One sales order by DocumentID, with its lines.

| Input | Value | Notes |
| --- | --- | --- |
| `documentId` | number | Accredo DocumentID (an integer, not the printed document number). Required. |

## Purchase orders

Purchase Order (PO) documents to suppliers. `outstandingOnly` keeps orders that still have goods to be received.

Example prompts:

- "Which purchase orders are still waiting on stock?"
- "List orders to supplier BOLTS this quarter."
- "What did we order on purchase order 5512?"

### `purchase_orders_search`

List purchase orders (PO) by date. Defaults to the last 90 days; the range can be at most 366 days. Filter by supplier (CreditorCode), status, document class, or only orders with quantity still to be received. Use purchase_order_get with the DocumentID for the lines.

| Input | Value | Notes |
| --- | --- | --- |
| `supplier` | text | CreditorCode. |
| `from` | date, YYYY-MM-DD | First date, inclusive, YYYY-MM-DD. |
| `to` | date, YYYY-MM-DD | Last date, inclusive, YYYY-MM-DD. |
| `status` | list of `Unprocessed`, `Open`, `Processed` |  |
| `outstandingOnly` | true or false | Only orders with QuantityOutstandingReceipt above zero. |
| `documentClass` | list of `Order`, `Quotation`, `Standing Order` |  |

Fields: DocumentID, DocumentNo, DocumentClass, DocumentDate, DateRequired, DateExpected, CreditorCode, CreditorName, PostStatus, OrderedAmount, ReceiptedAmount, InvoicedAmount, QuantityOutstandingReceipt, OutstandingAmountReceipt, InternalReference, CurrencyCode.

### `purchase_order_get`

One purchase order by DocumentID, with its lines, and actions: what the purchase order card offers this user (edit, PDF, locked lines).

| Input | Value | Notes |
| --- | --- | --- |
| `documentId` | number | Accredo DocumentID (an integer, not the printed document number). Required. |

### Creating a purchase order

`purchase_order_create` writes to Accredo. Rapido switches it on per company (group `purchase_orders_write`, opt-in per user); it is off otherwise. Like the other write tools, it takes `rows: [...]` (1 purchase order per call) and works in two calls:

1. **Call 1 — Preview** (`rows: [{ supplier, lines, ... }]`, no `confirmToken`): checks the supplier and every product in Accredo and returns the order exactly as it would be created, with a `batchId` and `confirmToken`. Nothing is written.
2. **Call 2 — Confirm** (`batchId` and `confirmToken`): creates the order. The assistant should only do this after you have seen the preview and said yes.

The token lasts 30 minutes, works for that exact order and that person only, and creates one order: calling again with the same token returns the order already created. If the order changes, preview it again. If Accredo does not answer clearly, the tool says `outcome_unknown` and will not try again with that token, or create the same order with a new one, until someone has checked `purchase_orders_search` for that supplier on the order's date and found nothing (then preview again with `checkedNotCreated: true` on the row). Each person can make a set number of single creates an hour: the company's limit, 20 by default. Purchase orders and other single creates, such as new products, share that one count.

Lines (up to 100), in order, are any mix of:
- **Product lines**: product code, quantity, and optionally unit cost, location and description.
- **Description-only lines**: description, quantity and unit cost with no product code, for new ranges that have no product in Accredo yet. Use these rather than a placeholder code such as MISC.
- **Text lines**: a heading, spec or note with no quantity or cost (for example "LOCKABLE ZIPS"), or an empty one for a blank spacer line.

Accredo holds 60 characters per line description and 30 in the order comment. Longer descriptions and text carry on over extra text lines underneath, broken between words, and a comment over 30 characters goes on text lines at the top of the order, so nothing gets cut off. The preview shows the lines exactly as Accredo will get them.

Suppliers that trade in a foreign currency get an exchange rate on every order. If you give one (`exchangeRate`, written the way Accredo shows it: units of the supplier's currency per 1 unit of your own, e.g. 0.56 for NZD to USD), that rate is used. Leave it out and Rapido uses Accredo's current purchasing (BUY) rate for the order date. The preview shows the currency, the rate and where it came from. If Accredo has no rate on file for that date, the order is refused and you are asked for a rate; it is never sent as 0. A given rate outside the limits set on the currency in Accredo, or more than 1.5 times off Accredo's own rate (usually a rate typed upside down, like 1.78 for 0.56), is refused. If Accredo's rate changes between the preview and the create, preview again. Orders to suppliers in your own currency work as before, with no rate sent.

Other fields: supplier (CreditorCode) and optionally the order date (`documentDate`, default today in New Zealand; it must fall in a period Accredo has open for purchase orders), the date required, default location, branch, the PO number (`poNumber`), your reference and a comment. If the company needs an authorisation code on every order, Rapido sets it for the company; the assistant cannot choose one. Accredo fills everything else from the supplier and product, as it does when you key an order in.

**PO number.** Leave `poNumber` out and Accredo numbers the order itself. If your Accredo makes you type the PO number when you key an order in, Rapido can switch PO numbers on for your company; then give the number here (up to 30 characters, e.g. `MG081126`). The assistant should only use a number you gave it. The preview checks the number is not already on an order in Accredo (`po_number_in_use`); if it is on an order to the same supplier, that may be this order created earlier, so check it before picking another number. Accredo also refuses a used number on create when it requires unique numbers. If PO numbers are not switched on, or Accredo will not let Rapido's Accredo user set them, the tool says `po_number_not_allowed`.

Example prompts:

- "Draft a purchase order to BOLTS for 20 of P100 and 5 of P200, needed by Friday."
- "Reorder everything from supplier BOLTS that is below minimum stock." (the assistant previews it first)

### Editing a purchase order

`purchase_order_update` changes an open purchase order. Rapido switches it on per company (group `purchase_orders_edit`, opt-in per user), separately from creating orders; it is off otherwise, and it also needs you to be able to read purchase orders (`purchase_order_get`). Like the other write tools, it takes `rows: [...]` (1 purchase order edit per call) and works in two calls: **Call 1** (`rows: [{ documentId, ... }]`, no `confirmToken`) reads the order from Accredo and shows it before and after the edit, with a `batchId` and `confirmToken`, and writes nothing; then **Call 2** (`batchId` and `confirmToken`) applies the edit, only after you have said yes.

What it can change:
- **The order:** date required, comment (up to 30 characters; `""` clears it), your reference, and the exchange rate on an order in a foreign currency (checked like a rate on create).
- **Lines,** each named by its line ID (`lineId`, shown by `purchase_order_get` and the preview), never by its position: change the quantity, unit cost or description; remove a line; add product, description-only or text lines at the end of the order. Long text in new lines carries on over extra text lines as on create; a changed description can only carry on if it is on the last line, otherwise keep it to 60 characters.

What it will not do:
- Change the supplier or the PO number.
- Edit an order that is complete (processed) or deleted.
- Change, remove or move a line that has goods shipped, received or invoiced against it, or change the exchange rate once any line has.
- Leave the order with no line being ordered.
- Overwrite someone else's change. The token is tied to the order's revision in Accredo. If anyone changes the order after the preview, the update is refused (`changed_since_preview`): preview again.

**New lines go at the end.** Accredo always adds new lines at the bottom of an order, and putting one higher up would mean deleting and re-adding the lines below it, which loses details Accredo will not take back (such as line details, analysis code, sell price or lot number). So Rapido never does that: every line that stays on the order is changed in place and keeps its line ID, and asking for a new line mid-order is refused (`bad_input`). To insert a line mid-order, do it in Accredo.

**Checked after the edit.** After every edit that touches lines, Rapido reads the order back and compares each line with what it planned. The reply has `verified: true` when everything matches. If anything differs, `verified` is false, `warnings` lists what differs, and the assistant should show you that and ask you to check the order in Accredo rather than say it worked.

**From the purchase order card.** In Claude and ChatGPT, `purchase_order_get` shows the order as a card, and its reply has `actions`: whether you may edit this order (`edit`, with `editNote` saying why not when the order is not open), which lines are locked (`lockedLines`), whether the PDF is available (`pdf`) and whether costs are shown (`pricesShown`). The card's Edit button builds the same `purchase_order_update` call the assistant would make. It runs Call 1 and shows the preview, and runs Call 2 only when you click Confirm, so every check above still applies. The card hides Edit when you cannot edit purchase orders or the order is not open, and offers cost edits only where costs are shown. Where costs are not shown, the card shows no line amounts or money totals either. A field your Accredo permissions withhold (listed in `meta.withheld`) shows as "Withheld", never as zero. The invoice view works the same way, and its reply's `actions.pdf` says whether it can offer the PDF.

**Linked lines.** If you change or remove a line that is linked to another document (such as a sales order), the preview warns you before you confirm.

The token lasts 30 minutes and makes one edit. Calling confirm again with it does not edit twice. If Accredo does not answer clearly (`outcome_unknown`), check the order with `purchase_order_get` before doing anything else, then preview again with `checkedNotApplied: true` on the row only if the edit is not there. Each person can make a set number of single edits an hour: the company's limit, 30 by default. Purchase order edits and other single edits, such as price updates, share that one count.

Example prompts:

- "On PO 500269 change the quantity of the wheels to 12 and remove the heading line."
- "Add a line 'FRAGILE - HANDLE WITH CARE' under the first item on purchase order 500269."

## Shipments

Accounts Payable (AP) shipments: goods received and supplier invoices matched to purchase orders. A shipment can be received, invoiced, both or neither yet.

Example prompts:

- "Which shipments have been received but not invoiced?"
- "Show shipments for purchase order 5512."

### `shipments_search`

List AP shipments (goods received and supplier invoices against purchase orders) by date. Defaults to the last 90 days; the range can be at most 366 days. Filter by supplier, receipt or invoice status, document class or purchase order number.

| Input | Value | Notes |
| --- | --- | --- |
| `supplier` | text | CreditorCode. |
| `from` | date, YYYY-MM-DD | First date, inclusive, YYYY-MM-DD. |
| `to` | date, YYYY-MM-DD | Last date, inclusive, YYYY-MM-DD. |
| `receiptStatus` | one of `Unposted`, `Posted`, `Not Applicable` |  |
| `invoiceStatus` | one of `Unposted`, `Posted`, `Not Applicable` |  |
| `documentClass` | list of `Shipment`, `Invoice Only`, `Receipt Only` |  |
| `orderNo` | text | A purchase order number that appears in OrderNos (starts-with). |

Fields: DocumentID, Reference, DocumentClass, DocumentDate, CreditorCode, CreditorName, OrderNos, ReceiptStatus, ReceiptDate, InvoiceStatus, InvoiceDate, InvoiceReference, ShipmentAmount, ShipmentGross, CurrencyCode, PostStatus.

### `shipment_get`

One AP shipment by DocumentID, with its lines. Landed-cost lines appear only if the company has enabled cost fields.

| Input | Value | Notes |
| --- | --- | --- |
| `documentId` | number | Accredo DocumentID (an integer, not the printed document number). Required. |

## Suppliers

Accounts Payable (AP) creditors, also called suppliers: contact details, aged balances and purchases to date.

Example prompts:

- "Which suppliers do we owe the most?"
- "Find suppliers whose name starts with Pacific."

### `creditors_search`

List AP creditors (suppliers) with balances and purchases to date. Filter by `query` (starts-with on code or name), creditor group, or only suppliers we owe money to. Bank details are never returned.

| Input | Value | Notes |
| --- | --- | --- |
| `query` | text | Starts-with match on the code or the name (case as stored in Accredo). |
| `group` | text | CreditorGroupCode. |
| `includeInactive` | true or false |  |
| `owingOnly` | true or false | Only creditors with a BalanceTotal above zero. |

Fields: CreditorCode, CreditorName, PhoneNo, EmailAddress, CreditorGroupCode, CurrencyCode, Inactive, BalanceCurrent, Balance1, Balance2, Balance3, BalanceTotal, PurchasesYearToDate, PurchasesLastYear, DateOfLastPayment, Category1, Category2.

### `creditor_get`

One AP creditor by CreditorCode, with contacts. Bank details are never returned.

| Input | Value | Notes |
| --- | --- | --- |
| `creditorCode` | text | Exact CreditorCode. Required. |

## Ledger transactions

One tool covers three ledgers. Set `ledger` to `ar` for customer transactions, `ap` for supplier transactions or `gl` for the general ledger.

- AR and AP default to the last 90 days. `account` is a CustomerCode or CreditorCode.
- GL needs `from` and `to`, at most 92 days apart, and returns at most 50 rows a page. `account` is a GL AccountCode; `sourceModule` is a two-letter module code such as `IN` or `AP`.
- `transaction_get` returns one transaction. AR and AP transactions include their dissection, the split of the amount across GL accounts.

Example prompts:

- "Show unallocated receipts from customers this month."
- "List payments to supplier BOLTS since April."
- "GL transactions on account 4000 for September."

### `transactions_search`

List AR (customer), AP (supplier) or GL (general ledger) transactions by date. `ledger` picks which. AR and AP default to the last 90 days (at most 366). GL needs both from and to, at most 92 days apart, and returns at most 50 rows a page. `account` is a CustomerCode (ar), CreditorCode (ap) or GL AccountCode (gl). `type` is Invoice, Credit, Receipt or Journal for AR and Invoice, Credit, Payment or Journal for AP.

| Input | Value | Notes |
| --- | --- | --- |
| `ledger` | one of `ar`, `ap`, `gl` |  Required. |
| `account` | text |  |
| `from` | date, YYYY-MM-DD | First date, inclusive, YYYY-MM-DD. |
| `to` | date, YYYY-MM-DD | Last date, inclusive, YYYY-MM-DD. |
| `type` | one of `Invoice`, `Credit`, `Receipt`, `Payment`, `Journal` | AR or AP only. |
| `reference` | text | Exact Reference. |
| `unallocatedOnly` | true or false | AR or AP only: transactions with an unallocated amount. |
| `sourceModule` | text | GL only. |

Fields: TransactionID, TransactionDate, TransactionType, Reference, CustomerCode, CustomerName, TransactionAmount, UnallocatedAmount, DueDate, DateFullyPaid, DaysToPay, OrderNo, PeriodName, CreditorCode, CreditorName, PaymentMethod, AccountCode, AccountName, Debit, Credit, SourceModule, BatchID, Narration.

### `transaction_get`

One AR, AP or GL transaction by TransactionID, with its dissection for AR and AP.

| Input | Value | Notes |
| --- | --- | --- |
| `ledger` | one of `ar`, `ap`, `gl` |  Required. |
| `transactionId` | number |  Required. |

## Document PDFs

`document_pdf` returns Accredo's own printed PDF of one document, in the same layout Accredo prints it. Rapido switches it on per company (group `documents`); it is off otherwise. Each kind of document also needs the matching read tools:

| `type` | Needs | Identify it by |
| --- | --- | --- |
| `purchase_order` | `purchase_order_get`, and cost fields switched on for your company (a PO shows cost prices) | `id` (DocumentID) or `documentNo` |
| `invoice`, `credit_note`, `quote` | `invoice_get` | `id` (DocumentID) or `documentNo` |
| `customer_statement` | `customer_get` and `transaction_get` (a statement lists transactions) | `customer` (CustomerCode) |
| `receipt` | `transaction_get` | `id` (the AR receipt's TransactionID) |

A kind your Accredo server does not offer is left out. The document must be of the kind asked for: an invoice's id given as a `credit_note` is refused (`wrong_type`). Sales orders are not offered: Accredo gives an order a packing slip number the first time it is printed, even as a preview.

The tool returns a download link. Anyone who has the link can open the PDF, at most 5 times and only for 15 minutes; after that, ask again. A purchase order link stops working if cost is switched off for your company or for you. Every download is logged. The PDF itself is not put into the chat. By default nothing in Accredo changes: Rapido uses calls that leave the document as it was (print preview for POs and invoices), so it is not marked as printed and nothing is emailed. Accredo stamps a preview "Preview only". Each person can get at most 30 PDFs an hour.

**Final purchase order copy.** For a purchase order, ask for a final copy (`final: true`) to get the PDF without the "Preview only" label, ready to send to the supplier. Because it changes the PO, it is offered only when a purchase order write tool (`purchase_order_create` or `purchase_order_update`) is switched on for you. Rapido then uses Accredo's real print, so the PO shows as **Printed** in Accredo, the same as printing it there; printing it again changes nothing more. Only POs that already have a number can be printed this way (`not_numbered` otherwise). Invoices, credit notes, quotes, statements and receipts are always the standard copy: printing an invoice for real can give it an invoice number, so Rapido does not do it.

Example prompts:

- "Get me the PDF of purchase order PO0262."
- "Send me a statement for customer BROWN."
- "PDF of invoice 465 please."

## Special pricing

Special Pricing (SP) rules (`SPRule` with quantity breaks) and effective customer price lookups (`SPEnquiry`). Off by default (`special_prices` for read tools; `special_prices_create`, `special_prices_update`, `special_prices_delete` and their `*_batch` companions for writes, opt-in per user). Cost and margin fields (`BaseCost`, `BypassMinimumMargin`, `SpecialCost`) appear only when cost fields are switched on for your company.

Example prompts:

- "Show active special pricing rules for customer SMITH."
- "What effective price does customer SMITH get for product WIDGET-10 for a quantity of 20?"
- "Give customer SMITH a 10% discount on product WIDGET-10 until 31 December." (a Sell Relative rule)

### `special_prices_search`

List Special Pricing (SP) rules with their quantity breaks expanded. Filter by customer, product, customer/product category, activeOn date, reference or ruleType. Inactive rules are left out unless includeInactive is true. Cost/margin fields appear only if the company has enabled them.

| Input | Value | Notes |
| --- | --- | --- |
| `customer` | text | Filter rules targeting this CustomerCode (Who1Code or Who2Code). |
| `product` | text | Filter rules targeting this ProductCode (What1Code or What2Code). |
| `customerCategory` | text | Filter rules targeting this AR Category 1/2 code. |
| `productCategory` | text | Filter rules targeting this IC Category 1/2 code. |
| `category` | text | Filter rules targeting this AR or IC category code. |
| `activeOn` | text | Only rules whose StartDate/EndDate window covers this YYYY-MM-DD date. |
| `reference` | text | Exact Reference on the rule. |
| `ruleType` | one of `Fixed`, `Sell Relative`, `Cost Relative` | Filter by RuleType. |
| `includeInactive` | true or false | Include rules marked Inactive. Default false. |

Fields: RuleID, Inactive, Who1Type, Who1Code, Who2Type, Who2Code, What1Type, What1Code, What2Type, What2Code, Where1Type, Where1Code, CurrencyCode, Priority, UOMQuantity, RuleType, HasQuantityBreaks, Comment, Reference, BaseSell, StartDate, EndDate.

With cost fields switched on, also: BaseCost, BypassMinimumMargin.

### `special_price_lookup`

Looks up the price a customer pays for a product via Accredo `SPEnquiry`, including which `RuleID` matched (if any), `SellingPrice`, `DiscountPercentage` and `netUnitPrice`. `SellingPrice` is before `DiscountPercentage` (a Sell Relative 10% rule leaves `SellingPrice` at the base price and returns `DiscountPercentage` 10); the customer pays `netUnitPrice`. A negative `DiscountPercentage` is a surcharge. Requires `customerCode` and `productCode`, plus optional `date` (defaults to today in NZ time), `quantity` (default 1), `priceCode`, and `uomCode`. Read only.

### Creating, updating and deleting special pricing rules

- `special_price_create` (`special_prices_create` for 1 row; `special_prices_create_batch` + batch limits for >1 row; opt-in per user): creates `SPRule` rules with inline `Break` rows (`Fixed`, `Sell Relative`, or `Cost Relative`). Requires `who1Type`/`who1Code` (or explicit `allCustomers: true` for all customers), `what1Type`/`what1Code`, `ruleType`, `currencyCode`, and `breaks` (first tier at `minQuantity: 0`, strictly ascending; `Fixed` requires `amount > 0`; relative rules require `percentage`). Sell Relative `percentage` is a discount off the base price (negative = surcharge); Cost Relative `percentage` is a markup on cost; relative rules take no `amount`. `priority` (1–9) defaults from Accredo `SPWho`/`SPWhat` `DefaultPriority` if available, else is required. **Fixed rules created through the Accredo API have not taken effect in pricing on DEMO (3 Dec 2026)**, so a Fixed row needs `acknowledgeFixedMayNotApply: true`; prefer a Sell Relative discount, and if a Fixed rule does not apply, create it in the Accredo desktop. After creating, Rapido checks each single Customer + Product rule with `SPEnquiry` and reports `after.verified` (other scopes: check with `special_price_lookup`). Call 1 validates customer/product/category codes, flags overlapping active rules (showing them), flags Fixed prices below cost (when cost fields are on), and flags Sell Relative discounts over 50%. Cross-batch duplicate guard blocks retries after an unclear outcome until checked in `special_prices_search` and confirmed with `checkedNotCreated: true`.
- `special_price_update` (`special_prices_update` / `special_prices_update_batch`; opt-in per user): edits `inactive`, `priority`, `startDate`, `endDate`, `reference`, `comment`, and `breaks` via `PATCH` with the preview `If-Match` etag bound per row. Quantity `breaks` merge by `minQuantity` (**omitted = kept; `[]` = no change; removals only via `remove`** `{ breaks: [...] }`), with removals listed separately in the preview and bound to the previewed values. Before/after preview; revertable via `batch_revert` (records modified externally since are skipped).
- `special_price_delete` (`special_prices_delete` / `special_prices_delete_batch`; opt-in per user): permanently deletes rules by `RuleID`. Preview shows the full rule and warns that deletion is **not revertable** — prefer setting `inactive: true` or an `endDate` via `special_price_update` instead.
