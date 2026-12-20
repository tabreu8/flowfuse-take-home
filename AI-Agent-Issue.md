# Run an AI Agent inside a Node-RED flow with approved tools and traceable actions

An industrial integrator needs to reconcile delivery notes against purchase orders. Some notes only have a supplier reference. Others could match several orders. Today the integrator has to wire each lookup, decide when to ask for help and make sure no discrepancy is recorded without the supervisor’s approval.

**Outcome** — Let a flow trigger an agent that chooses among existing, permitted tools. The runtime enforces approval before a protected action. The customer keeps their own review process, and the engineer can see what ran and why a run stopped.

[Download the interactive mockup](https://github.com/tabreu8/flowfuse-take-home/raw/refs/heads/product-review/AI-Agent-Node.html) and open it offline. Start with **Goods receipt** (P0). Switch to the supplier reference and compare the calls. The other examples also illustrate optional capabilities.

<details>
<summary><strong>Why</strong></summary>

[Expert and external agents](https://flowfuse.com/docs/user/mcp/) can build applications. [Insights](https://flowfuse.com/docs/user/expert/chat/) can query live systems through MCP. [LLM nodes](https://flowfuse.com/docs/flowfuse-nodes/ai/llm-nodes/) already call models inside flows. The gap I’d address is an application event starting a bounded sequence of model and tool calls, with no developer or chat session present.

For a known order, a fixed flow is simpler. When the evidence determines which lookup comes next, an agent can select a tool and pass the result back to ordinary Node-RED logic. The same mechanism supports alarm investigation, operator chat, shift reporting, supplier correspondence and structured extraction from images. Keep purchasing rules, equipment controls and site-specific approvals in customer flows.

[n8n](https://docs.n8n.io/advanced-ai/human-in-the-loop-tools/) offers per-tool review. [Coreflux](https://docs.coreflux.org/latest/lot-language/agents/syntax#approvals) addresses approvals in industrial automation, while [HighByte](https://guide.highbyte.com/release/configuration/servers/mcp/) exposes pipelines as tools. FlowFuse can make the industrial workflows customers already operate reusable by an agent, with the same deployment and support model.

</details>

<details>
<summary><strong>Validate the opportunity</strong></summary>

Ask Solutions and integrators to show where they repeatedly build tool selection, review and recovery. Replay representative inputs against a fixed flow with LLM nodes, an external agent with MCP, a [community agent node](https://flows.nodered.org/node/node-red-contrib-ai-agent) and the prototype. Include ambiguous matches, denied calls and interrupted writes. Compare engineering effort, correct outcomes, unauthorised or duplicate actions and time to diagnose failures.

The community package already offers memory, orchestration and an approval tool with a second output. Test whether a protected call is blocked even when the model never asks for approval. Prefer contributing to, extending or certifying that package if it meets the requirements. Invest in new runtime code only for recurring gaps that FlowFuse can support across customers. If deterministic flows meet the need, keep the solution there.

</details>

## Capabilities and priorities

| Priority | Capability | Scope |
|---|---|---|
| P0 | Agent and model | Instructions, reusable provider configuration, text input, validated JSON or text output. Images where the provider integration supports them. |
| P0 | Tools | Local subflows and authenticated MCP tools. Start with subflows if MCP client reuse would delay safe execution. |
| P0 | Execution | Per-tool approval, rejection policy, execution limits, preview, redacted trace and optional bounded session memory. |
| P1 | Input binding | Set each argument independently from the agent, a fixed value or a message property. |
| P1 | Shared schemas | Select a published FlowFuse Schema and version. |
| P1 | Skills and agents | Reuse instructions and call another agent as a tool. |
| P2 | Tables, knowledge and library | Direct parameterised operations, attached documents and discovery of packaged tools. |

**First six months.** Protect the ability to call existing workflows safely and understand every action. Defer additional providers and convenience features first. If MCP needs a new client, split it into a follow-up before committing the release scope.

## P0 acceptance criteria

### Core

- [ ] A builder can add, name, describe, configure, wire and deploy the node in an empty flow. An incoming message starts a run and output 1 returns the result.
- [ ] Builders can select, add and edit a shared model configuration with provider, model, credential reference, endpoint and supported parameters. Accept text and supported images. Return text or JSON validated against an example or JSON Schema.
- [ ] Builders can select enabled subflows and available MCP tools by name, define their inputs and inherit or override descriptions. An agent can answer directly or make multiple permitted calls using earlier results.
- [ ] **Requires Approval** pauses a tool before invocation and sends the resolved request to output 2. A valid approval resumes only that call. Preview shows intended calls with simulated responses and invokes no real tool.
- [ ] Builders can limit calls, total tokens, active time and approval wait independently. Both outputs carry a redacted trace with the same run and trace IDs.
- [ ] Memory is optional. When enabled, retain at most the configured message count per agent, trusted caller and session. With memory off, runs are independent.

### Edge Cases

- [ ] Denial never executes or retries the rejected call. **Stop** returns rejected, **Continue** permits other calls, **Throw error** triggers Catch. Approval wait is excluded from active time.
- [ ] Unknown, stale, duplicate or altered approvals cannot resume a run. Approval never overrides permission. Deny a call if the runtime identity lacks access.
- [ ] Unsupported input, missing session identity with memory enabled, invalid output, exhausted limits and timeouts reach Catch with the failed step. No invalid result goes to output 1.
- [ ] On restart or redeploy, invalidate pending requests unless safe recovery is proven. Never automatically repeat a write whose outcome is unknown. Block unsupported HA configurations.

<details>
<summary><strong>P1 acceptance criteria</strong></summary>

### Core

- [ ] Combine agent, fixed and message inputs on one tool. Resolve them before requesting approval.
- [ ] Select an immutable [FlowFuse Schema](https://flowfuse.com/docs/flowfuse-nodes/flowfuse-schemas/validator/) version and validate output independently of model generation.
- [ ] Create, edit and share named skills with a description and instructions. Select existing agents as tools and return their results to the caller.

### Edge Cases

- [ ] Missing bindings and unavailable schema versions fail explicitly. Never fall back to the latest version.
- [ ] Block circular calls. Child calls count towards parent limits. Skills cannot grant permissions or execute scripts.

</details>

<details>
<summary><strong>P2 acceptance criteria</strong></summary>

### Core

- [ ] Expose a parameterised [Tables Query](https://flowfuse.com/docs/flowfuse-nodes/flowfuse-tables/query/) directly. P0 can wrap the same operation in a subflow.
- [ ] Attach reference documents alongside retrieval tools. Discover versioned tools through [packaged subflows](https://flowfuse.com/docs/user/packaging-subflows/) with descriptions and contracts intact.

### Edge Cases

- [ ] Rebind credentials locally. Missing permissions or unavailable documents must never be treated as retrieved evidence.

</details>

## Success

Track production use and reuse across applications, correct outcomes against reviewed inputs, effort to integrate a second tool and time to diagnose failures. Track denials separately from errors. Treat any bypassed approval or duplicate write as a release blocker.

## Possible evolutions

- Publish versioned skills and reusable agents across instances. Show where each agent runs and its traces.
- Connect approved knowledge libraries and add inspectable, editable long-term memory.
- Save evaluation cases and replay them against changed models, prompts and tools with simulated writes.
- Offer native presets for [Langfuse](https://langfuse.com/integrations/native/opentelemetry) and [LangSmith](https://docs.langchain.com/langsmith/trace-with-opentelemetry) over OTLP.

## Out of scope

Customer-specific approval screens, autonomous safety-critical control, a new orchestration canvas and guaranteed recovery of arbitrary external writes. Publishing a local subflow externally is a [separate proposal](https://github.com/tabreu8/flowfuse-take-home/blob/product-review/Subflow-MCP-Issue.md).

## Technical details

### Message contract

One input accepts new work in `msg.payload` or a decision. Use `msg.sessionId` for conversation continuity. Output 1 returns the result in `msg.payload`. Output 2 requests approval. Both include `msg.trace`.

~~~json
{"payload":{"approvalId":"req-001","tool":"Log discrepancy","inputs":{"orderId":"PO-108","delta":-2}}}
~~~

~~~json
{"payload":{"approvalId":"req-001","approved":true}}
~~~

The customer flow authenticates the reviewer. The ID correlates the reply and confers no authority. Bind it to the run, tool version and resolved inputs, check permissions again and consume it atomically. The default rejection returns `{"status":"rejected"}` in the payload, bypassing the success schema.

### Tracing and reuse

Preserve the existing `msg.ai_meta` convention for provider responses. Summarise the run separately in `msg.trace` with IDs, model, status, ordered steps, token totals, active time and approval wait. Use [OpenTelemetry GenAI conventions](https://github.com/open-telemetry/semantic-conventions-genai) for agent, model and tool spans. Preserve the trace across approval. Exclude credentials, prompts and raw records by default. Export separately over OTLP.

### Open engineering questions

1. Can the LLM layer share provider configuration, image support and usage accounting? Compare existing runtime code with the OpenAI Agents SDK and LangGraph for provider portability and edge footprint.
2. Can we reuse the Insights MCP client? Which application identity applies to unattended events, and how do we restrict tools independently of model instructions?
3. How do subflows declare one result when they have several outputs, emit multiple messages or never reply? When is [Project Call](https://flowfuse.com/docs/user/projectnodes/) preferable to installing a copy?
4. [HA replicas](https://flowfuse.com/docs/user/high-availability/) do not synchronise Persistent Context. How do we route approvals and isolate memory? What can safely resume, and which tools support idempotency or reconciliation?
5. How do we bound concurrent runs, session lifetime and pending approvals on an edge device? How do we handle providers without reliable token counts?
6. How do we isolate tests when [development and production share team resources](https://flowfuse.com/docs/application-guide/app-delivery-methods/)? Which tools require a simulated response?
