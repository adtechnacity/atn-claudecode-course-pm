Show the user's course progress.

Read @course-state/progress.json and display progress in this format:

```
+==============================================================================+
|   COURSE PROGRESS                                                            |
+==============================================================================+

FUNDAMENTALS:
  [status] 1.1 Welcome to Claude Code
  [status] 1.2 File Operations
  [status] 1.3 Parallel Agents
  [status] 1.4 Project Memory

ADVANCED PM WORK:
  [status] 2.1 Writing PRDs (DV360 Integration)
  [status] 2.2 Data Analysis (Campaign Performance)
  [status] 2.3 Research Synthesis (User Feedback)

PROGRESS: X/7 modules complete (XX%)

ACHIEVEMENTS:
  [list earned achievements]

+==============================================================================+
```

Replace [status] with:
- [x] for complete
- [>] for in_progress
- [ ] for not_started
- [~] for locked

Show actual percentage and list any achievements earned.
