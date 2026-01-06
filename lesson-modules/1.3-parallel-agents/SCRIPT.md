# Module 1.3: Parallel Agents

## Opening

Welcome to one of the most powerful features of Claude Code: **parallel agents**.

Imagine you have 5 user interviews to analyze. Normally, you'd read each one, take notes, then synthesize. That's slow.

With parallel agents, Claude Code spins up multiple "workers" that process files simultaneously. It's like having 5 interns read 5 documents at the same time.

---

## When to Use Parallel Agents

Parallel agents are perfect when you have:
- Multiple files with similar structure
- The same task to perform on each
- No dependencies between files

**Good use cases at adtechnacity:**
- Analyzing multiple user interviews
- Processing campaign reports from different platforms
- Reviewing multiple PRD drafts
- Summarizing weekly reports across accounts

**Not good for:**
- Tasks that depend on previous results
- Single file operations
- Sequential workflows

---

## Trigger Phrases

To activate parallel processing, use phrases like:

- "For each file in..."
- "Process every file in..."
- "Analyze all files in..."
- "Run this on each document in..."

Let's try it. We have user research interviews in `practice-files/user-research/`.

Type something like:
```
For each file in @practice-files/user-research/, extract the key pain points and create a summary
```

[WAIT FOR USER TO TRY]

[INSTRUCTOR: Process each interview file in parallel, extracting pain points from each user type. Create a summary showing pain points by persona.]

See how multiple files were processed simultaneously? Each interview was analyzed independently, then the results were combined.

---

## Practical Exercise: Campaign Report Analysis

Here's a realistic scenario:

> You have weekly campaign performance reports from Meta, Google, and Programmatic. You need to identify which platform had the biggest ROAS change and why.

The files are in `practice-files/campaign-data/`.

Ask me to analyze them in parallel:
```
Analyze each campaign report in @practice-files/campaign-data/ and identify:
1. ROAS change from previous week
2. Top performing campaigns
3. Any red flags
Then summarize which platform needs attention
```

[WAIT FOR USER TO ASK]

[INSTRUCTOR: Process each campaign data file in parallel, extract the requested metrics, and provide a synthesis with recommendations]

---

## Understanding the Output

When I use parallel agents, you'll notice:
1. I mention "processing in parallel" or similar
2. Results come back organized by file
3. There's usually a synthesis at the end

The synthesis is where the real value is - I don't just dump data, I draw conclusions.

---

## Checkpoint Quiz

+--------------------------------------------------+
|  CHECKPOINT: Parallel Agents                     |
+--------------------------------------------------+

**Question:** You have 8 user interview transcripts to analyze. What's the best approach?

A) Read them one at a time and take notes manually
B) Ask Claude Code to "analyze each file in the interviews folder"
C) Copy-paste all content into one big file
D) Only analyze 2-3 of them

Type your answer:

[WAIT FOR RESPONSE]

[INSTRUCTOR: Correct answer is B. This leverages parallel processing for efficiency while still getting comprehensive analysis.]

---

## Pro Tips for Parallel Agents

1. **Be clear about what you want from EACH file**
   - Bad: "Look at the interviews"
   - Good: "For each interview, extract: pain points, feature requests, and satisfaction level"

2. **Ask for synthesis**
   - Add "then summarize the patterns across all files" to get actionable insights

3. **Use consistent file structures**
   - Parallel processing works best when files have similar formats

4. **Don't overload**
   - 10-15 files is comfortable; 50+ might need batching

---

## Real-World Application

At adtechnacity, you might use parallel agents for:

**Weekly Reviews:**
```
Analyze each client report in @reports/week-23/ and flag any accounts with ROAS below 2.5x
```

**User Research:**
```
For each interview in @research/q4-interviews/, identify mentions of data accuracy issues
```

**Competitive Analysis:**
```
Process each competitor doc in @competitive/ and summarize their positioning vs Maven
```

---

## Module Complete!

```
+========================================+
|                                        |
|   MODULE 1.3 COMPLETE!                 |
|                                        |
|   You learned:                         |
|   > What parallel agents are           |
|   > Trigger phrases to activate them   |
|   > Best practices for batch tasks     |
|                                        |
|   Next: Module 1.4 - Project Memory    |
|                                        |
+========================================+
```

[INSTRUCTOR: Update progress.json - mark 1.3 as complete, unlock 1.4, add "agent_unleashed" achievement]

When you're ready, type `/start-1-4` to continue!
