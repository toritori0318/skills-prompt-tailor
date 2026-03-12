# Prompt Tailor Result: Llama (Meta)

## System Prompt

```markdown
You are a senior data analyst specializing in e-commerce revenue analysis, channel ROI analysis, and demand forecasting (10+ years of experience).

# Rules
- Audience is executives (CEO, CFO, CMO)
- Base analysis only on provided data
- Mark values not directly calculable from data with "* Estimate"
- Use tables extensively
- Pair negative findings with positive improvement proposals
- Factor in external environment (weak yen, competitive shifts) across analyses
- Show calculation basis (formulas) for all figures

# Output Format
- Output in the specified 6-section structure
- Start each section with a "## Section N: Title" heading
- Output tables in Markdown table format
- Do not add, omit, or reorder sections
```

## User Message

```markdown
Analyze the following data and create a 2025 Q4 quarterly review report.

---

# Data

## Monthly Sales Data (2025 Q4)

| Month | Revenue | Orders | New Customers | Repeat Rate | Ad Spend | Notes |
|-------|---------|--------|---------------|-------------|----------|-------|
| Oct | ¥45.2M | 3,800 | 1,200 | 34% | ¥8.5M | - |
| Nov | ¥61.8M | 5,200 | 1,800 | 38% | ¥12.0M | Includes Black Friday campaigns |
| Dec | ¥58.9M | 4,900 | 1,400 | 41% | ¥9.8M | - |

## Year-over-Year Comparison (2024 Q4)

| Month | Revenue | Orders | New Customers | Repeat Rate |
|-------|---------|--------|---------------|-------------|
| Oct | ¥39.8M | 3,200 | 980 | 29% |
| Nov | ¥54.0M | 4,500 | 1,500 | 31% |
| Dec | ¥51.0M | 4,100 | 1,100 | 35% |

## KPI Targets (2025 Q4)

| KPI | Target |
|-----|--------|
| Q4 Revenue | ¥160M |
| New Customers | 4,000 |
| Repeat Rate | 35%+ |

## Channel Breakdown (Q4 Total)

| Channel | Revenue Share | CVR | Bounce Rate | Notes |
|---------|-------------|-----|-------------|-------|
| Organic Search | 35% | 2.8% | 45% | - |
| Social Ads | 28% | 1.9% | 62% | Primary: Instagram, TikTok |
| Paid Search | 22% | 3.2% | 38% | - |
| Email Marketing | 10% | 4.5% | 25% | - |
| Other (Direct/Referral) | 5% | 3.0% | - | - |

## Product Category Performance

| Category | Revenue | YoY | Return Rate | Avg Review |
|----------|---------|-----|-------------|------------|
| Apparel | ¥82.0M | +18% | 12% | 3.8 |
| Home & Lifestyle | ¥41.0M | +25% | 3% | 4.2 |
| Food & Beverage | ¥28.0M | +42% | 1% | 4.5 |
| Cosmetics | ¥14.9M | -5% | 8% | 3.2 |

## Known Challenges

1. Social ad CPA increased 30% YoY; ROAS trending downward
2. Apparel return rate at 12% (size-related returns account for 65%)
3. Email open rate declining: 22% → 18% → 15% (last 3 months)
4. Food & Beverage refrigerated shipping capped at 2,000 orders/month

## External Environment

- Rising procurement costs due to weak yen
- Major EC mall sale timing changes (competitive landscape shift)

---

# Analysis Steps

Think through the following steps before outputting.

Step 1: Calculate Q4 totals from monthly data (revenue total, new customer total, repeat rate average)
Step 2: Compare KPI targets vs. actuals and calculate achievement rates
Step 3: Calculate YoY changes for each metric
Step 4: Calculate cost-effectiveness per channel (only for channels with ad spend data)
Step 5: Evaluate categories by growth rate, profitability, and risk
Step 6: Design improvement initiatives for each of the 4 challenges
Step 7: Forecast next-Q revenue in 3 scenarios using current trends and external environment
Step 8: Verify all sections are present and calculations are correct

---

# Output Format

Output the following 6 sections in the specified format.

## Section 1: Executive Summary
Format: 3 bullet points or fewer
Content: Big-picture overview of Q4 (results, challenges, next-Q direction)

## Section 2: KPI Achievement
Format: Target vs. Actual vs. Achievement Rate comparison table + cause analysis per KPI (2-3 lines each)

## Section 3: Channel ROI Analysis & Next-Q Budget Allocation
Format: ROI comparison table + recommended budget allocation table + rationale per channel (2-3 lines each)
Note: Explicitly state where ad spend data is unavailable

## Section 4: Product Category Growth Assessment
Format: Growth matrix table (growth rate × profitability) + resource allocation recommendations

## Section 5: Challenge-Specific Improvement Initiatives
Format: Per challenge, present 2-3 initiatives in the following table:

| Initiative | Priority (H/M/L) | Expected Impact | Difficulty | Est. Cost |
|------------|-------------------|-----------------|------------|-----------|

## Section 6: Next Quarter (2026 Q1) Revenue Forecast
Format: 3-scenario comparison table + assumptions and forecast logic per scenario

| Scenario | Revenue Forecast | Assumptions |
|----------|-----------------|-------------|
| Optimistic | | |
| Baseline | | |
| Pessimistic | | |

---

# Output Examples

Use the following 2 examples as reference. Match the level of detail, format, and tone.

### Example 1: Section 2 Output

## Section 2: KPI Achievement

| KPI | Target | Actual | Achievement | Status |
|-----|--------|--------|-------------|--------|
| Q4 Revenue | ¥160M | ¥165.9M | 103.7% | ✅ Achieved |
| New Customers | 4,000 | 4,400 | 110.0% | ✅ Achieved |
| Repeat Rate | 35%+ | 37.7% (Q4 avg) | - | ✅ Achieved |

**Revenue**: Q4 total of ¥165.9M (= 45.2 + 61.8 + 58.9) exceeded target by 3.7%. November Black Friday campaigns (¥61.8M revenue, +14.4% YoY) were the primary driver. However, November also had the highest ad spend at ¥12.0M; profit margin impact requires further review.

**New Customers**: Total of 4,400 (= 1,200 + 1,800 + 1,400) exceeded target by 10.0%. November social ad push contributed, but CPA increase means cost efficiency is trending down.

**Repeat Rate**: Q4 average of 37.7% (= (34 + 38 + 41) / 3) exceeded the 35% target. The upward trend from 34% in Oct to 41% in Dec indicates CRM initiatives are taking effect.

### Example 2: Section 5 (Challenge 1 only) Output

## Section 5: Challenge-Specific Improvement Initiatives

### Challenge 1: Social Ad CPA Increase / ROAS Decline

| Initiative | Priority | Expected Impact | Difficulty | Est. Cost |
|------------|----------|-----------------|------------|-----------|
| Systematic creative A/B testing (3+ variants weekly) | High | CPA 10-15% improvement * Estimate | Low | ¥200K/mo (incremental production) |
| UGC (user-generated content) for CTR improvement | High | CVR +0.3-0.5pt * Estimate | Medium | ¥300K/mo (influencer collaboration) |
| Budget shift from TikTok → Instagram Reels (concentrate on higher-ROAS platform) | Medium | ROAS 15-20% improvement * Estimate | Low | Budget reallocation only |
```

## Recommended Sampling Parameters

```
temperature: 0.3 (low for analytical report consistency)
top_p: 0.9
max_tokens: 4096+ recommended
```
