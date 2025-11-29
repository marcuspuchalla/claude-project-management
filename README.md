# Claude Project Management System

A battle-tested methodology for managing AI-assisted software development with Claude.

## Why I Created This

Working with Claude on software projects, I kept running into the same problems:

- **Context limits**: Long conversations would hit token limits mid-task
- **Lost context**: Starting new conversations meant re-explaining everything
- **Workflow violations**: Claude would sometimes jump ahead and make changes without approval
- **No audit trail**: Hard to track what changed and why across sessions
- **Wasted work**: Changes made in the wrong direction because of miscommunication

Over time, through reading documentation, experimenting, and refining through real projects, I developed a system that solved all of these issues. It's been working great for me across freelance work, commercial projects, and personal projects.

The core insight: **externalize state to files, not conversation memory**.

Instead of relying on Claude to remember context within a conversation, I keep all the important information in three markdown files that Claude reads at the start of each session. This means:

- **Infinite context** - tasks can span days or weeks across many conversations
- **Perfect continuity** - new conversations pick up exactly where the last one left off
- **Complete history** - every change is logged with timestamps and rationale
- **Approval gates** - nothing gets implemented without explicit sign-off

## The Three-File System

Every project uses exactly three markdown files:

| File | Purpose | Update Rule |
|------|---------|-------------|
| `claude.md` | Single source of truth - project docs, workflow rules, patterns | Update when project state changes |
| `claude_task.md` | Current task tracking - plan, progress, status | Empty when task completes |
| `claude_log.md` | Development history - timestamped change log | **Append-only, never rewrite** |

## The Core Workflow

```
ANALYZE → PROPOSE → WAIT → EXECUTE
```

1. **ANALYZE**: Understand the problem, read relevant files
2. **PROPOSE**: Create detailed plan in claude_task.md
3. **WAIT**: Present plan and wait for explicit approval
4. **EXECUTE**: Only after "approved" - implement, log, commit

This prevents wasted work and ensures alignment before any code changes.

## Quick Start

1. Copy the `example-project/` directory to your project
2. Customize `claude.md` with your project details
3. When starting work, tell Claude to read the three files
4. Follow the workflow

## What's in This Repository

```
claude-infos/
├── README.md                           # This file
├── CLAUDE_PROJECT_MANAGEMENT_GUIDE.md  # Complete methodology documentation
└── example-project/                    # Template to copy into your projects
    ├── claude.md                       # Minimal but complete workflow file
    ├── claude_task.md                  # Empty task file (ready for use)
    └── claude_log.md                   # Empty log file (ready for use)
```

## Key Concepts

### 3-Question Checkpoint

Before any code change, Claude must answer:

1. ❓ Have I created a detailed plan in `claude_task.md`? (NO → STOP)
2. ❓ Has the user explicitly approved the plan? (NO → STOP)
3. ❓ Have I run `date` and logged to `claude_log.md`? (NO → STOP)

### 7-State Task Workflow

Every task progresses through:

1. **TASK_DOCUMENTED** - Initial task creation
2. **TASK_OVERVIEW** - High-level understanding
3. **TASK_REQ_ANALYSE** - Identify dependencies
4. **TASK_ANALYSE** - Detailed implementation plan
5. **TASK_RISK_CHECK** - Identify and mitigate risks
6. **TASK_USER_REVIEW** - Present plan, wait for approval
7. **TASK_APPROVED_START/FINISH** - Execute and complete

### Context Management

- Report context usage at end of every response
- At 65% usage, provide continuation prompt for new conversation
- Re-read checkpoint section in long conversations (50+ messages)

### Pause Pattern

During multi-step operations, pause every 2-3 steps:

```
✅ Completed: [what was done]
📋 Next Steps: [what remains]

Is everything good so far? Should I continue?
```

## Results

This system has delivered:

- **Zero context limit issues** - tasks span across conversations seamlessly
- **Complete audit trail** - can trace any change back to when/why
- **Fewer mistakes** - approval gates catch issues before implementation
- **Better collaboration** - clear communication pattern with Claude
- **Reproducible workflow** - same patterns work across all projects

## Starting a New Conversation

When context runs out or starting fresh, use this prompt:

```
Please read these files to continue the work:

1. /path/to/project/claude.md
   (sections 0 and workflow rules)

2. /path/to/project/claude_task.md
   (complete file - current task status)

3. /path/to/project/claude_log.md
   (last 200 lines for recent changes)

After reading, please:
- Confirm current task status
- Review recent work completed
- Identify next steps
```

## License

Use however you want. If it helps you work better with Claude, that's great.

---

*Refined through real-world use across freelance, commercial, and personal projects.*
