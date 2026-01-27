---
name: learn-progress
description: Show visual tree of learning progress through a curriculum or knowledge graph. Triggers when user says "/learn-progress [node]".
allowed-tools: [Read, Glob]
---

# Learn Progress Skill

Display a visual tree representation of learning progress starting from a given node (or root).

## Invocation

```
/learn-progress              # Show full tree from root
/learn-progress math         # Show tree starting from math subject
/learn-progress proportional-reasoning  # Drill into specific area
```

## Output Format

```
{node} ({context})                                    [████░░░░░░░░░] X/Y
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

├─ {child}                                            {N} stable · {M} queued
│  ├─ {grandchild}
│  │  ├─ {node}                                      ✓ {confidence}
│  │  └─ {node}                                      ○ queued
│  └─ {grandchild}
│     └─ {node}                                      ·
│
└─ {child}                                            not started
   └─ {node}                                         ·
```

## Legend

| Symbol | Status |
|--------|--------|
| ✓ | stable (with confidence score) |
| ◐ | provisional |
| ○ | queued |
| · | not started / not assessed |
| ✗ | blocked |

## Behavior

1. **Load learner state**
   - Read `learner-state.yaml` from learner's directory
   - If learner has curriculum in context, use that for total counts

2. **Find starting node**
   - If no argument: start from root (show all subjects)
   - If argument: find matching node and show subtree

3. **Calculate rollup stats**
   - Count stable/provisional/queued/blocked at each level
   - Show progress bar based on stable vs total nodes

4. **Render tree**
   - Use box-drawing characters for tree structure
   - Show status symbol and confidence for leaf nodes
   - Show rollup summary for intermediate nodes

## Files

- `learners/{name}/learner-state.yaml` - Source of truth for progress
- `learners/{name}/learner-state.yaml` → `context.curriculum` - Official curriculum if defined

## Integration with Curriculum

If the learner has a curriculum defined:
- Top-level progress bar shows curriculum completion (e.g., 2/13 content standards)
- Curriculum items map to nodes in the knowledge graph
- Unstarted curriculum items shown even if no node exists yet
