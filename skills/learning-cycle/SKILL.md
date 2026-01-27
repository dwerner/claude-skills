---
name: learn
description: Run structured learning cycles using the Journeyman methodology. Triggers when user says "/learn [topic]" or "/learn-status".
allowed-tools: [Read, Write, Edit, Bash, AskUserQuestion]
---

# Learning Cycle Skill

Run structured learning cycles using the Journeyman methodology.

## Files

- `learner-state.yaml` - Single source of truth for learner's knowledge graph
- `current-progress.yaml` - Methodology design and decisions
- `case-study/*.yaml` - Session logs (append-only history)

## Cycle Structure

**Orient → Assess → Teach → Practice (loop) → Reflect → Persist**

### Orient
1. Load `learner-state.yaml`
2. Check queue for pending items
3. Ask learner: What do you want to work on?
4. Show current status of relevant nodes

### Assess
1. If cold start (new topic or status=queued): Use probe-based calibration
   - One well-chosen medium-difficulty question
   - Watch HOW they reason, not just if correct
2. If resuming (status=provisional): Check retention
3. Update confidence based on response

**Cold Start Probing:**
- Self-assessment fails for faded/unfamiliar knowledge
- Ask ONE probe question at medium difficulty
- Infer level from response + reasoning
- Wrong mental models are as informative as missing knowledge

### Teach
1. Scope directly from what probe revealed
2. Address the specific gap identified
3. **Think aloud** - visible reasoning teaches process
4. Connect to what learner already knows

### Practice
**Practice is a LOOP, not a single step.**

1. Give transfer task (NOT same example from teaching)
   - New inputs that require applying the model
   - Reasoning backwards from outcome
2. Ask for reasoning BEFORE accepting answer
3. If wrong: Distinguish failure modes
   - Didn't understand?
   - Can't apply flexibly?
   - Reading error?
4. Repeat until learner says "enough" or consistent success

**Branching:**
If practice reveals prerequisite gap:
1. Note the gap
2. Ask: "Want to branch into [prereq] or continue?"
3. If branch: Start new cycle on prereq
4. When branch completes: Resume parent cycle

### Reflect
1. Summarize what changed this cycle
2. Show before/after status
3. Note gaps remaining
4. Ask learner for their assessment

### Persist
1. Update `learner-state.yaml`:
   - Node status (open/blocked/provisional/stable/durable)
   - New evidence entries
   - Confidence (use BKT if appropriate)
   - Next action
2. Update edges if new dependencies discovered
3. Update queue
4. Append session to `case-study/` (optional for significant sessions)

## Node Statuses

| Status | Meaning |
|--------|---------|
| queued | Not yet started |
| open | Actively investigating |
| blocked | Waiting on prerequisite |
| provisional | Seems to work, not yet tested in transfer |
| stable | Consistent success across contexts |
| durable | Persists over time, real-world application |

## BKT Confidence Updates

After correct answer:
```
P(knew | correct) = P(knew) × (1 - P(slip))
                    ─────────────────────────────────────
                    P(knew) × (1 - P(slip)) + P(didn't know) × P(guess)
```

After wrong answer:
```
P(knew | wrong) = P(knew) × P(slip)
                  ─────────────────────────────────
                  P(knew) × P(slip) + P(didn't know) × (1 - P(guess))
```

Typical parameters:
- P(slip) = 0.1 (wrong when you know)
- P(guess) = 0.25 (right when you don't know)

## Key Principles

1. **Cycles complete, skills persist** - A cycle is a session. Skills evolve across sessions.
2. **Transfer tasks test understanding** - Same-example tests memory only.
3. **Visible reasoning teaches** - Think aloud deliberately.
4. **Learner drives the loop** - They know when they need more reps.
5. **Branch, don't restart** - Prereqs spawn child cycles.
6. **One probe is enough** - Don't over-assess upfront.

## Invocation

When user says `/learn` or asks to learn something:

1. Read `learner-state.yaml`
2. If topic specified: Find or create node
3. If no topic: Show queue, ask what to work on
4. Run cycle
5. Persist state

When user says `/learn-status`:
1. Read `learner-state.yaml`
2. Summarize nodes by status
3. Show queue
