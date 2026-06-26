# Loop Maps

Use these maps as reusable checklists. Adapt them to the repository, product, or workspace in front of you. Do not assume the example file names exist unless they are present in the current project.

## Data Or Message Sync Health Check

Use when records are missing, pages disagree, search is stale, derived files are out of date, or media paths are broken.

Check in order:

1. Source API or upstream data has the expected latest records.
2. Local raw data has the expected latest records.
3. Derived data files were regenerated.
4. Main index or list view reflects the new data.
5. Detail pages reflect the new data.
6. Search index reflects the new data.
7. Unresolved or low-confidence items have a review list.
8. Media or attachment paths exist.

Stop when latest timestamps or counts are correct, pages render, search works, media opens, and unresolved items have a list.

## Member Name Repair

Use when people, accounts, owners, customers, or senders appear as unknown, generic, or unmapped IDs.

Process:

1. Scan unresolved names.
2. Group by stable ID.
3. Look for high-confidence names in historical records, quoted context, profile cache, metadata, or avatar cache.
4. Replace only high-confidence results.
5. Put low-confidence cases into a manual confirmation list.
6. Never guess names.

## Media Repair

Use when images, videos, files, or attachments are broken.

Process:

1. List all media references from the page or data source.
2. Check whether local files exist.
3. Check whether remote files exist.
4. Check path mapping and filename mapping.
5. Retry the same direction only 2 to 3 times.
6. Repair what can be repaired, then list unrepaired files and reasons.

## Deployment

Use for cloud servers, Docker, SSH, service startup, image publishing, or frontend/API integration.

Phases:

1. Local build.
2. Package image.
3. Upload to server.
4. Import image on server.
5. Start service.
6. Verify locally with curl.
7. Verify inside server network.
8. Verify frontend/API integration.

For each phase, report whether it was actually executed, the success evidence, the current failure point, and the next single action.

## Agent Judgment And Badcases

Use when intent recognition, risk rules, routing, manual confirmation, or logs are wrong.

Process:

1. Record the original message.
2. Record the agent's original judgment.
3. Record the correct human judgment.
4. Identify the failing layer: data, rule, prompt, context, or UI expression.
5. Apply one fix.
6. Run regression tests on similar cases.
7. Persist the rule, case, script, or checklist.

## Product Page Usability

Use for workbenches, demos, dashboards, review pages, and execution-log pages.

Check whether users can immediately understand:

1. Current state.
2. Agent reasoning.
3. Next action.
4. Confirm, reject, or edit an action.
5. Logs and evidence.
6. How a badcase returns to rule optimization.

## GitHub Publishing

Use when preparing a local artifact for a public repository.

Process:

1. Confirm the source directory is the intended artifact, not a dependency folder.
2. Remove private paths, tokens, cookies, logs, personal data, generated dependency folders, and local-only outputs.
3. Add only the minimum public documentation needed for a new user to understand and try the project.
4. Verify the project with format checks, tests, validators, or at least a deterministic file inspection.
5. Initialize git only inside the publish directory.
6. Commit with a clear message.
7. Create the remote repository.
8. Push and verify the remote URL opens or `gh repo view` succeeds.

Stop before publishing if ownership, license, private data, or credentials are unclear.

## Project Expression And Interviews

Use for resumes, interviews, project reviews, and Loop Engineer positioning.

Check whether the explanation covers:

1. Real business problem.
2. Input data.
3. AI judgment.
4. Human fallback.
5. Logs and traceability.
6. Badcase feedback.
7. Tough follow-up questions.
