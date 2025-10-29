---
name: remember-style-choices
description: Captures code style instructions and best practices into style-choices.yaml. Triggers when user provides style feedback, corrections, or says "remember this style". Maintains a succinct knowledge base of general style rules.
allowed-tools: [Read, Write, Edit]
---

# Remember Style Choices

This skill captures code style instructions and best practices into a YAML knowledge base for future reference.

## When to Use

Trigger this skill when:
- User explicitly says "remember this style" or "capture this pattern"
- User provides style feedback or corrections (e.g., "don't use Result type aliases")
- User mentions a coding convention they want followed consistently

## Steps

1. **Read existing style choices**
   - Read `~/.claude/skills/remember-style-choices/style-choices.yaml`
   - Understand what style rules are already captured
   - Check if the new rule is similar to or conflicts with existing ones

2. **Analyze the style instruction**
   - Identify the category (e.g., error-handling, naming, architecture, formatting)
   - Extract the core rule in a succinct, general way
   - Note any specific rationale if provided
   - Keep it general enough to work across projects

3. **Update the YAML file**
   - If it's a new rule: append it to the appropriate category
   - If it updates an existing rule: modify the existing entry
   - If it conflicts with an existing rule: ask the user which to keep
   - Maintain clean, readable YAML structure

4. **Confirm with user**
   - Tell the user what was captured
   - Show the rule as you've written it
   - Confirm it captures their intent

## YAML Structure

The `style-choices.yaml` file should follow this structure:

```yaml
categories:
  error-handling:
    - rule: "Never create Result type aliases over std::result::Result"
      rationale: "Causes type confusion and incompatible trait implementations"
      example: "Use bare Result<T, ErrorType> instead"

  naming:
    - rule: "Use kebab-case for file and directory names"
      example: "my-component.ts not MyComponent.ts"

  architecture:
    - rule: "Keep bridges stateless"
      rationale: "Caching and buffering belongs in higher-level services"
```

## Guidelines

- **Be succinct**: Capture the essence, not verbose explanations
- **Be general**: Rules should apply broadly, not be project-specific
- **Be clear**: Someone reading the rule should understand what to do
- **Include rationale**: When provided, capture why the rule exists
- **Examples help**: Brief examples clarify the rule

## Notes

- The YAML file will grow over time as you provide style feedback
- Rules are meant to be general principles, not exhaustive documentation
- If a rule seems project-specific, ask the user if it should still be captured
