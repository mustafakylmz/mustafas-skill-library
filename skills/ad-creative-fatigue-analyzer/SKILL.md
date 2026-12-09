---
name: ad-creative-fatigue-analyzer
description: >-
  Analyzes ad creatives and copy for ad fatigue, rising frequency, and CTR decline.
  Use when checking whether ads are fatiguing, deciding if new creatives are needed, or identifying top-performing visuals.
---

# Ad Creative Fatigue & Performance Analysis

This skill detects performance degradation in ad creatives over time and structures new creative testing cycles.

## Fatigue Indicators
1. **Rising Frequency:** Campaign frequency exceeds 3.5 while CTR (Click-Through Rate) declines.
2. **CPA / CPC Spike:** 7-day CPA increases by more than 30% compared to the previous period.
3. **Early Engagement Drop:** CPM rises on an ad that previously achieved strong initial engagement.

## Action Protocol
- Flag fatiguing creatives with a "Fatigue Warning" and recommend reducing or reallocating their budget.
- Review previously winning variations or new concepts in `<memory-dir>/creatives/` to assemble a fresh test set.
