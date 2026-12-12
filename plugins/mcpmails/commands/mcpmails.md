---
description: Connect MCPMails Streamable HTTP MCP (https://mcpmails.com/mcp) to quote USPS carrier routes, proof designs, and mail physical postcards, letters, Certified Mail, checks, or EDDM campaigns.
---

# MCPMails Physical USPS Mail & Agent Email

Connect the remote Streamable HTTP MCP server:

```bash
claude mcp add --transport http mcpmails https://mcpmails.com/mcp
```

Or install all three Agent Skills (`mcpmails-physical`, `mcpmails-hyper-abm`, `mcpmails-bespoke-negotiator`):

```bash
npx skills add FlicLabs/mcpmails-mcp
```

- Repository: https://github.com/FlicLabs/mcpmails-mcp
- Docs: https://mcpmails.com/docs
- Read-only USPS pricing quotes and carrier-route lookups require no API key; live USPS mailpieces settle per piece via Stripe Checkout or HTTP x402 Base Mainnet USDC.
