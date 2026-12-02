# Leviathan X MCP integration status

[![mcptry](https://mcptry.com/badge/io.github.LeviathanXCDN/leviathanx)](https://mcptry.com/servers/io.github.LeviathanXCDN/leviathanx)

This repository currently contains documentation only; it does not contain an MCP server implementation. The [toolkit](https://github.com/LeviathanXCDN/leviathan-x-toolkit) prints a remote configuration with `levx mcp-config`.

## What is documented

The [public API documentation](https://leviathanx.org/docs#mcp) identifies `https://api.leviathanx.org/mcp` as a Streamable HTTP endpoint, documents `x-api-key` and bearer authentication, and advertises protocol versions `2025-03-26` and `2024-11-05`. It names Claude Code, Cursor, OpenAI Codex and MCP Inspector as tested clients and lists 18 tools, three prompts and three resources. These are **published claims**, not independently verified in this repository. Consult the public documentation for the current list and quota terms.

The toolkit emits this example, with a placeholder rather than a credential:

```json
{
  "mcpServers": {
    "leviathanx": {
      "type": "http",
      "url": "https://api.leviathanx.org/mcp",
      "headers": { "x-api-key": "YOUR_LEV_KEY" }
    }
  }
}
```

Client configuration formats differ; check the client's documentation. Store real keys in a client-supported secret store or a protected configuration file; do not commit or share them. Tool calls can consume quota and some documented tools perform live checks. Only use them on authorized assets.

## Verification and limitations

On 2 December 2026 the endpoint and authentication above were corroborated against the public documentation and toolkit source. No MCP initialization, tool listing, client interoperability, deployment health, or live endpoint test has been performed in this review: no owner-approved controlled MCP test environment or test credentials were supplied. The toolkit generates configuration; it does not implement or verify an MCP server. A mock server would test a client or fixture, not establish remote deployment status.

Secure code scanning and additional client support mentioned in the former placeholder are **planned or unverified**, not implemented capabilities evidenced by this repository. Do not infer that any listed client or tool works until tested against an owner-approved isolated environment.

## Owner verification before release

1. Provide an approved isolated endpoint and synthetic credentials with no production access.
2. Exercise MCP initialization and version negotiation, send the initialized notification, and list tools, prompts, and resources using a supported client. Record server version, negotiated protocol, sanitized responses, client version, date and errors.
3. Compare the returned capabilities and authentication behavior with the public documentation, and check quota behavior using fixture data only.
4. Test each client intended for a compatibility claim. Record failures and update this status with evidence; never include keys in logs or examples.
