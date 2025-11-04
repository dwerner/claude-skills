---
name: goals
description: Track and manage long-term goals across sessions. Triggers when user says "set a goal" or asks about goals.
allowed-tools: [Read, Write, Edit, Bash, AskUserQuestion]
---

# Goals Skill

This skill helps track and work toward persistent goals across Claude sessions.

## When This Triggers

Activate this skill when the user:
- Says "set a goal"
- Says "check goals" or "goal status"
- Asks "what are my goals"
- Mentions working toward a specific goal
- At the start of a session (check for active goals)

## Data Location

**Goal data is stored in:** `~/.claude/skills/goals/goals.yaml`

This skill reads/updates the YAML file directly.

## Workflow

### Show Active Goals

When triggered, always start by showing active goals:

```bash
grep -A 20 "status: active" ~/.claude/skills/goals/goals.yaml
```

### Add New Goal

When user wants to set a goal:

1. Ask for goal details using AskUserQuestion or conversation
2. Generate a unique ID (kebab-case of title)
3. Add to goals.yaml with structure:

```yaml
  - id: goal-id-here
    title: Short goal title
    description: Detailed description of what success looks like
    created_at: 2025-10-29T23:25:48Z
    status: active  # active | completed | abandoned
    project: project-name
    context:
      # Any relevant context (flexible structure)
      key: value
    success_criteria:
      - Criteria 1
      - Criteria 2
    commands_to_check:
      - command to verify progress
    last_checked: 2025-10-29T23:25:48Z
    last_status:
      # Current metrics/status (flexible structure)
      key: value
```

### Update Goal Progress

When working on a goal:

1. Read current goal state from goals.yaml
2. Execute commands_to_check (if any) to get current status
3. Update last_checked timestamp
4. Update last_status with new metrics
5. Write updated YAML

### Mark Goal Complete

When a goal is achieved:

1. Change status to "completed"
2. Add completion_date field
3. Update last_status with final metrics

### Example YAML Editing

Use yq or direct file editing:

```bash
# Update timestamp
sed -i "s/last_checked: .*/last_checked: $(date -u +%Y-%m-%dT%H:%M:%SZ)/" ~/.claude/skills/goals/goals.yaml

# Or use Edit tool for precise changes
```

## Goal Structure

Each goal has:
- **id**: Unique identifier (kebab-case)
- **title**: Short description
- **description**: Detailed explanation
- **created_at**: ISO timestamp
- **status**: "active" | "completed" | "abandoned"
- **project**: Related project name
- **context**: Flexible dict with current state/metrics
- **success_criteria**: List of what success looks like
- **commands_to_check**: Commands to verify progress (optional)
- **last_checked**: ISO timestamp of last check
- **last_status**: Current metrics (flexible structure)

## When to Use This Skill

1. **User says "set a goal"**: Add new goal to goals.yaml
2. **Start of session**: Show active goals
3. **During work**: Update progress when milestones reached
4. **End of session**: Record final state
5. **Goal completion**: Mark as completed

## Principles

- **Data lives in goals.yaml** - never hardcode goal data in SKILL.md
- **Skills are stateless** - read/write data, don't store it
- **Goals persist** - survive across sessions and context windows
- **Goals guide work** - use them to maintain focus on long-term objectives
- **Flexible structure** - context and last_status can have any structure

## Example Usage

**User:** "set a goal"

**Claude:**
1. Shows current active goals
2. Asks what goal they want to set
3. Collects details (title, description, success criteria)
4. Adds to goals.yaml with proper structure
5. Confirms goal added

**User:** "check goals"

**Claude:**
1. Reads goals.yaml
2. Shows all active goals with their status
3. Executes commands_to_check if available
4. Updates last_checked and last_status
5. Reports progress toward success criteria
