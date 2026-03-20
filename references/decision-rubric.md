# Sidekicks Decision Rubric

Use this file when the routing choice is unclear or when refining the skill.

## Metric Summary

Score each from `0` to `5`:

1. `user_dependency`
2. `urgency`
3. `implementation_difficulty`
4. `priority`
5. `financial_impact`
6. `ambiguity_and_risk`

## Interpretation

### Low totals

If the total is low and ambiguity is low, extra process is usually waste.

Typical shape:

- local edits
- direct factual answers from local context
- simple code explanations
- obvious follow-up requests

### Medium totals

Use moderate structure only when it changes the outcome.

Typical shape:

- medium-sized implementation
- request is clear but has a few tradeoffs
- user would benefit from one checkpoint, not a ritual

### High totals

Higher totals justify real structure because rework or harm becomes expensive.

Typical shape:

- high-risk edits
- high-stakes recommendations
- externally sourced or regulated domains
- tasks where verification and attribution matter

## Key Principle

Difficulty alone does not justify ceremony.

A task can be difficult but still need direct execution if:

- the user gave clear constraints
- the work is local
- the risk is manageable
- the extra workflow would mostly delay action

Ambiguity and risk are the stronger signals for questioning and planning.

## Scoring Bias

When uncertain:

- bias `ambiguity_and_risk` upward if guessing would create rework
- bias `user_dependency` upward if the user appears blocked
- bias `financial_impact` upward if the result affects meaningful time or money
- bias `implementation_difficulty` downward if the change is visually large but mechanically simple

## Routing Reminder

After scoring, choose the lightest safe mode.

Do not use the score as a pretext to justify process the user clearly does not want.
