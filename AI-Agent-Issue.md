# Add an AI Agent node with structured output, tool calling and memory

Introduce a native AI Agent node for Node-RED so developers can add AI-driven decisions and actions to existing flows.

Developers configure the model, instructions, memory, available tools and expected output, while retaining control over execution, approvals and integration with existing systems.

[Interactive mockup](AI-Agent-Node.html) · Five simulated flows illustrate capabilities across P0–P2.

<details>
<summary><strong>Why</strong></summary>

Industrial integrators already use Node-RED to connect machines and business systems. As customers move beyond individual model calls, they need a way to let agents choose tools while retaining control over which actions run, who approves them and how to diagnose failures. FlowFuse can build on the integrations and business logic customers already have.

[n8n](https://docs.n8n.io/advanced-ai/human-in-the-loop-tools/) and [Microsoft Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/library-add-actions) already support agents in business automation. Industrial platforms are moving in the same direction. [EMQX](https://www.emqx.com/en/cloud/emqx-agents), [Coreflux](https://docs.coreflux.org/latest/lot-language/agents/syntax#approvals) and [HiveMQ Act](https://docs.hivemq.com/hivemq-platform/act/act-overview.html) (in public preview) support event-driven agents and human oversight. [HighByte](https://guide.highbyte.com/release/configuration/servers/mcp/) lets agents call existing industrial pipelines as MCP tools.

Consider a manufacturer receiving photographs of delivery notes. A multimodal model can extract quantities, and a fixed flow can check a known order. But a note may refer to several orders, include only a supplier reference or leave the match uncertain. An agent can choose which lookup to run and ask an operator to review a discrepancy before recording it.

Teams can reuse the same building blocks for alarm investigation, operator chat, shift planning, supplier email routing, visual inspection, energy cost comparisons and reporting.

Many customers are still exploring AI. I expect demand for these applications to grow as teams see what others have deployed. Building the foundations now would put FlowFuse one step ahead of that demand.

</details>

<details>
<summary><strong>Validate the opportunity</strong></summary>

[Community nodes](https://flows.nodered.org/node/node-red-contrib-ai-agent) already support memory and tools. Ask the Solutions team, integrators and community members where those nodes or ordinary flows fall short and which capabilities they would reuse.

Compare the proposed node with existing approaches across three tasks — building a chatbot, extracting complex data and generating reports using tools. Measure time to the first correct result and how consistently teams can reproduce it. If existing options already meet production needs, reconsider the investment or extend a community node.

After the P0 release, use adoption data and feedback to reassess P1 and P2 priorities.

</details>

## Capabilities and priorities

**P0 covers the first release. P1 and P2 are optional additions, in descending order of priority.**

| Priority | Component | Scope |
|---|---|---|
| P0 | Agent node | Name, description, instructions, text and image inputs. Return text or validated JSON from an example or schema. |
| P0 | Shared model configuration | Select, add or edit a configuration with a provider, model, credential reference, endpoint and supported parameters. |
| P0 | Tools | Choose which subflows to make available. Find local subflows and MCP tools by name. Describe tools and inputs. Inherit or locally override a subflow’s description. |
| P0 | Execution | Per-tool approval, agent-level rejection policy, tracing, maximum calls, execution timeout, maximum token consumption and approval timeout. |
| P0 | Memory | Optional built-in memory with a message limit, isolated by agent, caller and `msg.sessionId`. |
| P1 | Tool input binding | Set each argument independently using an agent-supplied value, a fixed value or a message property. |
| P1 | Reusable skills | Create, select and edit shared skills like model configurations. Agent instructions cover basic needs in P0. Sharing skills across agents may reduce duplication and help optimise token usage. |
| P1 | Agents as tools | Let an agent call existing agents as tools. Block circular calls. |
| P2 | FlowFuse Tables as tools | Expose parameterised operations directly. Teams can already expose these operations through subflows in P0. |
| P2 | Knowledge | Attach reference documents alongside retrieval tools. |
| P2 | Library Subflows | Extend [subflow packaging](https://flowfuse.com/docs/user/packaging-subflows/) so agents across instances can discover and reuse a versioned tool, its description and input contract. Bind credentials locally. |

## P0 acceptance criteria

### Core

- [ ] A builder can add an AI Agent node to an empty flow, name and describe it, set instructions, select a model, wire the node and deploy the flow. The node processes an incoming message and returns the result on output 1.
- [ ] Builders can create, edit and reuse a model configuration across agents, including the provider, model, credential reference, endpoint and supported parameters.
- [ ] The node accepts text and, with a compatible model, images. It returns text or structured JSON in `msg.payload`. Builders define the expected JSON structure using an example or JSON Schema.
- [ ] Builders can expose a local subflow as a tool, select subflows and MCP tools by name, describe their inputs and inherit or override descriptions locally.
- [ ] Based on the input and instructions, the agent can respond directly or call one or more enabled tools and use their results in its response.
- [ ] With **Requires Approval** enabled, the node pauses before calling the tool and sends the proposed inputs and a unique ID to output 2. A matching approval on the node’s input executes the original call once and resumes the run.
- [ ] Builders can configure the agent’s tool rejection policy (stop, continue, throw error), maximum calls, token budget, execution timeout and separate approval timeout.
- [ ] Builders can enable session memory and limit retained messages. With memory disabled, each message starts an independent run.
- [ ] Both outputs include a redacted execution summary in `msg.trace`. The approval request and final result share a trace ID.

### Edge Cases

- [ ] Rejection skips the call without retrying it. **Stop** returns a rejection on output 1, **Continue** resumes with the denial and **Throw error** triggers Catch.
- [ ] Malformed, expired, duplicate or unrelated approval replies cannot authorise a call or resume another run.
- [ ] Invalid structured output, exhausted budgets and timeouts trigger Catch and identify the failed step. Approval waiting does not consume active execution time.
- [ ] With memory enabled, a missing `msg.sessionId` triggers Catch. History cannot cross agent, caller or session boundaries.

<details>
<summary><strong>P1 acceptance criteria</strong></summary>

### Core

- [ ] **Tool input binding.** In the tool configuration, builders can choose the source of each argument independently and combine agent-supplied values, fixed values and message properties in one call.
- [ ] **Reusable skills.** Builders can attach multiple skills to one agent and share a skill across agents. Edits apply to all references. P1 uses the name, description and instruction body from the [Agent Skills specification](https://agentskills.io/specification). It excludes executable scripts and bundled resources.
- [ ] **Agents as tools.** A builder can select an existing agent by name. The calling agent receives its result and retains control of the run.

### Edge Cases

- [ ] The node blocks direct and indirect circular agent calls.

</details>

<details>
<summary><strong>P2 acceptance criteria</strong></summary>

### Core

- [ ] **FlowFuse Tables.** Builders can expose a parameterised Tables operation directly as an agent tool.
- [ ] **Knowledge.** Builders can upload reference documents in the Knowledge tab. Agents can combine those documents with information retrieved through tools.
- [ ] **Library Subflows.** Builders can discover and reuse a versioned subflow tool across instances with its description and input contract intact.

### Edge Cases

- [ ] Reusing a library tool never transfers credentials between instances. Each instance must supply its own required credentials.

</details>

## Related work outside this issue

[Hypothetical issue · Expose a subflow as an MCP tool with one toggle](Subflow-MCP-Issue.md).

## Success

Success means customers can progress from simple model interactions to more complex agent-driven automation as their needs evolve, while retaining reliability and control.

Track adoption, how customers use more advanced capabilities over time, and whether their applications run reliably in production.

| Dimension | Metrics |
| --- | --- |
| Adoption | Number of customers and applications using AI Agent nodes |
| Maturity | Uptake of tools, memory, approvals, skills and agent composition over time |
| Production value | Production deployments, sustained usage and reuse across applications |
| Reliability | Execution success rate, types of error, timeouts and recovery time |

## Possible evolutions

- **Central skills library.** Publish versioned skills in FlowFuse so teams can discover and reuse them across instances. Keep credentials and tool permissions local.
- **Native trace integrations.** Offer [Langfuse](https://langfuse.com/integrations/native/opentelemetry) and [LangSmith](https://docs.langchain.com/langsmith/trace-with-opentelemetry) presets for OTLP endpoints, credentials and project mapping. Let teams verify a redacted test trace from FlowFuse.
- **Long-term memory.** Let authorised users review, correct and delete selected preferences retained across sessions. Retrieve current production data from live systems.
- **Central knowledge access.** Share current manuals, procedures and workflow documentation with authorised agents.
- **Agents as FlowFuse platform entities.** Let teams discover and reuse agents, see where each runs and inspect its execution traces.
- **Agent testing and evaluation.** Save representative inputs, expected outcomes and permitted tool calls. Replay them with simulated writes before deploying changes to prompts, models, tools or knowledge. Flag regressions in accuracy, approval behaviour, latency and cost.

## Technical Details · Proposal for engineering review

### Message contract

One input accepts new work and approval replies. Output 1 returns the result in `msg.payload`. Output 2 requests approval before a tool runs. Both outputs include `msg.trace` with run and trace IDs, agent, model, status, duration, token usage and ordered steps. Redact sensitive values.

### Tool approvals and rejection handling

<details>
<summary>Approval example · payloads only</summary>

Enable **Requires Approval** on the write tool. Output 2 emits the resolved request.

```json
{"approvalId":"req-001","tool":"Log discrepancy","inputs":{"orderId":"PO-108","delta":-2}}
```

The customer’s flow authenticates the reviewer and replies through the same input. The unique ID links the decision to the pending call. It does not authenticate the reviewer.

```json
{"approvalId":"req-001","approved":true}
```

For `approved: false`, the agent’s **On tool rejection** setting determines what happens. The rejected call never executes.

| Setting | Behaviour |
| --- | --- |
| Stop (default) | End the run. Output 1 returns the rejection below, bypassing the success schema. |
| Continue | Tell the agent the call was declined. It may use other permitted tools. Validate the final result normally. |
| Throw error | End the run through Node-RED Catch without emitting a result. |

```json
{"status":"rejected","approvalId":"req-001","tool":"Log discrepancy"}
```

</details>

### Tracing

FlowFuse defines `msg.trace` as a Node-RED summary of the run. Use [OpenTelemetry GenAI conventions](https://github.com/open-telemetry/semantic-conventions-genai) for the underlying agent, model and tool spans. Preserve the trace ID when a run resumes after approval. Export telemetry separately via OTLP.

### Implementation and reuse

FlowFuse owns the editor, execution policies and diagnostics. Reuse existing provider connections and MCP infrastructure where possible. Evaluate the OpenAI Agents SDK and LangGraph for provider portability, edge footprint and safe resumption after approval.

### Open engineering questions

**Resolve before committing to P0**

1. **Runtime and reuse.** Can we extend the existing FlowFuse LLM nodes and MCP components to run the agent inside Node-RED?
2. **Subflows as tools.** Can an agent invoke a configured subflow with its existing settings and credentials? Can it use a credential reference from a configuration node? How do we identify the result if a subflow has multiple outputs, emits several messages or never replies?
3. **Approval and recovery.** How do we verify that a reply authorises the exact tool version and inputs reviewed? After a restart or redeployment, when can we safely resume and when must we request fresh approval?
4. **Load and concurrency.** How many simultaneous runs and pending approvals can an instance support without delaying other flows? When should it queue or reject new messages?
5. **Session memory.** How should we limit memory growth across sessions? Should inactive sessions expire after a configurable period?
6. **Future development and technical debt.** Which design decisions do we need to make now to support P1, P2 and future capabilities without costly rework?
