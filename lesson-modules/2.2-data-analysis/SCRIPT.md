# Module 2.2: Data Analysis (Campaign Performance)

## Opening

Data analysis is a core PM skill at adtechnacity. You need to understand campaign performance, evaluate A/B tests, and make data-driven recommendations.

In this module, we'll analyze real campaign data and make recommendations - exactly like you'd do for a weekly review or client QBR.

---

## The Scenario

**Context:**
It's Monday morning. You need to prepare for the weekly performance review. The team wants to know:

1. Which platform performed best last week?
2. Is the new dashboard feature improving engagement?
3. Where should we focus optimization efforts?

Let's use Claude Code to analyze the data and build a recommendation.

---

## Step 1: Explore the Data

First, let's see what data we have:

```
What campaign data files are in @practice-files/campaign-data/?
```

[WAIT FOR USER TO ASK]

[INSTRUCTOR: List the files in the campaign-data folder and briefly describe what each contains]

---

## Step 2: Cross-Platform ROAS Analysis

Let's analyze ROAS across platforms:

```
Analyze @practice-files/campaign-data/platform-comparison.csv and tell me:
1. Which platform has the highest ROAS?
2. Which platform has the most spend?
3. Is there a correlation between spend and ROAS?
4. Any red flags?
```

[WAIT FOR USER TO ASK]

[INSTRUCTOR: Analyze the platform comparison data and provide:
- ROAS by platform with rankings
- Spend distribution
- Efficiency analysis
- Any concerning trends (e.g., high spend low ROAS)]

---

## Step 3: A/B Test Evaluation

Now let's evaluate an A/B test:

```
Analyze the A/B test results in @practice-files/campaign-data/ab-test-results.csv:
1. Is there a statistically significant winner?
2. What's the lift in the key metric?
3. Should we ship the variant?
```

[WAIT FOR USER TO ASK]

[INSTRUCTOR: Analyze the A/B test data:
- Calculate percentage differences
- Assess statistical significance (mention confidence level)
- Make a clear recommendation: ship, continue testing, or kill
- Note any caveats or segment-specific findings]

---

## Step 4: Weekly Performance Summary

Let's look at the weekly trends:

```
Analyze @practice-files/campaign-data/weekly-performance.csv and identify:
1. Week-over-week ROAS change
2. Any campaigns that need immediate attention
3. Top 3 recommendations for this week
```

[WAIT FOR USER TO ASK]

[INSTRUCTOR: Provide a comprehensive weekly analysis:
- Overall performance vs previous week
- Specific campaigns that are over/underperforming
- Actionable recommendations with reasoning]

---

## Step 5: Create the Analysis Report

Now let's put it all together:

```
Create a Weekly Performance Report that combines all our analysis:
- Executive summary (1-2 sentences)
- Platform performance section
- A/B test results and recommendation
- This week's priorities
- Risks and watchouts

Save to outputs/weekly-performance-report.md
```

[WAIT FOR USER TO ASK]

[INSTRUCTOR: Create a polished report that:
- Starts with a clear executive summary
- Organizes findings by section
- Uses tables where appropriate
- Ends with clear action items
- Is formatted for stakeholder consumption]

---

## Checkpoint Quiz

+--------------------------------------------------+
|  CHECKPOINT: Data Analysis                       |
+--------------------------------------------------+

**Question:** You see a campaign with 5x ROAS but only $500 in spend. What should you do?

A) Immediately increase the budget 10x
B) Report it as a top performer
C) Investigate whether it can scale before celebrating
D) Ignore it - too small to matter

Type your answer:

[WAIT FOR RESPONSE]

[INSTRUCTOR: Correct answer is C. High ROAS at low spend might not scale. You need to test whether the efficiency holds as you increase budget before making big moves.]

---

## Key Analysis Patterns

Here are patterns you can use for any analysis:

**Cross-Platform Comparison:**
```
Compare [metric] across [platforms/segments] and identify the top performer and any concerns
```

**A/B Test Evaluation:**
```
Analyze [test data] for statistical significance and make a ship/no-ship recommendation
```

**Trend Analysis:**
```
Identify week-over-week changes and flag anything that moved more than [X]%
```

**Anomaly Detection:**
```
Find any campaigns where [metric] is significantly above or below normal
```

---

## Pro Tips for Data Analysis

1. **Always ask "so what?"**
   - Data without insight is useless
   - Every finding should lead to an action or decision

2. **Segment before averaging**
   - Overall ROAS might hide problems in specific segments
   - Break down by platform, campaign type, or audience

3. **Watch for small sample sizes**
   - High ROAS on $100 spend means nothing
   - Always note the scale alongside performance

4. **Compare to baselines**
   - "3x ROAS" means nothing without context
   - "3x ROAS vs 2.5x target" is actionable

5. **Flag uncertainty**
   - If the data is inconclusive, say so
   - "More testing needed" is a valid conclusion

---

## Module Complete!

```
+========================================+
|                                        |
|   MODULE 2.2 COMPLETE!                 |
|                                        |
|   You analyzed campaign data!          |
|                                        |
|   You learned:                         |
|   > Cross-platform ROAS analysis       |
|   > A/B test evaluation                |
|   > Creating stakeholder reports       |
|                                        |
|   Check outputs/weekly-*.md            |
|                                        |
|   Next: Module 2.3 - Research Synth    |
|                                        |
+========================================+
```

[INSTRUCTOR: Update progress.json - mark 2.2 as complete, unlock 2.3, add "data_driven" achievement]

When you're ready for the final module, type `/start-2-3`!
