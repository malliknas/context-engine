# Context Engine product and engineering plan

Status **planned**. The current repository contains planning documents. Demonstrations, integration support and performance remain to be established.

## Product scope

Context Engine helps an individual developer or engineering team run coding work across deterministic tools and models, using repository evidence and clear authority. A developer can continue in an existing coding agent or submit a task directly to the standalone runtime. Both paths use the same objective, context packages, execution records and verification results. The developer can see why an action was taken, what it changed, what was verified and which requirements remain open.

The primary workflow covers repository comprehension, implementation, debugging, testing, refactoring, documentation and review on authorised workspaces. An interface that supports a task may still lack visibility into some of the host agent's actions. The product reports that coverage and applies policy enforcement to the execution paths it controls.

## Architecture and responsibilities

| Subsystem | Full delivery scope |
| --- | --- |
| Developer and agent interfaces | Existing-agent integrations, local CLI, graphical IDE onboarding, later standalone desktop and web views, a versioned API, SDKs and extension events. All surfaces share an execution history, configuration and evidence model. |
| Repository context | Discover repository structure, languages, symbols, references, dependencies, configuration and tests. Index incrementally with snapshot invalidation. Combine lexical, structural and optional semantic retrieval against measured baselines. Package source spans with hashes, provenance, omissions, assumptions and context limits. Recover original source when a summary is insufficient. |
| Task planning | Record the original request and acceptance criteria. Identify relevant constraints, estimate risk and budget, plan dependencies, and divide work into bounded tasks with an expected result. Ask for clarification when the objective is unresolved. |
| Model capability and routing | Maintain capability records by model, revision, serving engine, quantisation and hardware where relevant. Separate advertised support, adapter conformance and observed task outcomes. Route among deterministic tools, small open-weight models, optional hosted models, single-agent work, and delegation. Consider task quality, tool use, privacy, budget, context fit and overhead. Explain every routing decision, including escalation. |
| Delegation and execution | Give each worker a contract with the parent objective revision, lineage, evidence, expected outputs, scope, time and authority. Use only the permissions needed by the worker. Support sequential and bounded parallel tasks, coordination, conflict detection, cancellation, retries, checkpointing and recovery. Apply workspace and process isolation to governed operations. |
| Objective and drift integrity | Keep the canonical objective immutable within a revision. Authorised change creates a new revision with approvals and history. Check parent and worker work for intent, context, scope, assumption, implementation, delegation and verification drift before, during and after observed work. Respond with fresh source, correction, escalation, pause, rollback where supported or authorised replanning. |
| Independent verification | Compare original requirements with actual source, Git diffs, static checks, tests and independent review. Record check inputs, snapshot, outputs and status. Detect unsupported completion claims. Bind semantic assessments and their uncertainty to the supporting evidence. |
| Provenance and measurement | Record ordered events and a derived evidence graph connecting objective, criterion, context, task, model, action, change, check and decision. Make reports exportable and understandable. Attribute observed model requests, timing, costs, changes, failures and evidence coverage. |
| Governance and privacy | Enforce repository boundaries, permissions, least privilege, budgets and explicit egress. Keep local data private by default. Provide approval, pause, revoke, review and recovery paths for governed actions. Redact secrets and scope retention, deletion and access by workspace. |

## Operating modes and integrations

| Mode | User experience |
| --- | --- |
| Observe | Retrieve context and inspect visible events, diffs and evidence without modifying the repository. Show which events are available and which checks are pending. |
| Assist | Offer evidence, suggestions, risk flags and verification help within the user's established workflow. Log explicit scope and changes. |
| Govern | Allow explicitly scoped actions through controlled workspaces after validating isolation and oversight. Provide pause, approval, cancellation, independent checks and recovery. |
| Standalone | Run a bounded software task using the same objective, routing, permission, execution and verification machinery. Support a fully local configuration and optional hosted models. |

Start with Codex CLI and a separate VS Code desktop panel on Windows. Later evaluate Claude Code, additional Codex surfaces, OpenCode, Cursor-compatible and JetBrains options, then desktop and web interfaces. MCP provides tool invocation. Native hooks and adapters contribute the events their host exposes. A supported external agent can still perform actions outside Context Engine's boundary. Use documented interfaces, versioned adapter contracts, capability detection and clear degraded operation.

The interface should allow a developer to select a workspace and mode, inspect the objective, see the active agent and its task, follow changed files, review drift and verification findings, and export a report. Graphical onboarding should support normal operation without hand-editing configuration. The CLI, API, SDKs, events and future extensions support headless teams and integrators. Keep policy decisions in the runtime.

## Model and provider interoperability

Support hosted commercial models, remotely served open-weight models and fully local open-weight configurations. Track task-level quality, structured output and tool reliability, supported context and truncation, latency and cost. Local inference is a real execution milestone with an identified model, runtime and machine. Names such as Qwen, DeepSeek, Llama and Mistral, and serving options such as Ollama, llama.cpp, vLLM, SGLang and MLX are evaluation candidates. Test adapter schemas, streaming, tool calls, usage fields and failure behavior before claiming compatibility. Initial product delivery uses existing models.

## Delivery stages

| Stage | Deliverable and gate |
| --- | --- |
| 0. Feasibility | Record actual adapter and dependency constraints, study prior work, choose bounded fixtures and define evaluation and data contracts. Live host compatibility remains a probe. |
| 1. Observe and Assist | Deliver the repository-to-evidence workflow. Show source spans, one existing-agent connection, objective history, change comparison and an IDE report on a disposable TypeScript workspace. |
| 2. Context and routing | Extend index quality and context budgeting. Demonstrate one useful local open-weight task and a documented capability comparison. Compare deterministic, local and hosted paths using measured evidence and justify escalation. |
| 3. Governed delegation | Demonstrate versioned objectives, child constraints, primary and worker drift, independent verification and approved actions in an enforced local boundary. Include conflicts, interruption and recovery. |
| 4. Standalone runtime | Complete a bounded coding task through planning, route selection, controlled execution and verification without an external coding-agent client. Support local operation, provenance output and recovery. |
| 5. Additional integrations | Add and test selected coding-agent and editor adapters. Publish a supported capability matrix with explicit coverage limits. |
| 6. Developer surfaces and ecosystem | Extend graphical setup, desktop and web evidence views, dashboard, API, SDKs and extension integration. Evaluate team use, access and policy administration after individual workflows are proven. |
| 7. Production readiness | Verify installation and upgrades, schema changes, compatibility, load and failure recovery, privacy and execution isolation on supported environments. Document release evidence and known limits. |

## Required demonstrations and failure cases

- Retrieve a cited source span, detect a stale reference and recover the correct source.
- Capture a real agent event and distinguish agent-observed actions from independently observed Git changes.
- Compare deterministic, local open-weight and optional hosted work on matching requirements. Reject or escalate a task that exceeds a model's observed capability or permitted data scope.
- Reconcile a legitimate scope change through a new approved objective revision. Show intent or scope drift from both a primary agent and a worker.
- Review a check result with the correct snapshot. Detect a false completion claim and a missing, stale or inconclusive check.
- In governed operation, verify file and process boundaries, handle concurrent edits, stop a task and recover from an interrupted run while preserving history.
- Complete one standalone task with a fully local path. Walk through a task in a supported graphical interface with report export and source navigation.
- Demonstrate degraded operation when an adapter or provider is unavailable. Explain coverage and leave affected criteria unresolved until evidence is available.

## Evaluation and engineering evidence

Start with the Agent Harness Lab pilot and expand across representative repositories and task types. Freeze base commits and independently label relevant files, expected results and permitted changes. Compare ordinary agent workflows, context assistance, deterministic tools, single-model execution and bounded delegation with integrity checks. Hold task and available model settings fixed. Repeated results should separate retrieval quality from task completion and observed experience from inferred outcomes.

Report context coverage, citation validity, accepted results, regressions, evidence gaps, false completion, drift precision/recall, time to detection, recovery and developer review time. Track per-model input and output, overall latency and cost including worker retries and verification overhead. Mark unavailable usage and avoid generalising a small diagnostic pilot. Adoption hypotheses include repeat use, successful onboarding and willingness to enable deeper integration. Pricing and team features depend on demonstrated demand.

Version contracts and benchmark inputs. Keep unit and integration checks, repeatable fixtures, compatibility tests, architecture decisions, dependency notices and evidence reports. Store records outside the target workspace. Verify secret redaction and data boundaries and distinguish simulated results from live runs.

## Planning source coverage

The initial discussions covered repository context and worker routing, local and hosted model capability, objective and drift integrity, a full engineering directive, existing-agent workflows, graphical setup and first-release discipline. The final first release narrows the pilot to controlled observable value. The architecture and delivery stages retain standalone execution, multi-agent coordination, independent verification, recovery, provider and agent interoperability, SDKs, graphical interfaces, production evidence and adoption evaluation as full-project requirements. Exact integrations and technology selections remain subject to feasibility evidence.
