# Orchestrating parallel work

[Back to the resource list](../README.md) · [First session](getting-started.md) · [Remote access](remote-access.md)

A manager thread can divide a task, integrate results, and deliver the final result. Start with one thread until you can name independent pieces and a clear integration point.

## Choose the unit of work

| Choice | Use it when | Management cost |
| --- | --- | --- |
| Single thread | The change is small, sequential, or shares tricky state. | One context and checkout to follow. |
| Provider-native subagent | A bounded investigation or review fits the current provider's capabilities. | Follow it through the parent. Its T3 view is read-only. |
| T3 delegate | A parent needs a child with a particular provider, model, worktree, or linked machine. | Give it a complete brief. Its composer and approvals are available in the child. Permissions cannot exceed the parent's. |
| Separate top-level thread | Work deserves an independent, persistent conversation and lifecycle, such as a long-running feature or a separate review. | You must coordinate the handoff and reconcile results yourself. |
| Scheduled task or Workflow | A repeated trigger or a recoverable multi-stage process is worth maintaining. | Own the schedule, permissions, failures, and changes to the automation. |

T3 delegates and provider-native children have different interaction and approval behavior. Stopping the parent also stops its delegates. Wait for or cancel delegated work before archiving. [Subagents and delegation](https://t3.codes/docs/subagents) · [Working with threads](https://t3.codes/docs/thread-sidebar)

## Isolation and handoffs

A shared checkout is useful for non-overlapping edits and quick feedback, but all workers see the same files and branch. Assign exclusive file ownership, avoid concurrent branch operations, and tell reviewers whether they are inspecting a moving target. Threads in the same checkout share its branch. [Working with threads](https://t3.codes/docs/thread-sidebar)

A worktree gives a worker a separate working directory and branch at a chosen commit. Choose a base commit explicitly. A new worktree starts with the contents of that commit. Commit the needed base or provide an applicable patch, including untracked files, and verify it on the receiving side. For remote review, use a reachable commit or deliver the complete binary diff against the named base plus new files. A commit SHA alone is insufficient if the other machine cannot fetch it. Allocate separate databases, ports, caches, external services, or credentials where needed. Serialize operations that use the same resources. Review the resulting branch diff before integrating. [Source control](https://t3.codes/docs/source-control) · [Project settings](https://t3.codes/docs/project-settings)

For a linked machine, **delegate** a bounded task to a child that can report back. **Move a thread** to continue the same conversation on the other host. Let children finish or stop before moving. A move has transfer limits, leaves ignored files such as `.env` behind, and may require pushing large changes. Recreate any scheduled tasks targeting the thread on the destination. Check the move report and destination setup. If you also switch providers, the new session may receive a shortened history without attachments or raw tool state. Repeat critical constraints and supply artifacts explicitly. [Remote access and machine links](https://t3.codes/docs/remote-access) · [Portable handoffs](https://t3.codes/docs/portable-handoffs)

An outside agent can connect through T3's MCP interface to launch and follow threads. Use an active T3 thread to call `delegate_task`. Grant only the access needed. [Outside agents](https://t3.codes/docs/outside-agents)

## Manager, worker, reviewer

1. The **manager** establishes the goal, base commit, acceptance checks, file ownership, and shared resources. Delegate independent work and keep integration decisions with the manager.
2. The **worker** makes the scoped change, runs relevant checks, and reports the exact resulting commit or diff, tests, and blockers. The manager integrates and checks the combined result.
3. The **reviewer** inspects a fixed, reachable revision independently against its base. Ask for actionable findings with locations and reproduction or reasoning. Distinguish unverified concerns from confirmed defects. Recheck fixes against the new revision.

Choose a model based on the task, available provider access, context needs, latency, cost, and your own evaluations. Give independent reviewers a fresh brief and a fixed artifact. T3 supports explicit provider and model selection for delegates. Availability and permissions depend on the environment. [Subagents and delegation](https://t3.codes/docs/subagents) · [Usage and limits](https://t3.codes/docs/usage)

Replace every bracketed field before sending either brief. Provide the actual patch and new files when using a diff. Omit secrets.

### Worker brief

```text
Objective: [specific change and acceptance criteria].
Context: [relevant behavior, constraints, and why this change is needed].
Base and handoff: Use [repository and reachable base commit/branch]. Required additional changes: [none, or complete attached binary diff against that base plus untracked files]. Confirm you can access and apply them before starting.
File scope: Edit only [paths]. Coordinate before touching anything else. Use [shared checkout or isolated worktree] with [ports, databases, services, and allocation].
Verification: Run [commands or concrete checks]. Report failures and anything you could not run.
Output: Summarize changes, list files, give the resulting commit SHA or complete diff and base, and report checks and remaining risks. Do not commit, push, or open a PR unless explicitly authorized here: [authorization].
Stop/block: Stop and report if the base or handoff is missing, scope conflicts with another worker, a destructive action or secret is required, or acceptance criteria cannot be met without an unapproved decision.
```

### Independent reviewer brief

```text
Objective: Independently review [change and intended behavior] for correctness, regressions, and missing meaningful verification. Do not implement fixes.
Context: [requirements, relevant constraints, and known objections or prior findings].
Artifact: Compare [reachable head commit or PR] against [reachable base commit] in [repository]. If unpublished, use [complete attached binary diff against named base and all new files]. Verify the exact revision and that the full change is available before reviewing.
File scope: Inspect [paths or entire change] and relevant surrounding code in read-only mode. Use [isolated worktree or read-only checkout] and avoid changing shared services.
Verification: Inspect the full diff and run [safe, relevant checks], if available. Say what was not checked.
Output: Findings first, ordered by severity, with file/line, concrete impact and reproduction or reasoning. State the reviewed base and head, checks, and residual risks. Explicitly say if there are no findings.
Stop/block: Stop and report if the artifact is incomplete or unreachable, the base is ambiguous, tests require unsafe shared state, or a required permission is missing.
```

## Follow through on PRs and CI

After integrating, review the branch comparison, run appropriate checks, and identify the exact head under review. Create or update the PR when authorized. Link it to the responsible thread, including each relevant stack layer. Inspect CI and review feedback, fix failures, push updates, and recheck the current head before merging. Have the parent watch the PR for checks and reviews. State who will act when the results arrive. Host authentication is needed on the environment that performs source-control actions. [Source control](https://t3.codes/docs/source-control)

## Repeatable setup and automation

Use a repository-root [`t3.json`](https://t3.codes/docs/t3-json) for shared worktree defaults and project actions such as setup, test, and cleanup. Set `defaultThreadEnvMode: "worktree"` to default new threads to worktrees. An action with `runOnWorktreeCreate: true` and `async: false` can finish setup before the agent starts. Automatic setup is skipped for agent-initiated worktrees below Full access, so the brief should include a fallback setup check. Keep scripts safe to rerun and avoid destructive cleanup of shared resources. Project overrides and environment settings take precedence over `t3.json`. [Project settings](https://t3.codes/docs/project-settings)

Use a **scheduled task** to run a prompt on a timer or webhook. Choose a new thread per run or a continuing thread. Set the time zone for timed runs. Settle a target thread to keep it available for future runs. For webhook tasks, configure signature verification and filters where appropriate. [Scheduled tasks and webhooks](https://t3.codes/docs/project-settings#scheduled-tasks-and-webhooks)

Adopt **Workflows** when repeated work actually needs multiple checkpointed stages, dependencies, approvals, or recovery across restarts. Enable Settings → Labs → Workflows on the executing server, test a small pipeline, and define owners for failures and approvals. Keep old workflow versions while runs remain unfinished. When a workflow agent delegates and a later step needs its result, configure a return schema and appropriate quiet/timeout periods as documented. A single timed prompt usually needs only a scheduled task. [Workflows](https://t3.codes/docs/workflows)
