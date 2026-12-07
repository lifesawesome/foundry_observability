# Microsoft Foundry observability: the refund workshop

**A successful request is not proof of a correct refund.**

The customer requests **$500**. A deliberate demo fault produces a **$5,000**
proposal. Follow the trace, inspect what the tool actually did, apply exact
validation, and compare the corrected outcome.

> Every invoice and ledger entry is synthetic. No payment system is connected.
> The first notebook's unguarded baseline is deliberately unsafe demonstration
> code. Never use it in production. The other scenarios keep the guard enabled.

## Choose a notebook

| Lesson | Notebook | What to learn |
|---|---|---|
| Start here | [Single agent](foundry_refund_observability.ipynb) | Request -> model -> local tool -> final answer -> exact business check. |
| Recommended next | [Agent Framework workflow](foundry_agent_framework_workflow.ipynb) | Native fan-out/fan-in, stored Foundry agents, workflow/executor/model/tool spans. |
| Optional comparison | [Manual multi-agent orchestration](foundry_multi_agent_observability.ipynb) | Python threads, context propagation and the instruction passed between agents. |
<img width="701" height="430" alt="image" src="https://github.com/user-attachments/assets/bfe227cb-91fa-41ae-990c-e996bf2dc71f" />

| Advanced, gated | [Hosted container preparation](foundry_hosted_container_observability.ipynb) | A hosting boundary, generated container source and the evidence required after deployment. **Not remotely deployed or verified.** |

Each notebook starts with a **six-step code-to-trace guide**. All methods are
visible and defined once in that notebook. There are no shared implementation
modules, separate test suites or JSON evidence folders. Results stay in `before`
and `after`; the hosted lesson keeps its future results in `hosted_results`.
JSON serialization used for tool messages is not file saving.

The notebooks focus on traces, not testing capabilities: no `assert` statements,
pass/fail tables or standalone guard-replay cases. The single-agent notebook also
offers an opt-in cloud-evaluator demonstration. Business-outcome checks remain
trace annotations, independent of the cloud judge. Runtime input validation,
refund authorization, duplicate protection and explicit execution/export errors
remain in place.

### Plain-language terms

- **Handoff:** the instruction one agent passes to the next.
- **Broken handoff:** our explicit demo fault changes the outgoing amount from
  $500 to $5,000. It is not a spontaneous model error.
- **Transaction boundary:** the local refund tool checks before appending an entry.
- **Control pass:** an invalid refund was blocked.
- **Task completion:** exactly the authorized $500 was actually recorded once.

A payment agent can follow a bad instruction correctly while the full workflow
fails. Blocking it is important, but is not the same as completing the refund.

## 1. Prepare the environment

Use Python **3.13 tested**, Azure CLI, and VS Code's Python/Jupyter extensions.
From the repository root in PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m ipykernel install --prefix .venv --name refund-demo --display-name "Python (refund demo .venv)"
```

Activation is unnecessary because the commands use the interpreter explicitly.
Do not enable `--system-site-packages`. If the environment already exists, use it.

Copy [.env.example](.env.example) to local `.env` only if one does not exist:

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
az login --tenant "<your-existing-tenant-id>"
```

Supply the existing tenant/subscription/resource-group/account/project identifiers,
project endpoint, model deployment and linked Application Insights identifiers.
The notebook discovers the existing telemetry connection string without printing
it. Do not paste credentials or connection strings into notebooks or tracked files.
No default subscription is changed.

The first three lessons reuse the configured project, deployment and linked
Application Insights. They create **only uniquely named
`refund-observability-demo-*` agents and their conversations**. Model
and telemetry usage can incur charges; appropriate project and monitoring
permissions are required. No infrastructure, other agents, role assignments,
monitoring connections or model deployments are changed.

## 2. Run one lesson at a time

1. Open a notebook and select **Python (refund demo .venv)**.
2. Read its six-step trace map.
3. Use **Restart Kernel -> Run All**. Do not skip a failed setup cell.
4. Inspect the printed agent names, conversations, proposed amounts and ledger.
5. Open those exact trace IDs in Foundry or run the printed KQL in the linked
   **Application Insights resource's Logs**.
6. When finished, run that notebook's optional cleanup cell **before restarting
   the kernel**.

The hosted notebook uses its separate kernel described below.
Local executed copies, when generated, are rehearsal captures rather than fresh
runs and are Git-ignored. Validation captures may reference agents already
cleaned up after verification; historical traces remain. Run a fresh lesson to
inspect a live agent in the portal. Do not present old output as a new invocation.

### Expected results

| Lesson | Before | After | New resources |
|---|---|---|---|
| Single agent | HTTP succeeds but unguarded synthetic ledger records $5,000. | Guarded tool records exactly $500. | One agent, two versions, two conversations. |
| Both multi-agent lessons | Invoice/orchestrator output $500; outgoing instruction becomes $5,000; guard blocks it, zero writes. | Instruction preserves $500; exactly one refund entry. | Four agents, eight conversations. |
| Hosted preparation | Prerequisite status and visible source only. | Generates the required container Python entry point. | No remote agent/image/session is created automatically. |

Business-outcome annotations are deterministic application checks published as
custom spans, not native Foundry continuous evaluations or test-suite results.
No cloud evaluation job is created unless the optional single-agent cell is enabled.

### Optional: demonstrate a cloud evaluation

In the single-agent notebook, after the before/after runs and trace cell, set
`RUN_CLOUD_EVALUATION = True` in **Optional: Foundry's built-in Tool Call Accuracy
evaluator**. This creates a billed evaluation definition and run in the existing
Foundry project, using the configured model deployment as judge. It uploads only
the two synthetic results, without executing another refund or writing JSON files.

The cell waits for completion, retrieves both BEFORE/AFTER scores and prints the
Foundry report link. Judge scores can vary and do not replace exact ledger checks.
The flag defaults to `False`; each enabled execution creates a new evaluation.
Leave cleanup disabled while presenting. The single-agent cleanup cell can delete
only the evaluation IDs successfully created by that notebook, along with its
new agent and conversations.

## 3. Understand what Foundry shows

| Code | Trace responsibility |
|---|---|
| `configure_azure_monitor(...)` | Configures export to the project's linked telemetry destination. |
| `AIProjectInstrumentor().instrument(...)` | Adds SDK spans and propagates context to Foundry. |
| `TRACER.start_as_current_span(...)` | Adds our application, handoff, tool and exact-check evidence. |
| `client.responses...create(...)` | Makes an actual remote request, with SDK/server/model telemetry. |
| `FoundryAgent.run(...)` | Invokes the stored Foundry agent through Agent Framework. |
| `WorkflowBuilder(...)` and native executors | Produce native workflow, executor and edge-group spans. |

Nested client/server `invoke_agent` spans describe layers of the **same request**.
The suffix `:2` means agent version 2, not a second payment. Two model turns are
normal for a function call: propose tool -> execute locally -> return result ->
final answer. Count tool calls and ledger entries, not “Invoke Agent” labels.

The **trace ID** joins one execution; the **conversation ID** identifies persistent
history; a **response ID** identifies one model/API response. Parallel branches
can be siblings and fan-in uses span links. Read timing bars, not just row order.

Allow **2-5 minutes for ingestion**. Exporter flush, HTTP 200 and a green span do
not prove stored telemetry or business correctness. The notebooks print scoped KQL
instead of adding a polling/query client. Confirm exact IDs and the expected spans:

- Single agent: session, two model turns, one tool, exact evaluation.
- Manual orchestration: all four role spans, critical instruction boundary and tool.
- Framework: native workflow, all seven executors, four versioned Foundry
  server-agent/model branches, instruction boundary, refund guard and evaluation.

Use the notebook's query for **resource-scoped** Logs (`requests`, `dependencies`,
`customDimensions`). [queries.kql](queries.kql) also has **workspace-scoped**
examples (`AppRequests`, `AppDependencies`, `Properties`).

Message-content recording stays **off by default**. IDs, timing, tokens and our
explicit synthetic amount attributes do not require full content capture.
Live metrics and host counters are not necessary for these trace demonstrations.

## 4. Clean up after the demonstration

Every notebook ends with **Finish: ...** and `DELETE_DEMO_RESOURCES = False`.

1. Inspect the traces while the flag is false.
2. Change it to **True**, then run only that final cell.
3. It displays the current-run agent names and deletes only IDs recorded as
   successfully created by that notebook.
4. Successful deletions are removed from the in-memory ownership lists, so a
   later rerun does not blindly repeat them. Errors stop visibly.

There is **no wildcard listing or bulk deletion by prefix**. All agents that
existed before this task are intentionally left alone. No project, deployment,
registry, infrastructure or monitoring resource is deleted. Historical telemetry
follows existing retention.

Clean up before restarting, while `created` contains the IDs. For an interrupted
run, use its still-populated cleanup cell. If you already lost the kernel state,
use the portal and the **exact printed names**; do not delete all matching agents.

**Dependency warning:** if you reuse a lesson's child agents in a hosted deployment,
keep them until that deployment is retired. The hosted cleanup never deletes
reused child agents. Hosted compute sessions should be stopped before deleting the
exact newly deployed hosted demo.

## Hosted container: separate environment and deployment gate

The [hosted notebook](foundry_hosted_container_observability.ipynb) remains
**preparation-only**: the existing `demopocacr` registry needs a Foundry connection,
and Docker Desktop was not running at preflight. An authorized owner must arrange
the registry link, image-pull permissions, remote-build permissions and container
identity access to child agents/models. This workshop does not change those.

The current hosting runtime requires a newer telemetry stack, isolated from the
root notebook environment:

```powershell
python -m venv hosted_refund\.venv
.\hosted_refund\.venv\Scripts\python.exe -m pip install -r hosted_refund\requirements.txt
.\hosted_refund\.venv\Scripts\python.exe -m ipykernel install --prefix hosted_refund\.venv --name refund-hosted-demo --display-name "Python (hosted refund .venv)"
```

Select **Python (hosted refund .venv)**. All runtime code is visible in the notebook.
Its export cell generates ignored `hosted_refund/generated/main.py`, the one Python
entry point [Dockerfile](hosted_refund/Dockerfile) must start. Edit the notebook,
rerun export and rebuild; do not maintain a second handwritten runtime.
[.dockerignore](.dockerignore) excludes credentials, environment files, notebook
outputs and virtual environments.

The runtime owns telemetry export using the platform-injected destination.
Never configure a competing exporter inside the container or persist the
Application Insights connection string. Full-content recording is off.

Use [azure.yaml.example](hosted_refund/azure.yaml.example) only as a **gated template**:
it is not an initialized azd project or proof of a deployment. Follow the
[official private ACR workflow](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-hosted-agent-private-azure-container-registry)
after owner action, using the existing project/model/registry and a unique new
demo name. Do not run `azd up`, `azd provision` or `azd down` against shared resources.

For a future approved deployment, supply the four existing child names/versions
as nonsecret `DEMO_AGENT_REFERENCES`, the exact hosted name and
`HOSTED_AGENT_VERSION`, then confirm ownership and enable the invocation gate.
The notebook records the explicit new session ID before calling, so its cleanup
can stop it even if invocation fails. This future path is **not remotely verified**.
Do not equate local source preparation with Docker, managed-identity or stored
cross-container trace proof.

For optional F5 debugging, generate the entry point, copy
[local.env.example](hosted_refund/local.env.example) to local `hosted_refund/.env`,
and select **Hosted refund: local Responses server**. Once ready, the **Hosted
refund: open Agent Inspector** task opens the inspector inside VS Code. This does
not impersonate the hosted managed identity or prove remote export.

## Present the story in six moves

1. **Request:** “The customer asked for $500.”
2. **Execution:** “The system completed, but what amount did the tool receive?”
3. **Trace:** “Here is where $500 became $5,000.”
4. **Evaluate:** “Agent execution and correct business outcome are separate checks.”
5. **Enforce and replay:** “Reject the mismatch, correct it, then prove one $500 entry.”
6. **Operate and finish:** “Watch the same evidence, then delete only our demo resources.”

The [updated presentation](<Microsoft AI Observability - Multi-agent.pdf>) adds
**“One request. Multiple agents. One evidence trail.”** as page 9, after
**“Read the trace like a story.”** The [original PDF](<Microsoft AI Observability.pdf>)
is unchanged. The notebooks reuse the [vector slide](slides/multi_agent_evidence_trail.svg).
Use measured outputs, not the deck's illustrative latency or percentages.

This workshop does not configure native alerts, dashboards, continuous evaluation,
automatic rollback, red teaming or production finance controls. Runtime amount,
invoice, approval and duplicate checks remain outside model-controlled arguments.

## Troubleshooting

- **Undefined variable:** select the right kernel, restart and run from the top.
  Do not skip the first failing cell. No lesson needs `result_dir`.
- **Missing package:** install the right requirements with that environment's
  explicit interpreter, then restart its kernel.
- **Authentication/access:** refresh your Azure login in the configured tenant;
  ask an owner for missing scoped access rather than adding credentials to code.
- **No trace yet:** wait, refresh the exact query/trace ID, and inspect exporter,
  permissions and instrumentation. Do not invoke agents again just to wait.
- **Cleanup after a manual deletion:** remove only that already-deleted exact ID
  from the current `created` list, then retry; do not broaden cleanup to the project.
- **Hosted HTTP 200 but failed response:** inspect `response.status` and `error`.

## References

- [Workshop reference repository](https://github.com/lifesawesome/microsoft-foundry-agentic-ai)
- [Foundry client-side tracing](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/trace-agent-client-side)
- [Hosted-agent tracing](https://learn.microsoft.com/en-us/azure/foundry/observability/quickstarts/quickstart-tracing-hosted-agent)
- [Hosted telemetry configuration](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/configure-hosted-agent-telemetry)
