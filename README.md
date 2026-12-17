# mcp-guardrail-policies

Reference policy files, strict JSON Schema rules, and a hardened Docker Compose profile for running Model Context Protocol (MCP) servers inside corporate EU networks.

This repository contains configuration templates, not a runtime product. They accompany the architecture note on [Securing MCP Servers and Internal AI Agents](https://sifkor.eu/notes/mcp-server-guardrails.html).

## Why this exists

Connecting an internal LLM directly to an MCP server with broad ERP or database credentials turns indirect prompt injection (for example, hidden instructions inside a supplier PDF or email) into arbitrary tool execution. System prompts do not stop this. Policy checks have to sit in deterministic code outside the model.

## What is in this repo

- `policies/erp-readonly.json` — default-deny tool allowlist with strict parameter regexes, `additionalProperties: false`, rate limits, and a human-approval flag for state-changing calls.
- `docker/mcp-sandbox.compose.yml` — hardened container profile with read-only root filesystem, dropped Linux capabilities (`cap_drop: ALL`), non-root user, and an internal-only Docker network with no internet egress.

## Minimum production baseline

1. Do not forward `tools/list` directly from third-party MCP servers; expose only explicitly approved tool names per user role.
2. Validate every tool argument against a strict JSON Schema before execution.
3. Run each MCP server in its own non-root container with outbound internet blocked at the firewall.
4. Write every allowed and denied call to a local append-only audit log (JSONL with SHA-256 hash chaining) for NIS2 and EU AI Act traceability.

## Maintainer

Maintained by [Sifkor](https://sifkor.eu/) — on-premise AI infrastructure, local PII sanitization, and egress controls for European networks.

Full technical notes:
- [Securing MCP Servers & Internal Agents](https://sifkor.eu/notes/mcp-server-guardrails.html)
- [On-Premise Document AI & GDPR Art. 9](https://sifkor.eu/notes/on-premise-document-ai-gdpr.html)
- [Local PII & File Metadata Sanitization](https://sifkor.eu/notes/local-pii-sanitization-before-llm.html)
- [Shadow AI & Egress Controls for NIS2](https://sifkor.eu/notes/shadow-ai-egress-controls-nis2.html)
