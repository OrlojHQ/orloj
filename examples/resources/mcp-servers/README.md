# MCP server examples

`McpServer` registers a Model Context Protocol server. The controller discovers tools via `tools/list` and materializes matching `Tool` resources (`spec.type: mcp`) for agents to bind.

## Prerequisites

- **Node.js** and **npx** on the machine running `orlojd` (stdio transport spawns the child process).
- Orloj server reconciling `McpServer` resources (see [Connect an MCP server](../../../docs/pages/guides/connect-mcp-server.md)).

## Sample: MCP “everything” server (stdio)

[`mcp_server_everything_stdio.yaml`](./mcp_server_everything_stdio.yaml) runs the reference `@modelcontextprotocol/server-everything` package with a narrow `tool_filter` so only a couple of tools are imported.

Apply:

```bash
go run ./cmd/orlojctl apply -f examples/resources/mcp-servers/mcp_server_everything_stdio.yaml
```

Inspect generated tools and bind them to agents like any other tool name (see the guide).

## Sample: Floo (remote HTTP)

[`mcp_server_floo_http.yaml`](./mcp_server_floo_http.yaml) connects to Floo's hosted MCP server over Streamable HTTP. Floo lets agents build and run production web apps (hosting, Postgres, auth, scheduled jobs, and storage, managed through MCP; see https://getfloo.com/docs/guides/mcp). No local process is spawned, so Node.js/npx are not needed for this sample. The manifest pulls the Floo API key from a `Secret` named `floo-api-key` (your `FLOO_KEY` value) via `spec.auth` with the `bearer` profile, and uses a narrow `tool_filter` so only the core app and deploy tools are imported.

Apply:

```bash
go run ./cmd/orlojctl apply -f examples/resources/mcp-servers/mcp_server_floo_http.yaml
```

## Secrets and authenticated MCP servers

Stdio and HTTP transports can pull credentials from `Secret` resources via `spec.env[].secretRef` or `spec.auth` on the `McpServer`. Copy the patterns in [Connect an MCP server](../../../docs/pages/guides/connect-mcp-server.md); do not commit real tokens.
