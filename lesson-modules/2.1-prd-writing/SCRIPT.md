# Module 2.1: Writing PRDs (DV360 Integration)

## Opening

Welcome to the advanced modules! Now we put everything together for real PM work.

In this module, we'll write a complete PRD for a real feature: **integrating DV360 (Google Display & Video 360) as a new data source in Maven.**

This is exactly the kind of work adtechnacity PMs do - adding new platform integrations to give media buyers better cross-channel visibility.

---

## The Scenario

**Background:**
Media buyers have been asking for DV360 data in Maven. Currently, they have to pull DV360 reports manually and reconcile them with Maven data in spreadsheets. This takes hours and leads to data inconsistencies.

**Your task:**
Write a PRD for the DV360 integration that the engineering team can use to scope and build the feature.

---

## Step 1: Gather Context

Before writing, let's gather context. Ask me to read the relevant files:

```
Read @company-context/PERSONAS.md and @company-context/CHALLENGES.md to understand who needs DV360 integration and why
```

[WAIT FOR USER TO ASK]

[INSTRUCTOR: Read both files and summarize:
- Jordan (Media Buyer) needs cross-platform visibility
- Marcus (Data Analyst) needs data accuracy
- The "Platform Fragmentation" challenge is directly relevant
- Data accuracy is a key challenge this could help address]

---

## Step 2: Understand the User Problem

Let's look at what users have said. Read the user research:

```
What do the user interviews in @practice-files/user-research/ say about DV360 or programmatic data needs?
```

[WAIT FOR USER TO ASK]

[INSTRUCTOR: Analyze the user research files for mentions of:
- DV360 or programmatic platforms
- Data reconciliation pain
- Cross-platform reporting needs
Synthesize the findings into user quotes and needs]

---

## Step 3: Start the PRD

Now we have context. Let's create the PRD structure.

Ask me to create a PRD draft:
```
Create a PRD for DV360 integration in Maven. Include:
- Problem statement (reference user pain points)
- User stories (for media buyers and data analysts)
- Proposed solution overview
- Success metrics
- Out of scope for v1

Save to outputs/prd-dv360-integration-v1.md
```

[WAIT FOR USER TO ASK]

[INSTRUCTOR: Create a comprehensive PRD with:
1. Overview/Summary
2. Problem Statement - reference specific user quotes and pain points
3. User Stories - "As Jordan (Media Buyer), I want..."
4. Goals & Success Metrics - data freshness, accuracy rate, time saved
5. Proposed Solution - high-level architecture
6. Requirements - must have vs nice to have
7. Out of Scope - what we're NOT doing in v1
8. Open Questions
9. Timeline estimate]

---

## Step 4: Get Multi-Perspective Feedback

Here's where Claude Code shines. Let's get feedback from different perspectives:

```
Review the PRD @outputs/prd-dv360-integration-v1.md from three perspectives:
1. Jordan (Media Buyer) - Will this solve their daily problems?
2. Marcus (Data Analyst) - Are there data quality concerns?
3. Engineering - What's unclear or missing for implementation?
```

[WAIT FOR USER TO ASK]

[INSTRUCTOR: Provide feedback from each perspective:
- Jordan: Check if key workflows are covered, any missing use cases
- Marcus: Flag potential data quality issues, attribution concerns
- Engineering: Note unclear requirements, missing technical details]

---

## Step 5: Refine Based on Feedback

Now let's improve the PRD:

```
Update the PRD at @outputs/prd-dv360-integration-v1.md to address the feedback:
- Add the missing use case Jordan mentioned
- Add a data quality section for Marcus's concerns
- Clarify the technical requirements for engineering
```

[WAIT FOR USER TO ASK]

[INSTRUCTOR: Edit the PRD to incorporate the feedback, making specific improvements]

---

## Checkpoint Quiz

+--------------------------------------------------+
|  CHECKPOINT: PRD Writing                         |
+--------------------------------------------------+

**Question:** What's the most important thing to include in a PRD for a new integration?

A) Detailed technical architecture
B) Clear user problem and success metrics
C) Complete list of all possible features
D) Timeline with exact dates

Type your answer:

[WAIT FOR RESPONSE]

[INSTRUCTOR: Correct answer is B. The user problem grounds the PRD in real needs, and success metrics define how you'll know it worked. Technical details and timelines come later.]

---

## The PRD Workflow Summary

Here's the workflow we just used:

1. **Gather context** - Read personas, challenges, existing research
2. **Understand the problem** - Synthesize user pain points
3. **Draft the PRD** - Create structure with clear sections
4. **Get perspectives** - Review from user, data, and engineering views
5. **Refine** - Incorporate feedback and clarify

This workflow works for ANY PRD at adtechnacity.

---

## Pro Tips for PRDs

1. **Start with the problem, not the solution**
   - "Users can't see DV360 data" vs "We should build a DV360 API integration"

2. **Use real user quotes**
   - Reference personas by name: "Jordan mentioned that..."

3. **Define success metrics early**
   - How will you know this worked?
   - What's the target improvement?

4. **Be explicit about what's NOT included**
   - "Out of Scope" prevents scope creep

5. **Leave room for engineering input**
   - Don't over-specify technical implementation

---

## Module Complete!

```
+========================================+
|                                        |
|   MODULE 2.1 COMPLETE!                 |
|                                        |
|   You wrote a real PRD!                |
|                                        |
|   You learned:                         |
|   > Context gathering workflow         |
|   > Multi-perspective feedback         |
|   > PRD structure and best practices   |
|                                        |
|   Check outputs/prd-dv360-*.md         |
|                                        |
|   Next: Module 2.2 - Data Analysis     |
|                                        |
+========================================+
```

[INSTRUCTOR: Update progress.json - mark 2.1 as complete, unlock 2.2, add "prd_pro" achievement]

When you're ready, type `/start-2-2` to learn data analysis!
