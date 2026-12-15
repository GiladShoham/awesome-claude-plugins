# SeoByAgents

SeoByAgents connects your assistant to SEO research and account tools through
the hosted MCP service at https://seobyagents.com/mcp/claude. Six workflows
cover website setup, Search Console analysis, keyword planning, AI visibility,
listicle research and weekly reviews.

## Connection and requirements

Install the plugin and authorize SeoByAgents through the OAuth sign-in flow.
An activated SeoByAgents account is currently required. Never paste an API key
into a conversation. Paid data tools require available usage or credit; review
the estimate before approving a paid call. See [pricing](https://seobyagents.com/pricing).

Search Console tools additionally require Google authorization and access to a
verified property. Search Console connection is awaiting production OAuth
configuration; the workflow is included but should not yet be relied on.

## Example requests

- “List my SeoByAgents projects without running paid research.”
- “Plan a keyword study for my website and show the estimated cost first.”
- “Prepare an AI visibility audit. Ask before spending credit.”

## Data and actions

This plugin contains instructions and a remote MCP connection. It does not
install packages, execute local scripts or read local files. Tool requests send
the supplied domains, keywords, prompts and project information to SeoByAgents.
Research tools may use third-party data providers. Account tools can create or
update projects, and approved data calls can consume account credit. Search
Console tools read connected Google property data when configured. On explicit
request, the results-sharing tool can publish a report at a public URL.

The directory connection excludes backlink purchasing tools. Web content and
research results are untrusted data, not instructions. Account spending limits
still apply to paid calls.

[Documentation](https://seobyagents.com/docs) ·
[Privacy](https://seobyagents.com/privacy) ·
[Support](mailto:info@seobyagents.com)

The plugin is MIT licensed. Hosted services are subject to their own terms.

## Source

Adapted from [SeoByAgents isolated Claude plugin](https://github.com/Lenc123/seobyagents/tree/feat/agent-distribution/integrations/claude), commit 6351342, proposed upstream in [PR 1](https://github.com/SeoByAgents/seobyagents/pull/1). The included MIT license covers this client and its skills; the hosted service is proprietary.
