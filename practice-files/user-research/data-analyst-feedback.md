# User Interview: Marcus Thompson (Data Analyst)

**Date:** December 13, 2024
**Interviewer:** Sarah (PM)
**Duration:** 55 minutes

## Background
- Role: Senior Data Analyst
- Tenure: 4 years at adtechnacity
- Focus: Attribution modeling, data pipelines, incrementality testing
- Technical: SQL, Python, dbt, BigQuery

## Daily Workflow

**Q: Walk me through a typical day.**

Marcus: "Most of my time is split between building dashboards, debugging data issues, and running incrementality tests. The debugging part is way bigger than it should be."

"I'd estimate 30% of my week is just investigating why numbers don't match. Client sees one thing, platform says another, Maven shows a third number. I'm the one who has to figure out why."

## Pain Points

**Q: What's the most frustrating part of your job?**

Marcus: "Data quality. It's always data quality. We're pulling from 15+ platforms, each with their own attribution logic, their own timezones, their own definition of a 'conversion.' Getting all of that to tell a consistent story is... hard."

"The worst is when a client catches a discrepancy before we do. That's an immediate trust hit that takes weeks to recover from."

**Q: Can you give a specific example?**

Marcus: "Sure. Last month, one of our top accounts noticed that Maven showed 450 conversions for a campaign but Meta showed 520. Turns out it was a timezone issue - we were cutting off at midnight UTC but Meta was using the client's local timezone. Took me 6 hours to diagnose and fix."

"That kind of thing shouldn't happen. We need automated checks that catch discrepancies before clients do."

## Feature Requests

**Q: If you could add one thing to Maven, what would it be?**

Marcus: "Automated data quality monitoring. Every night, compare Maven data to source platforms. If there's more than a 5% discrepancy, alert someone before the client sees it."

**Q: What about new integrations like DV360?**

Marcus: "Yeah, we need DV360 badly. But I'd actually prefer we fix our data accuracy issues FIRST. Adding another data source when we can't keep the current ones consistent is just adding more problems."

"If we do add DV360, we need to be really careful about attribution methodology. DV360 has different default windows than Meta and Google. We need a normalization layer."

**Q: Anything else?**

Marcus: "Better incrementality testing tools. Right now I'm doing geo holdouts manually in spreadsheets. Would love a proper incrementality framework in Maven."

## Quotes

> "Every platform lies to you differently. My job is to find the truth in the middle."

> "I'd rather have accurate data from 10 platforms than inaccurate data from 15."

> "Data discrepancies are like cockroaches - if a client sees one, there are probably 50 you haven't found yet."

## Observer Notes
- Deeply concerned about data accuracy - higher priority than new features
- Specific about the root causes (attribution windows, timezones)
- Wants automated monitoring rather than manual investigation
- Cautious about DV360 - worried it will add complexity before existing issues are fixed
- Incrementality testing is a sophisticated need - might be separate initiative
- Very technical perspective but aligned with client trust concerns
