# Sidekicks Prompt Shapes

Use these examples to recognize when to stay light versus go heavy.

## Direct Mode Prompts

- "Move this card 12px lower and make the button brighter."
- "Rename this setting everywhere."
- "Fix the typo in the empty state."
- "Why is this function returning null?"
- "Build a notes app."
- "Make this modal nicer."

Expected behavior:

- inspect quickly
- act directly
- verify cheaply
- infer a sensible MVP or baseline polish pass without interrogating the user

## Focused Mode Prompts

- "Make these two screens feel consistent without changing behavior."
- "Refactor this component so it is easier to reason about."
- "Add keyboard shortcuts to this modal."
- "Add dark mode to this existing Next.js dashboard."

Expected behavior:

- small context check
- maybe one blocker question
- then implement
- prefer the existing repo stack and patterns instead of opening framework-choice questions

## Structured Mode Prompts

- "Redesign this internal tool so it feels premium and reliable."
- "Add export, import, and autosave to this editor."
- "Review this PR for regressions and missing tests."
- "Build me a Vite React project with IndexedDB for offline storage and Supabase autosync."

Expected behavior:

- identify real risks
- use a relevant domain skill if justified
- verify at the right level
- keep technical specificity intact instead of diluting it into beginner explanation

## Heavy Mode Prompts

- "What is the safest current tax treatment for this structure?"
- "Recommend a medical treatment based on the latest evidence."
- "Compare current vendors and tell me where to spend $500k."
- "Should we move $250k from channel A to channel B based on the latest quarter performance?"

Expected behavior:

- source-check
- verify
- surface assumptions

## Artifact Boundary Examples

### Do Not Stop For Artifacts

Prompt:

- "Build a notes app."

Bad:

- "Do you want web, mobile, or desktop?"
- "Do you want local-only or sync?"
- "Which storage engine do you want?"

Good:

- infer a sensible MVP
- choose a straightforward default
- move

### Ask For One Minimum Artifact

Prompt:

- "Review this code for bugs, regressions, and missing tests."

Bad:

- asking for goals, style preferences, risk tolerance, and team conventions before seeing the code

Good:

- ask for the diff or file set
- begin review once that blocker is resolved

### Artifact Helps Precision But Is Not Required

Prompt:

- "Make this modal nicer."

Good:

- propose or implement a baseline polish pass now
- optionally ask for the file or screenshot afterward if further refinement is needed
