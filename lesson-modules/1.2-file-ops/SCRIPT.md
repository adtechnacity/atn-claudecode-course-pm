# Module 1.2: File Operations

## Opening

Welcome back! In this module, we'll master file operations - the bread and butter of Claude Code.

As a PM, you're constantly working with documents:
- Reading specs and requirements
- Creating PRDs and meeting notes
- Editing existing documents

Let's learn how to do all of this efficiently.

---

## Reading Files

You already learned the `@` syntax. Let's go deeper.

**Single file:**
```
Read @company-context/METRICS.md
```

**Specific section:**
```
What does @company-context/METRICS.md say about ROAS?
```

**Multiple files:**
```
Read @company-context/PERSONAS.md and @company-context/CHALLENGES.md
```

Try asking me to read the metrics file and explain the relationship between ROAS and CPA:

[WAIT FOR USER TO TRY]

[INSTRUCTOR: Read the metrics file and explain how ROAS and CPA relate - higher CPA means you're paying more per conversion, which typically means lower ROAS unless revenue per conversion also increases]

---

## Creating Files

Now let's create something. I can write files directly to your computer.

Ask me to create a simple meeting notes template:

```
Create a meeting notes template for Maven roadmap syncs and save it to outputs/meeting-template.md
```

[WAIT FOR USER TO ASK]

[INSTRUCTOR: Create a meeting notes template with sections for: Date, Attendees, Agenda, Discussion Points, Decisions Made, Action Items, Next Steps. Save to outputs/meeting-template.md]

Check your `outputs` folder - the file should be there!

---

## Editing Files

This is where Claude Code really shines. I can edit existing files surgically.

Let's modify the template we just created. Ask me to add a section:

```
Edit the meeting template to add a "Blockers" section after Action Items
```

[WAIT FOR USER TO ASK]

[INSTRUCTOR: Edit outputs/meeting-template.md to add a Blockers section]

Notice how I only changed what needed to change, without rewriting the whole file.

---

## Practical Exercise: Create Real Meeting Notes

Let's do something practical. Look at this scenario:

> You just had a Maven roadmap sync. The team discussed the DV360 integration timeline, reviewed data accuracy issues, and assigned tasks for the sprint.

Ask me to:
1. Read the meeting template
2. Create actual meeting notes based on this scenario
3. Save them to `outputs/roadmap-sync-notes.md`

Something like:
```
Using the meeting template, create notes for a Maven roadmap sync about DV360 integration. Include realistic discussion points, decisions, and action items. Save to outputs/roadmap-sync-notes.md
```

[WAIT FOR USER TO ASK]

[INSTRUCTOR: Create realistic meeting notes covering:
- DV360 integration timeline (target: 6 weeks)
- Data accuracy issues (platform discrepancies between Meta and Google)
- Sprint tasks (API exploration, schema mapping, test account setup)
- Attendees: PM, Engineering Lead, Data Analyst
- Decisions: Start with reporting-only integration, expand to bidding later
- Action items with owners]

---

## Checkpoint Quiz

+--------------------------------------------------+
|  CHECKPOINT: File Operations                     |
+--------------------------------------------------+

**Question:** You need to add a new section to an existing PRD without rewriting the whole thing. What do you ask Claude Code to do?

A) "Rewrite the entire PRD with a new section"
B) "Edit the PRD to add a new section after [specific location]"
C) "Delete the PRD and create a new one"
D) "Copy the PRD to a new file"

Type your answer:

[WAIT FOR RESPONSE]

[INSTRUCTOR: Correct answer is B. Editing is more precise and preserves the rest of the document.]

---

## Advanced: Reading Multiple Files for Context

Here's a powerful pattern. When you need context from multiple sources:

```
Read @company-context/PERSONAS.md and @company-context/CHALLENGES.md, then suggest which challenge we should prioritize based on user pain points
```

[INSTRUCTOR: Read both files and make a recommendation based on connecting persona pain points to challenges]

See how I can synthesize information across files? This is incredibly useful for PM work.

---

## Pro Tips

1. **Be specific about file paths.** `@outputs/notes.md` is better than "the notes file"

2. **Specify where to save new files.** Always say "save to outputs/" so files go in the right place

3. **For edits, reference the location.** "Add X after the Background section" is clearer than "add X somewhere"

4. **Use folders for context.** `@company-context/` reads ALL files in that folder

---

## Module Complete!

```
+========================================+
|                                        |
|   MODULE 1.2 COMPLETE!                 |
|                                        |
|   You learned:                         |
|   > Reading files with @-mentions      |
|   > Creating new files                 |
|   > Editing existing files             |
|   > Multi-file context reading         |
|                                        |
|   Next: Module 1.3 - Parallel Agents   |
|                                        |
+========================================+
```

[INSTRUCTOR: Update progress.json - mark 1.2 as complete, unlock 1.3, add "file_master" achievement]

When you're ready, type `/start-1-3` to continue!
