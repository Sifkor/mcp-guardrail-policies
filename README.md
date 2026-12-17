# mcp-guardrail-policies

Example policy configs and a locked-down Docker Compose profile for running MCP servers on internal networks.

These are static config templates, not a proxy binary. Full write-up: https://sifkor.eu/notes/mcp-server-guardrails.html

## Files

- `policies/erp-readonly.json`: default-deny tool allowlist with `additionalProperties: false`, regex checks on IDs, rate limits, and a manual approval flag for writes.
- `docker/mcp-sandbox.compose.yml`: non-root container (`10001:10001`), `read_only: true`, `cap_drop: ALL`, `no-new-privileges`, and an `internal: true` bridge network with no internet route.

## Basic rules

1. Filter `tools/list` in front of the model. Do not expose raw third-party MCP tool lists to an LLM.
2. Enforce argument schemas and row limits outside the prompt.
3. Isolate each MCP server with its own read-only DB/API user and block outbound internet from the container.
4. Log every allowed and denied tool call outside the MCP container (local append-only JSONL).

## Related notes

- https://sifkor.eu/notes/mcp-server-guardrails.html
- https://sifkor.eu/notes/on-premise-document-ai-gdpr.html
- https://sifkor.eu/notes/local-pii-sanitization-before-llm.html
- https://sifkor.eu/notes/shadow-ai-egress-controls-nis2.html

Maintained by [Sifkor](https://sifkor.eu/).
