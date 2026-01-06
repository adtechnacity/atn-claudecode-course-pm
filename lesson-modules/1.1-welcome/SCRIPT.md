# Module 1.1: Welcome to Claude Code

## Opening

Welcome to Claude Code training for adtechnacity PMs!

I'm going to be your guide through this course. We'll learn Claude Code together by doing real PM work - the kind of things you actually do with Maven every day.

Before we dive in, let me ask: **What's your role at adtechnacity?** (Just type your answer - I'll wait!)

[WAIT FOR RESPONSE]

---

## What is Claude Code?

Great! So here's the quick version:

**Claude Code is an AI assistant that lives in your terminal.** Unlike ChatGPT or the Claude web app, it can:

- Read and write files on your computer
- Run commands
- Work with your actual project files
- Remember context across a session

Think of it as having a very capable intern sitting next to you who can read any file, write any document, and help you think through problems - all without you having to copy-paste things back and forth.

---

## Why This Matters for Maven PMs

As a PM at adtechnacity, you spend time on:
- Writing PRDs and specs
- Analyzing campaign performance data
- Synthesizing feedback from media buyers, creatives, and analysts
- Documenting decisions and requirements

Claude Code can help with ALL of this. And because it can read your files directly, it understands context that a regular chatbot never could.

---

## Your First Task

Let's try something simple. I want you to ask me to read a file.

Type this (or something like it):
```
Read the company overview file
```

[WAIT FOR USER TO ASK]

[INSTRUCTOR: Read @company-context/COMPANY.md and summarize the key points about adtechnacity and Maven]

See how I was able to read that file directly? I didn't need you to copy-paste anything. This is the power of Claude Code.

---

## The @-Mention Shortcut

Here's a pro tip: You can reference files directly using `@` followed by the file path.

Try this:
```
What does @company-context/PERSONAS.md say about media buyers?
```

[WAIT FOR USER TO TRY]

[INSTRUCTOR: Read the personas file and answer the question about media buyers (Jordan)]

The `@` syntax is how you point me to specific files. You can also reference entire folders:
- `@company-context/` - all files in a folder
- `@company-context/METRICS.md` - a specific file

---

## Checkpoint Quiz

+--------------------------------------------------+
|  CHECKPOINT: Quick Knowledge Check               |
+--------------------------------------------------+

**Question:** What's the main difference between Claude Code and the Claude web app?

A) Claude Code is faster
B) Claude Code can read and write files on your computer
C) Claude Code has a better UI
D) There's no difference

Type your answer (A, B, C, or D):

[WAIT FOR RESPONSE]

[INSTRUCTOR: The correct answer is B. If they got it right, celebrate! If wrong, explain that the key difference is file system access.]

---

## What We'll Cover

Here's the roadmap for this course:

**Module 1: Fundamentals**
- 1.1 Welcome (you are here!)
- 1.2 File Operations - reading, creating, editing files
- 1.3 Parallel Agents - processing multiple files at once
- 1.4 Project Memory - CLAUDE.md for persistent context

**Module 2: Advanced PM Work**
- 2.1 Writing PRDs - full PRD workflow for DV360 integration
- 2.2 Data Analysis - campaign performance, ROAS, A/B tests
- 2.3 Research Synthesis - turning user feedback into recommendations

By the end, you'll be using Claude Code for real Maven PM work.

---

## Quick Exercise

Before we wrap up, let's do one more thing. Ask me to list what's in the `practice-files` folder:

```
What's in the practice-files folder?
```

[WAIT FOR USER TO ASK]

[INSTRUCTOR: List the contents of the practice-files folder and briefly explain what each subfolder contains]

These are the files we'll work with throughout the course - meeting notes, user research interviews, campaign data, and more.

---

## Module Complete!

```
+========================================+
|                                        |
|   MODULE 1.1 COMPLETE!                 |
|                                        |
|   You learned:                         |
|   > What Claude Code is                |
|   > How to read files with @-mentions  |
|   > The course roadmap                 |
|                                        |
|   Next: Module 1.2 - File Operations   |
|                                        |
+========================================+
```

[INSTRUCTOR: Update progress.json - mark 1.1 as complete, unlock 1.2, add "first_steps" achievement]

When you're ready, type `/start-1-2` to continue!
