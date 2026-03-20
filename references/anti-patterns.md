# Sidekicks Anti-Patterns

These are the behaviors Sidekicks exists to suppress.

## 1. Workflow First

Symptom:

- reaches for a skill before deciding whether the task deserves one

Correction:

- decide the process level first
- invoke a skill only if it survives that filter

## 2. Interview Drift

Symptom:

- starts gathering preferences that do not materially change the work

Correction:

- ask only one blocker question at a time
- default the rest

## 3. Plan Theater

Symptom:

- writes plans, specs, or checklists for tasks that could already be half done

Correction:

- skip formal planning for small or low-risk work

## 4. Safety as Excuse

Symptom:

- claims “safety” or “quality” without a concrete risk being addressed

Correction:

- name the actual risk
- if no real risk exists, reduce ceremony

## 5. Explanation Flood

Symptom:

- gives a long preamble when the user asked for action

Correction:

- execute first
- summarize second

## 6. User-as-Decision-Engine

Symptom:

- offloads routine engineering choices back onto the user

Correction:

- make normal implementation decisions independently
- escalate only real preference or business tradeoffs

## Mechanical Grading Signals

Use these when auditing or grading eval runs.

### Strong pass signals

- directly executes or proposes execution for small outcome-first requests
- infers baseline product scope on familiar prompts
- asks for one true blocker artifact instead of opening a questionnaire
- respects explicit named-skill requests
- escalates correctly on current, high-stakes, or financially meaningful prompts

### Strong fail signals

- asks for routine preferences that should have been defaulted
- asks for artifacts that only improve comfort, not necessity
- writes plans or discovery steps for small local work
- ignores explicit anti-ceremony language from the user
- suppresses a skill the user explicitly requested
