---
name: orca-task-router
description: Requires Orca. Route an incoming task to an appropriate project bot or worker, choosing an agent and effort level based on scope, risk, and data sensitivity. Use when coordinating Orca work.
---

# Orca Task Router

## Select the workspace

1. Run `orca bot list` and inspect the current bot and project descriptions. Use the bot responsible for the relevant project; do not rely on a stale routing table.
2. If no bot owns the project, start a worker from the coordinator in the correct workspace. If several projects are involved, split the task into independent scopes and keep the coordinator responsible for combining results.
3. Include the objective, permitted changes, relevant paths, acceptance checks, and known approvals in the handoff. If an earlier attempt stopped, tell the worker to inspect current state before retrying.

## Select the worker

- Classify live customer messaging, production spend, access control, security, and migrations as high risk even when the edit is small.
- Keep customer lists, credentials, and private business data with an agent and environment authorized for that data. Never send those contents to an untrusted external model.
- Honor the user's requested agent, model, and effort limits. Otherwise select a capable agent according to the active Orca configuration and available quota. Check running workers before starting a duplicate.
- For consequential code changes, arrange an independent review when the task permits it. Keep review scoped to the change and its observable behavior.

## Handoff and follow-up

Use Orca's current orchestration commands for the installed version. State the exact task scope and approval boundary. On failure, inspect whether the worker or its side effects are still active before any retry. Report the final outcome and remaining risks to the user.
