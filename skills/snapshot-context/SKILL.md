---
name: snapshot-context
description: Save and restore conversation context across Claude sessions using YAML snapshots. Triggers when context exceeds 100k tokens or when explicitly requested. Helps bypass conversation compacting by capturing key state.
---

# Snapshot Context Skill

This skill manages conversation context across Claude Code sessions by saving/restoring structured snapshots.

## When to Use

- Automatically suggest when context usage exceeds ~100k tokens
- When user asks to "save context", "snapshot", "export context", etc.
- When user asks to "restore context", "load snapshot", "resume from snapshot", etc.

## Context File

- Filename: `context-snapshot.yaml`
- Location: Can be in root directory (top-level or index) and/or subdirectories (per-project)
- Must be in `.gitignore` (check and warn if not)
- YAML format for human readability and easy editing
- Top-level index file references subproject snapshots via relative paths

## Save Context Flow

When saving context:

1. **Detect session type**:
   - Check if subdirectories already have `context-snapshot.yaml` files
   - If working in a root directory with multiple project subdirectories

2. **Check gitignore**: Verify `context-snapshot.yaml` is in `.gitignore`, warn if not

3. **Ask user**: "What context should I carry forward to the next session?"
   - Don't be verbose - keep it brief
   - Let them tell you what's important

4. **Structure the snapshot** with these sections:
   ```yaml
   snapshot_date: YYYY-MM-DD HH:MM:SS
   project_name: project-name  # Optional: for subproject snapshots
   current_task: |
     Brief description of what we're working on

   key_points:
     - Important decision or fact
     - Another key point

   relevant_files:
     - path/to/file.rs: Brief note about relevance

   active_todos:
     - Task description (status)

   next_steps:
     - What to do next

   active_skills:
     - skill-name

   notes: |
     Any additional context
   ```

5. **Multi-project sessions**: If working with multiple projects:
   - Check if subdirectories already have `context-snapshot.yaml` files
   - **If subproject snapshots exist**:
     - Create a top-level `context-snapshot.yaml` that references them
     - Use `subproject_snapshots` field with list of paths
     - Top-level file contains cross-project context only
     - Example:
       ```yaml
       snapshot_date: YYYY-MM-DD HH:MM:SS
       session_type: multi-project
       subproject_snapshots:
         - defiant/context-snapshot.yaml
         - tocin/context-snapshot.yaml
       key_points:
         - Cross-project decisions
       active_skills:
         - shared-skill-name
       notes: |
         High-level multi-project context
       ```
   - **If no subproject snapshots exist**:
     - Create single top-level `context-snapshot.yaml` with all context
     - User can later split into subproject files if needed

6. **Write the file(s)** using the Write tool

7. **Confirm**: Tell user "Context snapshot saved to `context-snapshot.yaml`. Restart Claude and ask me to restore from snapshot."

**Note**: This design allows users to:
- Work in a subproject directory and only see that context
- Work in parent directory and combine all contexts
- Maintain independent subproject sessions

## Restore Context Flow

When restoring context:

1. **Check current directory first**: Look for `context-snapshot.yaml` in current working directory
   - If found: This is the primary snapshot (could be standalone or index)
   - If not found: Search subdirectories with `**/context-snapshot.yaml`

2. **Determine snapshot type**:
   - **Top-level index**: Has `session_type: multi-project` and `subproject_snapshots` field
   - **Standalone snapshot**: Standard snapshot with all context in one file
   - **Subproject-only**: Working in subdirectory, only that project's context
   - **Multiple discovered**: No top-level but found multiple in subdirs

3. **Load based on type**:

   **Top-level index** (has `subproject_snapshots`):
   - Read the top-level context
   - Read all referenced subproject snapshots
   - Combine them into unified context:
     - Start with top-level cross-project context
     - Add each subproject's context with project labels
     - Merge all `active_skills` (deduplicate)
     - List all projects with their `current_task`
     - Combine all todos by project

   **Standalone snapshot**:
   - Read the single snapshot file
   - Use it as-is

   **Subproject-only** (working in subdirectory):
   - Read only that subproject's snapshot
   - User gets isolated context for that project

   **Multiple discovered** (no top-level):
   - Same as current multi-project behavior
   - Read all snapshots found
   - Combine into unified context
   - Suggest creating top-level index file

4. **Load skills first**: If `active_skills` are present, immediately invoke them using the Skill tool
   - Do this before presenting anything to the user
   - These were the skills active when context was saved

5. **Present summary**: Show user a brief summary of what's in the snapshot(s)

6. **Restore state**:
   - Recreate todo list if todos were present
   - Reference relevant files
   - Summarize the context so both you and user are aligned

7. **Ready to continue**: "Context restored. Ready to continue where we left off."

## Important Notes

- Keep snapshots concise - capture decisions and state, not full conversation history
- The user will manually restart Claude between save and restore
- Don't snapshot everything - ask the user what matters
- YAML is meant to be human-editable - users can modify it before restoring

## Tool Usage

- Use Read, Write for snapshot files
- Use Skill tool to invoke other skills during restore
- Use TodoWrite if restoring todos
- Check gitignore with Read on `.gitignore`
