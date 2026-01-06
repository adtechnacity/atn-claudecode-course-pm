# Key Metrics at adtechnacity

Understanding these metrics is essential for PM work at adtechnacity. Every feature we build should ultimately impact one or more of these KPIs.

---

## Primary Performance Metrics

### ROAS (Return on Ad Spend)
**Definition:** Revenue generated divided by advertising spend

```
ROAS = Revenue / Ad Spend
```

**Example:** If we spend $10,000 and generate $35,000 in revenue, ROAS = 3.5x

**Why It Matters:** ROAS is the north star metric for most clients. It directly measures the efficiency of ad spend.

**Typical Targets:**
- Prospecting campaigns: 2-3x ROAS
- Retargeting campaigns: 4-6x ROAS
- Blended (all campaigns): 3-4x ROAS

---

### CPA (Cost Per Acquisition)
**Definition:** Total ad spend divided by number of conversions

```
CPA = Ad Spend / Conversions
```

**Example:** $10,000 spend / 200 purchases = $50 CPA

**Why It Matters:** CPA tells us how efficiently we're acquiring customers. Lower is better, but must be balanced against volume.

**Considerations:**
- CPA varies widely by industry ($20 for apparel, $150+ for financial services)
- Must account for customer lifetime value (LTV)
- Acceptable CPA = LTV / target payback period

---

### Incrementality
**Definition:** The true lift in conversions caused by advertising, beyond what would have happened organically

```
Incrementality = (Test Group Conversions - Control Group Conversions) / Test Group Conversions
```

**Example:** If test group had 1,000 conversions and control had 700, incrementality = 30%

**Why It Matters:** Platform-reported conversions include people who would have converted anyway. Incrementality measures the *actual* impact of ads.

**Measurement Methods:**
- Geo holdout tests
- Conversion lift studies
- Ghost ads / PSA tests
- Media mix modeling

---

### Scale Metrics

#### Spend Capacity
**Definition:** How much ad spend we can deploy efficiently

**Why It Matters:** Clients want to grow. Can we maintain ROAS while increasing spend?

#### Reach / Impressions
**Definition:** Number of unique users (reach) or total ad views (impressions)

**Why It Matters:** Indicates market penetration and awareness building.

---

## Secondary Metrics

### CTR (Click-Through Rate)
```
CTR = Clicks / Impressions
```
Measures ad engagement. Higher CTR = more relevant ads.

### CVR (Conversion Rate)
```
CVR = Conversions / Clicks
```
Measures landing page and offer effectiveness.

### CPM (Cost Per Mille)
```
CPM = (Spend / Impressions) x 1,000
```
Cost to reach 1,000 users. Indicates market competition.

### Frequency
```
Frequency = Impressions / Reach
```
Average times each user sees the ad. High frequency = creative fatigue risk.

---

## Platform-Specific Considerations

### Meta (Facebook/Instagram)
- Uses 7-day click, 1-day view attribution by default
- Modeled conversions included in reporting
- iOS14+ privacy changes affect data accuracy

### Google (Search, Display, YouTube)
- Uses last-click attribution by default
- Different conversion windows per campaign type
- Cross-device tracking limitations

### DV360 / Programmatic
- Relies heavily on impression-based attribution
- View-through conversions are significant
- Data freshness can lag 24-48 hours

### TikTok
- Newer platform with evolving measurement
- Strong view-through attribution
- Creative performance highly volatile

---

## Metric Relationships

```
Revenue = Spend x ROAS

Conversions = Spend / CPA

True Conversions = Reported Conversions x Incrementality Rate

Efficient Scale = Maintaining ROAS while increasing Spend
```

---

## Red Flags to Watch

| Metric | Warning Sign | Possible Cause |
|--------|--------------|----------------|
| ROAS | Sudden drop >20% | Creative fatigue, audience saturation, platform issue |
| CPA | Rising steadily | Increased competition, declining ad relevance |
| Incrementality | <20% | Over-targeting existing customers, poor audience selection |
| Frequency | >4x per week | Creative fatigue, too narrow targeting |
| CTR | Declining | Creative fatigue, wrong audience |

---

## For PMs: Connecting Features to Metrics

When building Maven features, always ask:
1. **Which metric does this feature impact?**
2. **How will we measure success?**
3. **What's the expected improvement?**

Example feature mapping:
- "Automated alerts for ROAS drops" → Faster response time → Better ROAS maintenance
- "DV360 integration" → More complete data → Better incrementality measurement
- "Creative performance dashboard" → Faster winner identification → Higher ROAS through better creatives
