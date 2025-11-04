---
name: Atomic Commits
description: Generate a commit-changes.sh script that stages individual files into atomic commits telling the story of changes. Used after refactors to break up large changesets. User runs the script themselves.
---

# Atomic Commits Skill

This skill generates a `commit-changes.sh` script that breaks up large refactors into logical, atomic commits. Each commit tells part of the story of what changed and why.

## When to Use

Activate this skill when:
- The user asks to "break up commits" or "create atomic commits"
- The rabbithole-refactor skill invokes it after fixing error categories
- You've made multiple related changes that should be separate commits
- The user says "generate commit script" or similar

## Workflow

### Phase 0: Code Quality Checks (REQUIRED FIRST)

**ALWAYS run these commands before analyzing changes:**

1. **Run clippy with automatic fixes**
   ```bash
   cargo clippy --fix --allow-dirty --allow-staged --all-targets --all-features
   ```
   - Fixes common issues automatically
   - Shows remaining warnings that need manual attention
   - May modify files - this is expected

2. **Check for remaining warnings**
   ```bash
   cargo clippy --all-targets --all-features 2>&1 | grep -E "warning:|error:"
   ```
   - If warnings remain, manually fix them using Edit tool
   - Common fixes:
     - Remove unused imports
     - Change `try_into()` to `into()` for infallible conversions
     - Remove unnecessary `mut` keywords
     - Fix other clippy suggestions

3. **Format code with nightly rustfmt**
   ```bash
   cargo +nightly fmt --all
   ```
   - Ensures consistent formatting across all files
   - Uses nightly for latest formatting features
   - May modify files - this is expected

4. **Check git status after fixes**
   ```bash
   git status --short
   ```
   - See what clippy and format changed
   - These changes will be included in the atomic commits

**Important:** These steps ensure code quality before commits are created. Run them BEFORE analyzing changes.

### Phase 1: Analyze Changes

1. **Check for existing work**
   ```bash
   # Check if there are recent commits on current branch
   git log --oneline -10

   # Check if commit-changes.sh already exists
   test -f commit-changes.sh && echo "exists" || echo "does not exist"
   ```

   **If commit-changes.sh exists and there are recent commits:**
   - Ask user if they want to:
     - Overwrite the existing script (lose previous version)
     - Append new commits to the existing script
     - Skip generation (keep existing script)

   **If there are uncommitted changes but also recent commits:**
   - Warn user that some work may already be committed
   - Ask if they want to proceed with creating/updating the script

2. **Check git status**
   ```bash
   git status --short
   ```

3. **Review what changed**
   ```bash
   git diff --stat
   ```

4. **Understand the scope**
   - How many files changed?
   - What types of changes? (new features, bug fixes, refactors, tests, docs)
   - Are there natural groupings?

### Phase 2: Discuss Grouping Strategy

1. **Present findings to user**
   Show:
   - Total files changed
   - Categories of changes (e.g., "derive macro", "trait definition", "tests", "examples")
   - Suggested logical groupings

2. **Ask user for preferences**
   Example questions:
   - "I see changes to the derive macro, trait definition, and tests. Should these be 3 separate commits?"
   - "The changes follow this logical flow: [X] → [Y] → [Z]. Does this ordering tell the right story?"
   - "Should documentation updates be bundled with the feature or separate?"

3. **Confirm commit order**
   Commits should tell a story in logical sequence:
   - Foundation first (new traits, types)
   - Implementation second (derive macros, generators)
   - Usage third (tests, examples)
   - Documentation last (if separate)

### Phase 3: Generate Script

1. **Create commit-changes.sh**
   ```bash
   #!/bin/bash
   set -e  # Exit on error

   echo "Creating atomic commits for [refactor name]..."

   # Commit 1: Foundation
   git add path/to/trait_definition.rs
   git commit -m "Add ArenaDefault trait for arena-allocated types

   - Define ArenaDefault<'arena> trait with Builder associated type
   - Enables default values for types with arena lifetimes
   - Returns builder instead of frozen view for flexibility

   Part of refactor: arena allocation for protobuf messages"

   # Commit 2: Implementation
   git add path/to/derive_macro.rs
   git commit -m "Generate ArenaDefault impl in View derive

   - Auto-implement ArenaDefault for types with arena lifetime
   - Only set Plain/Required fields with explicit defaults
   - Optional/Repeated use natural defaults (None, empty)

   Part of refactor: arena allocation for protobuf messages"

   # Continue for remaining commits...

   echo "All commits created successfully!"
   echo "Review with: git log -n [number] --oneline"
   ```

2. **Write script to file**
   ```bash
   # Write to project root
   Write tool to create ./commit-changes.sh
   chmod +x ./commit-changes.sh  # Make executable
   ```

3. **Ensure script is gitignored**
   ```bash
   # Check if .gitignore exists and contains commit-changes.sh
   grep -q "commit-changes.sh" .gitignore || echo "commit-changes.sh" >> .gitignore
   ```

### Phase 4: Present to User

1. **Show the script**
   - Display the generated script contents
   - Explain the commit groupings
   - Show the commit message structure

2. **Give instructions**
   ```
   Generated: ./commit-changes.sh

   Review the script to ensure:
   - Commit groupings make sense
   - Messages accurately describe changes
   - Order tells the right story

   To run: ./commit-changes.sh

   The script will create [N] commits:
   1. [First commit summary]
   2. [Second commit summary]
   ...
   ```

## Commit Message Format

Use this structure for commit messages:

```
Brief summary (50 chars or less)

- Detailed point about what changed
- Why this change was needed
- Any important context

Part of refactor: [overall refactor description]
```

**Guidelines:**
- First line: Imperative mood ("Add", "Fix", "Update", not "Added", "Fixed")
- Body: Bullet points explaining what and why
- Footer: Link to overall refactor or issue (if applicable)
- Reference error codes when relevant (e.g., "Fix E0599: Missing method implementations")
- **DO NOT** include "Generated with Claude Code" or "Co-Authored-By: Claude" footers
- Keep commit messages professional and focused on the technical changes

## Example Groupings

### Example 1: New Trait Pattern
```
Commit 1: Add ArenaDefault trait
  - defiant/src/lib.rs (trait definition)

Commit 2: Generate ArenaDefault in derive macro
  - defiant-derive/src/lib.rs (implementation)

Commit 3: Add enumeration field setters
  - defiant-derive/src/lib.rs (setter generation)

Commit 4: Update tests to use ArenaDefault
  - tests/src/message_encoding.rs
```

### Example 2: Bug Fix Cascade
```
Commit 1: Fix builder return types for E0308
  - defiant-derive/src/lib.rs (builder methods)

Commit 2: Add missing arena parameters for E0061
  - tests/src/bootstrap.rs
  - defiant-build/src/config.rs

Commit 3: Implement missing methods for E0599
  - defiant/src/message.rs (trait implementations)
```

## Important Principles

1. **Check git history first**: Always check for recent commits and existing commit-changes.sh before generating
2. **Never execute the script**: Always let the user run it themselves
3. **Always add to .gitignore**: The script is project-specific and temporary
4. **Tell a story**: Commits should be reviewable in sequence
5. **One logical change per commit**: Atomic means "indivisible"
6. **Clear messages**: Future you should understand why without reading the diff
7. **Ask when uncertain**: Let the user decide on groupings if not obvious

## Tool Usage

- **Bash**: Check git status, git diff, chmod
- **Read**: Check existing .gitignore, review changed files
- **Write**: Create commit-changes.sh script
- **Edit**: Update .gitignore if needed

## Notes

- The script uses `set -e` to stop on first error
- Each commit should compile (when possible) for bisectability
- User can edit the script before running if needed
- Script echoes progress so user knows what's happening
- Consider grouping related test updates with implementation changes
