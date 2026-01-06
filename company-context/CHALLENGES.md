# Current PM Challenges at adtechnacity

These are the key challenges facing the PM team. Understanding these will help you apply Claude Code to real problems you'll encounter.

---

## Challenge 1: Data Accuracy

### The Problem
Data discrepancies between advertising platforms and our internal reporting erode trust with clients and slow down decision-making.

**Common Issues:**
- Meta reports 500 conversions, Google Analytics shows 420, our dashboard shows 475
- Attribution windows differ across platforms
- Conversion deduplication is imperfect
- Delayed data from some sources creates temporary mismatches

### Impact
- Clients question our credibility
- Media buyers waste time reconciling numbers
- Decisions get delayed while "checking the data"
- QBRs require extensive data validation before presenting

### Current State
- ~92% data accuracy (target: 98%)
- Average 4 hours/week per analyst spent on data reconciliation
- 15% of client questions relate to data discrepancies

### PM Opportunities
- Automated data quality monitoring and alerts
- Clear documentation of attribution methodology
- Data source comparison tools
- Discrepancy root cause analysis features

---

## Challenge 2: Workflow Efficiency

### The Problem
Manual processes slow down our team and limit how many accounts each person can manage effectively.

**Common Bottlenecks:**
- Campaign setup requires touching multiple platforms
- Reporting takes hours of copy-paste from different sources
- Finding historical data requires digging through folders
- Cross-platform analysis means exporting CSVs and merging in Sheets

### Impact
- Media buyers manage fewer accounts than they could
- Creative strategists spend more time on admin than strategy
- Report generation delays client communication
- Scaling the team is expensive

### Current State
- Average 3 hours/week per buyer on manual reporting
- Campaign setup takes 45 minutes (target: 15 minutes)
- 60% of workflows involve manual data export/import

### PM Opportunities
- Templated campaign setup workflows
- Automated report generation and scheduling
- Unified search across all historical data
- Bulk operations for common tasks

---

## Challenge 3: AI Integration

### The Problem
The team knows AI could help but struggles to integrate it effectively into daily workflows.

**Current Struggles:**
- "I tried ChatGPT but it doesn't know our data"
- No clear guidance on where AI adds value vs. wastes time
- Concerns about data privacy with external AI tools
- Inconsistent adoption - some team members use AI, others don't

### Impact
- Missing efficiency gains from AI assistance
- Uneven skill development across the team
- Ad-hoc AI usage without best practices
- Risk of sharing sensitive data with public AI tools

### Current State
- ~30% of team uses AI tools regularly
- No standardized AI workflows
- No internal AI capabilities in Maven (yet)

### PM Opportunities
- AI-assisted campaign recommendations in Maven
- Natural language data queries
- Automated insight generation
- AI-powered creative analysis

---

## Challenge 4: Platform Fragmentation

### The Problem
Supporting 15+ advertising platforms means constant maintenance and incomplete coverage.

**Symptoms:**
- New platform requests every quarter (TikTok, Reddit, CTV, etc.)
- Each integration has different data structures
- Some platforms have better coverage than others
- Breaking API changes require emergency fixes

### Impact
- Inconsistent data quality across platforms
- Some platforms missing key metrics
- Integration maintenance consumes engineering time
- Clients frustrated when their platform isn't fully supported

### Current State
- 15 platforms integrated
- 3 platforms with "limited" integration (missing key metrics)
- Average 2 breaking API changes per quarter

### PM Opportunities
- Standardized integration framework
- Platform coverage dashboard
- Proactive API change monitoring
- Prioritization framework for new platforms

---

## Challenge 5: Client Self-Service

### The Problem
Clients want more direct access to their data without always going through their account team.

**Client Requests:**
- "Can I just pull this report myself?"
- "I want to check performance without scheduling a call"
- "Our finance team needs access to spend data"
- "Can we get automated weekly emails?"

### Impact
- Account team time spent on simple data requests
- Clients feel dependent rather than empowered
- Scaling requires adding more account managers

### Current State
- <10% of clients have any self-service access
- 40% of account manager time on ad-hoc data requests
- No client-facing dashboards

### PM Opportunities
- Client portal with curated views
- Automated report delivery
- Permission-based data access
- Self-service query tools

---

## Prioritization Framework

When deciding what to work on, consider:

| Factor | Weight | Question |
|--------|--------|----------|
| Client Impact | High | Does this improve client outcomes or experience? |
| Team Efficiency | High | Does this save significant time for our team? |
| Data Quality | Medium | Does this improve accuracy or reliability? |
| Scalability | Medium | Does this help us grow without adding headcount? |
| Technical Debt | Low | Does this reduce maintenance burden? |

---

## Quick Wins vs. Big Bets

### Quick Wins (< 2 weeks)
- Automated data quality alerts
- Report template library
- Bulk campaign operations
- Improved search functionality

### Big Bets (1-3 months)
- DV360 full integration
- Client self-service portal
- AI-powered recommendations
- Incrementality testing platform

---

## For This Course

The exercises in this course are designed around these real challenges:
- **PRD Exercise:** DV360 Integration (Platform Fragmentation challenge)
- **Data Analysis:** Cross-platform ROAS comparison (Data Accuracy challenge)
- **Research Synthesis:** Internal user feedback (Workflow Efficiency challenge)
