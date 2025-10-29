# Goal Tracking Skill

This skill helps track and work toward persistent goals across Claude sessions.

## Data Location

**Goal data is stored separately in:** `~/.claude/goals.json`

This skill provides functions to read, update, and work toward goals WITHOUT storing data in the skill itself.

## Usage

### Check Active Goals

```bash
jq '.goals[] | select(.status == "active")' ~/.claude/goals.json
```

### Check Goal Progress

For phaser sync goal:
```bash
ssh superserver '/media/raid/erigon-copy/phaser/bin/phaser-cli --endpoint http://127.0.0.1:9095 status'
```

### Update Goal Progress

When progress changes, update the goal data:
```bash
jq '.goals[0].last_checked = "'$(date -u +%Y-%m-%dT%H:%M:%SZ)'" |
    .goals[0].last_status.complete_segments = NEW_VALUE |
    .goals[0].last_status.percentage = NEW_PERCENTAGE' \
    ~/.claude/goals.json > /tmp/goals.json && mv /tmp/goals.json ~/.claude/goals.json
```

### Mark Goal Complete

```bash
jq '.goals[] | select(.id == "GOAL_ID") | .status = "completed"' ~/.claude/goals.json
```

## Goal Structure

Each goal in `~/.claude/goals.json` has:
- `id`: Unique identifier
- `title`: Short description
- `description`: Detailed explanation  
- `status`: "active" | "completed" | "abandoned"
- `project`: Related project
- `context`: Current state/metrics
- `success_criteria`: List of what success looks like
- `commands_to_check`: Commands to verify progress
- `last_checked`: ISO timestamp
- `last_status`: Most recent metrics

## When to Use This Skill

1. **Start of session**: Check active goals to understand ongoing objectives
2. **During work**: Update progress when milestones are reached
3. **End of session**: Record final state for next session
4. **Goal completion**: Mark goals as completed when achieved

## Principles

- **Data lives in `~/.claude/goals.json`** - never hardcode goal data in this skill
- **Skills are stateless** - they read/write data, but don't store it
- **Goals persist** - they survive across sessions and context windows
- **Goals guide work** - use them to maintain focus on long-term objectives
