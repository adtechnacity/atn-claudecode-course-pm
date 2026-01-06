# Module 1.4: Project Memory (CLAUDE.md)

## Opening

You've learned to read files, create documents, and use parallel agents. But there's one more fundamental skill: **project memory**.

Every time you start a new Claude Code session, I start fresh. I don't remember our previous conversations. But there's a way to give me persistent context: the `CLAUDE.md` file.

---

## What is CLAUDE.md?

`CLAUDE.md` is a special file that Claude Code reads automatically at the start of every session. It's like a briefing document that tells me:

- What project I'm working on
- Key context I should know
- Your preferences and standards
- Important files to reference

You already have one in this course - that's how I know about adtechnacity, Maven, and the PM context!

---

## The Hierarchy

CLAUDE.md files can exist at multiple levels:

```
~/.claude/CLAUDE.md         <- Global (your personal defaults)
~/work/CLAUDE.md            <- Company-wide context
~/work/maven-pm/CLAUDE.md   <- Project-specific
```

More specific files override more general ones. So your project CLAUDE.md can have different instructions than your global one.

---

## What to Include

For Maven PM work, a good CLAUDE.md might include:

1. **Project context**
   - What is Maven?
   - What does the PM team work on?

2. **Key metrics**
   - ROAS, CPA, Incrementality definitions
   - Target values

3. **User personas**
   - Or reference: "See @company-context/PERSONAS.md"

4. **Working standards**
   - PRD format preferences
   - Naming conventions
   - Output locations

5. **Don'ts**
   - Things to avoid
   - Common mistakes

---

## Let's Create Your CLAUDE.md

For this exercise, let's create a personalized CLAUDE.md for Maven PM work.

Ask me to create one:
```
Create a CLAUDE.md file for Maven PM work that includes:
- Brief context about adtechnacity and Maven
- Key metrics I work with
- References to the persona and challenges files
- A note that outputs should go in the outputs/ folder
Save it to outputs/MY-CLAUDE.md
```

[WAIT FOR USER TO ASK]

[INSTRUCTOR: Create a well-structured CLAUDE.md that:
- Has a header about Maven PM work
- Lists key metrics (ROAS, CPA, Incrementality)
- References company-context files using @
- Includes working preferences
- Has a "Don'ts" section]

---

## Review What We Created

Let's look at the file:

[INSTRUCTOR: Read outputs/MY-CLAUDE.md and walk through each section, explaining why it's useful]

Notice how I referenced other files using `@` rather than duplicating content? This keeps your CLAUDE.md maintainable.

---

## Checkpoint Quiz

+--------------------------------------------------+
|  CHECKPOINT: Project Memory                      |
+--------------------------------------------------+

**Question:** What happens when you have CLAUDE.md files at both the project and global level?

A) Only the global file is read
B) Only the project file is read
C) Both are read, but project-level overrides global
D) Claude Code gets confused and reads neither

Type your answer:

[WAIT FOR RESPONSE]

[INSTRUCTOR: Correct answer is C. The hierarchy allows general defaults to be overridden by project-specific needs.]

---

## Best Practices

1. **Keep it under 500 lines**
   - Long CLAUDE.md files get ignored or skipped
   - Reference files instead of duplicating content

2. **Update when priorities change**
   - Starting a new initiative? Add it to CLAUDE.md
   - Finished a project? Remove outdated context

3. **Be specific about preferences**
   - "Use bullet points" is better than "format nicely"
   - "Save to outputs/" is better than "save somewhere"

4. **Include "Don'ts"**
   - Prevent common mistakes
   - "Don't use jargon in PRDs"
   - "Don't assume API knowledge"

---

## Real Example: adtechnacity PM CLAUDE.md

Here's what a production CLAUDE.md might look like for an adtechnacity PM:

```markdown
# Maven PM Context

## Who I Am
PM at adtechnacity working on Maven platform improvements.
Focus areas: reporting, integrations, internal tools.

## Key Context
- Company: @company-context/COMPANY.md
- Users: @company-context/PERSONAS.md
- Metrics: @company-context/METRICS.md
- Challenges: @company-context/CHALLENGES.md

## Working Preferences
- Save outputs to outputs/
- Use clear, jargon-free language
- Include success metrics in PRDs
- Reference personas by name (Jordan, Alex, Marcus, Elena)

## Current Priorities
1. DV360 Integration
2. Data accuracy improvements
3. Workflow automation

## Don'ts
- Don't assume engineering knowledge
- Don't create files outside outputs/
- Don't skip user impact in PRDs
```

---

## Module Complete!

```
+========================================+
|                                        |
|   MODULE 1.4 COMPLETE!                 |
|                                        |
|   FUNDAMENTALS MASTERED!               |
|                                        |
|   You learned:                         |
|   > What CLAUDE.md is                  |
|   > The hierarchy system               |
|   > Best practices for project memory  |
|                                        |
|   Next: Module 2.1 - Writing PRDs      |
|                                        |
+========================================+
```

[INSTRUCTOR: Update progress.json - mark 1.4 as complete, unlock 2.1, add "memory_keeper" achievement]

Congratulations on completing the Fundamentals! You now have all the building blocks.

When you're ready for the advanced modules, type `/start-2-1` to begin writing real PRDs!
