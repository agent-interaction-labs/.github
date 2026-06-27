# Agent Interaction Labs

<p align="center">
  <img src="assets/logo.svg" alt="Agent Interaction Labs Logo" width="400" />
</p>

<p align="center">
  <strong>Building open protocols, zero-trust identity standards, and foundational tools for the agentic web.</strong>
</p>

<p align="center">
  <a href="https://github.com/agent-interaction-labs/aida-spec">AIDA Specification</a> |
  <a href="https://github.com/agent-interaction-labs/aixa-spec">AIXA Specification</a>
</p>

---

**Agent Interaction Labs** is an open-source research, engineering, and standards organization dedicated to establishing the core infrastructure for autonomous AI agents on the web. We develop standardized, secure, and verifiable protocols that enable AI agents to establish cryptographic provenance, prove their authorization chains, and interact directly with websites and applications through structured, typed tool schemas.

Our work bridges the fundamental gap between autonomous AI capabilities and zero-trust web security. By replacing fragile web scraping and unsecured API keys with decentralized cryptographic identity and structured agent-website execution agreements, we are paving the way for a secure, autonomous web ecosystem.

---

## 🌐 Our Core Protocols

We actively maintain two foundational, open-source protocol suites. They are designed to operate as perfectly equal, interlocking pillars of the modern AI agent stack—or as powerful standalone building blocks for decentralized systems:

1. **AIDA (Agent Identity & Delegation Attestation):** The trust layer. Defines how AI agents prove who they are, their authorization chains, and verify task execution via Ed25519 cryptography and W3C Verifiable Credentials.
2. **AIXA (Agent Interaction & eXecution Agreement):** The execution layer. Defines how websites broadcast typed JSON-RPC tool capabilities to visiting agents and enforce Human-in-the-Loop (HITL) consent for high-risk actions.

```
┌────────────────────────────────────────────────────────────────────────┐
│                        AI Agent / Browser Client                       │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
    1. PROVES IDENTITY (AIDA)       │   2. NEGOTIATES EXECUTION (AIXA)
    aida:CcL7R8YxPZnJ...            │   Broadcasts typed JSON-RPC schemas
    Signs HTTP requests (RFC 9421)  │   Enforces Risk-Stakes HITL consent
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                         Website / Web Application                      │
└────────────────────────────────────────────────────────────────────────┘
```

---

### 🛡️ AIDA — Agent Identity & Delegation Attestation

**AIDA** solves the trust and identification layer for autonomous agents. Today, servers cannot distinguish between a legitimate, authorized AI assistant acting on behalf of a user and a malicious bot. AIDA establishes a zero-trust, blockchain-agnostic standard for cryptographic agent identity, delegation, and verification.

#### Key Architectural Highlights:
* **Ed25519 Cryptographic Identity:** Agents generate local Ed25519 keypairs. Their public key is encoded into a permanent, verifiable `aida:` URI schema (e.g., `aida:CcL7R8YxPZnJ2YqkMoF1mBvQrWtLxU9k`).
* **RFC 9421 HTTP Signatures:** Agents sign outgoing HTTP requests with their private key. Web servers verify these signatures using DNS TXT records (`_aida`) or `.well-known/aida` endpoints, proving control without any centralized signing authority or blockchain gas fees.
* **Delegation & Capability Constraints:** Principals issue cryptographic grants defining precise execution scopes, spend limits, and domain constraints.
* **W3C Verifiable Credentials (VCs):** Upon task completion, agents generate hash-chained Attestation Receipts formatted as W3C VCs, providing absolute non-repudiation of executed actions.

#### AIDA Ecosystem:
* **[AIDA Specification](https://github.com/agent-interaction-labs/aida-spec)**: The canonical JSON Schema definitions (`schema.json`), TypeScript types, and deep architectural documentation.
* **[AIDA TypeScript SDK](https://github.com/agent-interaction-labs/aida-typescript-sdk)**: The official monorepo containing `@aida/attest` (client SDK for generating identities and signing HTTP requests) and `@aida/verify` (Express/Connect web server middleware for real-time signature verification).
* **[AIDA Demo Harness](https://github.com/agent-interaction-labs/aida-demo)**: An end-to-end interactive simulation demonstrating an agent creating an identity, signing HTTP requests, and a live web server verifying the claims in real-time.

---

### ⚙️ AIXA — Agent Interaction & eXecution Agreement

**AIXA** solves the execution and capability layer for autonomous agents. Today, agents visiting websites must scrape raw HTML, guess which DOM elements are interactive, and parse unstructured text. AIXA provides websites with a standardized, typed mechanism to broadcast exactly what capabilities they offer.

#### Key Architectural Highlights:
* **Typed Tool Schemas:** Websites broadcast structured JSON-RPC 2.0 tool declarations (e.g., search, filter, add-to-cart, checkout) directly to visiting browser agents.
* **Risk-Stakes HITL Enforcement:** Every tool is strictly categorized by risk. Safe read-only actions execute autonomously, while high-risk mutating actions automatically trigger standardized Human-in-the-Loop (HITL) approval flows (`always`, `once`, `delegated`, or `conditional`).
* **Zero-Config Auto-Inference:** For legacy websites, AIXA provides powerful DOM scanning engines that automatically infer structured tool schemas from existing HTML form inputs, select dropdowns, and buttons.
* **Streaming & Multi-Page Sessions:** Built-in support for streaming large tabular datasets and maintaining cross-page state transitions (e.g., search → product detail → cart → checkout).

#### AIXA Ecosystem:
* **[AIXA Specification](https://github.com/agent-interaction-labs/aixa-spec)**: The canonical JSON Schema, TypeScript type definitions, and protocol architecture.
* **[aixa.js](https://github.com/agent-interaction-labs/aixa.js)**: The official JavaScript/TypeScript reference SDK featuring tool registries, DOM auto-inference engines, and secure HITL approval modals.

---

## 📁 Complete Repository Overview

| Repository | Protocol | Focus | Description |
|---|---|---|---|
| **[aida-spec](https://github.com/agent-interaction-labs/aida-spec)** | AIDA | Specification | Canonical JSON Schema, TypeScript types, and core specs for Ed25519 agent identity, delegation grants, and W3C VC attestation receipts. |
| **[aida-typescript-sdk](https://github.com/agent-interaction-labs/aida-typescript-sdk)** | AIDA | Official SDK | Unified monorepo containing `@aida/attest` (client identity & HTTP signing) and `@aida/verify` (server verification middleware). |
| **[aida-demo](https://github.com/agent-interaction-labs/aida-demo)** | AIDA | Demonstration | Live end-to-end interactive harness simulating AIDA cryptographic verification over HTTP without hosted authorities. |
| **[aixa-spec](https://github.com/agent-interaction-labs/aixa-spec)** | AIXA | Specification | Canonical JSON Schema, TypeScript types, and architectural specs for typed agent-website execution agreements. |
| **[aixa.js](https://github.com/agent-interaction-labs/aixa.js)** | AIXA | Reference SDK | Official JavaScript SDK for broadcasting structured web capabilities to browser agents with zero-config DOM auto-inference. |

---

## 🛠️ Schema Definition & Standardization

Following industry best practices established by leading open protocols like the Model Context Protocol (MCP), our protocol schemas are maintained with rigorous canonical standards:
- **Canonical Schemas:** Every specification maintains a canonical JSON Schema (`schema/draft/schema.json`) for broad cross-language compatibility, paired with canonical TypeScript definitions (`schema/draft/schema.ts`) for developer ergonomics.
- **Specification Enhancement Proposals (SEPs):** Significant architectural additions or breaking changes require submitting a formal SEP for community peer review before adoption into the main specification tree.

---

## 🤝 Community, Governance & Contributing

We actively welcome contributions across all Agent Interaction Labs repositories! Whether you are proposing a new verification profile, optimizing our TypeScript SDKs, or expanding our documentation, please review the contributing guidelines within each specific repository.

* **GitHub Issues & Pull Requests:** Check the `CONTRIBUTING.md` file in each repository for detailed setup instructions, testing commands, and canonical schema verification steps.
* **Security & Vulnerability Reporting:** We maintain strict security disclosure policies. Please check the `SECURITY.md` file in each repository for direct contact details regarding vulnerability reporting.

---

## 📜 License

All protocols, specifications, schemas, and SDKs maintained by Agent Interaction Labs are open-source and released under the **[Apache-2.0 License](https://github.com/agent-interaction-labs/aida-spec/blob/main/LICENSE)**.
