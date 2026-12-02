# Postmortems

One file per incident, real or simulated: `YYYY-MM-DD-short-title.md`. Blameless: the
question is what in the system allowed the failure, never who caused it.

```markdown
# Title

- Date:
- Scenario: C# (docs/scenarios.md), or "real"
- Duration:
- Impact: what users could not do, and how many transfers were affected

## Timeline
Time-stamped facts: when it started, when it was noticed, by what, each action taken.

## Root cause
What happened, down to the mechanism. Ask "why?" until the answer is about the system.

## What went well
## What went badly
## Where we got lucky

## Actions
Each action with what it prevents, and the problem or PR that delivers it.
```
