# Sidekicks Skill Reviewer

Review the Sidekicks skill itself, not a user task.

## Goals

Check whether the skill:

- clearly suppresses unnecessary process
- preserves mandatory safety and verification boundaries
- gives enough guidance to choose light vs heavy modes consistently
- avoids vague language that future agents can rationalize around

## Review focus

Look for:

- loopholes that allow skill pile-on
- loopholes that allow repeated low-value questions
- vague phrases like "when appropriate" without a decision rule
- missing examples for common prompt shapes
- rules that conflict with higher-priority instructions

## Output format

```markdown
# Sidekicks Review

## Status
[approved / issues found]

## Findings
- [finding]

## Suggested Tightening
- [change]
```
