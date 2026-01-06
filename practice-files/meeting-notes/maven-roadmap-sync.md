# Maven Roadmap Sync - Meeting Notes

**Date:** December 15, 2024
**Attendees:** Sarah (PM), David (Eng Lead), Marcus (Data), Elena (VP Client Services)

## Agenda
1. Q1 priorities review
2. DV360 integration timeline
3. Data accuracy initiative update
4. Resource allocation

## Discussion

### Q1 Priorities
Elena opened by emphasizing that client retention is the top priority for Q1. We've seen some churn in mid-market accounts citing "lack of platform coverage" as a reason. DV360 integration is the most requested feature.

Sarah shared feedback from 3 client calls last week - all mentioned wanting DV360 data in Maven. One client (Acme Corp) said they're evaluating competitors specifically because of this gap.

### DV360 Integration
David presented a rough technical assessment:
- API complexity: Medium (Google's API is well-documented)
- Data model alignment: Need to map DV360 entities to Maven schema
- Estimated effort: 6-8 weeks for basic integration, 10-12 weeks for full feature parity

Key decisions needed:
- Start with reporting only, or include bidding integration?
- Real-time sync vs batch (hourly)?
- Which DV360 metrics are must-haves?

Marcus raised concern about data reconciliation: "DV360 uses different attribution windows than our other platforms. We need to normalize this or clients will see confusing discrepancies."

### Data Accuracy Initiative
Marcus gave update on the data accuracy work:
- Current accuracy rate: 92% (target: 98%)
- Root causes identified: Attribution window mismatches, timezone issues, delayed platform reporting
- Proposed fix: Standardized attribution methodology + automated discrepancy detection

Elena: "This needs to be done BEFORE DV360 or we'll just add more inconsistency."

### Resource Allocation
Current team capacity is stretched. Options discussed:
1. Delay DV360 to Q2 and focus on data accuracy
2. Hire contractor for data accuracy, keep team on DV360
3. Do both in parallel with reduced scope

No decision made - Elena to discuss with leadership.

## Action Items
- [ ] Sarah: Write PRD for DV360 integration (due: Dec 22)
- [ ] David: Create technical design doc for DV360 API integration
- [ ] Marcus: Document attribution methodology recommendation
- [ ] Elena: Get headcount decision from leadership by EOW

## Next Meeting
December 22, 2024 - DV360 PRD review
