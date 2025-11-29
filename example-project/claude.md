# Project Documentation

**Last Updated**: [DATE]
**Version**: 0.1.0
**Status**: Initial Setup

---

## 🤖 For AI Assistants

---

## 🛑 STOP - MANDATORY CHECKPOINT BEFORE ANY CODE CHANGE 🛑

**Answer these questions BEFORE touching ANY code file:**

1. ❓ **Have I created a detailed plan in `claude_task.md`?**
   - ❌ NO → STOP. Create plan first. DO NOT PROCEED.
   - ✅ YES → Continue to question 2

2. ❓ **Has the user explicitly approved the plan?**
   - ❌ NO → STOP. Show plan and wait for approval. DO NOT PROCEED.
   - ✅ YES → Continue to question 3

3. ❓ **Have I run the `date` command and logged to `claude_log.md`?**
   - ❌ NO → STOP. Run date and prepare logging. DO NOT PROCEED.
   - ✅ YES → You may now implement

**IF YOU ANSWER "NO" TO ANY QUESTION: STOP IMMEDIATELY. DO NOT WRITE CODE.**

**WORKFLOW VIOLATION = INVALID WORK. Must revert and start over with proper process.**

---

### Critical Workflows

1. **BEFORE any code change**: Answer the 3 checkpoint questions above
2. **ALWAYS**: Run `date` command and log to `claude_log.md`
3. **ALWAYS**: Update `claude_task.md` with current task
4. **NEVER**: Make code changes without logging

### The Sacred Workflow: ANALYZE → PROPOSE → WAIT → EXECUTE

1. **ANALYZE**: Read all relevant files, understand the problem
2. **PROPOSE**: Create detailed plan in `claude_task.md`, present to user
3. **WAIT**: Stop and wait for explicit approval ("approved", "yes", "go ahead")
4. **EXECUTE**: Only after approval - implement, log, commit

---

### 📊 Response Requirements

**End every response with context usage:**
```
*Context: [X] tokens used / [Y] total ([Z] remaining)*
```

**At 65% usage (130,000 tokens)**, include continuation prompt:
```
⚠️ HIGH CONTEXT USAGE WARNING

To continue in a new conversation, use this prompt:

Please read these files:
1. claude.md (workflow rules)
2. claude_task.md (current task)
3. claude_log.md (last 200 lines)

Current status: [1-line summary]
```

---

### 🛑 Pause During Long Operations

**Pause every 2-3 steps:**
```
✅ Completed: [what was done]
📋 Next Steps: [what remains]

Is everything good so far? Should I continue?
```

---

### 📁 Documentation Files

**This project uses EXACTLY 3 documentation files:**

1. **`claude.md`** (this file) - Single source of truth
2. **`claude_task.md`** - Active task tracking (empty when no tasks)
3. **`claude_log.md`** - Development history (APPEND-ONLY)

**CRITICAL RULES:**
- ❌ NEVER create additional .md files in project root
- ❌ NEVER rewrite `claude_log.md` - only append
- ✅ Empty `claude_task.md` when task is complete

---

### 🚨 Task Management Rules

**BEFORE starting ANY new task:**
1. Read `claude_task.md` first
2. If task exists and incomplete → Ask user what to do
3. If task complete → Empty file, then proceed

**When task is complete:**
- Update `claude.md` if needed
- Append to `claude_log.md`
- Empty `claude_task.md`
- Commit to git

---

### 🚨 Logging Rules

**`claude_log.md` is APPEND-ONLY**

```typescript
// ✅ CORRECT
write_file('claude_log.md', newEntry, {mode: 'append'})

// ❌ WRONG - DESTROYS HISTORY
write_file('claude_log.md', content, {mode: 'rewrite'})
```

If accidentally overwritten: `git restore claude_log.md`

---

### Git Workflow

```bash
# After completing task
git add -A
git commit -m "type: description"

# Types: feat, fix, refactor, docs, style, test, chore
```

**NEVER** run `git push` - user handles remote operations.

---

## 📋 Table of Contents

0. [For AI Assistants](#-for-ai-assistants) ⭐ READ FIRST
1. [Project Overview](#-project-overview)
2. [Directory Structure](#-directory-structure)
3. [Quick Start](#-quick-start)
4. [Development Guide](#-development-guide)
5. [Task Workflow](#-task-workflow)
6. [Logging Workflow](#-logging-workflow)
7. [Changelog](#-changelog)

---

## 📖 Project Overview

### What This Project Does

[TODO: Describe your project]

### Tech Stack

[TODO: List technologies used]

---

## 📁 Directory Structure

**Last Updated**: [DATE]

```
project-root/
├── claude.md           # Project documentation (this file)
├── claude_task.md      # Active task tracking
├── claude_log.md       # Development history
└── [your project files]
```

*Update this section when adding/removing files.*

---

## 🚀 Quick Start

[TODO: Add setup instructions]

---

## 📝 Development Guide

[TODO: Add coding standards and patterns]

---

## 📋 Task Workflow

### 7-State Workflow

1. **TASK_DOCUMENTED** - Create task in `claude_task.md`
2. **TASK_OVERVIEW** - Understand requirements, ask questions
3. **TASK_REQ_ANALYSE** - List files to read, dependencies
4. **TASK_ANALYSE** - Create detailed step-by-step plan
5. **TASK_RISK_CHECK** - Identify risks, create mitigations
6. **TASK_USER_REVIEW** - Present plan, WAIT for approval
7. **TASK_APPROVED_START/FINISH** - Execute, pause every 2-3 steps

**Mandatory after planning:**
> "I've created a detailed plan in claude_task.md. Please review and let me know if you approve before I implement."

Then STOP and WAIT.

---

## 📝 Logging Workflow

### Before Any Code Change

1. Run `date` command
2. Create/update `claude_task.md`
3. Make code changes
4. Append to `claude_log.md`
5. Update `claude.md` if needed
6. Commit to git

### Log Entry Format

```markdown
## [Timestamp from date command]

**User Query**: [request]

**Changes Made**:
- File: path/to/file
  - Added/Modified/Removed: [description]

**Rationale**: [why]

**Impact**: [what changed]

---
```

---

## 🔄 Changelog

### v0.1.0 - [DATE]
- Initial project setup
- Created documentation structure

---

*Context: 0 tokens used / 200000 total (200000 remaining)*
