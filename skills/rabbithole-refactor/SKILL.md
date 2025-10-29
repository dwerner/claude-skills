---
name: Rabbithole Refactor
description: Systematically handle large-scale compilation errors in Rust projects by categorizing, prioritizing, and fixing one error type at a time. Triggers when build errors are encountered. Uses commit-changes.sh pattern to break up large refactors.
---

# Rabbithole Refactor Skill

This skill handles systematic refactoring when facing large numbers of compilation errors. It prevents getting lost in "rabbit holes" by maintaining structure and tracking progress.

## When to Use

Activate this skill when:
- You encounter compilation errors during a build
- The user asks to "fix compilation errors"
- A refactor has created multiple error categories
- The user says "systematic error fixing" or similar

## Workflow

### Phase 1: Error Analysis

1. **Run compilation to capture errors**
   ```bash
   cargo test --no-run 2>&1 | tee /tmp/build-errors.txt
   ```

2. **Categorize errors by type**
   ```bash
   # Count by error code
   grep "^error\[E" /tmp/build-errors.txt | cut -d']' -f1 | sort | uniq -c | sort -rn

   # Get sample errors for top categories
   grep -A 5 "error\[E0599\]" /tmp/build-errors.txt | head -40
   ```

3. **Create TodoList with categories**
   Use TodoWrite to create tasks for each major error category:
   - Mark "Analyze current error categories" as completed
   - Create one task per error category (E0599, E0308, etc.)
   - Add task for "Commit changes after fixes"
   - Add task for "Verify all tests pass"

4. **Present findings to user**
   Show:
   - Total error count
   - Top 3-5 error categories with counts
   - Sample errors from each category with context
   - Brief analysis of what each category likely means

### Phase 2: Collaborative Fixing

1. **Discuss one category at a time**
   - Mark current category as "in_progress"
   - Explain the root cause
   - Discuss solution approach with user
   - Get user approval before making changes

2. **Implement fixes**
   - Make targeted changes to fix the error category
   - Verify compilation after each change
   - Mark category as completed in TodoList

3. **Verify progress**
   ```bash
   cargo test --no-run 2>&1 | grep "^error" | wc -l
   ```
   Show the new error count vs. previous count

4. **Repeat for next category**
   Ask user which category to tackle next

### Phase 3: Commit Strategy

After fixing multiple error categories (or when user requests it), invoke the `atomic-commits` skill:

```
Use the Skill tool to invoke "atomic-commits"
```

The atomic-commits skill will:
- Analyze the changes made during the refactor
- Generate a `commit-changes.sh` script (gitignored)
- Script stages individual files into atomic commits
- Each commit tells part of the story of changes
- User runs the script themselves

**Key principle**: One logical fix = one commit
- Group related file changes by purpose
- Clear commit messages explaining each fix
- Reference error codes being fixed
- Break up the refactor into reviewable chunks

**IMPORTANT**: Never make commits directly. Always invoke the atomic-commits skill to generate the script.

### Phase 4: Notes and Improvement

If the user asks to capture insights:
1. Open `additional-notes.md` in this skill directory
2. Add dated entry with:
   - Error pattern encountered
   - Solution approach that worked
   - Pitfalls to avoid
   - Any insights for future refactors

## Examples

### Example 1: Missing methods (E0599)
```
Error: no method named `encoded_len` found for struct `DefaultValues`

Root cause: View derive no longer generates encoded_len()
Solution: Implement MessageView trait which provides this method
```

### Example 2: Type mismatches (E0308)
```
Error: expected `i32`, found `()`

Root cause: Builder method returns () instead of proper type
Solution: Fix builder method to return self or the value
```

### Example 3: Argument count (E0061)
```
Error: this function takes 1 argument but 0 arguments were supplied

Root cause: Config::new() now requires &Arena parameter
Solution: Update call sites to pass arena reference
```

## Important Principles

1. **One category at a time**: Never try to fix multiple error types simultaneously
2. **Always discuss first**: Explain the issue and solution before implementing
3. **Verify progress**: Check error count after each fix
4. **Commit strategically**: Break large refactors into logical commits
5. **Capture learnings**: Add insights to additional-notes.md on request
6. **Stay focused**: If a fix reveals new issues, add them to TodoList but finish current category first

## Tool Usage

- **TodoWrite**: Track error categories and progress
- **Bash**: Run compilation, grep for errors, git operations
- **Read/Edit/Write**: Fix code issues
- **Grep**: Search for error patterns in codebase

## Notes

- This skill is designed for Rust projects but the pattern applies to any compiled language
- The categorization approach scales: works for 10 errors or 1000
- Breaking commits helps with code review and potential rollbacks
- The additional-notes.md becomes a knowledge base over time
