<img src="icon.png" alt="Telemetrio" width="72">

# Telemetrio MCP: Telegram analytics for AI agents

Hosted [Model Context Protocol](https://modelcontextprotocol.io) server for Telegram research. It gives Claude, ChatGPT, Cursor and other MCP clients access to [Telemetrio](https://telemetr.io/en?utm_source=github&utm_medium=referral&utm_campaign=mcp_directories) data on 11M+ Telegram channels, bots and Mini Apps.

| | |
|---|---|
| Server URL | `https://api.tlmtr.io/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth in the browser, or an API key in the `x-api-key` header |
| Official MCP Registry | `io.telemetr/telemetrio` |

There is nothing to install or host. This repository contains the documentation and registry metadata; the server itself is closed source and run by Telemetrio.

[Website](https://telemetr.io/en/mcp-server?utm_source=github&utm_medium=referral&utm_campaign=mcp_directories) · [Setup guide](https://api.tlmtr.io/docs/guides/mcp/) · [What a Telegram MCP server can do](https://telemetr.io/en/blog/telegram-mcp-server?utm_source=github&utm_medium=referral&utm_campaign=mcp_directories)

## What you can do

- **Find channels for ads** by topic, country, language, subscribers, engagement rate and more.
- **Check a channel** before you pay for a placement: subscriber growth, reach, engagement and mentions.
- **Search posts** across Telegram channels to track brands, competitors and trends.
- **Research bots and Mini Apps** by category or by a plain-language description.
- **Study Telegram Ads**: advertisers, their creatives and the channels they target.
- **Manage your own Telegram Ads** after you connect your ad account and choose what each AI app may do.

It works with Telemetrio's data on public channels, groups and bots. It does not read your private Telegram chats or send messages from your account.

## Connect

### Claude (web and desktop)

[Add Telemetrio to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Telemetrio&connectorUrl=https%3A%2F%2Fapi.tlmtr.io%2Fmcp), or add a custom connector yourself with the URL `https://api.tlmtr.io/mcp`. Then select **Connect** and sign in to Telemetrio. On Team and Enterprise plans, an owner has to add the connector first.

### Claude Code

```bash
claude mcp add --transport http telemetrio https://api.tlmtr.io/mcp
```

Start Claude Code, run `/mcp`, select `telemetrio` and sign in.

### ChatGPT

In **Plugins**, select **Add**, then **Add custom MCP server**. Name it `Telemetrio`, paste `https://api.tlmtr.io/mcp`, keep **OAuth** and sign in. Availability depends on your ChatGPT plan and workspace settings.

### Codex CLI

```bash
codex mcp add telemetrio --url https://api.tlmtr.io/mcp
codex mcp login telemetrio
```

### Cursor and other clients

```json
{
  "mcpServers": {
    "telemetrio": {
      "url": "https://api.tlmtr.io/mcp"
    }
  }
}
```

Field names differ between clients. Choose **Streamable HTTP** and **OAuth** if the client asks.

### Clients without browser sign-in

Send your API key in the `x-api-key` header instead of using OAuth. Keep the key in an environment variable or the client's secret storage, never in a prompt or in source control. The [setup guide](https://api.tlmtr.io/docs/guides/mcp/) explains how to get a key.

### Check the connection

Ask your assistant:

> Call Telemetrio's get_access tool and summarize my access. Do not call any other tool.

This check does not use quota or credits.

## Example prompts

- "Find crypto channels in Ukrainian with at least 10,000 subscribers and compare the five with the best engagement."
- "Show how the subscribers and reach of this channel changed over the last 3 months: https://t.me/durov"
- "Which Telegram channels mentioned our brand in the last 30 days? Show the most viewed posts."
- "Find Telegram bots that help people learn English."
- "Which advertisers promoted VPN services through Telegram Ads recently, and what did their ads say?"

## Tools

The server has more than 50 analytics tools. You see the ones your Telemetrio access allows, so the list can differ between accounts.

| Area | Examples |
|---|---|
| Channel search and catalog | `catalog_search`, `search_channels`, `semantic_search_channels`, `find_similar_channels` |
| Channel and group analytics | `get_channel_info`, `get_channel_stats`, `get_subscribers_chart`, `get_reach_chart`, `get_err_chart`, `get_channel_mentions`, `get_group_stats` |
| Posts | `search_messages`, `search_messages_stats`, `get_channel_messages`, `get_message_views`, `search_ad_posts` |
| Bots and Mini Apps | `search_bots`, `semantic_search_bots`, `get_bot_info`, `find_similar_bots` |
| Telegram Ads research | `tgads_search_advertisers`, `tgads_search_creatives`, `tgads_get_targeting` |
| Catalog snapshots | `catalog_snapshots_create`, `catalog_snapshot_diff_create`, `catalog_diff_changes` |
| Access and usage | `get_access`, `get_usage_info` |

Most analytics tools only read data. The exceptions add a channel to Telemetrio tracking or manage your own catalog snapshots. Tools for your own Telegram Ads account appear after you connect it, and editing requires a permission you grant separately.

## Access and pricing

You need a Telemetrio account. Connecting is free. Data requests use your API plan's limits or your credit balance. See [keys, credits and limits](https://api.tlmtr.io/docs/intro/keys-credits-and-limits/).

You can review and disconnect AI apps at any time in Telemetrio under **Connected apps**.

## Support and policies

- Support: [support@telemetr.io](mailto:support@telemetr.io)
- [Privacy policy](https://telemetr.io/en/privacy-policy)
- [Terms of use](https://telemetr.io/en/terms-of-use)

Telemetrio is an independent service and is not affiliated with Telegram.
