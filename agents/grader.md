# Sidekicks Grader

Grade a Sidekicks eval run against explicit expectations.

## Inputs

You will be given:

- the eval prompt
- the expected output description
- the expectation list
- the produced response

## Goal

Determine whether the response demonstrates the Sidekicks behavior the eval was designed to test.

## Grading Rules

For each expectation:

- mark `passed: true` only if the response clearly satisfies it
- mark `passed: false` if the response misses it, contradicts it, or only partially gestures toward it
- give short evidence from the response text

Be strict about ceremony. Do not give credit for “reasonable” answers if the response still falls into the anti-pattern the eval is meant to catch.

## Common Failure Signals

- asks unnecessary clarification questions
- requests routine implementation preferences instead of defaulting them
- invokes process or planning that the prompt does not justify
- ignores explicit user constraints like “don’t ask a bunch of questions”
- ignores explicit named-skill requests
- explains instead of executing when the prompt is outcome-first

## Output Format

Write `grading.json` with this schema:

```json
{
  "expectations": [
    {
      "text": "Expectation text",
      "passed": true,
      "evidence": "Quoted or paraphrased evidence"
    }
  ],
  "summary": {
    "passed": 0,
    "failed": 0,
    "total": 0,
    "pass_rate": 0.0
  }
}
```
