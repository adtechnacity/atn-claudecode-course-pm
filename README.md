# Claude Code for adtechnacity PMs

```
+==============================================================================+
|                                                                              |
|     ██████╗██╗      █████╗ ██╗   ██╗██████╗ ███████╗     ██████╗ ██████╗    |
|    ██╔════╝██║     ██╔══██╗██║   ██║██╔══██╗██╔════╝    ██╔════╝██╔════╝    |
|    ██║     ██║     ███████║██║   ██║██║  ██║█████╗      ██║     ██║         |
|    ██║     ██║     ██╔══██║██║   ██║██║  ██║██╔══╝      ██║     ██║         |
|    ╚██████╗███████╗██║  ██║╚██████╔╝██████╔╝███████╗    ╚██████╗╚██████╗    |
|     ╚═════╝╚══════╝╚═╝  ╚═╝ ╚═════╝ ╚═════╝ ╚══════╝     ╚═════╝ ╚═════╝    |
|                                                                              |
|                    ═══  FOR ADTECHNACITY PMs  ═══                           |
|                                                                              |
|                       Created by Felipe Guarin                               |
|                                                                              |
+==============================================================================+
```

An interactive course teaching Product Managers at adtechnacity how to use Claude Code for real PM work with Maven.

## What This Is

This course is taught **by Claude Code, inside Claude Code**. You'll learn by doing actual PM tasks - writing PRDs, analyzing campaign data, synthesizing user research - not by reading documentation.

**Dual UI System:**
- **Terminal (ASCII TUI)**: Where learning happens - interactive, immersive, conversational
- **HTML Panel**: Progress tracking, reference material, searchable content

They work together - learn in the terminal, track progress in the panel.

## Who This Is For

**Product Managers at adtechnacity** who want to:
- Write PRDs faster with AI-assisted feedback
- Analyze campaign performance data without complex queries
- Synthesize internal user research in minutes, not hours
- Use AI as a thinking partner for Maven feature development

**No coding experience required.** If you can describe what you want in plain English, you can use Claude Code.

## Course Structure

### Module 1: Fundamentals (~80 minutes)
- **1.1 Welcome**: What Claude Code is and first tasks
- **1.2 File Operations**: Read, create, edit files
- **1.3 Parallel Agents**: Process multiple files simultaneously
- **1.4 Project Memory**: CLAUDE.md for persistent context

### Module 2: Advanced PM Work (~90 minutes)
- **2.1 Writing a PRD**: Full PRD workflow for DV360 integration
- **2.2 Data Analysis**: Campaign performance, ROAS, A/B tests
- **2.3 Research Synthesis**: From user interviews to recommendations

## Getting Started

### Prerequisites
- Claude Max subscription (or Claude Code access)
- Cursor (VS Code fork) or VS Code
- ~3 hours to complete

### Quick Start

1. **Open this folder in Cursor**

2. **Open the HTML companion panel** (optional but recommended):
   ```
   Cmd+Shift+P → "Simple Browser: Open" → index.html
   ```
   Drag the panel to the right side for split-screen view.

3. **Open the terminal in Cursor** and start Claude Code:
   ```bash
   claude
   ```

4. **Begin the course:**
   ```
   /start-1-1
   ```

## Commands

| Command | Description |
|---------|-------------|
| `/start-1-1` through `/start-2-3` | Start a specific lesson |
| `/progress` | Show ASCII progress dashboard |
| `/help` | Show all available commands |
| `/review` | Quick reference of key concepts |

## What You'll Actually Do

- Process meeting notes from Maven roadmap syncs
- Analyze campaign performance across Meta, Google, and programmatic
- Write a PRD for integrating DV360 as a new data source
- Evaluate an A/B test for a new Maven dashboard feature
- Synthesize internal user feedback into actionable recommendations

## Practice Context: Maven

All exercises use realistic adtechnacity scenarios with Maven, our AI-powered performance marketing platform. You'll work with:

- Company context and Maven platform details
- User personas (Jordan the Media Buyer, Alex the Creative, Marcus the Data Analyst, Elena the VP)
- Key metrics (ROAS, CPA, Incrementality)
- Real challenges (data accuracy, workflow efficiency, AI integration)

## File Structure

```
claude-code-atn-course/
├── .claude/
│   └── commands/          # Slash command definitions
├── company-context/       # adtechnacity & Maven context files
│   ├── COMPANY.md
│   ├── PERSONAS.md
│   ├── METRICS.md
│   └── CHALLENGES.md
├── course-state/          # Progress tracking (JSON)
├── lesson-modules/        # Course content
├── practice-files/        # Exercise materials
├── outputs/               # Your work goes here
├── index.html             # HTML companion panel
├── CLAUDE.md              # Course instructions for Claude
└── README.md              # This file
```

## The Dual UI Experience

### Terminal (ASCII TUI)
- Elaborate ASCII art for welcome screens and celebrations
- Interactive teaching with Q&A
- Checkpoint quizzes with instant feedback
- Progress bars and achievements

### HTML Panel
- Persistent progress visualization
- Module navigation
- Searchable quick reference
- Company context cards
- Achievement tracking

The HTML panel auto-refreshes when you complete modules in the terminal!

## About This Course

Created by **Felipe Guarin** for the adtechnacity PM team.

This course adapts general Claude Code training to the specific context of adtechnacity - our platform (Maven), our users (media buyers, creatives, analysts), and our challenges (data accuracy, workflow efficiency, AI integration).

---

*Ready to start? Run `claude` and type `/start-1-1`!*
