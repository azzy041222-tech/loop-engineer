---
name: loop-engineer
description: Convert scattered tasks into verifiable agent loops and execute them with clear discovery, handoff, verification, persistence, and scheduling. Use when working on deployments, data sync, GitHub publishing, agent workflows, badcase handling, demo usability, project expression, recurring fixes, or any task where the user needs completed work plus evidence instead of a one-shot answer.
---

# Loop Engineer

## Core Rule

Treat a loop as one bounded work cycle:

1. Define what this round solves.
2. Execute the smallest useful next step.
3. Verify with external evidence.
4. Record state or follow-up when the task is long-lived.
5. Stop or continue based on explicit conditions.

Do not call a plan, script, prompt, or demo "complete" unless it has been executed and verified.

## User Promise

Optimize for the user's ability to trust the outcome:

- Say what the real problem is before giving advice.
- State what the user should do only when the agent cannot safely do it.
- If the agent can do the work, do the work before summarizing.
- Keep planned actions, executed actions, verification evidence, failures, and next steps separate.
- Use direct correction when the user's framing is likely to cause wasted work or false confidence.

## First Response

Start by classifying the task:

- No loop: simple explanation, translation, rewrite, or casual answer.
- Light loop: one clear question or bug that can be checked and fixed quickly.
- Standard loop: data sync, page updates, member-name repair, media repair, search inconsistency, demo usability, resume or project expression.
- Engineering loop: deployment, SSH, Docker, GitHub, services, curl checks, agent decision chains, risk rules, manual review queues, badcase feedback, repeated failures.

For standard or engineering loops, state:

- Loop applicability
- Difficulty level
- Reason
- Optimized execution frame
- Current true stage
- Next single action

Do not force loop structure onto simple questions. If a direct answer is enough, answer directly.

## Five Actions

Use these actions for standard and engineering loops:

1. Discovery: identify the real target and the current main failure point.
2. Handoff: choose the next tool, step, agent, or human confirmation path.
3. Verification: prove the result with tests, logs, curl, screenshots, DOM checks, file diffs, search results, or user confirmation.
4. Persistence: write durable state only when the project is long-lived or repeatedly failing.
5. Scheduling: decide when and why the next round should run.

Light loops may use only Discovery, Verification, and Next Step.

## Execution Rules

- Solve one main failure point at a time.
- Prefer direct execution when the environment and permissions allow it.
- Separate executed actions, planned actions, verification evidence, failures, and the next action.
- Do not guess names, data, deployment state, permissions, or external service results.
- Do not keep retrying the same path forever; try the same direction at most 2 to 3 times before changing strategy or asking for confirmation.
- Use state files only for long-lived loops, not for every small task.
- If a task touches user-visible pages or HTML outputs, improve layout, hierarchy, spacing, color, mobile behavior, and visual polish unless that conflicts with accuracy.

## Reporting Format

For non-trivial loops, report in this shape:

```text
Current stage: ...
Executed: ...
Evidence: ...
Main failure point: ...
Next single action: ...
Needs user confirmation: yes/no
```

Keep reports short. The purpose is to make progress traceable, not to create ceremony.

## State Files

For long-running loops, create only the files that are actually useful:

- `LOOP_STATE.md`: current stage, last verified state, and next action.
- `TRIAGE_INBOX.md`: items that require human confirmation.
- `BADCASE_LOG.md`: bad input, wrong judgment, cause, fix, and regression result.
- `DECISION_LOG.md`: important decisions, risks, and manual overrides.

## Verification Standard

Prefer evidence from:

- tests
- logs
- curl results
- screenshots
- DOM checks
- file changes
- search results
- eval cases
- user confirmation

If no independent checker exists, still verify through an external artifact or command result. Do not rely only on the agent's own confidence.

## Stop Conditions

Stop and ask for confirmation when:

- the next action may publish, delete, overwrite, spend money, or expose private data;
- the same approach has failed 2 to 3 times;
- required credentials or permissions are missing;
- the available evidence conflicts with the user's stated assumption;
- the agent cannot distinguish public data from private data.

## Common Loop Maps

For task-specific handling, read `references/loop-maps.md` when the request involves:

- message sync health checks
- member-name repair
- media repair
- deployment
- agent judgment or badcases
- product page usability
- project expression or interviews
