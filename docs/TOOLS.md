# Tool Reference

The Keyword.com MCP organizes around four surfaces: **projects & keywords**, **SERP analytics**, **AI visibility**, and **keyword research**. Discovery usually starts with `list_projects` (or `search_projects` if you named one).

> Write actions (create/add/delete/update) require the write scope on your API key. Adding to or deleting the wrong project is hard to reverse — resolve the `project_id` first.

---

## 📁 Projects

| Tool | Purpose |
|---|---|
| `list_projects` | List all tracked projects |
| `search_projects` | Resolve a project by name |
| `get_project` | Project detail |
| `add_project` | Create a new tracking project |
| `archive_project` / `restore_project` | Archive / un-archive |
| `delete_project` | Delete a project (irreversible) |
| `get_project_sharing_settings` / `update_project_sharing_settings` | Manage ViewKey / share settings |
| `list_tracked_regions` | Regions available for tracking |

## 🔑 Keywords

| Tool | Purpose |
|---|---|
| `list_keywords` | Project inventory, weekly gainers/losers, counts (`total_count`) |
| `search_keywords` | Narrow to specific terms |
| `get_keyword` | Single-keyword detail |
| `add_keywords` | Add tracked keywords (write) |
| `update_keywords` | Edit keywords (write) |
| `move_keywords` | Move keywords between projects (write) |
| `delete_keywords` | Remove keywords (write) |
| `get_keyword_metrics` | MSV / CPC / competition / rank metrics |
| `get_keyword_history` | Ranking history over time |
| `get_keyword_competitors` | Competitors ranking for a term |
| `refresh_individual_keywords` / `refresh_keywords_by_project` | Force a rank refresh |
| `export_keywords` | Single signed CSV download URL (use for "export"/"CSV"; supports `dry_run` for row count) |

## 🏷️ Tags & groups

| Tool | Purpose |
|---|---|
| `create_group` | Create a keyword group |
| `create_tag` / `delete_tag` | Manage tags |
| `attach_tag` / `detach_tag` | Tag / untag keywords |
| `search_tags` | Find tags |

---

## 🔍 SERP analytics

| Tool | Purpose |
|---|---|
| `get_serp` | Raw SERP for a tracked keyword |
| `serp_share_of_voice` | Share of voice |
| `serp_visibility` / `serp_visibility_drivers` | Visibility score + what's moving it |
| `serp_ranking_distribution_trend` | How rank buckets shift over time |
| `serp_top_pages` / `serp_emerging_pages` | Best and rising URLs |
| `serp_estimated_traffic` | Estimated organic traffic |
| `serp_features` | SERP feature presence (snippets, AI Overviews, etc.) |
| `serp_search_intents` | Intent classification per keyword |
| `serp_anomalies` | Unusual ranking movement |
| `serp_movers_window` | Biggest movers in a window |
| `serp_concentration` | Ranking concentration |
| `serp_ranking_urls` | URLs ranking for tracked terms |
| `serp_account_summary` / `serp_account_performance` / `serp_account_top_positions` | Account-level rollups |
| `serp_project_performance` | Project-level performance |
| `get_top_competitors` / `compare_with_competitor` | Competitor discovery & head-to-head |

---

## 🤖 AI visibility (AIV)

> A separate surface. Start with `aiv_list_domains` to get `domain_id`, then call the rest with `domain_id` (not `project_id`).

| Tool | Purpose |
|---|---|
| `aiv_list_domains` | List AI-visibility domains |
| `aiv_get_domain` | Domain detail |
| `aiv_metrics` | AI visibility metrics |
| `aiv_citations` | Where your brand is cited in AI answers |
| `aiv_sentiment` | Sentiment of AI mentions |
| `aiv_list_search_terms` | Terms driving AI mentions |

---

## 💡 Keyword research

> Grounded in real upstream search-volume data — the model does not invent volumes.

| Tool | Purpose |
|---|---|
| `suggest_related_keywords` | Expand from a seed term (returns MSV / CPC / competition) |
| `suggest_competitor_keywords` | What a competitor domain ranks for |
| `suggest_missing_keywords` | GSC terms the project gets impressions for but isn't tracking |

---

## 📍 Places & 🧾 account

| Tool | Purpose |
|---|---|
| `places_autocomplete` / `places_details` | Resolve locations for local tracking |
| `get_account_info` | Account detail & limits |
| `get_account_sharing_settings` / `update_account_sharing_settings` | Account-level sharing |
| `get_alerts` / `update_alert_settings` | Rank-change alerts |
| `contact_us` / `submit_feedback` | Reach the team |
