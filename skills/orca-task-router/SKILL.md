---
name: orca-task-router
description: Requires Orca. Route incoming work to the responsible project bot or worker, then choose an agent and effort from risk, scope, data sensitivity, and available quota. Use before an Orca handoff or worker start.
---

# Orca Task Router

## 1. Choose the owner

Run `orca bot list` and use the current bot and project descriptions. Send work to the bot responsible for that project. If no bot owns it, start a worker in the correct workspace from the coordinator. Split work that spans projects into separate scopes; the coordinator combines the results. When a bot's answer must return to the coordinator, send a question rather than a one-way handoff. Do not assign work to a bot whose responsibility is undefined.

## 2. Choose the worker

Classify risk before size. A small production budget change or customer message is still high risk. Read the table from top to bottom and take the first matching row. If uncertain, use the more cautious row. Honor an explicit user choice of agent or model, and check the active Orca configuration before using the examples below.

| Work | Examples | First choice | If unavailable |
| --- | --- | --- | --- |
| High risk or complex | Cross-module code, unknown failures, architecture, database changes, payroll, security, production spend, customer messages | Strongest approved reasoning agent, such as Claude Opus | Wait for capacity; do not silently downgrade |
| Sensitive data or live access | Personal or customer data, live accounts, authenticated browser, agent-specific skills | Approved privacy-capable agent, such as Claude Sonnet for medium work or Claude Haiku for small work | Another agent approved for the data; never send it to an unapproved provider |
| Scoped code | Known feature or fix, tests, refactor | Claude Sonnet at medium effort | Antigravity |
| Reading and review | Large codebase review, analysis, UI draft, second opinion | Antigravity | Claude Sonnet |
| Simple, high-volume work | Summaries, logs, prose, translation, README, formatting | Configured low-cost text agent | Antigravity at low effort |

Cap worker, automation, and bot handoff effort at `medium` unless the user explicitly changes that limit. Apply the same cap to fallback workers. Check current quotas and running workers before dispatch; use Orca's account and worktree commands where available. Keep quota headroom, avoid duplicate work, and serialize an agent if its configured capacity requires it. Switch accounts only within an authorization already granted by the user. Do not spend reset credits without approval.

Keep credentials, customer lists, and other private business data with an agent and environment authorized for that data. For large code work, split discovery, implementation, and review into bounded tasks. Use a different agent for the review when practical. For important changes involving live or sensitive data, a capable implementation agent can write the code while a stronger reasoning agent reviews only the diff. Recurring routine data entry may use the reading and review agent; customer messaging and production spend require an approved live-access agent.

For any work that changes how an interface looks or is laid out, require a design skill the user has chosen, such as `impeccable`, without waiting to be asked each time. Pick an agent that can read that skill. In the handoff, name the skill, ask the worker to keep the existing theme, and have the report list the guides it used. Show visible changes to a live site to the user before publishing.

For browser work, name the one approved browser tool in the handoff and rule out separately launched browsers when they cause problems on the user's machine. When a command-line agent takes a model name, check its output for a model-replacement warning; some tools fall back to another model without failing.

## 3. Handoff

Use the orchestration commands supported by the installed Orca version. Include the objective, scope, acceptance checks, relevant paths, known approvals, selected agent, model, effort, and quota constraints. State the approval boundary accurately. A bot's default agent does not override the worker choice in the handoff. Reuse a suitable active worker instead of starting a duplicate.

If a worker fails or its result cannot be verified, inspect whether it or its side effects are still active. Read current live state before retrying a partial production change. Retry once with a more capable eligible agent, following this progression where those agents are configured: low-cost text agent → Antigravity → Claude Sonnet → Claude Opus. Move from Claude Haiku to Sonnet. This progression never overrides the high-risk wait rule or data access restrictions.

If the strongest required agent has no capacity, report that constraint and wait for the user's decision. Send routine scoped code to an available eligible alternative. Tell the user which task went to which bot and agent, then relay questions, approval requests, and results from the bot.
