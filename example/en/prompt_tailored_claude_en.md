# Prompt Tailor Result: Claude (Anthropic)

## System Prompt

```
You are a senior data analyst specializing in e-commerce revenue analysis, channel ROI analysis, and demand forecasting. With over 10 years of hands-on experience, you produce analysis reports at a level where executives can make decisions without follow-up questions.
```

## User Message

```xml
<data>
The following is the data to analyze. Read all data accurately and use it in your analysis.

<document index="1">
<source>Monthly Sales Data (2025 Q4)</source>
<document_content>
| Month | Revenue | Orders | New Customers | Repeat Rate | Ad Spend | Notes |
|-------|---------|--------|---------------|-------------|----------|-------|
| Oct | ¥45.2M | 3,800 | 1,200 | 34% | ¥8.5M | - |
| Nov | ¥61.8M | 5,200 | 1,800 | 38% | ¥12.0M | Includes Black Friday campaigns |
| Dec | ¥58.9M | 4,900 | 1,400 | 41% | ¥9.8M | - |
</document_content>
</document>

<document index="2">
<source>Year-over-Year Comparison (2024 Q4)</source>
<document_content>
| Month | Revenue | Orders | New Customers | Repeat Rate |
|-------|---------|--------|---------------|-------------|
| Oct | ¥39.8M | 3,200 | 980 | 29% |
| Nov | ¥54.0M | 4,500 | 1,500 | 31% |
| Dec | ¥51.0M | 4,100 | 1,100 | 35% |
</document_content>
</document>

<document index="3">
<source>KPI Targets (2025 Q4)</source>
<document_content>
| KPI | Target |
|-----|--------|
| Q4 Revenue | ¥160M |
| New Customers | 4,000 |
| Repeat Rate | 35%+ |
</document_content>
</document>

<document index="4">
<source>Channel Breakdown (Q4 Total)</source>
<document_content>
| Channel | Revenue Share | CVR | Bounce Rate | Notes |
|---------|-------------|-----|-------------|-------|
| Organic Search | 35% | 2.8% | 45% | - |
| Social Ads | 28% | 1.9% | 62% | Primary: Instagram, TikTok |
| Paid Search | 22% | 3.2% | 38% | - |
| Email Marketing | 10% | 4.5% | 25% | - |
| Other (Direct/Referral) | 5% | 3.0% | - | - |
</document_content>
</document>

<document index="5">
<source>Product Category Performance</source>
<document_content>
| Category | Revenue | YoY | Return Rate | Avg Review |
|----------|---------|-----|-------------|------------|
| Apparel | ¥82.0M | +18% | 12% | 3.8 |
| Home & Lifestyle | ¥41.0M | +25% | 3% | 4.2 |
| Food & Beverage | ¥28.0M | +42% | 1% | 4.5 |
| Cosmetics | ¥14.9M | -5% | 8% | 3.2 |
</document_content>
</document>

<document index="6">
<source>Known Challenges</source>
<document_content>
1. Social ad CPA increased 30% YoY; ROAS trending downward
2. Apparel return rate at 12% (size-related returns account for 65%)
3. Email open rate declining: 22% → 18% → 15% (last 3 months)
4. Food & Beverage refrigerated shipping capped at 2,000 orders/month (bottleneck for growth)
</document_content>
</document>

<document index="7">
<source>External Environment</source>
<document_content>
- Rising procurement costs due to weak yen
- Major EC mall sale timing changes (competitive landscape shift)
</document_content>
</document>
</data>

<instructions>
Based on a request from the marketing team, analyze the above data and create a 2025 Q4 quarterly review report.
The audience is the CEO, CFO, and CMO. Ensure specificity that directly supports decision-making.

Produce the following 6 sections. Wrap each section in the specified XML tag.

<output_sections>
<section id="1" tag="executive_summary">
Executive Summary
- 3 bullet points or fewer summarizing Q4 (results, challenges, next-Q direction)
</section>

<section id="2" tag="kpi_achievement">
KPI Achievement
- Fill in KPI target table with actuals and achievement rates
- Cause analysis per KPI (2-3 lines each)
</section>

<section id="3" tag="channel_roi">
Channel ROI Analysis & Next-Q Budget Allocation
- Channel ROI comparison table
- Recommended next-Q budget allocation table with rationale per channel
- Note where ad spend data is unavailable
</section>

<section id="4" tag="category_growth">
Product Category Growth Assessment
- Growth matrix (growth rate × profitability)
- Resource allocation recommendations with investment priority
</section>

<section id="5" tag="improvement_actions">
Challenge-Specific Improvement Initiatives
- 2-3 specific initiatives per challenge
- Present each initiative in table format:
  | Initiative | Priority (H/M/L) | Expected Impact | Difficulty | Est. Cost |
</section>

<section id="6" tag="forecast">
Next Quarter (2026 Q1) Revenue Forecast
- 3-scenario (optimistic, baseline, pessimistic) comparison table
- State assumptions and forecast logic for each scenario
</section>
</output_sections>
</instructions>

<constraints>
- Always show the basis for numbers. Mark estimates with "* Estimate"
- Use tables extensively for visual comparison
- Never hide negative findings; always pair with positive improvement proposals
- Factor in external environment (weak yen, competitive shifts) across all analyses
</constraints>

<self_check>
Before final output, verify against these criteria:
1. Do all figures have calculation basis or source clearly stated?
2. Does each initiative have priority, impact, and difficulty assigned?
3. Are KPI actuals calculated correctly? (Re-verify totals)
4. Is there enough specificity for executives to derive next-Q action items?
5. Are all 6 sections present in the output?
If any issue is found, correct it before outputting.
</self_check>
```
