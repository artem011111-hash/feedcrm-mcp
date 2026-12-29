<p align="center">
  <a href="https://feedcrm.ru/developers">
    <img src="https://feedcrm.ru/apple-touch-icon.png" alt="FeedCRM" width="72" height="72" />
  </a>
</p>

<h1 align="center">FeedCRM MCP Server</h1>

<p align="center">
  Official remote <strong>Model Context Protocol (MCP)</strong> server for <a href="https://feedcrm.ru">FeedCRM</a> — connect <strong>Claude Desktop, Cursor, Windsurf, Cline, VS Code, ChatGPT Actions, n8n, and Make</strong> directly to your <strong>Avito</strong> accounts, XML feeds, prices, autobidder, Avito Delivery orders, chats, and CRM pipeline.
</p>

<p align="center">
  <a href="https://feedcrm.ru/developers">Documentation</a> ·
  <a href="https://feedcrm.ru/api/v1/openapi.json">OpenAPI 3.1</a> ·
  <a href="https://feedcrm.ru/register">Get Free API Key (7-day trial)</a> ·
  <a href="./README.ru.md">Русская версия</a>
</p>

---

## Remote Endpoint

| Property | Value |
| --- | --- |
| **MCP Endpoint** | `https://feedcrm.ru/mcp` |
| **Transport** | Streamable HTTP (`JSON-RPC 2.0`, MCP `2025-03-26`) |
| **Authentication** | `Authorization: Bearer fc_live_<API_KEY>` or `X-API-Key: fc_live_<API_KEY>` |
| **OpenAPI 3.1 Spec** | `https://feedcrm.ru/api/v1/openapi.json` |
| **Metadata Discovery** | `GET https://feedcrm.ru/mcp` |
| **Tools** | 18 tools filtered automatically by API key scopes |

> Get your scoped personal API key in **Settings → API & MCP** at [feedcrm.ru](https://feedcrm.ru/register). Keys are included in all plans with zero extra fees (300 requests/day during the 7-day free trial, up to 30,000 requests/day on Agency/Realty plans).

---

## Quick Setup

### Cursor / Windsurf / Cline (Streamable HTTP)

```json
{
  "mcpServers": {
    "feedcrm": {
      "type": "http",
      "url": "https://feedcrm.ru/mcp",
      "headers": {
        "Authorization": "Bearer fc_live_YOUR_API_KEY"
      }
    }
  }
}
```

### Claude Desktop (via `mcp-remote`)

```json
{
  "mcpServers": {
    "feedcrm": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://feedcrm.ru/mcp",
        "--header",
        "Authorization: Bearer ${FEEDCRM_API_KEY}"
      ],
      "env": {
        "FEEDCRM_API_KEY": "fc_live_YOUR_API_KEY"
      }
    }
  }
}
```

### VS Code (`mcp.json`)

See [`examples/vscode_mcp.json`](./examples/vscode_mcp.json) — prompts securely for your `fc_live_...` key without storing it in plaintext.

### ChatGPT Custom GPT Actions

1. Open **ChatGPT → My GPTs → Create a GPT → Configure → Actions → Import from URL**.
2. Paste `https://feedcrm.ru/api/v1/openapi.json`.
3. Set **Authentication → API Key → Bearer** and paste your `fc_live_...` key.

### n8n / Make / 1C / ERP

Use the **MCP Client Tool Node** pointing to `https://feedcrm.ru/mcp` with `Authorization: Bearer fc_live_...`, or send REST requests to `https://feedcrm.ru/api/v1/*` (see [`examples/n8n_price_sync.json`](./examples/n8n_price_sync.json)).

---

## Available MCP Tools (18)

| Tool | Scope | Purpose |
| --- | --- | --- |
| `list_accounts` | `read` | List connected Avito accounts, XML feed URLs, ad counts, and sync status |
| `get_analytics` | `read` | Views, contacts, conversion, spend, CPL, top ads, and budget waste (`today`, `yesterday`, `7d`, `30d`, `all`) |
| `list_ads` | `read` | Search/filter Avito ads by status (`active`/`old`/`error`/`all`), title, city, or missing photos/text |
| `get_ad` | `read` | Full card of a single listing (description, photos, price, address, category, params) |
| `audit_ads` | `read` | Anti-duplicate & feed health audit: duplicate images, similar texts, autoload errors, wasted spend |
| `list_media` | `read` | List uploaded images in the cabinet media library (`/media/avito/...`) and usage flags |
| `plan_publication_ladder` | `read` | Compute `DateBegin` / `DateEnd` publication ladder schedules alternating across cities |
| `get_bidder` | `read` | Read current autobidder settings (strategy, daily cap, max bid, mode) and balances |
| `list_orders` | `read` | List Avito Delivery orders with statuses, items, totals, commissions, and tracking numbers |
| `list_deals` | `read` | List CRM pipeline deals from Avito, website widget, Telegram, MAX, and telephony |
| `list_chats` | `read` | List recent Avito buyer chats for an account |
| `update_ad_price` | `prices` | Bulk-update up to 100 prices directly via Avito API (`update_price`) and XML feed without losing photos |
| `run_price_sheet_sync` | `prices` | Trigger configured Google Sheets / CSV price sync on demand |
| `upsert_ads` | `ads` | Create, edit, or hide up to 100 ads in the XML feed and rebuild immediately |
| `upload_media_from_url` | `ads` | Download a public image URL into FeedCRM media storage and return a permanent `ImageUrls` link |
| `update_bidder_settings` | `bidder` | Update autobidder mode (`auto`/`manual`), strategy, daily budget, max bid, and waste pause |
| `create_or_update_deal` | `crm` | Create a new CRM deal or update stage, amount, name, phone, or note |
| `send_chat_message` | `crm` | Send a text message reply to an Avito buyer chat by `chatId` |

---

## Security & Scopes

- Keys are stored **server-side as SHA-256 hashes only** and shown once on creation.
- **5 independent scopes**: `read`, `prices`, `ads`, `bidder`, `crm`. Give analytics agents a `read`-only key so they cannot mutate prices or send messages.
- Up to 15 active keys per workspace with instant one-click revocation and full call audit log inside FeedCRM.
- See [`SECURITY.md`](./SECURITY.md) for details.

---

## Links

- Website: [https://feedcrm.ru](https://feedcrm.ru)
- API & MCP Docs: [https://feedcrm.ru/developers](https://feedcrm.ru/developers)
- OpenAPI 3.1 JSON: [https://feedcrm.ru/api/v1/openapi.json](https://feedcrm.ru/api/v1/openapi.json)
- Free Trial (7 days): [https://feedcrm.ru/register](https://feedcrm.ru/register)
- Pricing: [https://feedcrm.ru/pricing](https://feedcrm.ru/pricing)
- Telegram News: [https://t.me/feedcrm](https://t.me/feedcrm)

## License

[MIT](./LICENSE) — Metadata, manifests, docs, and integration examples. The hosted FeedCRM backend and MCP endpoint operate under the [FeedCRM Terms of Service](https://feedcrm.ru).
