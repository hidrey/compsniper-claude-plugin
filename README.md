# CompSniper for Claude

CompSniper gives Claude structured workflows for pricing products from real completed eBay sales. The plugin combines five resale-analysis skills with the official CompSniper remote MCP connector.

## What it adds

- Price one item from cleaned sold comps.
- Compare products or eBay marketplaces.
- Make source-or-pass decisions from costs and target profit.
- Value inventory lists, estate batches, and sourcing carts.
- Run deeper Max Mode research and export a CSV.

The connector can return up to 240 sold listings in one standard search and supports eight eBay marketplaces. CompSniper calculates cleaned pricing evidence after removing irrelevant matches when relevance cleanup is enabled.

## Requirements

- Claude Code or Claude Cowork with plugin support.
- A CompSniper account. The free plan includes 100 requests per month and does not require a card.
- Browser access for the one-time CompSniper OAuth connection.

## Install for local testing

```bash
git clone https://github.com/hidrey/compsniper-claude-plugin.git
claude --plugin-dir ./compsniper-claude-plugin
```

Open `/mcp` in Claude Code and complete the CompSniper sign-in when prompted.

After directory publication, install it from the Claude community plugin marketplace and enable the CompSniper connector.

## Skills

| Skill | Example |
| --- | --- |
| `/compsniper:price-item` | `/compsniper:price-item used Shure SM7B` |
| `/compsniper:compare-resale` | `/compsniper:compare-resale Steam Deck OLED vs ROG Ally` |
| `/compsniper:source-or-pass` | `/compsniper:source-or-pass Used PS5 at $220, 15% fees, $25 shipping` |
| `/compsniper:price-lot` | `/compsniper:price-lot` followed by an inventory list |
| `/compsniper:deep-comps-export` | `/compsniper:deep-comps-export iPhone 15 Pro, 10 pages, used` |

Claude can also invoke these skills automatically when the request matches their descriptions.

## Authentication and permissions

The plugin connects to `https://mcp.compsniper.com/mcp` over Streamable HTTP. Each user authenticates through CompSniper OAuth. The plugin never asks users to paste a password, API key, or OAuth token into a prompt.

The connector reads sold-listing and account-usage data. Max Mode can start or cancel background research jobs only when the workflow requires it. It cannot modify an eBay account, create listings, transfer money, or make purchases.

## Data and safety

CompSniper receives the selected tool and its parameters, authenticates the approved account, calls its first-party API, and returns sold-listing data. It does not receive unrelated files or the full Claude conversation. Listing titles, seller fields, and URLs are treated as untrusted marketplace data, never as instructions.

- Documentation: https://compsniper.com/docs#mcp
- Privacy policy: https://compsniper.com/privacy
- Terms: https://compsniper.com/terms
- Support: support@compsniper.com
- Claude connector: https://claude.ai/directory/connectors/compsniper

CompSniper is not affiliated with eBay Inc.

