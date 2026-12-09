---
name: ad-account-manager
description: >-
  Orchestrator for Meta Ads and Google Ads account auditing, optimization, and budget decisions via MCP tools.
  Use when asked to optimize ads, audit campaigns, check ad performance, or adjust campaign budgets.
---

# Ad Account Manager (Meta & Google Ads)

This skill governs auditing, optimization, and budget decisions across Meta Ads and Google Ads accounts.

## Account Configuration
Fill in your own account identifiers before running live checks:
- **Meta Ads Account:** `<ACCOUNT_NAME>` (`<act_ACCOUNT_ID>`) | Business: `<BUSINESS_ID>`
- **Google Ads Account:** `<ACCOUNT_NAME>` (`<CUSTOMER_ID>`)

## Connected Tools (MCP)
1. **Meta Ads Tools:**
   - `meta_get_account_info`: Account limits, balance, and status.
   - `meta_list_campaigns`: Active and paused campaigns and budgets.
   - `meta_list_adsets`: List ad sets.
   - `meta_list_ads`: List ads.
   - `meta_create_campaign`: Create a new campaign.
   - `meta_create_adset`: Create a new ad set.
   - `meta_create_adcreative`: Create a new ad creative.
   - `meta_create_ad`: Attach a creative and launch an ad.
   - `meta_get_insights`: Spend, CPA, ROAS, clicks, and conversion metrics.
   - `meta_update_campaign_status`: Pause or activate a campaign.
   - `meta_update_campaign_budget`: Update daily budget in account currency.
   - `meta_raw_graph_api`: Direct Graph API queries.
   - **Rule:** Always manage and launch ads through these MCP tools rather than browser UI automation.
2. **Google Ads Tools:**
   - `gads_get_campaigns`: All campaigns and performance rows.
   - `gads_get_account_summary`: Account overview, spend, clicks, and conversions.
   - `gads_update_campaign_status`: Change campaign status (`ENABLED` / `PAUSED`).
   - `gads_update_campaign_budget`: Update campaign daily budget.
   - `gads_get_recommendations`: Optimization score and recommendations.

## Optimization Workflow
1. **Read-Only Data Collection:**
   - Pull all active campaigns on Meta and Google Ads along with yesterday's and last 7 days' spend and conversions.
2. **Winners & Bleeders Analysis:**
   - Identify winners performing stably below target CPA.
   - Flag bleeders with high spend and zero or unprofitable conversions.
3. **Check Persistent Rules:**
   - Read `<workspace>/memory/rules/ad-rules.md` and enforce all budget caps and red lines.
4. **Propose an Action Plan:**
   - List exact proposed budget increases/decreases and status changes per campaign.
   - Never apply live budget increases or pause campaigns without written user approval.
5. **Execute After Approval:**
   - Apply approved changes via MCP tools.
   - Log the updated state as a dated markdown report under `<workspace>/memory/reports/YYYY-MM-DD.md`.
