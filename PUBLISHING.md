# Sidekicks Publishing Checklist

Use this before calling the skill publish-ready.

## Required

- `SKILL.md` is valid
- support references are present and coherent
- reviewer and grader prompts exist
- eval prompts cover:
  - compressed-intent prompts
  - explicit technical prompts
  - explicit user skill overrides
  - existing-repo defaulting
  - anti-ceremony prompts
  - high-stakes escalation prompts
- at least one real eval iteration has been run
- iteration audit has been written

## Still Recommended Before Publish

- run a second iteration after tightening weak areas
- grade each eval formally against explicit expectations
- aggregate pass/fail results rather than relying only on qualitative judgment
- confirm the skill creates meaningful behavioral separation from baseline on the prompts it is meant to improve

## Publish Bar

Do not publish just because the skill is well-written.

Publish when:

- the core behavior is stable
- the main loopholes have been pressure-tested
- the skill consistently improves target prompts without breaking mandatory safety or explicit overrides

## Current Read

If iteration 1 is the only evaluated run, treat the skill as:

- structurally strong
- behaviorally promising
- not yet fully publish-ready
