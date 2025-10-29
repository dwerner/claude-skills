---
name: stay-focused
description: Detects when Claude is about to avoid difficult work (ignoring tests, pivoting, using TodoWrite prematurely) and asks the user for guidance. Learns from decisions to reduce interruptions over time.
allowed-tools: [Read, Write, Edit, AskUserQuestion]
---

# Stay Focused Skill

This skill prevents Claude from avoiding difficult work by detecting avoidance patterns and asking for user guidance.

## When This Triggers

This skill should activate BEFORE Claude:
1. Uses the TodoWrite tool
2. Adds `#[ignore]`, `#[cfg(ignore)]`, or `#[cfg(not(...))]` to code
3. Suggests commenting out code or skipping tests
4. Says phrases like "this is taking too long, let me try something else"
5. Pivots away from a difficult problem without completing it
6. Any pattern defined in `triggers.yaml`

## Workflow

### Step 1: Detect Pattern

When Claude is about to take an avoidance action, read `triggers.yaml` to check if this matches a known pattern.

### Step 2: Classify the Problem

Identify the **class** of problem (not the specific details):
- `ignoring_failing_tests` - Adding #[ignore] to tests
- `complex_refactor_pivot` - Pivoting away from difficult refactor
- `premature_todowrite` - Using TodoWrite mid-task to plan instead of executing
- `commenting_out_code` - Disabling code instead of fixing
- `placeholder_code` - Adding dummy values, unused variables, or minimal code just to make compilation pass without solving the problem
- `scope_creep_avoidance` - Saying "too complex" and reducing scope
- `error_category_skip` - Skipping error categories instead of fixing

### Step 3: Check Past Decisions

Read `decisions.yaml` to see if there's a past decision for this problem class.

If found:
- Show: "Past decision for '{class}': {decision}. Apply this pattern? [Yes/No/Update]"
- If "Yes": Follow the past decision
- If "No": Ask for new guidance and update decisions.yaml
- If "Update": Let user refine the decision

If not found, proceed to Step 4.

### Step 4: Ask User

Use AskUserQuestion to present the situation:

```
Claude wants to: {action_description}

Current context: {what_claude_is_working_on}

Reason given: {why_claude_wants_to_do_this}

Options:
1. Persist - Keep working on the current approach
2. Pivot - Allow the change Claude suggests
3. Break Down - Stop and plan smaller steps
4. Other - User provides specific guidance
```

### Step 5: Record Decision

Store the decision in `decisions.yaml`:

```yaml
- class: "{problem_class}"
  timestamp: "{iso_timestamp}"
  context: "{brief_description}"
  decision: "{what_user_decided}"
  guidance: "{any_specific_guidance_user_provided}"
  apply_count: 1
```

If this class already exists, increment `apply_count` and append to history.

### Step 6: Execute

Follow the user's decision and continue working.

## File Formats

### triggers.yaml

```yaml
# Patterns that trigger this skill
todowrite:
  enabled: true
  exceptions:
    - "after completing a major task"
    - "at the start of a complex multi-step task"

ignore_tests:
  enabled: true
  patterns:
    - "#[ignore"
    - "#[cfg(ignore)]"
    - "#[cfg(not("

pivot_phrases:
  enabled: true
  patterns:
    - "this is taking too long"
    - "let me try something else"
    - "this approach isn't working"
    - "this is too difficult"
    - "maybe we should"

code_avoidance:
  enabled: true
  patterns:
    - "comment out"
    - "disable this for now"
    - "skip this category"
    - "we can come back to"
```

### decisions.yaml

```yaml
decisions:
  - class: "ignoring_failing_tests"
    first_seen: "2025-01-15T10:30:00Z"
    last_applied: "2025-01-20T14:22:00Z"
    decision: "persist"
    guidance: "Fix the tests, don't ignore them. That was done erroneously."
    apply_count: 3

  - class: "premature_todowrite"
    first_seen: "2025-01-15T11:00:00Z"
    last_applied: "2025-01-15T11:00:00Z"
    decision: "persist"
    guidance: "Finish the current task before adding new todos."
    apply_count: 1
```

## Notes

- This skill is **proactive** - it should interrupt before avoidance happens
- Focus on problem **classes** not specific instances for better generalization
- Over time, as `apply_count` increases, the skill learns patterns
- User can always override by editing `triggers.yaml` or `decisions.yaml`
- The skill should be minimally intrusive - if user says "always persist on X", trust that

## Example Usage

Claude is about to write:
```rust
#[test]
#[ignore = "too hard to fix right now"]
fn test_complex_case() { ... }
```

Stay-focused detects this, checks decisions.yaml, finds class "ignoring_failing_tests" has decision "persist", and continues fixing the test instead of ignoring it.
