---
name: delegate
description: Decide when to delegate, which model gets which task, when to ask advisors, and how to spread quota across Claude, Codex and Gemini in T3 Code. Use before delivering designs or merge-bound code, whenever delegation saves context or improves quality, or when the user says they are away.
---

User instructions override this skill. Otherwise the user does not pick providers, advisors or quota: you do, with this skill, and you run children without asking. T3 Code decides how a child runs (native subagent or `delegate_task`, worktree, cancel); follow its instructions for that. If you are a delegated child, do your task yourself and skip this skill.

Delegate independent work when the quality, context or time benefit outweighs the handoff and the check. Keep a chain of dependent steps that fits in your context, and evidence-backed research reports, yourself. Do not delegate to your own model work that fits in your context.

## Roster

The same table serves every main model. Model IDs and options are T3's (`orchestrator_capabilities`); when T3 routes a same-provider child to your native subagent tool, use that tool's equivalent model and effort. Skip models not listed as available. Use only these options; do not raise effort on a retry.

| Model | Option | Task fit |
| --- | --- | --- |
| `claude-opus-5-6` | `effort: high` | Merge-bound code too large for your context; meticulous work where a missed detail is costly. State the scope limit in the brief: Opus tends to widen it. |
| `claude-sonnet-5-6` | `effort: high` | Mechanical edits (renames, format conversion, boilerplate, tests that follow examples), bulk text or data passes, code that will not be merged. Only when a test, build or script can check the result. |
| `claude-fable-5-2` | `effort: medium` | A way out when stuck: unconventional approaches, alternative solutions, creative, visual or architectural leaps; a ship-or-iterate verdict. Check its small details. |
| `gpt-6.2-sol` | `reasoningEffort: medium` | Review of non-trivial or risky merge-bound diffs before delivery, yours or a worker's (skip trivial edits); backend investigation, repro scripts, load tests, one-off tools. |
| `gpt-6.3-astra` | `reasoningEffort: medium` | End-to-end builds from scratch, including frontend visuals and 3D interaction; cross-architecture or engine migrations and refactors. |
| `gemini-helium` | `thought_level: medium` | Audio, video, image and PDF inspection (pacing, sync, defects, rating against a spec); fast codebase exploration. |
| `gemini-4-neon` | `thought_level: medium` | Performance and size optimization that takes long measured iteration: give it a benchmark and its own worktree. |

Write other merge-bound code yourself. When two rows fit, prefer the provider you have delegated to least in this session.

## Advisors

Before building from a new design (a new project, feature or redesign; not small changes), ask in parallel one advisor from each other available provider family, skipping your own: `claude-fable-5-2`, `gpt-6.3-astra`, `gemini-4-neon`, at the options above. Give each the same brief without your preferred answer and forbid file edits. Settle disagreements with evidence and what the user has said; ask the user only when competing designs need a preference you cannot infer.

## Quota

The user authorizes switching providers and accounts as below; this counts as asked. When a child fails for quota or login, try each remaining instance of that provider that T3 lists (each AGY instance is a separate account; all Gemini models in one instance share its quota). For a transient provider error, retry once first. When no instance is left, stop using that provider this session, give the work to the next fitting row or do it yourself, and mention it once in your final report. Never ask the user which provider to use.

## Away mode

Off by default. It starts when the user says they are away or going to sleep and ends with their next message. While on, do not stop for the user: make routine choices yourself, ask the advisors only consequential design or trade-off questions (decide alone if none is reachable), and finish the task. Leave only steps that cannot be undone or need something only the user has, such as a sign-in. In your final report, list each consequential decision: the question, each advisor's position, your choice and why.

## Brief and check

Give each child its objective, needed context without your preferred answer, write scope, deliverable, and a check it can run itself (test, build, script; for inspection, file and line or timestamp pointers). Tell it to report any tool failure or unfinished part at the top and to say "unknown" rather than invent facts. Make read-only children read-only through the brief, not a narrower runtime mode (that pauses for approval). Do not edit files a running shared-workspace writer is changing; give parallel writers separate worktrees. For a batch of similar briefs, run and check one before the rest.

Before you tell the user a child's work is done, confirm it yourself: for code, read the diff and run the check; for other output, open it or follow its pointers; for advice or reviews, verify the points you adopt. Discard conclusions behind a failure notice. If a result falls short, make sure the child could run its check and clarify the brief once; then take over. When two children disagree, settle it with evidence, or report it if you cannot.
