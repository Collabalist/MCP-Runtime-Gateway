# MCP-Runtime-Gateway

Mid-Market AI Agent & MCP Runtime Gateway
​High-Level Solution (HLS)
​Mid-market firms (200–2,000 staff) run AI agents in production using static, over-privileged API keys and unauthenticated Model Context Protocol (MCP) servers. Legacy IAM tools (SailPoint, CyberArk) cost $75,000+/year and require months to deploy.
​This product acts as a 15-minute self-serve runtime proxy between AI agents and MCP servers. It enforces deterministic tool-call policies, issues short-lived scoped tokens, verifies tool manifests against rug-pulls, and provides a one-click kill switch with EU AI Act and US ADMT audit trails.
​High-Level Design (HLD)
​1. Discovery Scanner: An agentless CLI and OAuth connector scans GitHub repos, Slack, and cloud IAM to list shadow agents, static keys, and active MCP endpoints.
​2. Deterministic Policy Proxy: All agent-to-MCP traffic routes through a lightweight Go reverse proxy (sub-5ms latency). The proxy uses Open Policy Agent (OPA) or Cedar—never an LLM—to evaluate allow/deny rules on every tool call.
​3. Identity & Token Exchange: The proxy integrates with corporate IdPs (Okta, Microsoft Entra, Google Workspace). It executes OAuth 2.1 / RFC 8693 Token Exchange (supporting MCP Enterprise-Managed Authorization) to mint short-lived, per-tool tokens.  
​4. Integrity & Kill Switch: On every tools/list response, the proxy hashes tool descriptions to block tool poisoning. High-risk write actions trigger a Slack/Teams approval webhook. One click revokes all active agent tokens instantly.
​5. Audit Ledger: PostgreSQL logs every human-to-agent delegation chain, tool call, and policy decision in an append-only table for SOC 2 and EU AI Act exports.
​Product-Specific Tech Stack
​Runtime Proxy: Go (net/http/httputil reverse proxy) + Envoy (optional).
​Policy Engine: Open Policy Agent (OPA / Rego) or AWS Cedar (embedded Rust/Go library).
​Auth Standards: fosite (Go OAuth 2.1 / RFC 8693 library) + OIDC JWKS validation.
