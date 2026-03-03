---
aliases: [transition]
description: Create structured handoff document for session transition
allowed-tools: [Read, Write, Edit, Bash, Glob]
---

# Conversation Handoff

Prepare a smooth transition for the next conversation when approaching context limits or switching focus.

## Purpose

Creates a structured handoff document that:
1. **Extracts session-specific context** for immediate continuation
2. **Updates permanent memory** with durable learnings
3. **Prepares clean transition** for the next agent

## What Gets Created

### Transition Document
**Location**: `.claude/transitions/YYYY-MM-DD/HHMMSS.md` (UTC timestamps)

Contains:
- **Current Work Context**: What was being worked on, why, and current state
- **Recent Decisions**: Important choices made this session (not yet in permanent docs)
- **Active Challenges**: Current blockers, open questions, debugging context
- **Next Steps**: Specific, actionable tasks ready for immediate execution
- **Session-Specific State**: File changes, test results, temporary findings

### Memory Updates (if needed)
Updates `.claude/memory/` files with durable knowledge:
- **project_state.md**: Architecture changes, new components
- **conventions.md**: Discovered patterns, coding standards
- **dependencies.md**: New integrations, API changes

## Usage

```bash
# Standard handoff - analyzes conversation and creates transition
/handoff

# With specific focus for next session
/handoff "focusing on performance optimization"

# Quick handoff (minimal extraction)
/handoff --quick
```

## Handoff Process

I'll analyze our conversation and execute these steps:

### Step 1: Verify Working Directory (CRITICAL)

```bash
# ALWAYS check PWD first
pwd

# Verify .claude/transitions/ exists
[ -d ".claude/transitions" ] || echo "ERROR: Wrong directory!"
```

**Stop if not in correct directory** - Do not proceed with file creation.

### Step 2: Create Transition File

```bash
# Get UTC timestamp
UTC_DATE=$(date -u +%Y-%m-%d)
UTC_TIME=$(date -u +%H%M%S)

# Create date directory
mkdir -p ".claude/transitions/$UTC_DATE"

# Create transition file
TRANSITION_FILE=".claude/transitions/$UTC_DATE/$UTC_TIME.md"
```

### Step 3: Write Handoff Content

1. **Identify Durable Knowledge** → Update `.claude/memory/` files if needed
2. **Extract Session Context** → Write comprehensive transition document
3. **Include UTC Timestamp** → Header: `# Handoff: YYYY-MM-DD HH:MM:SS UTC`

### Step 4: Inform User

**IMPORTANT**: After I complete the handoff document, you must manually continue:

1. Run `/clear` (the CLI command, not a slash command)
2. Use `/transition:continue` OR say: "continue from .claude/transitions/YYYY-MM-DD/HHMMSS.md"

**Note**: Claude Code may ignore the continue command and check running processes first (internal command structure behavior). If this happens, run the command again or provide the explicit transition file path.

## Intelligence Guidelines

### What Goes in Permanent Memory
- Architectural decisions and rationale
- Discovered patterns and conventions
- Integration points and dependencies
- Long-term project goals

### What Stays in Transition
- Current debugging context
- Today's specific task progress
- Temporary workarounds
- Session-specific file edits

### What's Excluded
- Verbose narratives about changes
- Historical context ("we tried X then Y")
- Meta-discussion about process
- Redundant information already in docs

## Example Transition Structure

```markdown
# Handoff: 2025-09-18 14:32:15 UTC

## Active Work
Implementing MCP memory system with two-flow approach

## Current State
- Created /handoff and /memory-update commands
- Serena configured and working for semantic operations
- 4 MCP tools operational (Sequential Thinking, Context7, Serena, Firecrawl)

## Recent Decisions
- Use .claude/memory/ for durable knowledge referenced by CLAUDE.md
- Transition documents in .claude/transitions/ for session handoffs
- Keep README.md deliberately concise

## Next Steps
1. Test /handoff command with real scenario
2. Configure .claude/memory/ structure
3. Update CLAUDE.md to reference memory modules

## Session Context
Working in: /home/user/projects/my-project
Last focus: Memory system design
Open PR: feature/sophisticated-hook-system
```
