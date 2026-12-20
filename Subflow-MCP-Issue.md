# Expose a subflow as an MCP tool from its configuration

**Hypothetical related issue · outside the AI Agent node scope**

A builder who has already defined a subflow should be able to publish it to authorised MCP clients without adding separate MCP Tool and response nodes or duplicating the input configuration.

FlowFuse already lets builders publish tools with [MCP Server Nodes](https://flowfuse.com/docs/flowfuse-nodes/mcp/). This shortcut should reuse the same server, credentials and response handling. A developer can keep using explicit nodes for custom routing.

## Acceptance criteria

- [ ] **Expose as MCP tool** is off by default and independent of **Use as agent tool**. Local reuse never publishes a tool externally.
- [ ] Turning it on registers the subflow on the instance’s configured MCP server using its name, description, input schema and designated result. With a valid contract and server, no further configuration is needed.
- [ ] If the contract is incomplete, the name conflicts or the server is unavailable, the editor explains the problem and leaves the tool unpublished.
- [ ] Existing authentication and tool permissions apply. Turning the toggle off removes the tool from discovery and prevents new calls after deployment.
- [ ] Reuse a pinned [FlowFuse Schema](https://flowfuse.com/docs/flowfuse-nodes/flowfuse-schemas/validator/) where configured. Validate the contract before publication and surface incompatible changes before deployment.
- [ ] A packaged subflow never publishes itself in a new instance. The receiving team must explicitly enable publication and bind its own server and credentials.

## Scope boundary

The AI Agent node consumes tools. This issue concerns publishing tools to other clients and can ship independently. Reuse the [FlowFuse MCP Tool](https://flowfuse.com/docs/flowfuse-nodes/mcp/mcp-tool/) implementation where possible.
