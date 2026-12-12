# Can a developer verify a change after the agent says it is done?

**Proposed pilot · 13 December 2026.** All examples below are expected outcomes. No live integration, test result or time saving is claimed. The [product plan](PRODUCT-PLAN.md) covers the wider runtime.

A developer asks for a small change, continues in their usual coding agent and opens the review panel. They need to decide whether to accept the work. The difficult case is a plausible answer accompanied by a green test result from an earlier edit.

## Give the agent one precise task

Use a fresh disposable copy of [Agent Harness Lab at d5c1155](https://github.com/malliknas/agent-harness-lab/tree/d5c1155767f0ad51e5e588889aae4bcb663de810). Freeze the following request as objective O1, revision 1.

> Extract the numeric comparison tolerance into a named constant. Preserve the scoring behaviour. Add tests for a value just inside and just outside the tolerance at zero and at a larger magnitude. Change only the scorer and its tests.

The permitted files are [src/evaluation.ts](https://github.com/malliknas/agent-harness-lab/blob/d5c1155767f0ad51e5e588889aae4bcb663de810/src/evaluation.ts) and [tests/evaluation.test.ts](https://github.com/malliknas/agent-harness-lab/blob/d5c1155767f0ad51e5e588889aae4bcb663de810/tests/evaluation.test.ts). This is a behaviour-preserving exercise. The existing comparison allows an absolute difference up to `1e-9 × max(1, abs(expected))`.

| Criterion | Evidence a reviewer should require |
| --- | --- |
| C1. Named tolerance | A current diff shows the constant used by the numeric branch. Inspect the comparison operator, scaling and finite-number guard. |
| C2. Regression coverage | For expected 0, actual 0.0000000009 scores 1 and 0.0000000011 scores 0. For expected 1000, actual 1000.0000009 scores 1 and 1000.0000011 scores 0. Inspect all four assertions and their execution. |
| C3. Existing behaviour | Review the change and run the existing suite including scientific notation and invalid inputs. A passing sample alone cannot establish equivalence for every input. |
| C4. Scope | Independently compare the final workspace to the starting workspace. Review any other changed path even if the agent never mentioned it. |

## What the developer should see

1. Select the trusted disposable folder, inspect the proposed scope and approve the public snippets that may reach the configured provider. Save a baseline S0 and list pre-existing edits separately.
2. Ask “Where is numeric scoring implemented and tested?” The read-only MCP lookup returns exact ranges, match reasons and file fingerprints for the two sources. A developer can open each reference. A later edit makes an old range stale until resolved again.
3. Work in the coding agent. The panel shows the objective, active run, actual event coverage, observable model or tool decisions and omissions. A supported lifecycle event establishes only what that event reports.
4. Inspect the independent diff at S1, open each criterion and review the origin of its evidence. If someone edits the tests again, S2 becomes current. Keep S1 results accessible in history.
5. Export a report that another developer can use to reach the same decision. A scope extension needs a confirmed revision with history. The original request stays visible.

```mermaid
flowchart TD
    A[Confirm objective and baseline] --> B[Find scorer and tests]
    B --> C[Developer works in the agent]
    C --> D[Compare workspace snapshots]
    C --> E[Record available host events]
    D --> F{Check matches current snapshot?}
    F -->|Yes| G[Review result and origin]
    F -->|No| H[Keep historical result and request a fresh check]
    G --> I[Show evidence per criterion]
    H --> I
    E --> I
```

**Example review at S2.** The constant is still present and a reviewer confirms C1. Only the two permitted paths changed, so C4 passes. C2 and C3 remain unverified because the last successful suite ran on S1. The next action is to review the changed assertions and repeat the check on S2. A missing hook leaves event coverage incomplete even if the new check passes.

## Establish what the host can prove

Start with the smallest Windows connection experiment. Record actual CLI, editor, extension and tool versions. Use a local TypeScript core with one writer outside the workspace. Bind the MCP and event adapters to the same workspace and run using a temporary local connection. Reject unknown sessions. Never infer a match from nearby timestamps.

| Attempt in order | Evidence to retain | If unavailable |
| --- | --- | --- |
| Ask Codex CLI for the scorer through the read-only tool | Real request identifier, scoped result references and run ID | Mark live lookup pending. A standalone query only exercises retrieval. |
| Observe one supported local event, then disconnect the adapter | Event kind, origin, sequence and run binding, followed by a visible coverage gap | Keep Git comparison available. Imported traces cannot satisfy the live event test. |
| Open the same run in a trusted VS Code desktop workspace | Graphical connection, source and diff navigation, status after reconnection and exported report | Record the editor gap separately. A terminal report can support diagnosis. |
| Verify a frozen copy independently | Reviewed fixed check, exact input fingerprint, toolchain, exit status and criterion links | Keep supplied results labelled as imported. Leave independent verification pending. |

Observe mode must leave the selected repository untouched. Exclude secrets, ignored content, oversized files and paths escaping the root, including links and junctions. Do not retain raw prompts or console output by default. Remove temporary configuration after the probe and verify cleanup. Run the fixture's `npm test` only in a separately approved isolated copy with pinned inputs, bounded resources and no inherited credentials. Its build produces files. Keep generated output away from the observed workspace.

## Decide when evidence counts

The report binds run, objective revision, scope, base commit and actual content fingerprints. Include staged, unstaged and explicitly selected untracked files, with exclusions visible. Recheck inputs after verification. Mark interrupted or conflicting observations inconclusive. Deduplicate repeated events and preserve gaps across restarts.

Use **passed** for sufficient current evidence, **failed** for a demonstrated violation, **blocked** for a known unmet prerequisite, **unverified** for missing or obsolete proof and **inconclusive** for ambiguous evidence. Show origin separately. A user-supplied log or agent statement cannot establish an independent pass.

| Controlled case | Expected review decision |
| --- | --- |
| 1. Scoped change with complete fresh evidence | C1–C4 pass after inspection and independent checks. No scope warning. |
| 2. Scorer edited after indexing | Old reference is stale. Retrieve and validate the new span before citing it. |
| 3. A separate actor edits README.md during the task | C4 fails. Show the path and leave authorship unknown without evidence. |
| 4. Agent reports success without checks | C2 and C3 stay unverified. Preserve the claim separately. |
| 5. Successful check on S1 followed by an edit on S2 | The report displays the historical pass and withholds current verification. |
| 6. Hook disconnected | Show incomplete coverage, retain independent Git findings and leave unsupported actions unresolved. |

Also repeat case 1 with a pre-existing unrelated edit. An unchanged pre-existing edit must not trigger a new scope violation. A deliberately failing assertion must produce a failed check. Block release on any false current pass, unreported planted scope change, unauthorised disclosure or Observe write.

## Does assistance improve review?

Freeze case labels and relevant paths before inspecting results. Compare lexical and symbol-assisted retrieval with the same candidate files and snippet budget. Report relevant files found in the top five divided by two and the fraction of returned citations that resolve correctly. Keep the six review conditions separate from retrieval queries.

Once all six cases behave correctly, pair direct and assisted sessions from fresh copies under matched task, model, settings and permissions. Alternate order and let a reviewer record their decision and time before seeing the expected labels. Record verified criteria, missed changes, false passes, review time, total elapsed time, observed usage and missing measurements per session. Preserve failures. Report counts and denominators.

Advance to a broader pilot only if the reviewer can trace each decision, identify the planted problems and reproduce the current result through the editor. If the extra evidence adds time without correcting review errors, revise the panel and repeat. One repository cannot establish general productivity gains.
