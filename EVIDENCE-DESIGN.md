# How a review stays accurate across edits

**Technical design · 13 December 2026 · Proposed.** The [review pilot](REVIEW-PILOT.md) defines the task. This document decides how to collect evidence for it. The [product plan](PRODUCT-PLAN.md) covers later execution and routing.

## The decision that shapes the design

Suppose a developer stages a change to the scorer, asks the agent to edit the tests, then changes one assertion while a check is running. A commit ID alone would identify all three states as the same. An event stream could also miss the last edit. The review needs an independent record of what was on disk, what was staged and what the check actually read.

Use one local TypeScript process per selected workspace. It owns the ordered event log and derives the review from it. The editor can disconnect without losing the run. Both the CLI and editor read the same projection. A read-only MCP adapter answers context questions. A separate adapter reports supported host events. Neither adapter can approve an objective revision, run a check or mark a criterion passed.

```mermaid
flowchart LR
    A[Codex CLI] -->|Lookup| B[Read-only MCP adapter]
    A -->|Supported event| C[Hook adapter]
    B --> D[Local run owner]
    C --> D
    E[Git and file observations] --> D
    F[Independent check receipt] --> D
    D --> G[Ordered local record]
    G --> H[Criterion decisions]
    H --> I[CLI and editor]
```

## Can the two adapters identify the same action?

Start one disposable session from a trusted folder. The run owner issues a temporary session binding scoped to that folder and run. Pass it to both adapters outside the model-visible arguments. Use a local connection restricted to the current user. Keep credentials out of the repository, report and event log. If the host cannot supply the binding, leave that adapter disconnected.

1. Expose one tool, `lookup_context`. Accept a query and a result limit of one to five. The core supplies the workspace. Return the run-local lookup ID, snapshot, repository-relative path, line range, file digest and match reason. Include text only within the approved excerpt budget.
2. Generate a unique lookup ID inside the core. Return it in the tool result. For the first live test, observe the corresponding `PostToolUse` event. Check the bound session, tool name and returned lookup ID against the recorded response. Record the host tool-use ID separately from the MCP request ID.
3. Discard raw hook inputs and outputs after extracting the allowlisted fields. If the host omits the lookup ID, record the event as unpaired. Two identical questions submitted together must never be paired by timing or by query text.
4. Replay a duplicate event, disconnect the hook, then reconnect. A duplicate cannot add a second action. A missing event leaves a visible coverage gap. A late event may complete a pair while preserving the earlier gap in the history.

[Codex MCP](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) documents local stdio servers. [Codex hooks](https://learn.chatgpt.com/docs/hooks) describes the tool-use identifier, MCP response and coverage limits. Carrying the lookup ID through the installed host is the first unresolved integration question. A pair demonstrates observation of a call. It gives no proof of who wrote a file.

## Capture the workspace without changing it

For the first small repository, rescan the permitted files at each decision boundary. Optimise only after measuring the cost. Start with one local Git worktree, ordinary files and saved content. Warn on unsaved buffers. Treat unresolved merges, unsupported nested repositories or unreadable required inputs as incomplete coverage.

| Observation | Retain | Decision |
| --- | --- | --- |
| Start | Base commit, resolved root, initial index entries, file fingerprints, selected untracked paths and exclusions | Label pre-existing edits before accepting the objective. |
| Lookup | Path, range, exact file digest and snapshot | Re-read before navigation. Show a stale citation if the source changed. |
| Review | Current index and disk manifests compared separately with the start | Report staged and unstaged changes even when one reverses the other. Include both sides of a rename. |
| Check | Frozen input manifest, check definition, environment identity, objective revision and result origin | Apply the receipt only to the exact verified inputs. |

Use [Git status](https://git-scm.com/docs/git-status) with optional locks disabled and machine-readable, NUL-delimited paths for the change inventory. Read index identities separately. Include repository-relative path, kind, mode and exact content digest in each sorted manifest. Record deletions explicitly. A path excluded from content inspection must never silently disappear from scope coverage. Report protected omissions without exporting sensitive names or content.

Compare state before and after capture. Retry once if the index or observed files move during collection. Persistent movement yields an inconclusive snapshot. A scan cannot prove the absence of transient edits between scans. The pilot reports observed differences. It cannot reconstruct every action.

Separate the **review snapshot** from the **test input digest**. The first includes staging state. The second identifies the files materialised for the check. Staging alone requires a new scope review. Preserve an earlier test as history and explicitly revalidate identical inputs before linking it to the new review. A source, test, lockfile or configuration change always requires fresh verification for affected checks.

## Work through the race

| Point | What happens | What the reviewer sees |
| --- | --- | --- |
| S0 | Record revision 1 and the starting workspace. | Four open criteria. Existing changes listed separately. |
| S1 | The scorer and test file change. Capture a frozen copy for verification. | Two paths in scope. C2 and C3 await results. |
| S2 | An assertion changes while the S1 suite runs. | The previously cited test range is stale. The S1 run remains visible. |
| Receipt arrives | The S1 suite succeeds. | Historical pass on S1. C2 and C3 remain unverified on S2. |
| New check | Review the four assertions and independently verify S2 with matching inputs. | Apply each result only to the criteria it supports. C1 still needs source review and C4 needs a current scope comparison. |

Store an ordered, append-only run record outside the target folder. Each entry carries a run ID, sequence, event ID, origin and applicable objective, snapshot and criterion references. Rebuild the current view from complete entries after interruption. If continuity cannot be established, flag the gap and require a new observation. A disconnected editor must reload current decisions before exporting. Deleting a run removes its local excerpts and derived views as well as the record.

## What is feasible today?

The following are source and environment checks on 13 December 2026. No live integration or suite was run.

| Inspected evidence | Implication for the first build |
| --- | --- |
| Clean [fixture at d5c1155](https://github.com/malliknas/agent-harness-lab/tree/d5c1155767f0ad51e5e588889aae4bcb663de810) with [numeric parser and scorer](https://github.com/malliknas/agent-harness-lab/blob/d5c1155767f0ad51e5e588889aae4bcb663de810/src/evaluation.ts#L10-L29) and [numeric tests](https://github.com/malliknas/agent-harness-lab/blob/d5c1155767f0ad51e5e588889aae4bcb663de810/tests/evaluation.test.ts#L12-L18) | Use these ranges as independent retrieval labels. Recompute ranges after an edit. |
| The [test script](https://github.com/malliknas/agent-harness-lab/blob/d5c1155767f0ad51e5e588889aae4bcb663de810/package.json#L10-L12) builds first and runs compiled tests. | Start an isolated copy with no inherited build outputs. Require a successful fresh build and evidence that the intended assertions ran. A supplied log remains imported evidence. |
| Windows host with Codex CLI 0.177.1, Node 24.19.0 and Git 2.55.0.windows.3 | Verify one real paired call before expanding retrieval. No application configuration has been changed. |
| VS Code unavailable on PATH and at checked standard locations | Confirm the actual editor separately. Use [Workspace Trust](https://code.visualstudio.com/api/extension-guides/workspace-trust) to disable active integration in untrusted folders. The graphical milestone stays open. |

## Build decisions after the first probe

First capture two distinct lookups and their events, then repeat with the hook disabled. Retain a redacted trace and proof that the observed folder and temporary settings were left unchanged after cleanup. If pairing fails, preserve independent lookup and Git evidence and investigate the adapter before making any coverage claim.

Next prove the S1/S2 race and the six [controlled cases](REVIEW-PILOT.md#decide-when-evidence-counts) with labelled receipts. Require identical decisions after restart. Then check editor navigation, trust restrictions, reconnection and report export. Independent execution remains disabled until a separately reviewed runner can isolate the copy, resources, credentials and outputs. Synthetic receipts can test decision logic only. The paired user study requires real evidence.
