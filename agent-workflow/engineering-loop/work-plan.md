# Work decomposition and staged validation

Use this contract for any task domain. Decompose the entire confirmed scope before approval, at the depth needed to implement without guessing material requirements or design decisions. A small task may have one item; do not split work merely to fill a template. Resolve consequential choices with repository evidence and applicable official contracts, not a fixed technology checklist.

## Approved plan

Give work items stable IDs such as W1 and map them to numbered requirements or acceptance criteria. For each item record purpose, observable deliverable, dependencies, necessary design decisions, validation method and expected result, and evidence needed for completion. Specify inputs/outputs or behavior contracts where they matter. Detail material contracts and choices where applicable: data structures and field types/constraints, supported formats and parsing/error behavior, decision rules and evaluation criteria, model/prompt/output contracts, interface versions/encoding, and operational behavior. These are conditional examples, not required technologies. Keep routine implementation details with Coder; identify exact files or clearly labeled candidates as usual.

Cover the confirmed scope, important data/behavior flow, normal/error/boundary paths, applicable safety and security controls, external prerequisites, and durable documentation. Check dependency order and ensure every required outcome has an implementation and verification path. Do not assume a technology, storage layer, interface, or external service merely because an example mentioned it.

Choose and explain the review schedule in the plan:
- Concentrated review: implement and validate items in dependency order, then review the complete task at the final gate.
- Milestone review: group independently verifiable outcomes into gates with stable IDs such as G1; identify the covered items, stable review target, acceptance evidence, and dependencies. A dependent item waits for its prerequisite gate to pass. Do not review every function or small step by default.

Both schedules require staged validation and a final gate such as GF covering the full original request, accumulated implementation, cross-stage integration, required tests, and documentation. The last milestone may serve as GF if that full scope is explicit; do not add a redundant final review. The approved plan authorizes the initial review cycle at each planned gate. Routine item execution needs no separate user approval.

## Scalable, adaptive, and reliable implementation

Consider scalability, adaptability, and reliability together for every task, proportionate to its scope. Record each as applicable with an observable criterion, or give a concrete no-impact/not-applicable reason; do not silently omit one. For applicable criteria, capture the operating conditions or change/failure scenario, expected outcome or limit, design response and tradeoffs, validation method, and evidence. Resolve material unknown targets before dependent implementation, or use the bounded-investigation rules below. Do not invent service levels, future workloads, or infrastructure requirements.

- **Scalable:** preserve required behavior and performance as the relevant workload or data volume grows within an agreed operating envelope. Identify material bottlenecks, capacity/resource limits, and expected behavior at saturation where relevant. Scaling need not mean distributed infrastructure or automatic scaling.
- **Adaptive:** accommodate identified changes in requirements, configuration, integrations, or deployment environment through appropriate boundaries and compatibility/evolution rules. Validate a representative change scenario when applicable. Runtime self-adaptation is required only when explicitly requested and specified with safe limits; do not invent plugin systems or speculative abstractions.
- **Reliable:** maintain the required correctness and availability under relevant normal, failure, and recovery conditions. Specify failure behavior, data integrity and recovery expectations, and resource/concurrency bounds where relevant. Retries, timeouts, idempotency, degradation, or restart/recovery checks are possible responses, not universal requirements.

Planner turns the relevant scenarios into work items and acceptance criteria, including tradeoffs between the three qualities and cost/complexity. Coder implements and validates them at useful boundaries; Reviewer independently checks the criteria, implementation, and evidence, including justified exclusions. Use proportionate evidence: analysis or focused checks may suffice for a small change; benchmarks, load tests, fault injection, or evolution/compatibility checks are needed only when the accepted claim requires them. Missing required evidence blocks the acceptance it supports. Report tested conditions, limits, and remaining uncertainty; do not claim unlimited scale, universal adaptability, or failure-free operation.

## Validation stages

Define observable expected results, not just an OK label. Choose validation appropriate to the deliverable; a documentation or other non-code task may use inspection or a reproducible manual check instead of inventing redundant automated tests. Use proportionate component, contract, integration, and end-to-end checks, including relevant failure/boundary/abuse cases and partial failure, retry, concurrency, or recovery behavior. Distinguish fixtures/mocks, test-environment checks, and real external-system checks; record which claims each can support. For consequential external effects, specify preview/test steps and the authorization needed for a real action. A plan approval does not authorize an otherwise unrequested production deployment, publication, or external write.

Validate at useful implementation boundaries rather than waiting until all coding is done. Record input or fixture, expected outcome, actual outcome, command/check, and evidence reference concisely. Keep secrets and full logs out of reports/checkpoints. Required unavailable checks block the acceptance they support; simulated success does not prove a live integration. A revised criterion needs explicit plan approval and still reports any unverified scope.

If feasibility is unresolved, plan a bounded investigation/prototype with a question, evidence to collect, success/failure criteria, and a decision gate before dependent implementation. Such an investigation may be approved while downstream design is explicitly conditional; its approval does not approve an unknown material design. If the result materially changes requirements, architecture, controls, scope, or acceptance, return to Planner for a revised plan and approval before dependent work.

## Planning evidence and revisions

Before stating counts, invariants, expected values, or reachable behavior, use proportionate repository/data checks when available and retain the source, version/time, method, and limits. A sample does not establish a whole-population invariant, and text search alone does not prove code executes. Label unchecked assumptions explicitly; resolve acceptance-critical uncertainty or use a bounded investigation before dependent implementation. Consolidate material user decisions early and resolve them before unconditional READY_FOR_APPROVAL.

Keep full versioned plans as the approval artifacts. Planner may return exact revision patches tied to a base version/hash instead of reprinting unchanged text. The Orchestrator may mechanically assemble the candidate, but Planner must confirm the complete result is self-contained, consistent, and preserves or explicitly revises dependencies, controls, acceptance, quality criteria, and documentation coverage. Present the complete candidate/version for the user's standalone PLAN_APPROVED; neither a patch nor an Orchestrator summary authorizes implementation.

A nonmaterial clarification may be recorded separately with affected IDs, evidence, author, time, and rationale only when it cannot change implementation or acceptance decisions (for example an unambiguous typo or added evidence reference). Preserve approved bytes. Changes to expected outcomes, tolerances, requirements, scope, architecture, security, compatibility, or acceptance need a new Planner version and PLAN_APPROVED even if no design code changes. Uncertain classification stops affected work for Planner clarification; do not relabel a weakened criterion as an erratum.

## Progress and changes

Track work as PENDING, IN_PROGRESS, VERIFIED, BLOCKED, or INVALIDATED. VERIFIED means the item's required checks and deliverable were verified; it does not mean an independent review passed. Track review gates separately as PENDING, READY, PASS, BLOCKED, or INVALIDATED. The Orchestrator owns persistent progress; roles return concise results and evidence keyed by work/gate IDs.

A failed prerequisite blocks dependent items. Unrelated work may proceed only when the approved dependency graph allows it and proceeding does not share the failed prerequisite or risk. Changing previously verified or reviewed work invalidates affected evidence, gate PASS, and dependent claims; preserve history and revalidate the affected scope. Do not reset review budgets merely because a target changed. Final completion requires all required items and gates, including GF, to satisfy current approved criteria with current evidence; local PASS results alone are insufficient.

## Documentation impact and completeness

The full ready plan includes a concise mapping: change/requirement or work ID -> document and section (or justified candidate) -> required update -> verification method. State concrete reasons for relevant no-change decisions; omit unrelated document categories. Observable acceptance covers the information an unfamiliar maintainer needs for the changed scope, including external prerequisites and any unverified operational steps.

Coder reconciles the mapping against actual changes and references, adds newly affected sections/examples/contracts, and returns each disposition with evidence or an explicit gap. Keep the full mapping with the plan and reconciliation evidence; the checkpoint links it and records unresolved scope rather than duplicating the table. Routine reconciliation under unchanged approved scope does not rewrite approved plan bytes; material requirement/design/acceptance changes need a new approved version.

Reviewer independently reverse-traces the actual change into behavior, configuration, contracts, examples, and their references before comparing the mapping. A missing entry does not excuse a documentation defect. Required incomplete, stale, missing, or incorrect content blocks acceptance. Final reporting names updates and checks, justified no-change decisions, and any unverified scope.
