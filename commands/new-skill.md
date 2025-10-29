---
description: Plan out and implement a new Claude Code skill
---

You are helping the user create a new Claude Code Skill. Follow this workflow:

## Step 1: Planning

Ask the user these questions to understand what they want:

1. **What should this Skill do?** (What capability or task should it handle?)
2. **When should it trigger?** (What keywords or scenarios should activate it?)
3. **Where should it be stored?**
   - Personal (`~/.claude/skills/`) - available across all projects
   - Project (`.claude/skills/`) - shared with team via git
4. **What should it be named?** (Use kebab-case, e.g., `my-skill`)
5. **Does it need supporting files?** (Scripts, templates, configs, etc.)

## Step 2: Create the Skill

Based on their answers:

1. Create the `SKILL.md` file in the appropriate location with:
   - YAML frontmatter with `name` and `description`
   - Clear, detailed instructions for Claude to follow
   - Specific triggers and use cases in the description
   - Any tool restrictions if needed (using `allowed-tools`)

2. If supporting files are needed, create them in the same directory

## Step 3: Verify and Test

1. Show the user the created Skill structure
2. Explain how to test it (by asking Claude to do something that matches the description)
3. Remind them they can edit the SKILL.md file to refine it

## Guidelines for Skill Creation

- **Focused**: One Skill = one capability
- **Clear descriptions**: Include what it does AND when to use it
- **Actionable instructions**: Write clear steps for Claude to follow
- **Examples**: Include examples in the instructions when helpful
- **Tool restrictions**: Use `allowed-tools` for security-sensitive workflows

## Example SKILL.md Structure

```yaml
---
name: Skill Name
description: Brief description including what it does and when Claude should use it
allowed-tools: [Read, Write, Edit, Bash]  # Optional: restrict tools
---

# Main Instructions

Clear, detailed instructions for what Claude should do when this Skill is invoked.

## Steps

1. First step...
2. Second step...

## Examples

Show examples if helpful.

## Notes

Any additional context or constraints.
```

Start by asking the user the planning questions above.
