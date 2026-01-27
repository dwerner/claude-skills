# Shared Context Skill

You are managing shared context between agents working on the same project.

## Purpose

Agents working on different aspects of the same task can leave context for each other:
- **Own context**: Your progress, state, and notes (for resuming or handoff)
- **Messages**: Information for specific other agent roles (read-once communication)

This enables asynchronous collaboration without verbose explanations or duplicate work.

## Directory Structure

Files are stored in the project's `.claude/shared-context/` directory (relative to the current working directory):
- `context/{role}.yaml` - Each agent's own context (overwritten as you progress)
- `messages/to-{role}.yaml` - Messages for a specific role (deleted after reading)

## Role Hints

Read `~/.claude/skills/shared-context/roles.yaml` for common role patterns and communication guidelines. These are suggestions - adapt as needed for your specific task.

## Operations

### 1. On Startup: Check for Messages

Check if there's a message for your role:
- Determine your role based on your task (Explorer, Coder, Tester, etc.)
- Read `.claude/shared-context/messages/to-{your-role}.yaml` if it exists
- Process the information
- **Delete the message file immediately after reading**
- If the message is stale or irrelevant, delete it anyway

### 2. During Work: Save Your Context

Periodically save your state to `.claude/shared-context/context/{your-role}.yaml`:

```yaml
role: "Coder"
task: "Implement Prometheus metrics exporter"
status: "in_progress"  # or: completed, blocked
timestamp: "2025-01-04T16:30:00Z"

progress:
  completed:
    - "Created MetricsExporter trait"
    - "Implemented PrometheusExporter"
  current: "Adding custom label support"
  remaining:
    - "Add histogram metrics"
    - "Document the API"

# TodoWrite list - will be restored on load
todos:
  - content: "Add histogram metrics"
    status: "in_progress"
    activeForm: "Adding histogram metrics"
  - content: "Document the API"
    status: "pending"
    activeForm: "Documenting the API"

key_files:
  - "crates/phaser-metrics/src/lib.rs"
  - "crates/phaser-metrics/src/exporters/prometheus.rs"

blocking_issues: []

notes:
  - "Using prometheus crate v0.13"
  - "Metrics registered globally via lazy_static"
```

Overwrite this file as you progress. It's for continuity if you need to resume or hand off.

**After saving context, output a resume prompt** for the user to copy:

```
using shared context skill. load it
```

This prompt will:
1. Load the shared-context skill from ~/.claude/skills/shared-context/
2. Load the context file from .claude/shared-context/context/{role}.yaml (relative to the current working directory)
3. Check for messages to the appropriate role

This allows a new instance to quickly load the skill and pick up where you left off.

### 3. When Finished: Send Message (if needed)

If another agent needs to continue, write a message to `.claude/shared-context/messages/to-{target-role}.yaml`:

```yaml
from_role: "Coder"
to_role: "Tester"
timestamp: "2025-01-04T16:45:00Z"

summary: "Prometheus metrics exporter ready for testing"

changes:
  - type: "new_feature"
    description: "Added /metrics HTTP endpoint with Prometheus format"

  - type: "new_api"
    description: "MetricsExporter trait for custom exporters"
    file: "crates/phaser-metrics/src/lib.rs"

  - type: "bug_fix"
    description: "Fixed race condition in RocksDB flush logic"

action_required:
  - "Run: cargo test --package phaser-metrics"
  - "Start server and verify http://localhost:8090/metrics"
  - "Check that gauge/counter metrics appear in Prometheus format"

context:
  - "Used prometheus crate v0.13 (not client_rust)"
  - "Global registry via lazy_static - may need refactoring later"
```

Keep messages concise - focus on **what** changed, not **how** it was implemented.

## Guidelines

- **Read = Delete**: Always delete message files after reading them
- **One context per role**: Overwrite your own context file with latest state
- **Be concise in messages**: The recipient doesn't need implementation details
- **Include file references**: Use `file:line` format for code locations
- **Note actions required**: Be explicit about what the recipient should do
- **Ignore if not applicable**: Not every task needs shared context - use judgment

## When to Use This Skill

Use this skill when:
- You're part of a multi-agent workflow (explore → code → test)
- You need to hand off work to another agent role
- You want to save progress for resuming later
- You notice a message might exist for your role

Don't use this skill for:
- Simple single-agent tasks
- When you're the only agent and won't need to resume
- Communication with the user (use regular responses instead)
