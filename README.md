Mid-Market AI Agent & MCP Runtime Gateway
A lightweight, deterministic security proxy and governance control plane for Model Context Protocol (MCP) servers and production AI agents. Built for mid-market organizations (200–2,000 employees) that need enterprise-grade agent identity, zero standing privileges, and compliance audit trails in 15 minutes—without the $75,000+/year enterprise IAM price tag.

1. High-Level Solution (HLS)
The Problem
Mid-market teams are deploying AI agents into production faster than security teams can govern them. Most deployments rely on static, over-privileged API keys and unauthenticated MCP servers, exposing organizations to:

Tool Poisoning & Rug Pulls: Silent changes to remote MCP tool definitions that hijack agent behavior.
Standing Privilege Abuse: Agents operating with broad, permanent credentials instead of user-delegated, task-scoped tokens.
Compliance Gaps: Inability to prove human-to-agent delegation chains for SOC 2, EU AI Act (Articles 26 & 50), Colorado SB 26-189, and California CCPA ADMT.
Market Gap: Legacy IAM consolidation has left mid-market companies stranded below enterprise pricing floors (~$75,000/year).
The Solution
This platform installs in 15 minutes as a deterministic runtime gateway between AI agents and internal/external MCP servers:

Zero LLM in the Policy Path: Evaluates allow/deny/escalate rules deterministically in sub-5ms using Cedar or Open Policy Agent (OPA).
Zero Standing Privileges: Enforces OAuth 2.1 (PKCE) and RFC 8693 Token Exchange to mint ephemeral, per-tool tokens tied to the delegating human.
Flat-Rate Pricing: Priced flat per organization—never per agent—so security teams can register every shadow agent without budget penalties.
2. High-Level Design (HLD)
The architecture separates a low-latency, zero-dependency edge proxy from a lean cloud control plane.

[AI Agents / IDEs / Workflow Runners]
                 |
                 | (1) JSON-RPC Tool Call + OAuth 2.1 / RFC 8693 Delegation Token
                 v
+-------------------------------------------------------------------+
|               MCP Runtime Security Proxy (Edge)                   |
|  - Deterministic Policy Engine (Cedar / OPA — <5ms latency)       |
|  - Manifest Hash Guard (Blocks MCP tool poisoning / rug pulls)    |
|  - Ephemeral Token Broker (Zero Standing Privilege)               |
|  - Instant Kill Switch (<1s global revocation via SSE / Redis)    |
+-------------------------------------------------------------------+
         |                                         |
         | (2a) Allowed Call                       | (2b) Async Audit Batch
         v                                         v
[Target MCP Servers /             +-------------------------------------------+
 Internal SaaS APIs]              |     Cloud Control Plane (Hetzner VPS)     |
                                  |  - Agent & Shadow MCP Discovery Scanner   |
                                  |  - Slack / Teams Approval Webhooks        |
                                  |  - Identity Provider Sync (Okta / Entra)  |
                                  +-------------------------------------------+
                                                       |
                                      +----------------+----------------+
                                      |                                 |
                                      v                                 v
                           [PostgreSQL 16 (Neon)]           [Cloudflare R2 Ledger]
                           - Tenants & Policies             - Append-Only Audit Logs
                           - Delegation Graphs              - SOC 2 / EU AI Act Exports
Core System Modules
Discovery Scanner: An agentless CLI and OAuth connector that scans GitHub repositories, Slack, and cloud IAM to inventory shadow agents, static keys, and active MCP endpoints.
Deterministic Policy Proxy: Intercepts all agent-to-MCP JSON-RPC traffic (HTTP/SSE). Evaluates policies via Cedar or OPA before forwarding any tool call.
Identity & Token Exchange Broker: Integrates with corporate IdPs (Okta, Microsoft Entra, Google Workspace) using OAuth 2.1 and RFC 8693 Token Exchange to issue short-lived, scoped credentials.
Manifest Integrity Guard: Hashes tools/list responses using SHA-256 on every call. Blocks execution and alerts security if a tool schema or description changes unexpectedly.
Human-in-the-Loop & Kill Switch: High-risk write actions trigger real-time Slack or Microsoft Teams approval webhooks. A single click globally revokes all active agent tokens in under 1 second.
Immutable Audit Ledger: Streams every tool call, delegating human ID, and policy decision to PostgreSQL and append-only JSON/Parquet archives in Cloudflare R2.
3. Tech Stack
Designed to run on a lean bootstrap infrastructure (<₹11,000/month fixed cost at launch) while scaling to high-throughput enterprise traffic.

Layer	Technology	Role
Runtime Proxy	Rust (Tokio, Hyper) or Go (Fiber / httputil)	Single static binary reverse proxy for JSON-RPC MCP traffic.
Policy Engine	AWS Cedar or Open Policy Agent (OPA / Rego)	Embedded, deterministic authorization engine.
Auth Standards	OAuth 2.1 (PKCE), RFC 8693, OIDC JWKS	User-to-agent delegation and ephemeral token minting.
Control Plane UI	Next.js 15 (TypeScript) + Tailwind CSS	Self-serve dashboard hosted on Cloudflare Pages.
Backend API	Go or TypeScript on Hetzner Cloud (CX22/CX23)	Control plane APIs, webhooks, and discovery workers.
Database	PostgreSQL 16 (Neon Free Tier / Self-Hosted)	Relational storage for policies, tenants, and active sessions.
Audit Storage	Cloudflare R2	Zero-egress, immutable storage for compliance exports.
Alerts & Auth	Clerk (UI Auth) + Resend (Email) + Slack Webhooks	User authentication, security alerts, and approval flows.
Global Billing	Paddle or Dodo Payments (Merchant of Record)	Automated global VAT/sales tax and flat-rate subscriptions.
4. Repository Structure (Planned)
.
├── proxy/                  # Static binary MCP reverse proxy (Rust / Go)
│   ├── src/
│   │   ├── policy/         # Cedar / OPA evaluation engine
│   │   ├── integrity/      # SHA-256 tool manifest pinning
│   │   ├── oauth/          # OAuth 2.1 & RFC 8693 token exchange
│   │   └── killswitch/     # SSE/Redis real-time revocation listener
├── control-plane/          # Backend API & discovery workers
│   ├── api/                # Tenant, policy, and audit endpoints
│   ├── discovery/          # GitHub, Okta, Entra shadow-agent scanners
│   └── webhooks/           # Slack & Teams human-in-the-loop approvals
├── web/                    # Next.js 15 dashboard (Cloudflare Pages)
├── policies/               # Starter Cedar/Rego templates for common MCP tools
└── deploy/                 # Docker Compose & Hetzner deployment scripts
5. Quick Start (Local Development)
Prerequisites
Rust 1.80+ (or Go 1.23+)
Node.js 20+
PostgreSQL 16
Docker & Docker Compose
1. Clone and Configure
git clone https://github.com/your-org/mcp-runtime-gateway.git
cd mcp-runtime-gateway
cp .env.example .env
2. Start Local Services
docker compose up -d postgres redis
3. Run the Runtime Proxy
cd proxy
# Example with Rust
cargo run -- --listen 0.0.0.0:8080 --policy-dir ../policies
4. Point an AI Agent to the Gateway
Update your MCP client configuration to route through the local proxy endpoint (http://localhost:8080/mcp) instead of directly to the upstream MCP server.

6. 2027 Implementation Roadmap
Phase 1: Core Infrastructure (Weeks 1–2)

Provision Hetzner VPS, Neon PostgreSQL, Cloudflare Pages/R2, and Merchant of Record billing.

Stand up base Next.js dashboard and Clerk authentication.


Phase 2: Open-Core Runtime Proxy (Weeks 3–6)

Build HTTP/SSE JSON-RPC reverse proxy with embedded Cedar/OPA policy evaluation.

Implement SHA-256 manifest pinning (tool-poisoning guard) and OAuth 2.1 / RFC 8693 token exchange.

Add Slack approval webhooks and global Kill Switch.


Phase 3: Open-Source Launch & Design Partners (Weeks 7–12)

Release the open-core proxy on GitHub to drive developer adoption.

Onboard 3–5 mid-market design partners onto the managed cloud control plane.


Phase 4: Enterprise Connectors & Compliance Scale (Q2–Q4 2027)

Ship agentless Okta, Microsoft Entra, and GitHub shadow-agent discovery connectors.

Automate one-click audit evidence bundles for SOC 2, EU AI Act, and US ADMT regulations.


7. Security & Compliance
No Data Retention in Proxy: Tool payloads are evaluated in memory; only metadata, policy decisions, and hashed delegation trails are logged unless full payload auditing is explicitly enabled by the tenant.
Deterministic Enforcement: Security boundaries never rely on LLM-based guardrails, preventing prompt-injection bypasses at the gateway layer.
8. License
Runtime Proxy (/proxy): Apache 2.0 (Open-Core)
Control Plane & Enterprise Connectors (/control-plane, /web): Commercial / Source-Available