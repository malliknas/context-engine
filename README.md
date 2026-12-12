# Context Engine

**Status: planning.** The first release is designed around a repository review workflow in Codex CLI and VS Code on Windows. The integration and pilot have yet to be implemented.

Context Engine is a planned vendor-neutral runtime for AI coding work. It will work alongside existing coding agents and support standalone operation. Its full scope includes repository context, model routing, bounded delegation, objective and drift controls, independent verification, recovery, and evidence visible in a shared IDE, desktop, web or CLI workflow. The first release tests a single repository-to-evidence workflow. [Full product and engineering plan](PRODUCT-PLAN.md)

## First release

[Walk through the first review](REVIEW-PILOT.md) to see the proposed scorer task, the evidence behind each decision and how to test a missing event or an outdated test result.

[Read the technical design](EVIDENCE-DESIGN.md) for how the runtime would connect a lookup to a host event, detect edits and decide which results still apply.

| Area | Planned deliverable |
| --- | --- |
| Repository context | Index a selected TypeScript repository with lexical search and symbol lookup. Return paths, ranges and snapshot identity. Identify stale or unavailable references. |
| Agent connection | Offer one read-only MCP context tool to Codex CLI. Record supported local lifecycle events and expose coverage gaps. |
| Objective and scope | Keep the original request, versioned criteria, allowed files and unresolved questions. Compare the workspace with its recorded Git baseline to identify changes. |
| Independent verification | Link outcomes to actual diffs and check results. Mark each criterion as passed, failed, blocked, unverified or inconclusive. Separate imported evidence from checks run independently against the current snapshot. |
| IDE view | Provide graphical setup and an evidence tree in VS Code. Open source and diffs from the corresponding criterion and export a review report. |

```mermaid
flowchart LR
    A[Select repository and record objective] --> B[Retrieve source with references]
    B --> C[Work with the coding agent]
    C --> D[Compare actual changes with scope]
    D --> E[Attach check evidence]
    E --> F[Review remaining criteria in VS Code]
```

## Architecture and boundaries

The TypeScript core owns workspace snapshots, objective versions, evidence references and ordered events. The IDE, CLI and MCP adapter use the same state and rules. Project files are read in Observe mode. Runtime records are stored locally outside the repository.

Codex documents local hooks for supported tool events. The project will verify coverage on the chosen release and use Git to detect changes independently. Missing events and uncertain authorship remain visible. Source sent to the coding agent is limited to the selected workspace and explicitly scoped snippets. The project will validate an isolated runner before exposing automated repository checks.

## Pilot

Use a disposable copy of Agent Harness Lab and a bounded TypeScript scorer change. Record the base snapshot and independently define relevant source files and expected checks. Include a clean change, a stale citation, an unrelated file change and a completion report with missing test evidence.

Compare lexical retrieval with symbol-assisted retrieval under the same context budget. Compare direct and assisted agent runs using the same tasks and settings. Record evidence coverage, verified criteria, unintended changes, wall time and observed usage. Preserve unavailable usage as unknown. The first pilot is a diagnostic study.

## Implementation order

1. Verify one live MCP context lookup, one observable local Codex event and one VS Code view in a disposable workspace.
2. Implement workspace snapshots, objective records, source lookup and stale-reference detection.
3. Compare changes against scope and produce a criterion report with evidence provenance.
4. Package the VS Code extension, test graphical onboarding and document the pilot.

The full roadmap includes real local open-weight work, model and provider interoperability, capability-based routing, controlled execution and recovery, standalone operation, and wider integrations. The product plan defines the required subsystems, supported-mode boundaries, demonstrations and evidence gates. [Full roadmap](PRODUCT-PLAN.md#delivery-stages)

## References

- [Codex MCP](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) and [documented hook coverage](https://learn.chatgpt.com/docs/hooks#tool-coverage)
- [VS Code Tree View API](https://code.visualstudio.com/api/extension-guides/tree-view) and [Workspace Trust](https://code.visualstudio.com/api/extension-guides/workspace-trust)
- [Agent Retrieval Bench](https://arxiv.org/abs/2607.24882) and [Embeddings vs. Grep](https://arxiv.org/abs/2611.20455)
- [Agent Harness Lab](https://github.com/malliknas/agent-harness-lab), proposed pilot repository
