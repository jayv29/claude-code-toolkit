# Claude Code Plugins

**Production-tested plugins for structured AI-assisted development**

> Plugin framework built over 6+ months of production use across technical books, content production, and framework development.

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

---

## Quick Start

### Installation

Add to any project's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "local": {
      "source": {
        "source": "directory",
        "path": "/path/to/claude-code-toolkit/plugins"
      }
    }
  },
  "enabledPlugins": {
    "setup@local": true,
    "system@local": true,
    "workflow@local": true,
    "development@local": true,
    "transition@local": true,
    "memory@local": true,
    "presentations@local": true
  }
}
```

Or use `/setup:existing` to auto-generate this configuration.

### First Commands

```bash
cd ~/my-project/
/setup:existing                      # Initialize framework
/explore "add user authentication"   # Analyze requirements
/plan                                # Create task breakdown
/next                                # Implement next task
```

---

## Plugins

7 plugins, 36 commands, 7 agents, 2 in-plugin skills.

| Plugin | Commands | Agents | Description |
|--------|----------|--------|-------------|
| **workflow** | 7 | 1 | Structured task execution: explore, plan, next, ship |
| **development** | 7 | 3 | Code analysis, review, testing, git operations |
| **memory** | 6 | — | Context management, session knowledge, performance tracking |
| **transition** | 2 | — | Session handoff and continuation |
| **system** | 3 | 2 | Framework health, auditing, cleanup |
| **setup** | 10 | — | Project initialization and configuration |
| **presentations** | 1 | 1 | McKinsey/Bain-style consulting deck generation |

---

## Why We Built This

Claude Code is powerful but has constraints that break productivity if you don't work systematically:

**Context perception error**: Claude reports ~30% lower usage than actual (shows "64%" when actual is 92%)
**Hallucination risks**: Agents fabricate plausible details without systematic verification
**Execution constraints**: Commands run in project directory, not `~/.claude/`, preventing utility sharing

Our plugin framework provides guardrails that work productively within these constraints.

---

## Core Workflow Commands

### Systematic Task Execution: /explore -> /plan -> /next -> /ship

**`/explore [description]`** - Systematic requirements and codebase analysis
```bash
/explore "add payment processing"
# Analyzes: requirements, current implementation, integration points
# Creates: Work unit with exploration findings
```

**`/plan [--from-requirements]`** - Create structured implementation plan with task breakdown
```bash
/plan --from-requirements
# Creates: Ordered tasks with dependencies, state tracking
# Output: implementation-plan.md + state.json
```

**`/next [--task TASK-ID] [--parallel N]`** - Execute next task from plan
```bash
/next                    # Execute next pending task
/next --task TASK-03     # Execute specific task
/next --parallel 3       # Execute 3 tasks in parallel
```

**`/ship`** - Deliver completed work with validation
```bash
/ship
# Validates: All tasks complete, tests passing, documentation current
# Creates: COMPLETION_SUMMARY.md
```

### Work Unit Management

**`/work [active|paused|completed|all]`** - List and manage work units
```bash
/work                    # List all work units
/work active             # List only active units
/work switch 2025-11-15_01_feature_name  # Switch to different work unit
```

Work units are organized as `.claude/work/YYYY-MM-DD_NN_description/`.

---

## Memory & Context Management

**`/handoff`** - Create session handoff **before context limits**
```bash
/handoff
# When to use: At 70% perceived usage (~85% actual)
# Creates: .claude/transitions/YYYY-MM-DD/HHMMSS.md
```

**`/continue [transition-file]`** - Resume from most recent handoff
```bash
continue
# Or explicitly:
continue from .claude/transitions/2025-11-15/223452.md
```

**`/index [--update] [focus_area]`** - Create persistent project knowledge base
```bash
/index
# Generates: Memory files in .claude/memory/
```

**CRITICAL**: Handoff at 70% perceived usage. Context perception error means "64% shown" = "92% actual". By the time you notice quality issues, hallucinations have already entered output.

---

## Development Commands

**`/analyze [focus_area] [--semantic]`** - Deep codebase analysis
**`/review [file/directory]`** - Code review with prioritized action plan
**`/test [tdd] [pattern]`** - Test-driven development workflow
**`/fix [error|review|audit|all] [pattern]`** - Debug and apply fixes
**`/prepare-review [focus]`** - Package codebase for external code review
**`/docs fetch|search|generate [args]`** - Documentation operations
**`/git commit|pr|issue [args]`** - Unified git operations

---

## System & Setup Commands

**`/setup:python`** - Initialize Python project with Claude Code framework
**`/setup:javascript`** - Initialize JavaScript/TypeScript project
**`/setup:existing`** - Add Claude Code framework to existing project
**`/audit`** - Framework compliance validation
**`/cleanup [--dry-run|--auto]`** - Clean up generated clutter
**`/system:status [verbose]`** - Current project and task status
**`/deck [config.yaml]`** - Generate consulting presentation deck

---

## Installation Troubleshooting

### Common Issues

**1. Commands not appearing**

After adding to `.claude/settings.json`, commands don't show up.

```bash
# Restart Claude Code completely
# In VS Code: Cmd/Ctrl+Shift+P -> "Claude Code: Restart"

# Verify plugin path is correct
ls /path/to/claude-code-toolkit/plugins/workflow/commands/
# Should show: explore.md, plan.md, next.md, ship.md, work.md
```

**2. Plugin manifest validation errors**

Plugins fail to load silently with no error message.

```bash
# Validate each plugin manifest
cd /path/to/claude-code-toolkit/plugins
for plugin in */; do
  echo "Validating $plugin..."
  jq empty "$plugin/.claude-plugin/plugin.json" && echo "OK" || echo "INVALID"
done
```

**3. Commands execute but do nothing**

Commands run in **project directory**, not `~/.claude/`. Ensure you're in the correct directory:
```bash
pwd  # Should be your project root, not ~/.claude/
```

**4. Context perception issues**

Claude says "64% usage" but quality is degrading.

**Always handoff at 70% perceived usage.** Actual usage is ~30% higher. By 85% actual (64% shown), hallucinations begin.

**5. /continue doesn't find latest transition**

Claude Code may ignore the continue command and check running processes first. Use explicit path:
```bash
continue from .claude/transitions/2025-11-15/223452.md
```

---

## Key Lessons Learned (6 Months Production)

### 1. Handoff at 70% Perceived Usage

Context perception is ~30% off. Claude shows "64%" when actual is 92%. Create `/handoff` at 70% perceived usage (roughly 85% actual). Quality degrades before Claude realizes.

### 2. Clean Background Processes Before Handoff

`/continue` loses focus when 11+ background processes create system reminders. Kill all background processes before creating handoff.

### 3. Embrace Duplication When Execution Context Requires It

Commands execute in project directory, not `~/.claude/`. Cannot source external utilities. Copy utilities inline to each command. We spent 8-12 hours building sophisticated shared utilities. Usage: **zero**. Working duplicated code beats elegant broken abstractions.

### 4. Fact Manifests Prevent Hallucinations

Agents fabricate plausible details (names, dates, metrics) without verification. Track every quantitative claim to source file and line number. Run section checkpoints every 1,500-2,000 words.

### 5. Schema Validation Matters

Invalid `plugin.json` breaks command loading silently. No error messages. We broke 13 projects simultaneously with invalid schema. **Always validate manifests.**

```bash
jq empty .claude-plugin/plugin.json && echo "Valid" || echo "Invalid"
```

---

## When Claude Code Excels

- Multi-file coordinated refactoring
- Systematic workflow automation (explore -> plan -> next -> ship)
- Content production with verification (fact manifests + checkpoints)
- Long-form technical writing (with handoff discipline)

---

## When Claude Code Struggles

- Real-time systems (no persistent connections)
- Background monitoring (stateless execution model)
- One-off simple tasks (overhead not worth it)
- GUI applications (terminal-only)

Work within constraints: context limits require handoffs, hallucination risks require verification, execution context requires duplication.

---

## Plugin Architecture

### Official Claude Code Structure

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json          # Manifest (name, version, author, commands)
├── commands/                # Slash commands
│   └── command-name.md
├── agents/                  # Specialized agents
│   └── agent-name.md
├── hooks/                   # Event handlers (optional)
│   └── hook-name.sh
├── skills/                  # Reusable knowledge modules (optional)
│   └── skill-name/
│       └── SKILL.md
└── README.md               # Plugin documentation
```

**Critical**: Commands, agents, hooks, and skills live at plugin **root**, not inside `.claude-plugin/`.

---

## License

MIT License - See [LICENSE](LICENSE) file for details.

**Repository**: [github.com/pandashark/claude-code-toolkit](https://github.com/pandashark/claude-code-toolkit)

---

**Use this framework. Build on our lessons. Avoid our mistakes.**
