# Thriix MCP server

Connect Claude, ChatGPT, Cursor or any MCP client to your [Thriix](https://thriix.com/) account.

Thriix is an agency and platform for SEO, content and link building. Its remote MCP server lets your AI assistant browse the link building catalogue, estimate a price and follow your tasks, carts and websites, with the same rights and limits as the [Thriix API](https://thriix.com/notre-api).

This repository holds no server code. The server is hosted by Thriix; this page explains how to connect to it.

## Endpoint

```
https://authoring-api.thriix.com/mcp/
```

Transport: Streamable HTTP. Authentication: an API key in the `X-API-Key` header, or the connector sign-in in claude.ai and ChatGPT.

## Get an API key

1. Create a Thriix account on [hub.thriix.com](https://hub.thriix.com/).
2. Open your account settings and create an API key. Two-factor authentication is required.
3. Choose what the key may do. It can be revoked at any time, and every call is logged.

## Connect

**Claude Code**

```bash
claude mcp add --transport http thriix \
  https://authoring-api.thriix.com/mcp/ \
  --header "X-API-Key: <your key>"
```

**Cursor**

```json
{
  "mcpServers": {
    "thriix": {
      "url": "https://authoring-api.thriix.com/mcp/",
      "headers": { "X-API-Key": "<your key>" }
    }
  }
}
```

**claude.ai and ChatGPT**

Add `https://authoring-api.thriix.com/mcp/` as a custom connector, then authorise access from your Thriix account.

## What your assistant can do

- Browse the link building catalogue and read a website's details.
- Estimate the price of an order.
- Follow your tasks and their status history, your carts and your websites.

You tick the rights when you connect, and you can disconnect the assistant in one click from your API keys. Ordering, managing a cart and adding a website from the assistant are in development.

## Documentation

- API documentation, public and readable without an account: [English](https://hub.thriix.com/docs/en/api) · [Français](https://hub.thriix.com/docs/fr/api)
- API overview: [thriix.com/notre-api](https://thriix.com/notre-api)
- Contact: [thriix.com/contact](https://thriix.com/contact)

Thriix is operated by KYNECTIX LTD, London (company number 17004696).
