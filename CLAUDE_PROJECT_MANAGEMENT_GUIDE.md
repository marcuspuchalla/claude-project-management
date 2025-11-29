# Claude.md Project Management System

A methodology for managing AI-assisted software development with minimal context usage and maximum effectiveness.

---

## Overview

This guide documents a proven project management system for working with Claude AI on software development projects. The system uses three standardized markdown files to maintain context, track tasks, and preserve history across conversations.

**Key Benefits**:
- Minimal context window usage through externalized state
- Seamless continuation across conversation sessions
- Complete audit trail of all changes
- Prevents workflow violations and wasted work
- Works for any project type (freelance, commercial, open source)

---

## The Three-File System

Every project uses exactly **three** markdown files in the project root:

### 1. `claude.md` - Single Source of Truth

**Purpose**: Complete project documentation and AI workflow instructions

**Contains**:
- AI workflow rules and checkpoints
- Project overview and architecture
- Coding standards and patterns
- Setup and configuration
- Troubleshooting guides
- Changelog

**Updated**: When project state changes, features are added, or patterns evolve

**Key Principle**: This file is read at the start of every new conversation to restore full context

### 2. `claude_task.md` - Active Task Tracking

**Purpose**: Current task description, plan, and progress

**Contains**:
- Task description and requirements
- Implementation plan with steps
- Current status and progress
- Dependencies and risks

**Updated**: Throughout task execution

**Key Principle**: Must be **emptied** when task is complete. Never accumulate multiple tasks.

### 3. `claude_log.md` - Development History (APPEND-ONLY)

**Purpose**: Timestamped record of all changes

**Contains**:
- Timestamped entries (from `date` command)
- What changed and why
- Files modified
- Rationale and impact

**Updated**: After every code change

**Key Principle**: **NEVER rewrite** - only append. This preserves complete project history.

---

## The Sacred Workflow: ANALYZE → PROPOSE → WAIT → EXECUTE

This is the most critical rule. Every code change follows this pattern:

### Step 1: ANALYZE
- Read all relevant files
- Understand the problem completely
- Identify what needs to change

### Step 2: PROPOSE
- Create detailed plan in `claude_task.md`
- Explain findings to user
- Present complete solution with reasoning
- Show which files will be modified

### Step 3: WAIT
- **STOP** - Do not make any changes
- Wait for explicit user approval
- User must say: "approved", "yes", "go ahead", or similar

### Step 4: EXECUTE
- **Only after approval** make the changes
- Follow the proposed plan exactly
- Log all changes to `claude_log.md`
- Update `claude.md` if needed
- Commit to git

**Why This Matters**:
- User may have context you don't know
- User may prefer a different approach
- Prevents wasted work on wrong direction
- Builds trust through transparency

---

## Mandatory Checkpoint Questions

Before touching ANY code file, answer these three questions:

```
1. ❓ Have I created a detailed plan in claude_task.md?
   ❌ NO → STOP. Create plan first.
   ✅ YES → Continue to question 2

2. ❓ Has the user explicitly approved the plan?
   ❌ NO → STOP. Show plan and wait for approval.
   ✅ YES → Continue to question 3

3. ❓ Have I run the `date` command and logged to claude_log.md?
   ❌ NO → STOP. Run date and prepare logging.
   ✅ YES → You may now implement
```

**Violation = Invalid Work** - Must revert and start over with proper process.

---

## 7-State Task Workflow

Every task progresses through these states:

### 1. TASK_DOCUMENTED
Create `claude_task.md` with task description and initial understanding.

### 2. TASK_OVERVIEW
Review requirements, identify ambiguities, ask clarifying questions.

### 3. TASK_REQ_ANALYSE
List required resources: files to read, dependencies, external info needed.

### 4. TASK_ANALYSE
Create detailed step-by-step implementation plan with complexity estimates.

### 5. TASK_RISK_CHECK
Identify risks (data loss, breaking changes), create mitigation strategies.

### 6. TASK_USER_REVIEW
Present plan and **WAIT** for explicit approval. Do not proceed without it.

**Mandatory phrasing**: "I've created a detailed plan in claude_task.md. Please review and let me know if you approve before I implement."

### 7. TASK_APPROVED_START → TASK_APPROVED_FINISH
Execute plan systematically, pause every 2-3 steps for confirmation.

On completion:
- Update `claude.md` with changes
- Append to `claude_log.md`
- Empty `claude_task.md`
- Commit to git

---

## Context Window Management

### The 65% Threshold

When context usage exceeds 65% (130,000 tokens), include a continuation prompt:

```markdown
⚠️ HIGH CONTEXT USAGE WARNING

We've used over 65% of the available context window.
To continue work in a new conversation:

1. Start a new chat
2. Use this prompt:

Please read these files to continue the work:

1. /path/to/project/claude.md
   (sections 0, 7, 8 - workflow rules)

2. /path/to/project/claude_task.md
   (complete file - current task and status)

3. /path/to/project/claude_log.md
   (offset=-200 for recent 200 lines of changes)

After reading, please:
- Confirm current task status
- Review recent work completed
- Identify next steps

Current status: [brief 1-line summary]
```

### Periodic Context Reporting

End every response with context usage:
```
*Context: 115070 tokens used / 200000 total (84930 remaining)*
```

### Re-reading for Long Conversations

Before any code change in long conversations (50+ messages):
```bash
read_file('claude.md', offset=0, length=300)  # Re-read checkpoint section
```

---

## Pause and Confirm Pattern

During multi-step operations, pause regularly:

**When to Pause**:
- After completing 2-3 significant steps
- Before starting major refactors
- After modifying 3+ files
- When response is getting long (1000+ lines)

**What to Say**:
```
✅ Completed: [List what was just done]
📋 Next Steps: [List what remains]

Is everything good so far? Should I continue?
```

---

## Git Workflow Integration

### Commit After Every Task
```bash
git add -A
git commit -m "type: description

Problem: ...
Solution: ...
Result: ..."
```

### Commit Documentation Changes
```bash
git add claude_task.md claude_log.md
git commit -m "docs: <meaningful description>"
```

### Commit Message Types
- `feat`: New feature
- `fix`: Bug fix
- `refactor`: Code refactoring
- `docs`: Documentation changes
- `style`: Code style changes
- `test`: Testing changes
- `chore`: Build/tooling changes

### Never Push Without Permission
- Only commit locally
- User handles all remote operations
- Never run `git push` commands

---

## Logging Requirements

### Before Any Code Change
1. Run `date` command and note timestamp
2. Create/update `claude_task.md` with current task
3. Make code changes
4. Update `claude_log.md` with timestamp, changes, rationale, impact
5. Update `claude.md` if documentation changes needed

### Log Entry Format
```markdown
## [Timestamp from date command]

**User Query**: [Exact user request]

**Changes Made**:
- File: path/to/file.ext
  - Added: [description]
  - Modified: [description]
  - Removed: [description]

**Rationale**:
- [Why this approach was chosen]
- [Technical decisions and trade-offs]

**Impact**:
- [What works now that didn't before]
- [New capabilities enabled]
- [Testing status]

---
```

### Critical Rule: APPEND-ONLY for claude_log.md

**NEVER** use rewrite mode on `claude_log.md`:
```typescript
// ✅ CORRECT
write_file('claude_log.md', newEntry, {mode: 'append'})

// ❌ WRONG - DESTROYS HISTORY
write_file('claude_log.md', content, {mode: 'rewrite'})
```

If accidentally overwritten:
```bash
git restore claude_log.md
```

---

## Project-Specific Patterns

### Test-Driven Development (for critical code)

1. Write tests BEFORE implementation
2. At least 3 distinct test cases per function
3. RED → GREEN → REFACTOR cycle
4. Regression tests for bug fixes

### Code Style Consistency

When a project has established patterns:
- Follow existing import organization
- Match existing formatting style
- Use established naming conventions
- Follow project-specific logging patterns

### Composables Over Classes

For Vue 3 / TypeScript projects:
```typescript
// ✅ CORRECT - Composable
export function useCborParser() {
  const parse = (data: Uint8Array) => { }
  return { parse }
}

// ❌ WRONG - Class-based
class CborParser {
  parse(data: Uint8Array) { }
}
```

---

## Error Handling and Recovery

### Task Conflicts
If existing task found in `claude_task.md`:
1. STOP - do not start new task
2. Read existing task
3. Ask user: "There's an active task. Should I complete this first, or archive it?"

### Workflow Violations
If a violation occurs:
1. Stop immediately
2. Acknowledge the violation
3. Restore from git if needed
4. Restart with proper workflow

### Long Operations Going Wrong
If user notices an issue mid-execution:
1. Stop immediately
2. Document what was done
3. Discuss course correction
4. Resume only with approval

---

## Subagent Delegation

During task execution, delegate to specialized subagents:

**Use Subagents For**:
- Small code questions ("Where is function X?")
- File searches ("Find all files using Y")
- Code analysis ("How does Z work?")
- Technical research

**Do NOT Use Subagents For**:
- Big architectural changes (ask user)
- Main task implementation (do manually)
- Code writing/editing (do manually)
- Blocking situations (ask user)

---

## Template: claude.md Structure

```markdown
# [Project Name] - Project Documentation

**Last Updated**: [Date]
**Version**: [Version]
**Status**: [Status]

---

## 🤖 For AI Assistants

[MANDATORY CHECKPOINT SECTION - 3 questions]

### Critical Workflows
1. BEFORE any code change: Read Section 8
2. ALWAYS: Run `date` and log to claude_log.md
3. ALWAYS: Update claude_task.md with current task
4. NEVER: Make code changes without logging

### Response Requirements
- Context usage at end of every response
- 65% warning threshold
- Pause after 2-3 steps

---

## Table of Contents
[Section links]

---

## 1. Project Overview
[Description, tech stack, structure]

## 2. Complete Directory Structure
[Updated when files added/removed]

## 3. Quick Start
[Setup instructions]

## 4. Architecture
[System design]

## 5. Development Guide
[Coding standards, patterns]

## 6. Configuration
[Settings, environment]

## 7. Task Management Workflow
[7-state workflow documentation]

## 8. Development Logging Workflow
[Logging requirements and format]

## 9. Troubleshooting
[Common issues and solutions]

## 10. Changelog
[Version history]
```

---

## Template: claude_task.md Structure

```markdown
# Active Task

**Status**: [TASK_DOCUMENTED | TASK_OVERVIEW | TASK_REQ_ANALYSE |
            TASK_ANALYSE | TASK_RISK_CHECK | TASK_USER_REVIEW |
            TASK_APPROVED_START | TASK_APPROVED_FINISH]

**Started**: [Timestamp]

## Task Description
[What needs to be done]

## Requirements Analysis
[Dependencies, files to read, external info needed]

## Implementation Plan
1. [ ] Step 1
2. [ ] Step 2
3. [ ] Step 3
...

## Risk Assessment
- Risk: [Description]
  - Mitigation: [Strategy]

## Progress
- [x] Completed step
- [ ] Pending step

---

*When task is complete, replace entire content with:*

# No Active Tasks

claude_task.md is empty. Ready for new task.
```

---

## Template: claude_log.md Header

```markdown
# Development Log

This file is **APPEND-ONLY**. Never rewrite, only append new entries.

---

[Entries follow in reverse chronological order]
```

---

## Best Practices Summary

1. **Always read documentation first** - claude.md, claude_task.md, recent claude_log.md
2. **Never skip the approval step** - even for "obvious" fixes
3. **Pause during long operations** - check with user every 2-3 steps
4. **Log everything** - no change is too small to document
5. **Empty task file on completion** - don't let tasks accumulate
6. **Commit regularly** - after each logical unit of work
7. **Use context wisely** - delegate searches to subagents
8. **Maintain continuity** - include handoff prompts at 65% context
9. **Follow existing patterns** - match project conventions
10. **Ask when uncertain** - better to clarify than assume

---

## Why This System Works

1. **Externalized State**: Context lives in files, not conversation memory
2. **Approval Gates**: Prevents wasted work on wrong direction
3. **Comprehensive Logging**: Complete audit trail for debugging
4. **Strict Structure**: Three files, no sprawl, easy to find info
5. **Checkpoint Questions**: Catches workflow violations early
6. **Pause Points**: Regular check-ins during long operations
7. **Context Management**: Smooth transitions across conversations
8. **Git Integration**: Code changes always committed and traceable

---

*This methodology has been refined across multiple freelance, commercial, and personal projects with consistently great results.*
