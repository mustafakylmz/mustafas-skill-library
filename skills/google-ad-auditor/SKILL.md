---
name: google-ad-auditor
description: >-
  Audits Google Ads (Search, Shopping, Performance Max) search terms, negative keywords, and quality score.
  Use when scanning search queries, adding negative keywords, or improving campaign efficiency and quality score.
---

# Google Ads Audit & Optimization

Optimizes Search, Shopping, and Performance Max performance for a Google Ads account (`<CUSTOMER_ID>`).

## Audit Checklist
1. **Search Terms Review:**
   - Identify irrelevant or low-intent queries and prepare negative keyword additions.
   - Filter out broad, off-topic terms that waste budget without conversions.
2. **Optimization Score & Recommendations:**
   - Fetch Google's recommendation cards via `gads_get_recommendations` (or the equivalent Google Ads tool).
   - Filter out harmful auto-apply suggestions (such as unnecessary broad match expansions or uncontrolled budget increases).
3. **Budget-Constrained Campaign Check:**
   - For campaigns marked "Limited by budget" (e.g., `<CAMPAIGN_NAME>`), review CPC bidding caps, ad scheduling, and keyword focus to maximize return within the cap.
