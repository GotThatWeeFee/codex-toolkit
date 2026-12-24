---
name: codex-working-playbook
description: Use when substantive work needs a structured task brief, checkpoints for a long-running goal, root-cause diagnosis before changes, or a portable handoff between chats. Load only the relevant template; avoid ceremony for simple requests.
---

## Recipient policy and authorization

Follow the recipient's current request, applicable project instructions, and existing authorization for the exact action and target. Apply the recipient’s verification policy to writing and running tests. Report static checks and unrun verification separately. Installation and skill selection do not authorize Git mutations, live runs, connector writes, publication, or deployment. Preserve user changes. Model recommendations never switch the active model; use current runtime capabilities and recipient model-selection policy without imposing a shared preference.

# Codex Working Playbook

The assistant derives and maintains a concise internal task brief from the user request and inspected context. Track only the outcome, acceptance conditions, invariants, scope, relevant identity, operating constraints, authorized actions, evidence, and consequential decisions that materially affect the work. Do not make the user fill out or restate a template. Surface a short brief only when it helps a decision or the user requests it; resolve consequential missing details using available evidence, then ask and follow up until each affected decision is concrete. Continue work that does not depend on those answers.

Report investigation findings, evidence, and handoffs in the chat by default. Do not add investigation reports, task summaries, or handoff notes to project documentation unless the user requests a repository artifact or the work changes durable project guidance that belongs there. Keep temporary evidence in ignored task artifacts when needed, and link to it in chat.

- For a new substantive task or plan, use [task-contract.md](references/task-contract.md).
- For debugging before a patch, use the diagnosis section in [diagnosis-and-handoff.md](references/diagnosis-and-handoff.md).
- When carrying work into another chat, use the portable handoff section in [diagnosis-and-handoff.md](references/diagnosis-and-handoff.md).

## Long-running goals

For a persistent goal or sustained autonomous task, derive the next concrete checkpoint and its completion evidence from the requested outcome. Track the remaining acceptance conditions, current blocker, and next authorized action in the internal task brief. Use existing task artifacts to resume from the last verified state.

Honor user-supplied time, token, cost, or iteration budgets and their stop conditions. Set a goal token budget only when explicitly requested. When the user raises usage concerns, identify repeated work and suggest a bounded next milestone using measured usage when available. Avoid invented savings estimates or a new approval checkpoint for already-authorized work.

Reuse verification evidence while the relevant files, inputs, and environment remain unchanged. Repeat checks when a change or unresolved failure invalidates that evidence. After a failed attempt, retain its result and choose the next action that can resolve the blocker. A continuation should advance the task or explain a concrete dependency, with enough saved state to resume without repeating completed work.

Completion requires evidence for the acceptance conditions. Follow explicit pause requests and applicable budget limits. If progress requires a user decision or external change, preserve the blocker, evidence, and next action, and follow the active goal tool's status rules.

For an explicitly requested ten-task workflow trial, use [ten-task-trial.md](references/ten-task-trial.md). Do not introduce a scorecard into unrelated tasks.

The applicable AGENTS.md owns shared model-selection, task-scope, verification, and authorization policy. Follow it rather than reconstructing that policy here. A template never grants permission for external writes, live tests, Git mutations, or deployment.
