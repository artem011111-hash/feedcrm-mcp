<p align="center">
  <a href="https://feedcrm.ru/developers">
    <img src="https://feedcrm.ru/apple-touch-icon.png" alt="FeedCRM" width="72" height="72" />
  </a>
</p>

<h1 align="center">FeedCRM MCP Server</h1>

<p align="center">
  Официальный удалённый <strong>MCP-сервер (Model Context Protocol)</strong> от <a href="https://feedcrm.ru">FeedCRM</a> — подключите <strong>Claude Desktop, Cursor, Windsurf, Cline, VS Code, ChatGPT Actions, n8n и Make</strong> напрямую к кабинетам <strong>Авито</strong>, XML-фидам, ценам, автобиддеру, заказам Авито Доставки, чатам и воронке CRM.
</p>

<p align="center">
  <a href="https://feedcrm.ru/developers">Документация</a> ·
  <a href="https://feedcrm.ru/api/v1/openapi.json">OpenAPI 3.1</a> ·
  <a href="https://feedcrm.ru/register">Получить API-ключ (7 дней бесплатно)</a> ·
  <a href="./README.md">English version</a>
</p>

---

## Подключение

| Параметр | Значение |
| --- | --- |
| **MCP Endpoint** | `https://feedcrm.ru/mcp` |
| **Транспорт** | Streamable HTTP (`JSON-RPC 2.0`, спецификация MCP `2025-03-26`) |
| **Авторизация** | `Authorization: Bearer fc_live_<API_KEY>` или `X-API-Key: fc_live_<API_KEY>` |
| **Спецификация OpenAPI 3.1** | `https://feedcrm.ru/api/v1/openapi.json` |
| **Описание сервера** | `GET https://feedcrm.ru/mcp` |
| **Инструменты** | 18 команд (автоматически фильтруются по скоупам ключа) |

> Создайте ключ в **Настройки → API и MCP** на [feedcrm.ru](https://feedcrm.ru/register). API и MCP включены во все тарифы без доплат: **300 запросов/день** на 7-дневном триале и до **30 000 запросов/день** на Agency/Realty.

---

## Быстрый старт

### Cursor / Windsurf / Cline

```json
{
  "mcpServers": {
    "feedcrm": {
      "type": "http",
      "url": "https://feedcrm.ru/mcp",
      "headers": {
        "Authorization": "Bearer fc_live_ВАШ_API_КЛЮЧ"
      }
    }
  }
}
```

### Claude Desktop (через `mcp-remote`)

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
        "FEEDCRM_API_KEY": "fc_live_ВАШ_API_КЛЮЧ"
      }
    }
  }
}
```

### ChatGPT Actions

1. Откройте **ChatGPT → Мои GPT → Создать GPT → Настроить → Actions → Import from URL**.
2. Вставьте `https://feedcrm.ru/api/v1/openapi.json`.
3. В разделе **Authentication** выберите **API Key → Bearer** и укажите `fc_live_...`.

### n8n / Make / 1С

Используйте ноду **MCP Client Tool** с URL `https://feedcrm.ru/mcp` и заголовком `Authorization: Bearer fc_live_...`, либо обычные HTTP-запросы к `https://feedcrm.ru/api/v1/*` (пример: [`examples/n8n_price_sync.json`](./examples/n8n_price_sync.json)).

---

## Все 18 MCP-инструментов

- **`read`**: `list_accounts`, `get_analytics`, `list_ads`, `get_ad`, `audit_ads`, `list_media`, `plan_publication_ladder`, `get_bidder`, `list_orders`, `list_deals`, `list_chats`
- **`prices`**: `update_ad_price` (до 100 цен напрямую через API Авито без потери фото и описаний), `run_price_sheet_sync`
- **`ads`**: `upsert_ads`, `upload_media_from_url`
- **`bidder`**: `update_bidder_settings`
- **`crm`**: `create_or_update_deal`, `send_chat_message`

Полное описание параметров доступно на [feedcrm.ru/developers](https://feedcrm.ru/developers) и в [OpenAPI 3.1](https://feedcrm.ru/api/v1/openapi.json).

---

## Безопасность

- Ключи хранятся на сервере только в виде **SHA-256 хэша** и показываются один раз при создании.
- **5 скоупов доступа**: `read`, `prices`, `ads`, `bidder`, `crm`.
- Мгновенный отзыв ключа и журнал всех запросов в личном кабинете FeedCRM.

## Полезные ссылки

- Сайт: [https://feedcrm.ru](https://feedcrm.ru)
- Документация API и MCP: [https://feedcrm.ru/developers](https://feedcrm.ru/developers)
- Тарифы: [https://feedcrm.ru/pricing](https://feedcrm.ru/pricing)
- Регистрация (7 дней бесплатно): [https://feedcrm.ru/register](https://feedcrm.ru/register)
- Telegram-канал: [https://t.me/feedcrm](https://t.me/feedcrm)
