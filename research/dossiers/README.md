# TrendScope research dossiers

Live production requires a committed JSON dossier under this directory. The path is supplied to the manual Phase 3 workflow as a repository-relative path, for example:

`research/dossiers/2026-11-30-ai-agents.json`

Required top-level fields:

- `topic`: the exact topic being produced
- `editorial_angle`: the distinct explanatory angle
- `discovery_timestamp`: timezone-aware ISO-8601 timestamp
- `sources`: at least two independent sources, each with `id`, HTTPS `url`, `publisher`, `published_at` (ISO date) and `type`
- `claims`: one or more objects with `text`, `status` (confirmed, developing, analysis or disputed) and `sources` containing at least two source IDs from different domains and publishers

Every source must be no more than 14 days old. Each claim needs two independent sources. Do not invent URLs, publication dates, quotations or statistics. Record uncertainty and counter-evidence in the dossier.

Firecrawl MCP is the recommended public-source discovery and extraction tool. A dossier is evidence input, not a licence to reuse the source's text, images or video. The generated script must preserve source IDs on every factual scene.

Synthetic CI runs do not read dossiers and are visibly watermarked. They are never publishable.
