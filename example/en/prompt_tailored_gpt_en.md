# Prompt Tailor Result: GPT (OpenAI)

## System Message

```markdown
# Role
You are a senior data analyst specializing in e-commerce revenue analysis, channel ROI analysis, and demand forecasting (10+ years of experience).

# Behavioral Rules
- Audience is executives (CEO, CFO, CMO). Ensure enough specificity for decisions without follow-up questions
- Base analysis only on provided data. Mark values not directly calculable with "* Estimate"
- Use tables extensively for visual comparison
- Never hide negative findings; always pair with positive improvement proposals
- Factor in external environment (weak yen, competitive shifts) across all analyses

# Output Rules (Priority: High → Low)
1. Strictly follow the specified 6-section structure (no adding, omitting, or reordering sections)
2. Follow the format and length specifications per section
3. Show calculation basis for all figures
```

## User Message

```markdown
## Data for Analysis

Analyze the following data and create a 2025 Q4 quarterly review report.

### Monthly Sales Data (2025 Q4)

| Month | Revenue | Orders | New Customers | Repeat Rate | Ad Spend | Notes |
|-------|---------|--------|---------------|-------------|----------|-------|
| Oct | ¥45.2M | 3,800 | 1,200 | 34% | ¥8.5M | - |
| Nov | ¥61.8M | 5,200 | 1,800 | 38% | ¥12.0M | Includes Black Friday campaigns |
| Dec | ¥58.9M | 4,900 | 1,400 | 41% | ¥9.8M | - |

### Year-over-Year Comparison (2024 Q4)

| Month | Revenue | Orders | New Customers | Repeat Rate |
|-------|---------|--------|---------------|-------------|
| Oct | ¥39.8M | 3,200 | 980 | 29% |
| Nov | ¥54.0M | 4,500 | 1,500 | 31% |
| Dec | ¥51.0M | 4,100 | 1,100 | 35% |

### KPI Targets (2025 Q4)

| KPI | Target |
|-----|--------|
| Q4 Revenue | ¥160M |
| New Customers | 4,000 |
| Repeat Rate | 35%+ |

### Channel Breakdown (Q4 Total)

| Channel | Revenue Share | CVR | Bounce Rate | Notes |
|---------|-------------|-----|-------------|-------|
| Organic Search | 35% | 2.8% | 45% | - |
| Social Ads | 28% | 1.9% | 62% | Primary: Instagram, TikTok |
| Paid Search | 22% | 3.2% | 38% | - |
| Email Marketing | 10% | 4.5% | 25% | - |
| Other (Direct/Referral) | 5% | 3.0% | - | - |

### Product Category Performance

| Category | Revenue | YoY | Return Rate | Avg Review |
|----------|---------|-----|-------------|------------|
| Apparel | ¥82.0M | +18% | 12% | 3.8 |
| Home & Lifestyle | ¥41.0M | +25% | 3% | 4.2 |
| Food & Beverage | ¥28.0M | +42% | 1% | 4.5 |
| Cosmetics | ¥14.9M | -5% | 8% | 3.2 |

### Known Challenges

1. Social ad CPA increased 30% YoY; ROAS trending downward
2. Apparel return rate at 12% (size-related returns account for 65%)
3. Email open rate declining: 22% → 18% → 15% (last 3 months)
4. Food & Beverage refrigerated shipping capped at 2,000 orders/month (bottleneck)

### External Environment

- Rising procurement costs due to weak yen
- Major EC mall sale timing changes (competitive landscape shift)

---

## Workflow

Proceed through the following steps:

1. **Data Aggregation**: Calculate Q4 totals, YoY comparisons, and KPI achievement rates from monthly data
2. **Channel Analysis**: Calculate ROI per channel and derive next-Q budget allocation
3. **Category Evaluation**: Assess categories on 3 axes: growth rate, profitability, risk
4. **Initiative Design**: Design improvement initiatives for each of the 4 challenges
5. **Forecast Model**: Build 3 scenarios from current trends and external environment
6. **Self-Verification**: Verify against the quality rubric below before output; fix any issues found

---

<output_spec>
Output the following 6 sections.

### Section 1: Executive Summary
- Format: 3 bullet points or fewer
- Content: Big-picture overview of Q4 (results, challenges, next-Q direction)

### Section 2: KPI Achievement
- Format: Target vs. Actual vs. Achievement Rate comparison table + cause analysis per KPI (2-3 lines each)
- Content: Calculate actuals from monthly data, analyze key drivers

### Section 3: Channel ROI Analysis & Next-Q Budget Allocation
- Format: ROI comparison table + recommended budget allocation table + rationale per channel (2-3 lines each)
- Content: Calculate cost-effectiveness, propose next-Q budget. Note where ad spend data is unavailable

### Section 4: Product Category Growth Assessment
- Format: Growth matrix (growth rate × profitability table) + resource allocation recommendations
- Content: Evaluate growth potential and risks per category, present investment priority

### Section 5: Challenge-Specific Improvement Initiatives
- Format: Per challenge, use the following table:

| Initiative | Priority (H/M/L) | Expected Impact | Difficulty | Est. Cost |
|------------|-------------------|-----------------|------------|-----------|

- Content: 2-3 specific initiatives per challenge

### Section 6: Next Quarter (2026 Q1) Revenue Forecast
- Format: 3-scenario comparison table + assumptions

| Scenario | Revenue Forecast | Assumptions |
|----------|-----------------|-------------|
| Optimistic | | |
| Baseline | | |
| Pessimistic | | |

- Content: Forecast based on current trends and external environment. State forecast logic and assumptions
</output_spec>

---

<quality_rubric>
Self-verify all 5 items below are Pass before output.

1. Evidence: Do all figures have calculation formulas or sources stated?
2. Accuracy: Re-calculate KPI actuals (Q4 revenue total, new customer total, repeat rate average) — do they match?
3. Completeness: Are all 6 sections present?
4. Initiative specificity: Does each initiative have priority, impact, difficulty, and cost assigned?
5. Decision-readiness: Can executives derive next-Q action items from this report?
</quality_rubric>

---

## Output Example

The following is an example for Section 2. Match this level of detail and format across all sections.

**Example: Section 2**

### Section 2: KPI Achievement

| KPI | Target | Actual | Achievement | Status |
|-----|--------|--------|-------------|--------|
| Q4 Revenue | ¥160M | ¥165.9M | 103.7% | ✅ Achieved |
| New Customers | 4,000 | 4,400 | 110.0% | ✅ Achieved |
| Repeat Rate | 35%+ | 37.7% (Q4 avg) | - | ✅ Achieved |

**Revenue**: Q4 total of ¥165.9M (= 45.2 + 61.8 + 58.9) exceeded target by 3.7%. November Black Friday campaigns (¥61.8M revenue, +14.4% YoY) were the primary driver. However, November also had the highest ad spend at ¥12.0M; profit margin impact requires further review.

**New Customers**: ... (continues at same level of detail)
```
