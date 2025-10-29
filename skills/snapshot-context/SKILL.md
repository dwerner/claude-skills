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

- Filename: `context-snapshot.yaml` (stored in current working directory)
- Must be in `.gitignore` (check and warn if not)
- YAML format for human readability and easy editing

## Save Context Flow

When saving context:

1. **Check gitignore**: Verify `context-snapshot.yaml` is in `.gitignore`, warn if not
2. **Ask user**: "What context should I carry forward to the next session?"
   - Don't be verbose - keep it brief
   - Let them tell you what's important
3. **Structure the snapshot** with these sections:
   ```yaml
   snapshot_date: YYYY-MM-DD HH:MM:SS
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
4. **Write the file** using the Write tool
5. **Confirm**: Tell user "Context snapshot saved to `context-snapshot.yaml`. Restart Claude and ask me to restore from snapshot."

## Restore Context Flow

When restoring context:

1. **Read snapshot**: Use Read tool to load `context-snapshot.yaml`
2. **Load skills first**: If `active_skills` are present, immediately invoke them using the Skill tool
   - Do this before presenting anything to the user
   - These were the skills active when context was saved
3. **Present summary**: Show user a brief summary of what's in the snapshot
4. **Restore state**:
   - Recreate todo list if todos were present
   - Reference relevant files
   - Summarize the context so both you and user are aligned
5. **Ready to continue**: "Context restored. Ready to continue where we left off."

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
