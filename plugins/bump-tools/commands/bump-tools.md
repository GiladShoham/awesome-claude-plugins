---
description: Connect Bump Tools Streamable HTTP MCP (https://tools.bump.fm/api/mcp) for 36 audio mastering, LUFS metering, BPM/key, stem prep, royalty CSV auditing, DJ & guitar rig tools.
---

# Bump Tools — Artist Audio & Rig MCP (36 Tools + 8 Agent Skills)

Connect the remote Streamable HTTP MCP server (`fm.bump.tools/bump-tools`, v3.1.0):

```bash
claude mcp add --transport http bump-tools https://tools.bump.fm/api/mcp \
  --header "Authorization: Bearer YOUR_BUMP_ARTIST_MCP_TOKEN"
```

Or install all 8 modular Agent Skills (`bump-tools-mcp`, `bump-mastering-release`, `bump-royalty-music-business`, `bump-mix-audio-repair`, `bump-production-songwriting`, `bump-dj-live-stage`, `bump-guitar-hardware-rig`, `bump-promo-clips-editing`):

```bash
npx skills add BumpIntoPresent/bump-tools-mcp
```

- Repository: https://github.com/BumpIntoPresent/bump-tools-mcp
- Connect Portal (OAuth 2.1 / free Bearer key): https://tools.bump.fm/mcp
- Free Browser-Local Web Studio: https://tools.bump.fm
