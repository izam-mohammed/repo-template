## Summary

<2 to 4 sentences: what this changes for the user or the system, and why now.
Outcome first, not a file list.>

Closes #<n>   <!-- or: Plan: `plans/NN-<name>.md`; delete what does not apply -->

## Changes

<Bullets grouped by area (backend, frontend, schema, CI, docs). Each says what
changed and why, naming the key files or functions. Not a diff dump.>

- <area>: <what changed, and why>

## Behaviours verified

<One row per behaviour, from the plan's `## Verification`. Result is passed,
failed, blocked or cannot_verify, never claimed without a run.>

| Behaviour | How it was driven | Result | Evidence |
| --- | --- | --- | --- |
| <what the user can now do or see> | <script, or Claude in Chrome run> | passed | `docs/verified/<plan stem>/<name>.png` |

## Checks

<The project's check command and any other command run, each with its result.>

- `<check command>`: <passed, N tests>
- `<other command>`: <what it showed>

## Screenshots

<UI changes only: before and after, or the verification screenshots. Otherwise
write "none, no visible change".>

## Security and data

<Who can reach it, what is stored or sent, secrets by name only, the threat
tests that pin it. Otherwise "none: <why>".>

## Risk and rollback

<Migrations, config or env changes, deploy order, flags, what breaks if this
is reverted and how to revert. Otherwise "none: <why>".>

## Notes for the reviewer

<Where to start reading, decisions made and the alternatives declined, what
is deliberately out of scope or follows in another PR, open questions.>

## Links

- Plan: `plans/NN-<name>.md`
- Related PRs in merge order: <urls, or "none">
