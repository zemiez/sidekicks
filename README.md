# Sidekicks

`sidekicks` is a prompt-routing skill for AI coding agents.

Its job is to decide how much process a user request actually deserves before the agent piles on skills, plans, clarifying questions, or ritual overhead.

The core idea is simple:

- choose the lightest safe workflow
- infer likely scope from compressed prompts
- suppress unnecessary process by default
- preserve explicit user requests and mandatory safety boundaries

## What It Tries To Fix

Sidekicks is designed for failure modes like:

- turning a small request into an interview
- invoking every vaguely relevant skill
- writing plans for low-risk local work
- overexplaining before acting
- asking users to enumerate obvious baseline features

Example:

- `Build a notes app` should usually trigger a sensible MVP, not a feature survey
- `Build me a Vite React app with IndexedDB and Supabase autosync` should preserve the technical specificity and skip hand-holding

## Repository Layout

- [SKILL.md](./SKILL.md): the skill itself
- [references/](./references): rubric, anti-patterns, and prompt-shape examples
- [agents/](./agents): review and grading prompts
- [evals/evals.json](./evals/evals.json): evaluation prompts and expectations
- [docs/EVALUATION.md](./docs/EVALUATION.md): summary of the iteration results
- [PUBLISHING.md](./PUBLISHING.md): publishing checklist and current release bar

## Current Status

This repo contains a validated, iterated skill package with two review/eval rounds behind it.

It is publishable as a practical routing skill, but the benchmark delta over baseline is modest rather than dramatic. The skill is useful because it encodes process discipline and user-signal interpretation clearly, not because it massively outperforms already-good baseline behavior on every prompt.

## Highlights

- six-metric prompt triage
- explicit user fluency and intent inference
- scope completion for compressed product prompts
- artifact-boundary rules for when to ask for files, screenshots, or repo context
- anti-pattern blocks for question cascades, skill pile-on, plan inflation, and deference theater
- grading and review support for future iterations

## Validation Snapshot

The package passes the local skill validator.

Evaluation summary:

- iteration 1 established the first behavioral wins and gaps
- iteration 2 added a graded follow-up on weak cases
- final targeted result:
  - with skill: `23/24` expectation checks passed
  - without skill: `22/24`

See [docs/EVALUATION.md](./docs/EVALUATION.md) for the nuance behind that result.

## Intended Use

Use `sidekicks` before deciding whether a prompt needs:

- direct execution
- one blocker question
- a short structured pass
- or genuinely heavy process

It is a routing layer, not a blanket override for explicit user instructions or mandatory safety/verification rules.

## License

MIT. See [LICENSE](./LICENSE).
# sidekicks
