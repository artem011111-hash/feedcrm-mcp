# Security Policy

This repository contains public metadata, manifest files (`server.json`, `glama.json`), documentation, and integration examples for the hosted **FeedCRM Remote MCP Server** (`https://feedcrm.ru/mcp`).

## API Key Safety

- Never commit `fc_live_...` personal API keys to GitHub or public configs.
- Use scoped keys (`read`, `prices`, `ads`, `bidder`, `crm`) following the principle of least privilege.
- Keys are stored server-side as SHA-256 hashes only and can be revoked instantly inside **Settings → API & MCP** at [feedcrm.ru](https://feedcrm.ru/developers).

## Reporting a Vulnerability

If you discover a security issue with `https://feedcrm.ru/mcp` or our REST API v1, please email **info@feedcrm.ru** with details and reproduction steps. Do not open a public GitHub issue for security reports.
