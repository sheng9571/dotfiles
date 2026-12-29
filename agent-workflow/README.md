# Engineering Loop: Beginner's Guide

Engineering Loop lets you start a Planner -> plan approval -> Coder -> Reviewer workflow with one request. You review the plan; after approval, implementation and review continue automatically within the task. Planner decomposes the confirmed scope into work items and staged checks, choosing concentrated or milestone review. Each review gate permits at most two reviews per authorized cycle; the final gate checks the whole task. The configuration is installed for your user account, so you do not need to copy agent files into each project.

## 1. Install once

Keep the entire dotfiles folder in a permanent location. Open a terminal in the `agent-workflow` directory that contains this README, then run the installer for your operating system.

**Windows:** Open **Command Prompt (CMD)**, not PowerShell:

```cmd
cd /d C:\path\to\dotfiles\agent-workflow
install\install.cmd
```

**Linux:** Open a terminal:

```sh
cd /path/to/dotfiles/agent-workflow
sh install/install.sh
```

The Windows installer uses `%USERPROFILE%`; the Linux installer uses `$HOME`. Both install global guidance, skills, and agent definitions for Codex and Claude Code. They do not modify a project or start a task. On first install, an existing nonempty configuration file causes the installer to stop instead of overwriting it. Back up and merge that configuration before retrying.

Edit the files in this dotfiles source, then rerun the same installer to refresh the managed copies. Do not edit installed copies directly: a reinstall replaces them.

## 2. Start a task in your project

Open Codex or Claude Code in the project you want to change. In Codex, invoke the skill with `$engineering-loop`:

```text
$engineering-loop Add a report export feature. Show me the complete plan first; after I approve it, implement it, run relevant checks, and have Reviewer review it.
```

In Claude Code, replace `$engineering-loop` with `/engineering-loop`. Ordinary prompts do not start the full workflow.

Planner examines the project and relevant official specifications. It asks you only about decisions that could materially change the design. When the plan is ready, you receive its version, scope, implementation steps, acceptance criteria, testing, security considerations, and required documentation.

## 3. Approve the plan

After reviewing the current plan, send this **as its own message**:

```text
PLAN_APPROVED
```

Do not place it inside a quote or a longer message. The Orchestrator verifies the plan version, prepares a task branch, then delegates implementation to Coder and independent review to Reviewer. Major findings go back to Coder within that gate's two-review limit. A milestone PASS allows dependent work to proceed; the task finishes only after its final whole-task gate passes. A material change to the plan requires a new version and another approval. If several tasks are awaiting approval, identify the task first so the approval cannot be assigned to the wrong plan.

At completion, you receive the changed files, validation results, actual branch name, a one-line Conventional Commit message, and a suggested push command. The workflow does not automatically commit or push and never runs `git add .`.

## 4. Other useful requests

Use the same prefix, `$engineering-loop` in Codex or `/engineering-loop` in Claude Code:

- **Plan only:** `$engineering-loop plan-only: Plan feature X. Do not implement it.`
- **Audit documentation:** `$engineering-loop docs-only: Find documentation gaps that would prevent a new maintainer from taking over. Do not edit files.`
- **Update documentation:** `$engineering-loop docs-only: Update documentation against the actual code and deployment configuration. Do not change product code.`
- **Resume:** `$engineering-loop resume: Continue task <task-id>.`
- **Pause:** `$engineering-loop stop: Pause the current task.`
- **Cancel:** Explicitly say `Cancel task <task-id>`. Cancellation does not undo project changes already made.
- **Use one role:** Ask to use only Planner or to have Reviewer examine a specific diff. Coder still requires a complete, approved plan before editing.

### Copy-and-paste examples for Codex and Claude Code

Open either tool **in the project directory** after installing. Replace the example task and `<task-id>` with your own. The prefix starts the workflow; the words after it select a mode. For Claude Code, use `/engineering-loop` wherever these examples show `$engineering-loop`.

| What you want | In Codex | In Claude Code |
| --- | --- | --- |
| Full loop | `$engineering-loop Build feature X. Show me the plan for approval, then implement and review it.` | `/engineering-loop Build feature X. Show me the plan for approval, then implement and review it.` |
| Plan without implementation | `$engineering-loop plan-only: Plan feature X. Do not edit the project.` | `/engineering-loop plan-only: Plan feature X. Do not edit the project.` |
| Review a specific change | `$engineering-loop review-only: Review the current branch diff against <approved-plan-path>. Report findings; do not edit.` | `/engineering-loop review-only: Review the current branch diff against <approved-plan-path>. Report findings; do not edit.` |
| Check documentation | `$engineering-loop docs-only: Audit the project documentation against the code and configuration. Report gaps; do not edit.` | `/engineering-loop docs-only: Audit the project documentation against the code and configuration. Report gaps; do not edit.` |
| Update documentation | `$engineering-loop docs-only: Update documentation needed to maintain and operate this project.` | `/engineering-loop docs-only: Update documentation needed to maintain and operate this project.` |
| Resume interrupted work | `$engineering-loop resume: Continue task <task-id>.` | `/engineering-loop resume: Continue task <task-id>.` |
| Continue after the two-review limit | `$engineering-loop resume: Continue task <task-id>; I explicitly authorize a new review cycle of at most two reviews at gate <gate-id> to fix the remaining findings.` | `/engineering-loop resume: Continue task <task-id>; I explicitly authorize a new review cycle of at most two reviews at gate <gate-id> to fix the remaining findings.` |
| Pause at a safe boundary | `$engineering-loop stop: Pause task <task-id>.` | `/engineering-loop stop: Pause task <task-id>.` |
| Cancel and remove task state | `$engineering-loop cancel: Cancel task <task-id>. Report remaining project changes.` | `/engineering-loop cancel: Cancel task <task-id>. Report remaining project changes.` |

For a **single role without the full loop**, ask the main assistant directly. The installed agent definition is an entry point; `roles/*.md` contains its shared instructions. You can ask for Planner or Reviewer without creating an implementation task. Coder needs a complete approved plan and its normal handoff before changing project files.

| Role | Example request to either tool | Expected result |
| --- | --- | --- |
| Planner | `Use the installed planner agent only. Plan feature X in this project, including acceptance criteria and relevant official specifications. Do not implement.` | A read-only plan for your review. |
| Coder | `Use the installed coder agent only for approved plan <path>, version <version>. Implement its scope and run the required checks; do not start an independent review.` | Changes and validation against that approved plan. Supply the approval and task context so the handoff can be verified. |
| Reviewer | `Use the installed reviewer agent only. Review the current branch diff against approved plan <path>. Report findings with evidence; do not edit.` | An independent verdict for the specified stable change. |

These are requests to **actually delegate** to the predefined installed roles, not commands named `$planner`, `$coder`, or `$reviewer`. The loop invokes Planner for planning/material revisions, Coder for implementation/fixes/project-documentation updates, and Reviewer for independent assessment. A role heading in an ordinary assistant response is not a role invocation. The checkpoint records actual role, work/gate scope, available invocation identifier, result, and provenance. For a small ordinary request, omit the engineering-loop prefix and describe the task normally; that does not start plan approval or the two-review cycle.

If a role cannot start or deliver its handoff, the workflow reports the role and task/work/gate, available error evidence, confirmed cause (or UNKNOWN), affected work, and the exact recovery action. Missing tools or usage limits must not silently trigger Orchestrator substitution. After the reported condition changes, request `resume` with the same task ID; it rechecks state and does not reset review budgets. Complete labelled snapshots and mechanically applied role-authored edits may support a real role with limited tools; the report must identify who authored, inspected, wrote, and executed each relevant check.

If you deliberately want substitution, explicitly bound it, for example: "For task <task-id>, allow the Orchestrator to perform Coder work W2 only because the Coder cannot start." Normal "continue", resume, and PLAN_APPROVED do not grant this permission. The permission covers only the named task/role/scope. Substituted Reviewer work must disclose reduced independence and cannot become an independent PASS or complete a gate requiring independent review; resume with an actual Reviewer when available.

### What each workflow status means

The Orchestrator writes the current `Phase` to `<project>/.agent-runs/<task-id>/checkpoint.md`. The statuses below are internal progress markers; you normally use the requests above rather than manually setting a status.

| Status | What happens | What you do |
| --- | --- | --- |
| `NEW` | Creates a task ID and temporary checkpoint; reports the task ID to you. | Save the task ID for later resume. |
| `DISCOVERY` | Planner examines the project, requirements, and applicable standards. | Answer only material design questions if asked. |
| `PLAN_READY` | You receive the complete versioned plan. Revisions stay here with a new version. | Review the current version; request changes or send `PLAN_APPROVED` as a standalone message. |
| `APPROVED` | Orchestrator verifies and records approval of that exact plan. | No extra prompt is needed. |
| `GIT_PREP` | Checks existing work, switches to the default branch when safe, attempts pull, and creates a task branch. | Resolve a reported Git conflict if one prevents safe preparation. |
| `IMPLEMENTING` | Coder implements ready work items, validates each useful stage, and updates documentation. | No action unless a new material decision is needed. |
| `REVIEW_READY` | Orchestrator establishes the selected gate's stable target and evidence for Reviewer. | No action. |
| `REVIEW_DECISION` | Records the gate verdict, gate cycle/counts, and task cumulative reviews. | Read a reported blocker if the workflow cannot continue. |
| `FIXING` | Coder addresses assigned major findings; the change returns for review. | No action unless the fix changes the approved plan materially. |
| `BLOCKED` | Preserves state when no safe approved work can advance. Individual blocked items/gates may coexist with independent runnable work. | Resolve the blocker. If a gate exhausted its two-review limit, explicitly authorize a new cycle at that gate; plain resume does not restart its review. |
| `PAUSED` | Stops at a safe boundary while preserving task state. | Use `resume: Continue task <task-id>` when ready. |
| `COMPLETE` | Records accepted work and terminal intent; safely removes the task directory and verifies absence before the final successful closure reply. | Review the result; if cleanup failed, use the reported cleanup recovery action. Commit or push yourself if wanted. |
| `CANCELLED` | Records cancellation and residual project changes; safely removes only task state and verifies absence before confirming closure. | No work resume after cleanup; if cleanup failed, a cleanup-only resume retries safe removal. Project changes are not reverted. |

Each planned gate allows **at most two completed Reviewer reviews per authorized cycle**. First PASS ends that gate's cycle immediately. A milestone PASS releases dependent work; only the final full-task gate can complete the task. The second review follows required fixes. Unresolved BLOCKER/MAJOR findings after it block that gate and dependent work; independent approved items can still proceed safely. Plain resume does not reset a budget. To continue an exhausted gate, explicitly request a new cycle for the same task ID and gate ID using the example above. A task-only request is sufficient only if exactly one exhausted gate is unambiguous. Gate lifetime and task cumulative counts are preserved; a new cycle applies only to the selected gate. Material plan changes still require a revised plan and new approval. Do not edit `Phase` by hand to skip a gate. The Orchestrator reports the task ID when it creates the checkpoint and in later task-state updates; PAUSED and BLOCKED reports also include a copyable recovery command. To find it yourself, look at the direct child folder name under `<project>/.agent-runs/`; the checkpoint repeats it on its `Task ID:` line. You can also ask the Orchestrator to list resumable task IDs and phases. A usage limit or closed session does not automatically restart work: reopen the project in either tool and request `resume` with that ID. If approval evidence cannot be verified across sessions or tools, the Orchestrator will ask for a fresh standalone `PLAN_APPROVED`.

## 5. Interruptions and project documentation

An active task stores its plan, checkpoint, and any needed review notes under `<project>/.agent-runs/<task-id>/`. This directory must never enter Git. Accepted or cancelled task state is removed and its absence verified before the final successful closure reply; failed cleanup remains explicitly pending rather than silently retained as completed history. If the tool stops or your usage limit is reached, return to the project and use `resume`. The workflow checks the actual files, approved plan version, work evidence/dependencies, each gate's review-cycle budget, and task cumulative count before continuing. It does not restart itself in the background when a usage limit resets.

If the work is accepted but cleanup fails, the reply must say both facts and provide the residual path, actual error, and recovery action. You can request: `Use engineering-loop resume for task <task-id> to retry pending cleanup only.` This revalidates terminal evidence and safe boundaries, then retries removal without rerunning work or resetting reviews. Partial deletion may require a minimal recovery checkpoint at the same safe path; missing evidence, unsafe links/paths, or inability to save recovery state requires manual inspection explicitly reported by the tool. Do not delete an ambiguous task merely because its directory looks old.

Startup cleanup only considers direct child tasks with matching valid IDs, trusted explicit COMPLETE/CANCELLED intent, and sufficient evidence. Active, paused, blocked, missing/malformed, contradictory, linked, or out-of-root state stays untouched. Terminal legacy state lacking evidence must be reconciled first. A phase labelled COMPLETE means acceptance intent, not proof that cleanup already succeeded.

Planner maps each relevant change/requirement to affected document sections, required updates, and verification methods, including justified no-change decisions. Coder updates documentation alongside implementation and reconciles that mapping against the actual diff and references. Reviewer independently reverse-traces actual behavior, configuration, contracts, examples, and references to find omissions, including sections absent from the Coder's list. File names depend on the project. The goal is for a person or agent who did not participate in development to understand, verify, diagnose, change, and operate the system using project documentation and verifiable contracts. Document external access and infrastructure requirements; do not claim that an unverified production deployment succeeded.

## 6. Where the files live

There are three different locations. **The dotfiles folder is the source you edit.** The installer copies its contents into your user home so Codex and Claude Code can discover them. A project gets only its own code, long-lived documentation, and temporary task checkpoints.

### A. Editable dotfiles source

```text
dotfiles/
└── agent-workflow/
    ├── README.md                         This beginner's guide
    ├── AGENTS.md                         General rules for ordinary and delegated work
    ├── roles/
    │   ├── planner.md                    What Planner investigates and must hand off
    │   ├── coder.md                      What Coder may implement and must verify
    │   └── reviewer.md                   How Reviewer independently checks the result
    ├── session-handover/
    │   └── SKILL.md                       Cross-session handover instructions
    ├── engineering-loop/
    │   ├── SKILL.md                       Entry point for the complete workflow
    │   ├── workflow.md                    States, handoffs, review limit, and documentation gate
    │   ├── checkpoint-format.md          Fields and safety rules for resumable task state
    │   └── work-plan.md                  Work items, dependencies, staged checks, and review schedule
    ├── adapters/
    │   ├── codex/
    │   │   ├── planner.toml               Codex entry point for Planner
    │   │   ├── coder.toml                 Codex entry point for Coder
    │   │   └── reviewer.toml              Codex entry point for Reviewer
    │   └── claude/
    │       ├── planner.md                 Claude Code entry point for Planner
    │       ├── coder.md                   Claude Code entry point for Coder
    │       └── reviewer.md                Claude Code entry point for Reviewer
    └── install/
        ├── install.cmd                    Windows CMD installer
        └── install.sh                     Linux shell installer
```

The three files in `roles/` are the **single maintained source** of role behavior. `session-handover/SKILL.md` is the single maintained source for cross-session handovers. Files in `adapters/` use each product's required format to register a role and point it at those shared rules. `engineering-loop/SKILL.md` tells the main agent when to run the workflow; `workflow.md` contains the longer procedure. Edit these source files, then rerun the installer.

### B. Installed global files

The same layout is installed under `%USERPROFILE%` on Windows or `$HOME` on Linux. The tree below uses `<home>` for either location.

```text
<home>/
├── .agent-workflow/
│   ├── .installed-by-engineering-loop    Marks files managed by this installer
│   ├── AGENTS.md                         Copy of the general rules
│   ├── roles/
│   │   ├── planner.md                    Installed shared role rules
│   │   ├── coder.md
│   │   └── reviewer.md
│   └── engineering-loop/
│       ├── SKILL.md
│       ├── workflow.md
│       ├── checkpoint-format.md
│       └── work-plan.md                  Work items, dependencies, staged checks, and review schedule
├── .agents/skills/session-handover/
│   └── SKILL.md                          Codex discovers the handover skill here
├── .agents/skills/engineering-loop/
│   ├── SKILL.md                          Codex discovers the skill here
│   ├── workflow.md
│   ├── checkpoint-format.md
│   └── work-plan.md                  Work items, dependencies, staged checks, and review schedule
├── .codex/
│   ├── AGENTS.md                         Codex loads these global rules
│   └── agents/
│       ├── planner.toml                  Codex registers its three roles here
│       ├── coder.toml
│       └── reviewer.toml
└── .claude/
    ├── CLAUDE.md                         Claude Code loads these global rules
    ├── skills/session-handover/
    │   └── SKILL.md                      Claude Code discovers the handover skill here
    ├── skills/engineering-loop/
    │   ├── SKILL.md                      Claude Code discovers the skill here
    │   ├── workflow.md
    │   ├── checkpoint-format.md
    │   └── work-plan.md                  Work items, dependencies, staged checks, and review schedule
    └── agents/
        ├── planner.md                    Claude Code registers its three roles here
        ├── coder.md
        └── reviewer.md
```

These are **installed copies**, not a second set to maintain. The shared role files under `<home>/.agent-workflow/roles/` are read by the product-specific agent entry points. A reinstall refreshes managed copies from the dotfiles source. The installer does not put its `README.md` in your home directory.

### C. Files inside a project

The global workflow works in any project. It creates or updates project files only when the task needs them. This is an **example**, not a required list of document names:

```text
<project>/
├── README.md                              Project overview and documentation links, if needed
├── AGENTS.md                              Optional Codex rules specific to this project
├── CLAUDE.md                              Optional Claude Code rules specific to this project
├── docs/                                  Long-lived, task-relevant documentation
│   ├── architecture.md                   Components, dependencies, and data flow, if relevant
│   ├── development.md                    Build, tests, and local debugging, if relevant
│   ├── operations.md                     Deployment, production diagnosis, and rollback, if relevant
│   ├── contracts/                        API, MCP, CLI, mobile, or other behavior contracts, if relevant
│   ├── data/                             Data models and migration rules, if relevant
│   └── specs/                            Only specifications with long-term value
├── .gitignore                             Includes .agent-runs/ after task branch creation
└── .agent-runs/                           Temporary task state; NEVER commit this directory
    └── <task-id>/
        ├── checkpoint.md                 Phase, work/gate progress, evidence links, review budgets, next action
        ├── handover.md                   Optional temporary cross-session guide
        ├── plan-draft.md                 Complete versioned plan, including approved content
        └── reviews/                      Detailed review notes only when needed
            └── round-1.md
```

The project may have a different structure. Planner chooses which documentation is needed for the actual system and change; Coder keeps it consistent with implementation; Reviewer checks it. Long-lived project documentation and an applicable `.gitignore` rule belong in the project Git repository. `.agent-runs/` does **not**: it holds active/blocked state or explicitly pending/failed terminal cleanup; the task directory is safely removed and absence verified before successful completion/cancellation closure. A plan stays there during the task; only decisions or contracts that remain useful are moved into long-lived project documentation.

Project-level `AGENTS.md` and `CLAUDE.md` are optional and can add more specific rules for that project. They are separate from the global role files installed in your home directory.

## 7. The maintainable handoff standard

**Goal:** Enable a person or agent with no prior involvement in development to take over maintaining, modifying, migrating, or redeploying the system using only the project's documentation and verifiable contracts. This workflow README explains how to request that result; it is **not** the project documentation itself. A generated document is useful only when it matches the code, schemas, infrastructure configuration, and observed behavior. More pages alone do not meet this goal.

For each task, Planner identifies which handoff information the changed scope needs and writes **observable documentation acceptance criteria** and a concise impact mapping into the plan: change/requirement -> document and section -> required update -> verification method. Coder reconciles the mapping against actual changes, including affected examples and references not anticipated in planning, and records updates/no-change reasons, checks, and gaps as linked evidence without rewriting approved plan bytes. Reviewer independently derives the affected documentation from the actual change before comparing the mapping. Required missing, incomplete, stale, or inaccurate information is a finding and prevents PASS even if no one originally listed that section.

The final report states which documents/sections and content changed, how they were validated, concrete reasons for relevant no-change decisions, and any unverified scope. For example, if a configuration name changes, examine its actual usage and references in setup instructions, examples, and deployment guidance; updating only one named file is insufficient when other instructions become wrong. The project determines the affected documents; no universal document checklist is imposed.

Use this table as a scope-dependent handoff checklist, not a demand to create every named file. Keep the durable result in the **project Git repository**, with links from its README where useful.

| A new maintainer needs to... | Project evidence to provide when applicable | How to check it |
| --- | --- | --- |
| Understand the system | Purpose, supported behavior, component and dependency map, data flow, entry points, trust boundaries, important design decisions, and known limits. | Trace a representative request or operation from entry to result in the actual code and configuration. |
| Understand external behavior | Versioned API, MCP, CLI, event, mobile, or other contracts; request and response examples; errors; compatibility rules; applicable official specifications. | Compare with routes, schemas, protocol handlers, contract tests, and relevant standard versions. |
| Understand data and state | Data model, storage ownership, retention, migrations, compatibility, backup and restore assumptions where relevant. | Compare with schemas, migration files, and tests; verify the documented migration path when feasible. |
| Run and change it locally | Prerequisites, dependency versions, configuration names and meanings, setup, build, tests, representative local debug commands, and where code changes belong. | Execute documented local steps or representative commands in a suitable isolated environment; record any unavailable prerequisite. |
| Diagnose and operate it | Log and error formats, useful metrics/traces, failure and recovery paths, production diagnosis, access prerequisites and owners, and safe rollback. | Match instructions to actual logging, monitoring, runbooks, deployment configuration, and available evidence. Do not store secret values. |
| Deploy or migrate it | Environment topology, CI/CD flow, artifacts, environment variables and secret *names*, external services, certificates and network dependencies where relevant, release/migration order, health checks, rollback, and post-deployment verification. | Reconcile with checked-in Docker, Compose, Kubernetes, pipeline, infrastructure, and application configuration; exercise non-production steps when feasible. Mark live-environment steps unverified unless actually performed. |

This applies to any stack or interface. For example, a mobile application may need screen/navigation behavior, offline and sync rules, signing and store-release steps instead of server API documentation. A data pipeline may need input schemas, scheduling, replay, and data recovery. Document what the **actual system** needs, not a fixed technology template.

The handoff is strongest when a new maintainer can follow the project README to locate the relevant contracts, reproduce a local run and key tests, explain a representative data flow, diagnose a sample failure, and identify the exact deployment and rollback path. Reviewer should attempt that independent check for the changed scope. If credentials, production infrastructure, signing keys, private registries, or another external prerequisite are unavailable, document their purpose, access owner, and verification status. A repository alone cannot prove an unperformed production deployment or guarantee a future rewrite or migration will be effortless; the workflow must state the remaining uncertainty rather than claim success.

You can request this separately with `docs-only` (see section 4). A read-only audit reports gaps; a documentation update verifies the relevant facts before editing and follows plan approval and review for a nontrivial change. The full implementation loop includes the same documentation work when the task changes behavior or operations.

## 8. Hand over work to a new session

Use `session-handover` when another person or agent needs to understand unfinished work. It also works outside the engineering loop. The handover captures the goal, verified state, decisions and reasons, important constraints and pitfalls, unresolved questions, and next actions without reproducing the chat transcript. It distinguishes verified facts from user statements and unknowns.

| Situation | Codex request | Claude Code request |
| --- | --- | --- |
| Standalone handover in this chat | `$session-handover Prepare a handover for a new session to continue this work.` | `/session-handover Prepare a handover for a new session to continue this work.` |
| Save a handover file | `$session-handover Prepare a handover and save it at <path>.` | `/session-handover Prepare a handover and save it at <path>.` |
| Handover an active engineering-loop task | `$engineering-loop Prepare a session handover for task <task-id>. Include the next gate and where to verify it.` | `/engineering-loop Prepare a session handover for task <task-id>. Include the next gate and where to verify it.` |
| Continue that task in a new session | `$engineering-loop resume: Continue task <task-id>. Read its handover if present, then verify the checkpoint and project state.` | `/engineering-loop resume: Continue task <task-id>. Read its handover if present, then verify the checkpoint and project state.` |

By default, handover appears **in the current session only**. A Markdown copy is optional. For an active loop task, a requested saved copy goes to `<project>/.agent-runs/<task-id>/handover.md`; it is temporary, ignored by Git, and removed during verified terminal cleanup; pending/failed cleanup is reported explicitly. For standalone work, specify where to save it if you need a file. Put information that must survive the task in the project's durable documentation and contracts instead.

The handover is a **reading guide**, while `checkpoint.md` is the workflow's state record. The checkpoint tracks the exact phase, plan/version/approval evidence, branch, work/dependency state, gate cycles/counts, task cumulative reviews, findings, actual role invocations and bounded substitution permissions, documentation reconciliation references, terminal intent/cleanup status, and next action. Planner-to-Coder and Coder-to-Reviewer handoffs still use the full approved plan and actual diff, not a handover summary. A new session may read a handover first, but `resume` must independently verify the checkpoint, approval, Git state, and files. A handover cannot approve a plan or skip a review. If the two conflict, stop the dependent work and resolve the discrepancy.

## 9. Work items, staged tests, and review gates

### Scalable, adaptive, and reliable results

Every task considers these three qualities together, at a depth appropriate to the change. Planner defines applicable scenarios, observable targets, tradeoffs, and validation; Coder implements and validates them incrementally; Reviewer independently checks the actual result and evidence. A quality with no impact on the task gets a concrete reason rather than silently disappearing from the plan.

- **Scalable:** meets the agreed behavior and performance as relevant workload/data grows within stated capacity and resource limits.
- **Adaptive:** supports identified requirement, configuration, integration, or environment changes with appropriate boundaries and compatibility. It does not imply automatic runtime adaptation unless you request that behavior.
- **Reliable:** preserves required correctness and availability through relevant failures and recovery, with explicit integrity and recovery expectations.

You can supply expected workload, change scenarios, or recovery needs in your request. If a material target is unknown, Planner resolves it or proposes a bounded investigation before dependent work. The final evidence states what was checked and under which conditions; small changes do not automatically need distributed infrastructure, plugin systems, load tests, or fault injection. Required unsupported claims prevent acceptance. The detailed shared contract lives in [work-plan.md](engineering-loop/work-plan.md); existing phases and the maximum-two-review rule remain unchanged.

### Context and evidence efficiency

The workflow aims to reduce rework before reducing repeated reading or output; savings depend on the task and are not guaranteed. Scoped briefs point to the complete approved plan and relevant work, dependencies and shared constraints, including scalable/adaptive/reliable criteria. They do not replace the plan or excuse missed cross-cutting effects.

A new gate or independent implementation/fix scope normally gets a fresh Coder. An immediate small correction in the same scope may reuse it. Planner can continue small revisions; each gate starts with a fresh independent Reviewer and may reuse that Reviewer for its second assessment. There is no fixed one-hour cache rule. Agent changes never reset review budgets.

Planner checks consequential assumptions early. Revisions may be transferred as exact patches, but Planner confirms the complete assembled candidate and you approve that full version. Only harmless clarifications can be recorded separately; changing expected outcomes or acceptance requires a new version and standalone PLAN_APPROVED.

Before review, the Orchestrator checks evidence readiness and pins the actual target, including relevant untracked files. Roles reuse valid results and use concise reports with evidence paths, expanding underlying evidence when needed. The second review focuses first on corrections but still checks the complete relevant gate change and regressions; GF retains whole-task and documentation checks. Reports identify executor/environment, tested conditions, failures/skips and limits. These optimizations do not weaken approval, independent review, documentation completeness, the two-review limit, Git safety or terminal cleanup.

### Focused checks, local Docker, and cleanup

Planner specifies the smallest sufficient checks for changed acceptance, relevant risks and mandatory project rules. Coder stops when those pass; additional tests need a concrete reason. Reviewer independently verifies the change without automatically repeating full suites. Test failures are diagnosed before changing product code or test expectations; the workflow does not pursue unrelated harness/test cleanup or remove meaningful regression tests. Quality requirements remain, with evidence proportionate to the claims.

Build/test toolchains prefer your local Docker environment and existing project containers. Reuse suitable local images, or use a pinned trusted image and prefer smaller compatible variants. The correct Go image name is `golang`; an Alpine variant is suitable only when its libc, native dependencies, architecture and tools fit the project. If Docker is unavailable or inappropriate, the role reports its fallback and limitations instead of silently installing host dependencies. This preference does not require Docker for simple document inspection. See the [official Go image](https://hub.docker.com/_/golang) for variant caveats.

New standalone/manual test helpers default to **Python standard library, without extra package installation**. Existing project tests keep their native framework. Another language or dependency needs a concrete reason; prefer existing declared dependencies or Docker isolation over global installs. An already-installed compatible Python can run a dependency-free helper directly, so Docker is not required merely to execute it.

Scripts document their minimum runtime, actual prerequisites, exact run command, tested versions/platforms and unverified scope. They avoid unnecessarily new syntax and aim for broad practical compatibility, without promising every Python 3 release or future version, building speculative compatibility layers, or expanding into a large version matrix. JavaScript helpers prefer runtime built-ins; simple manual helpers should not require new TypeScript build tooling. See the [portable-script contract](engineering-loop/work-plan.md) for role responsibilities and limits.

The task tracks temporary files, test scripts/fixtures, caches, build outputs and Docker resources by exact path or daemon/context and ID. It removes only task-owned disposable resources after their last necessary use and at closure, verifies removal, and preserves source tests, deliverables and pre-existing/shared resources. It never uses a global prune as a shortcut. See [Docker cleanup guidance](https://docs.docker.com/engine/manage-resources/pruning/) and [image removal semantics](https://docs.docker.com/reference/cli/docker/image/rm/).

The final report lists cleanup results and any leftovers: full file path or Docker image/tag/ID/context, why removal failed or was unsafe, and the next action. Accepted work and failed cleanup are separate states; unresolved task-owned resources retain a cleanup-only checkpoint. Pause/block retains necessary resume evidence. An untagged image is not necessarily fully deleted, and shared cache is reported rather than destructively pruned. No fixed speedup is promised: orchestration and required independent review have overhead, while scoped reading and stopping rules aim to avoid unnecessary work.

### Work decomposition and review

The same rules apply to any task domain. Planner decomposes the complete confirmed scope before approval, deeply enough that Coder does not have to guess important requirements or design choices. Each work item has a stable ID, purpose, observable result, dependencies, necessary decisions, acceptance mapping, and validation method with expected results. Small changes can have a single item; larger changes may group several items into milestones. Routine function names and internal variables do not need their own tasks.

Planner selects a review schedule and explains it in the plan:

| Schedule | Execution | When it is useful |
| --- | --- | --- |
| Concentrated | W1 and checks -> W2 and checks -> final full-task gate GF | Small or tightly coupled work where intermediate independent reviews add little value. |
| Milestone | Ready items and checks -> milestone gate G1 -> dependent items and checks -> final gate GF | Larger work or consequential decisions where a stable intermediate outcome reduces downstream risk. |

You approve the full plan once, including its work graph, verification strategy, and gates. The Orchestrator then coordinates routine items automatically. Each gate starts with its own two-review cycle; using two reviews at G1 does not spend GF's budget. The last milestone can also serve as the final gate if its scope explicitly covers the whole task, avoiding an extra duplicate review.

Coder tests at useful boundaries while implementing. Every meaningful check has an input/fixture, expected result, actual result, and command or evidence reference. Staged checks can include component, interface-contract, integration, and end-to-end verification with relevant failure cases. These Coder checks do not consume Reviewer rounds. A printed OK or a successful connection alone is not sufficient evidence of correct behavior.

Required failed or unavailable validation blocks affected dependents. Independent approved work can proceed when safe. Fixtures/mocks, test environments, and real integrations support different claims; the report identifies which was used. Preview or test consequential external effects before an already-authorized real action. Unrequested production deployment, publication, or external writes still need specific authorization. A bounded investigation may precede a conditional design; material decisions discovered through it return to Planner and approval before dependent implementation.

Checkpoint tracks item states (PENDING, IN_PROGRESS, VERIFIED, BLOCKED, INVALIDATED) separately from gate states (PENDING, READY, PASS, BLOCKED, INVALIDATED). Item VERIFIED means its checks passed, not that Reviewer approved it. A gate PASS applies to its stable scope. If later work changes that scope or its prerequisites, invalidate affected evidence and dependent claims, preserve review history, and revalidate them. Resume inspects that evidence before skipping completed work; it does not blindly start from zero or trust an outdated PASS.

For a blocked gate, the Orchestrator displays the task ID, gate ID, findings, recovery condition, and a copyable continuation request. A normal resume cannot expand that gate's budget. Older single-scope checkpoints map to one final gate with their existing counts; ambiguous multi-stage state requires clarification, never invented completion or reset history.

Completion requires all necessary items/gates and current acceptance criteria, including cross-stage integration and documentation, to be satisfied at the final whole-task gate. Several local PASS verdicts do not by themselves prove the user's original goal was met. Required independent review and documentation completeness remain gates; successful operational closure additionally requires safe task-directory removal and verified absence before the final reply.
