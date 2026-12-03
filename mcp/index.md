---
title: Portreya MCP
description: Explore portrait styles, check a saved selfie and quote a portrait in your Portreya account with the Model Context Protocol.
---

# Portreya MCP

Ask an assistant to help you choose a look for your next portrait. The Portreya Model Context Protocol (MCP) preview connects it to your [Portreya account](https://www.portreya.com/), where it can check your saved photos and quote the exact style you choose.

**Developer preview.** The local MCP server, command-line client and REST API have been tested together. Public installation instructions and hosted Connect are forthcoming.

## Plan a portrait

> I’d like a new profile photo. Show me the styles I can use, check whether my saved selfie is ready, and tell me what my preferred look costs. Stop after the quote.

One approved selfie is enough for a standard portrait. If you want to try a particular jacket or dress, choose an Outfit Transfer style and a saved outfit. You can add clothing from a shopping page using [Portreya Outfit Capture for Chrome](https://www.portreya.com/virtual-try-on-extension).

| What you want to do | Preview MCP tools |
|---|---|
| Check your plan and available credits | `get_account` |
| Find a portrait style and see which choices you can change | `list_packages`, `list_styles`, `get_generation_options` |
| Find an eligible selfie | `list_selfies`, `get_selfie` |
| Pick a saved outfit for Outfit Transfer | `list_outfits` |
| Check the settings and credit price before you decide | `quote_generation` |
| Create the portrait you approve and check its status | `create_generation`, `get_operation` |

## Connect and approve

In the local preview, create a scoped token in **Settings → Connected apps** in Portreya. Keep it in your MCP host’s secret settings. Read permissions cover browsing and quotes. You can revoke access from the same account screen.

A quote spends zero credits. When you decide to generate, your connection needs write permission and you choose a credit limit. The assistant returns a Portreya approval link. Review the selfie, style and price there. After approval, the assistant submits the same request. Reusing the original request key after a disconnect recovers the same operation.

[Explore Portreya integrations](https://portreya.github.io/integrations/)
