---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code."
disable-model-invocation: true
---

You have been provided a spec and its implementation tickets. The issue tracker should have been provided to you; if not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented in one **Integration Workspace**, with every ticket resolved the way the issue tracker closes work. Tickets form a **task graph**: blocking relationships determine the **frontier** of ready tickets.

Follow [orchestration](../../../reference/orchestration.md), [model routing](../../../reference/model-routing.md), [workspace](../../../reference/workspace.md), and [verification](../../../reference/verification.md). Use built-in Subagents with fresh contexts; define their roles in task instructions and explicitly provide applicable reference paths, model, and reasoning level. Use context pointers to the spec, tickets, notes, and changes. Do not create or depend on Custom Agents.

## Steps

1. Read the spec and tickets, build the task graph, and record the initial workspace state and review baseline, including pre-existing user changes. Identify file ownership and shared resources for ready tickets.

2. If exploration is needed, delegate it to an exploration Subagent. Make its notes accessible to subsequent implementers.

3. Use the current workspace and branch as the Integration Workspace by default. If the issue tracker closes work through PRs or the user requests one, prepare the needed integration branch and open a draft PR once it has commits eligible for a PR, marked as closing the spec and tickets.

4. Dispatch a fresh implementer Subagent for each ready ticket. Give it its ticket, dependencies, owned files, shared resources, acceptance criteria, applicable references, model and reasoning level. Require it to invoke `tdd`, verify the ticket, and report changes, checks and blockers. Run independent tickets concurrently within the runtime limit; serialize overlapping file ownership or shared-resource operations. Use an isolated worktree only when [workspace](../../../reference/workspace.md) calls for isolation, and ensure it includes required prerequisite changes.

5. As each ticket finishes, the main Agent checks its changes and verifies integration. Shared-workspace changes require no branch merge; integrate isolated changes serially under the workspace rules. Release the slot and dispatch newly ready, non-conflicting tickets immediately. Unlock a dependent ticket only after its prerequisites pass verification. Continue until every required ticket is integrated and verified.

6. Freeze a stable integration candidate and invoke `code-review` once for its Standards and Spec axes. Supply the recorded baseline, original spec, acceptance criteria and applicable standards. Adapt its fixed-point comparison to cover the complete candidate diff, including staged, unstaged and relevant untracked changes, as well as committed changes; distinguish pre-existing user changes. Alternatively, the main Agent may manage an integration commit containing the complete candidate when appropriate. Both independent, read-only Reviewers must inspect the same stable candidate. In the delegation instructions for both, explicitly pass [model routing](../../../reference/model-routing.md) and [verification](../../../reference/verification.md), specify `gpt-6.1-sol` with `high` reasoning, and require that they do not recursively invoke `code-review`. Reuse the skill's two-axis review rather than launching a duplicate review process.

7. Have an implementer fix blocking review findings. Run affected tests against the updated candidate and obtain independent re-review of the fixes as required by [verification](../../../reference/verification.md). Run relevant integration tests and acceptance checks; record commands, results and any blocked or skipped checks. Complete acceptance only when its completion conditions are met.

8. If a draft PR exists, mark it ready for review after acceptance. Otherwise, resolve each ticket through the issue tracker. Report the integration workspace and branch, verification results, remaining non-blocking findings and any blockers. Integrate and clean up any worktrees created for this run only as permitted by [workspace](../../../reference/workspace.md).
