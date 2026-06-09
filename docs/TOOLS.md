# Tool Reference

The Keyword.com MCP exposes **67 tools**, grouped by purpose below — mirroring the [official docs](https://keyword.com/docs/mcp/). Each tool's name is the literal value your AI passes to `tools/call`.

Read tools run silently. Tools marked **write** prompt for OAuth-scoped consent on first use; *destructive* ones cannot be undone via the MCP and should be confirmed before firing.

> Discovery usually starts with `list_projects` (or `search_projects` if you named one). AI Visibility is a separate surface — start with `aiv_list_domains`.

---

## Projects & groups

| Tool | Purpose |
|---|---|
| `list_projects` | Every project the user owns with keyword counts, tags, and nested subprojects. No parameters. |
| `search_projects` | Find projects by name with case-insensitive substring match. |
| `get_project` | Full project details, keyword counts, tags, branding, subprojects. |
| `add_project` | Create a new keyword-tracking project, idempotent by name. **write** |
| `create_group` | Create a sub-project (group) under an existing parent project. **write** |
| `archive_project` | Archive a project — pause tracking without losing history. **write** |
| `restore_project` | Restore a previously archived project to active tracking. **write** |
| `delete_project` | Permanently delete a project and all its keywords. **write** · *destructive* |

## Keywords

| Tool | Purpose |
|---|---|
| `list_keywords` | A project's keywords with rank, MSV, CPC, and change metrics. Sort by `change_7d` for gainers/losers. |
| `search_keywords` | Search the user's keywords across every project, by text + filters (rank, country, language, tags, URL). |
| `get_keyword` | One keyword's current rank, MSV, CPC, change, and lifecycle state. |
| `add_keywords` | Add tracked keywords to a project in bulk (up to 100 per call). **write** |
| `update_keywords` | Bulk-update URL, region, language, type, and other attributes. Accepts a `tags: { attach, detach }` block for inline tag changes. **write** |
| `delete_keywords` | Soft-delete tracked keywords by id (up to 1000 per call). **write** · *destructive* |
| `move_keywords` | Move keywords across projects in bulk. Tags clone by name into the destination project. **write** |
| `refresh_individual_keywords` | On-demand SERP refresh for specific keywords by id. **write** |
| `refresh_keywords_by_project` | On-demand SERP refresh for every keyword in one or more projects. **write** |
| `export_keywords` | Export keywords to a downloadable CSV — full account or one project. **write** |
| `suggest_missing_keywords` | Surface terms a project's domain already gets impressions for in Google Search Console but isn't tracking. Returns a connect CTA if GSC isn't linked. |

## Tags

| Tool | Purpose |
|---|---|
| `search_tags` | Find tags by name within a single project. |
| `create_tag` | Create a tag in a project. Idempotent — re-creating returns the existing id with `created: false`. **write** |
| `delete_tag` | Delete a tag and its keyword pivots. **write** · *destructive* |
| `attach_tag` | Bulk-attach one or more tags to keywords. Accepts tag ids or names (missing names auto-create). **write** |
| `detach_tag` | Bulk-detach tags from keywords. **write** |

## Keyword analytics

| Tool | Purpose |
|---|---|
| `get_keyword_history` | One keyword's rank history over the last N days (up to 365). |
| `get_keyword_metrics` | Multi-timeframe rank-bucket movement for a single keyword (daily / weekly / monthly / semester / yearly / life). |
| `get_keyword_competitors` | Top competing domains for one keyword, with rank history. |
| `get_serp` | Daily SERP for one keyword (organic listings + rank) over a window. |

## Project & account performance

| Tool | Purpose |
|---|---|
| `serp_account_summary` | Cross-project keyword totals and rank-bucket distribution vs a baseline. |
| `serp_account_performance` | Per-project performance rollup vs a baseline date (paginated). |
| `serp_account_top_positions` | Per-project bucket counts (current / previous / start-of-period). |
| `serp_project_performance` | Project bucket comparison snapshot (Top 3 / 10 / 20 / 100) vs baseline. |
| `serp_visibility` | Daily visibility-score time series for a project. |
| `serp_visibility_drivers` | What drove visibility change — by keyword or by page. |
| `serp_estimated_traffic` | Daily estimated-traffic time series for a project. |
| `serp_share_of_voice` | Daily Share of Voice for the top-10 competitor domains. |
| `serp_ranking_distribution_trend` | Daily ranking-bucket distribution trend over a window. |
| `serp_concentration` | How much visibility or traffic comes from the top-N keywords. |

## Pages, intents, features

| Tool | Purpose |
|---|---|
| `serp_top_pages` | Top URLs in a project with deltas vs a baseline date. |
| `serp_ranking_urls` | Best-performing URLs snapshot — avg rank, MSV, CPC. |
| `serp_emerging_pages` | Pages whose first ranking appearance was in the last N days. |
| `serp_search_intents` | Keyword counts and estimated traffic per search-intent bucket. |
| `serp_features` | Featured Snippets, PAA, AI Overviews, and other SERP-feature counts. |

## Movement & alerts

| Tool | Purpose |
|---|---|
| `serp_movers_window` | Keywords entering / exiting top-N, consistent trends, recoveries, stagnation. |
| `serp_anomalies` | Detect unusual rank movement that crosses anomaly thresholds. |
| `get_alerts` | Account ranking alerts that crossed the user's thresholds. |
| `update_alert_settings` | Update alert preferences — recipient emails, digest frequency, min rank-change threshold, exclude-off-the-radar flag. **write** |

## Competitors & ideation

| Tool | Purpose |
|---|---|
| `get_top_competitors` | Top competitor domains in a project, ranked by SERP appearances. |
| `compare_with_competitor` | Side-by-side rank history for one keyword vs 1–10 competitor domains. Per-day timeline + summary (current / best / worst / avg / gap vs you). Auto-picks competitors when omitted. |
| `suggest_related_keywords` | Semantic keyword ideas around a seed term — with MSV / CPC / competition. |
| `suggest_competitor_keywords` | Keyword ideas mined from a competitor's ranking footprint. |

## Google Places (Maps keywords)

| Tool | Purpose |
|---|---|
| `places_autocomplete` | Resolve a free-text place name to concrete Google Place IDs. Use before `add_keywords` for Maps targets — Maps keywords rank by `gmb_place_id` and can't be invented. |
| `places_details` | Canonical details (name, address, coordinates) for a `ChIJ…` Place ID; confirms it resolves. |

## AI Visibility

| Tool | Purpose |
|---|---|
| `aiv_list_domains` | The user's tracked AI Visibility domains across LLM engines (ChatGPT, Perplexity, Gemini, AI Overviews). |
| `aiv_get_domain` | Fetch one AI Visibility domain by id. |
| `aiv_list_search_terms` | List the LLM prompts tracked for an AIV domain. |
| `aiv_metrics` | Composite AIV dashboard — visibility, sentiment, mentions, citations. |
| `aiv_sentiment` | AIV sentiment breakdown by engine (positive / neutral / negative). |
| `aiv_citations` | Who cites whom across LLM engines and prompts. |

## Account & sharing

| Tool | Purpose |
|---|---|
| `get_account_info` | Plan, usage counters, refresh-credit and AIV-credit balances. |
| `list_tracked_regions` | All search regions, languages, and device types in use. |
| `get_account_sharing_settings` | Account-wide share-link branding and visibility. |
| `update_account_sharing_settings` | Update account-wide share-link branding and visibility. **write** |
| `get_project_sharing_settings` | Per-project share-link settings and branding override. |
| `update_project_sharing_settings` | Update per-project share-link settings and overrides. **write** |

## Feedback

| Tool | Purpose |
|---|---|
| `submit_feedback` | Send feedback to the team when a tool falls short or you have an idea. |
| `contact_us` | Forward a contact-us message to the Keyword.com team — the same surface as the in-app "Contact us" / "Custom plan" dialog. Use when the user wants to talk to sales, request custom pricing, or ask about AIV credit bundles. **write** |
