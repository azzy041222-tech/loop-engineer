# Loop Engineer

Loop Engineer is an agent skill for turning messy work into bounded, verifiable execution loops.

It is useful when a user does not just need an answer. They need the agent to do the next real step, verify it, explain what failed, and leave a clear next action.

## What It Helps With

- Deployments and service checks
- GitHub publishing
- Data or message sync problems
- Agent judgment and badcase handling
- Demo or dashboard usability checks
- Project writeups, resume bullets, and interview preparation
- Recurring fixes where "try again" is not enough

## Why This Exists

Agents often sound confident too early. They may write a plan, produce a script, or generate a demo, then describe the task as done before anything has actually run.

This skill pushes the agent to separate:

- what was planned
- what was executed
- what evidence passed
- what failed
- what the next single action is

That makes the work easier to trust, review, and continue.

## Install

Use this repository as a skill folder in any agent environment that supports `SKILL.md`-based skills.

For Codex-style skill loading, place the folder where your agent discovers local skills, or point the agent directly at this repository.

Example prompt:

```text
Use $loop-engineer to turn this task into a verifiable loop and execute the next concrete step.
```

## Files

- `SKILL.md`: core loop rules and reporting contract
- `references/loop-maps.md`: task-specific checklists for sync, deployment, GitHub publishing, badcases, and usability
- `agents/openai.yaml`: optional UI metadata for OpenAI agent surfaces

## Example

User:

```text
Publish this local skill to GitHub after checking it for private data.
```

Agent using this skill:

```text
Current stage: Verification
Executed: scanned the publish directory for private paths, tokens, dependency folders, and local logs
Evidence: validator passed; no token/cookie/private path patterns matched
Main failure point: none
Next single action: create the GitHub repository and push the initial commit
Needs user confirmation: no
```

## Design Principles

- Do the work when it is safe to do so.
- Correct false assumptions early.
- Solve one main failure point at a time.
- Verify with evidence outside the agent's own confidence.
- Stop before publishing, deleting, overwriting, or exposing private data when ownership or permission is unclear.

## License

MIT

