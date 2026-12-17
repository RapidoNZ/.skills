# Rapido skills

Public agent skills for the [Rapido for Accredo](https://mcp.rapido.link) MCP connector (`https://mcp.rapido.link/mcp`).

| Skill | What it does |
|---|---|
| [`rapido-accredo`](rapido-accredo/SKILL.md) | Answer questions about a company's Accredo ERP data (customers, products, invoices, orders, purchase orders, shipments, suppliers, ledgers) through the connector: which tool to use, the SQL rules, paging and write-tool confirmation. |

## Use it

- **Claude**: download the zip from [mcp.rapido.link/docs](https://mcp.rapido.link/docs) and upload it under Settings → Capabilities → Skills, or copy the `rapido-accredo` folder into your Claude Code skills folder.
- **ChatGPT, Codex and other agents**: point the agent at this repo, or paste `rapido-accredo/SKILL.md` into its instructions and keep the `references/` files next to it.

These files are generated from the connector's own docs and synced automatically; edit them in the server repo, not here.

Help: support@rapido.co.nz
