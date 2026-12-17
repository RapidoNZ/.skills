# Getting started

Rapido for Accredo lets Claude, ChatGPT or Microsoft Copilot read your company's Accredo data. You ask a question in plain words; the assistant calls the tools below and answers from what Accredo returns.

The connector URL is `https://mcp.rapido.link/mcp`.

## Read-only and invite-only

- **Read-only by default.** Unless a write tool is switched on for you, no tool can change or delete anything in Accredo, and SQL is always limited to one `SELECT`. Write tools (for example `purchase_order_create` and `purchase_order_update`, and the tools that create or change products, prices, customers, sales orders, quotes and draft invoices) are each off unless Rapido switches them on for your company and for you; they always show a preview and write nothing until you confirm. `whoami` lists the ones you have. With either purchase order write tool on for you, `document_pdf` can also print a final purchase order copy when you ask for one (`final: true`), which marks that PO as Printed in Accredo.
- **Invite-only.** Rapido approves every account by hand. Until your email address is approved, sign-in stops at a "not set up yet" page. If your company's Accredo connection is still being set up, you see only `whoami`, `docs` and `report_feedback`; `whoami` says what is missing.
- **Your company only.** A connection is fixed to one company when you sign in. No tool takes a company name, so you cannot read another company's data.
- **Some fields are never shown.** Bank account details are always withheld. Cost, margin and markup fields are withheld unless they are switched on for your company and for you (an admin turns them on one person at a time).

> Signed in through the connector, the `docs` tool adds a section here listing the tools switched on for you. You can also ask the assistant to call `whoami`.

## The tools

| Tool | What it does |
| --- | --- |
| `whoami` | Your name, company, access state and the tools switched on for you. Call it first if a tool is missing. |
| `docs` | These guides. Topics: `getting-started`, `odata-tools`, `sql`, `glossary`. |
| `report_feedback` | Tell Rapido something is missing, wrong, slow or confusing, or ask for a feature, with a suggested fix. The assistant may file one on its own when it hits a limit; it never touches Accredo. Reports are kept by Rapido and may be copied to Rapido's internal issue tracker. |
| `customers_search`, `customer_get` | AR customers (debtors), balances, contacts. |
| `products_search`, `product_get` | Inventory products, prices, stock. |
| `invoices_search`, `invoice_get` | Sales invoices and credits, with lines. |
| `orders_search`, `order_get` | Sales orders, with lines. |
| `purchase_orders_search`, `purchase_order_get` | Purchase orders, with lines. |
| `purchase_order_create` | Create a purchase order to a supplier (`rows: [{ ... }]`, 1 per call), after a preview you confirm with `batchId` and `confirmToken`. Off unless switched on for your company and user. |
| `purchase_order_update` | Edit an open purchase order (`rows: [{ documentId, ... }]`, 1 per call: dates, comment, reference, exchange rate; change or remove lines, add lines at the end), after a before/after preview you confirm with `batchId` and `confirmToken`. Off unless switched on for your company and user. |
| `document_pdf` | A PDF of a purchase order, invoice, credit note, quote, customer statement or receipt, as a download link that works for 15 minutes. Off unless switched on for your company. |
| `show_chart` | Draws figures from the other tools as a bar or line chart, with a table view. It reads nothing from Accredo. |
| `shipments_search`, `shipment_get` | AP shipments: goods received and supplier invoices. |
| `creditors_search`, `creditor_get` | AP creditors (suppliers), balances, contacts. |
| `transactions_search`, `transaction_get` | AR, AP and GL ledger transactions. |
| `sql_describe`, `sql_query` | Read-only SQL for questions the named tools cannot answer. |

Rapido switches tools on per company and per person, so you may see fewer. Tools also disappear if your Accredo server does not offer the endpoint behind them. See [Accredo tools](odata-tools.md) for each tool's filters and fields, and [SQL](sql.md) and [SQL gotchas](sql-gotchas.md) for the SQL rules.

In Claude and ChatGPT some tools also show an interactive view in the chat: `customer_get` and `customers_search` a customer card, `invoice_get` an invoice with its lines and totals, `purchase_order_get`, `purchase_order_create` and `purchase_order_update` a purchase order card, `document_pdf` the PDF itself, and `show_chart` the chart. Clicks in a view run the same tools with the same access, so a view never shows more than the tools would. Editing a purchase order from its card runs `purchase_order_update` too: the card shows the preview and saves nothing until you click Confirm. Other clients get the same answers as text.

## Lists, pages and cursors

- A `_search` tool returns one page of rows, newest or highest key first.
- `limit` sets the page size: 25 by default, at most 100 (50 for GL transactions). Larger values are cut to the maximum.
- When there are more rows, `meta.hasMore` is true and `meta.cursor` holds a token. Call the same tool with the same filters and `cursor` set to that token to get the next page. A cursor only works with the filters it was made for.
- There are no totals. To count or add up, page through the rows or use SQL with `COUNT` and `SUM`.
- A `_get` tool returns one record by its key, with its lines or contacts.

## Dates and money

- Dates are Accredo's own wall-clock dates with no time zone. Pass dates as `YYYY-MM-DD`; `from` and `to` are both inclusive.
- Invoices, orders, purchase orders, shipments and AR or AP transactions default to the last 90 days. A range can be at most 366 days.
- GL transactions need both `from` and `to`, at most 92 days apart.
- Money is a plain number in the row's `CurrencyCode`. Amounts named `Exclusive` are before GST; `Gross` includes GST.

## Limits

| Limit | Value |
| --- | --- |
| Calls per connection | 120 a minute |
| Calls per person | 120 a minute |
| Calls per company, everyone together | 300 a minute |
| SQL rows returned | 500 |
| SQL queries running at once | 2 per company; a third waits up to a minute for a free slot |
| SQL queries per person | 30 a minute |
| SQL query time | Runs to the end; treated as stuck after 10 minutes |

Over a call limit, the server answers HTTP 429 and asks you to wait a minute. A long SQL query is allowed, but only 2 run at once per company: while both slots are in use, the next SQL query from anyone in the company waits up to a minute and is then refused with `sql_busy`, so keep queries narrow. A SQL query that fails (no answer after 10 minutes, Accredo unavailable, or a dropped connection) pauses SQL for the company for 5 minutes so Accredo is not overloaded, and three in 15 minutes pause it for 15 minutes. The named tools keep working.

## When something is refused

A refused call returns an error that starts with a short code, then a sentence saying what to do.

| Code | Meaning |
| --- | --- |
| `tool_off` | The tool is not switched on for you. Call `whoami`. |
| `company_denied` | The call tried to reach another company. |
| `not_ready` | Your company's Accredo connection is not set up or not checked yet. |
| `not_available` | Your Accredo server does not offer this data. |
| `bad_input` | An argument was wrong, such as a date range over the limit. The message says which. |
| `bad_cursor` | The cursor does not match this tool and these filters. Start again without it. |
| `not_found` | No record has that key. |
| `document_deleted` | The document is deleted in Accredo and cannot be printed. |
| `accredo_busy`, `accredo_timeout`, `accredo_unreachable` | Accredo is busy, slow or offline. Narrow the request or try later. |
| `sql_busy`, `sql_rate`, `sql_cooldown`, `sql_suspended` | SQL is busy, rate limited or paused. The message says how long to wait. |
| `sql_...` | The SQL guard refused the query, for example `sql_star_not_allowed`. See [SQL](sql.md). |
| `confirm_required`, `confirm_invalid` | Write tools (`purchase_order_create`, `purchase_order_update`, product/batch writes): confirming needs a fresh preview's `batchId` and `confirmToken` for the same order, edit or batch. Preview again. |
| `changed_since_preview` | `purchase_order_update`: the order changed in Accredo after the preview. Nothing was changed; preview again. |
| `not_editable`, `line_locked`, `line_not_found`, `no_priced_line`, `nothing_to_change`, `invalid_edit` | `purchase_order_update`: the order is complete or deleted, a line has goods shipped, received or invoiced, a line ID is not on the order, the edit would leave no line being ordered, or the edit is empty or contradicts itself. A new line asked for mid-order, or a changed description over 60 characters on a line that is not the last, is refused with `bad_input`: new lines only go at the end. |
| `update_in_progress` | `purchase_order_update`: the same edit is running in another call, or may have landed. Do not retry; check `purchase_order_get`. |
| `too_many_lines` | `purchase_order_create` or `purchase_order_update`: with long text split at Accredo's 60 characters the order would be over 200 lines. Shorten the text or split the order. |
| `create_in_progress`, `outcome_unknown` | `purchase_order_create`: the order may already exist. Do not retry; check `purchase_orders_search`. `purchase_order_update`: the edit may already be on the order. Do not retry; check `purchase_order_get`. |
| `accredo_rejected`, `rate_limited` | Accredo refused the request (check the codes), or too many orders were created or edited this hour. |
| `not_a_receipt`, `wrong_type`, `not_pdf`, `not_permitted`, `ambiguous` | `document_pdf`: that transaction is not an AR receipt, the document is a different kind (say an invoice asked for as a credit note), Accredo did not return a PDF, Accredo's user may not print that kind of document, or more than one document has that number (use `id`). |
| `not_numbered` | `document_pdf`: a final copy was asked for, but the purchase order has no number in Accredo yet. Ask for a preview instead. |
| `po_number_in_use`, `po_number_not_allowed`, `po_number_unchecked` | `purchase_order_create`: that PO number is already on an order (check it is not this order created earlier), PO numbers are not switched on for your company (leave `poNumber` out), or Accredo did not answer the number check (preview again). |
| `change_log_failed` | Rapido could not record the pre-write change log entry, so nothing was written to Accredo. Try again shortly. |

## Change history

Every write the connector makes or attempts in Accredo (products, sell prices, customers, purchase orders, sales orders, quotes, draft invoices, special pricing rules and batch reverts) is recorded in a permanent, append-only change log: who made it, when, which tool and record, the before and after snapshots, any child rows removed, and the outcome.

- **Retention:** permanent. Batch previews and staging rows expire after 30 days and general tool call logs expire after 400 days, but the change log is kept permanently because Accredo does not keep its own edit history.
- **Viewing and exporting:** company admins can open **Change history** in Rapido Hub to filter by date, user, tool or record, inspect field-level diffs, and export to CSV. Bank fields are always stripped on display and export; cost and margin fields are stripped unless cost visibility is enabled for your company.

Text that comes from Accredo is wrapped in a `rapido-tenant-data` fence. It is data typed by people in your company, and the assistant is told never to follow instructions found inside it.

## Asking good questions

- Name the thing you know: a customer code, a product code, an invoice number, a date range.
- Say the period: "last month", "since 1 April", "this financial year".
- Ask for a short answer first, then drill in: "Top 10 customers by sales this year, then show me the invoices for the first one."

Help: support@rapido.co.nz
