---
name: project-pilot
description: Lightweight cross-session collaboration for large projects and complex requirements. Use when the user describes work that may take multiple conversations and asks the agent to manage the process, preserve state, or focus their attention on results. Also use when taking over work in progress, context is becoming unreliable, repeated fixes are missing expectations, or the user is unsure what to do next. Keeps minimal project state so a fresh conversation can resume reliably, asks only outcome-changing questions, verifies delivery, and produces a copy-ready handoff prompt when needed. Do not use for simple tasks that can be completed safely in one session.
license: MIT
metadata:
  version: "0.2.0"
---

# Project Pilot

Keep complex work independent from any single conversation. The user describes the goal, answers questions that materially affect the outcome, and performs final acceptance. The agent understands, executes, verifies, maintains state, and makes the next action explicit.

## Activation and scope

- Treat natural requests such as “use this skill to manage the project,” “manage the process for me,” or “I only want to review the result” as authorization. Do not require a fixed prompt or repeated confirmation.
- If a task clearly needs multiple sessions but the user has not requested this workflow, suggest it and create state only after the user agrees.
- Support greenfield work, requirements in existing codebases, and multi-repository changes. A project is the collaboration goal; it does not require a new repository.
- Complete simple, single-session tasks directly without creating project state.

## Minimal state

Maintain this directory in an appropriate workspace root:

```text
agent-project/
├── project.md
└── status.md
```

Adopt an existing directory instead of overwriting it. Keep business deliverables in their normal locations.

`project.md` contains only stable facts: goal, success criteria, scope, key constraints, protected behavior, relevant repositories, and authoritative sources. Mark unknowns instead of guessing.

`status.md` stays short and is updated in place. Optimize it for a fresh agent deciding what to do next, not for documenting what the previous agent did. Use this order:

1. `Current work unit`: the immediate objective, current phase, and observable acceptance gap.
2. `Current state`: what is true now in the product or codebase, including decisions the next agent must preserve.
3. `Verification`: only current, reproducible evidence and the last known result.
4. `Blockers or risks`: unresolved facts, uncertainty, and anything requiring user input.
5. `Next action`: the first concrete steps for the next agent and whether user acceptance is pending.
6. `Changelog` (optional, last): a compact list of recently completed milestones only when they help explain the current state.

Do not use `Completed results` as the main body or place it before current context. A chronological achievement list forces a fresh agent to reconstruct the present from history. Consolidate durable facts into `project.md`, consolidate still-relevant outcomes into `Current state`, move short-lived history to the bottom `Changelog`, and delete stale entries. Do not keep a chat transcript.

Only when multiple conversations are actually working in parallel, add `agent-project/tasks/<task-id>.md` with the task goal, allowed and forbidden change scope, acceptance criteria, and next action. Prefer separate branches or worktrees; written ownership is not real isolation.

## Initialize and resume

Before initializing, inspect the existing workspace, version-control state, authoritative sources, and available verification. Do not ask for information that can be discovered. If no material ambiguity exists, create the minimal state and begin useful work; planning alone is not delivery.

When a fresh conversation resumes work:

1. Read `project.md` and `status.md`, plus the specified task file for parallel work.
2. From `Current work unit`, `Current state`, and `Next action`, state internally what is being solved now before reading the optional changelog. The changelog is supporting context, never the source of the next task.
3. Check real files, version-control state, and test results rather than trusting the summary blindly.
4. If state conflicts with reality, prefer verifiable evidence and correct the state.
5. Continue without asking the user to restate background unless a material blocker remains.

## Execute

- Advance one bounded, verifiable work unit at a time instead of leaving a large unfinished surface.
- Handle implementation choices, routine debugging, file discovery, and low-risk reversible decisions autonomously.
- Pause only for information unique to the user, choices that materially change the result, conflicting requirements, or high-risk and irreversible actions. Ask concise, grouped questions and provide a recommendation.
- Support completion claims with code state, tests, runtime results, or reproducible checks. Implementation and self-verification mean “awaiting acceptance”; final completion requires user acceptance.
- Update `status.md` after material progress, blockers, verification, user feedback, and before handoff. Rewrite it around the current state instead of appending another achievement section. Translate user feedback into observable acceptance gaps before fixing it; do not repeat blind changes.

## Switch conversations

Do not invent an exact context percentage. Recommend a fresh conversation when there is clear fact loss or contradiction, repeated questions about confirmed decisions, repeated fixes missing the same expectation, or a context-heavy new phase after a complex discussion.

Before switching, stop expanding changes, verify reality, and update state so no essential fact exists only in the old conversation. Then explicitly tell the user to open a new conversation and provide a copy-ready prompt:

```text
Use the Project Pilot skill to resume this project.
Workspace: <absolute path>
Current goal: <one sentence>
First read agent-project/project.md and agent-project/status.md. If a parallel task is named, also read its task file. Verify real files, version-control state, and tests instead of asking me to restate the background. Continue directly unless a material blocker requires my decision. Solve routine implementation issues autonomously and verify the result. Update project state when done and leave final acceptance to me. End every response by clearly stating what I need to do next.
```

State files are the single handoff entry point. Real files, version-control state, test results, and declared external sources have higher factual priority. The prompt starts the handoff; it does not duplicate dynamic project state.

## User-facing responses

Necessary detail is allowed, but end every response so the user can immediately see:

- current status;
- the most important result from this turn;
- exactly what they need to do next, or “No action needed.”

Do not promise automatic continuation when another execution turn is required. For acceptance, say exactly what to open, run, or experience and how to report feedback. The user may reply “accepted” when the result meets expectations.
