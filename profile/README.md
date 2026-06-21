# Agent Interaction Labs

<p align="center">
  <img src="assets/logo.svg" alt="AIP Logo" width="400" />
</p>

<p align="center">
  <strong>A protocol for structured interaction between AI agents and websites</strong>
</p>

<p align="center">
  <a href="https://github.com/agent-interaction-labs/aip-spec">Specification</a> |
  <a href="https://github.com/agent-interaction-labs/aipjs">Reference SDK</a> |
  <a href="https://github.com/orgs/agent-interaction-labs/discussions">Discussions</a>
</p>

---

The Agent Interaction Protocol (AIP) is an open protocol that enables AI agents to interact with websites through structured, typed tool schemas — rather than scraping raw HTML. Websites expose what they can do (search, filter, purchase) and agents invoke those capabilities through a standardized JSON-RPC 2.0 event bus, with built-in human-in-the-loop (HITL) enforcement for high-risk actions.

AIP is the protocol layer beneath [WebMCP](https://webmachinelearning.github.io/webmcp). It delivers the same semantics today across all modern browsers.

## Why AIP?

Today, AI agents visiting websites must **scrape raw HTML** — guessing which buttons do what, parsing unstructured text, and hoping they don't accidentally place an order. AIP gives websites a standard way to declare:

> *"Here's what I can do. These actions are safe (search, filter, navigate). These require human approval (add to cart, checkout). Here are the exact parameters I accept."*

The agent reads this declaration and interacts with the site like an API, not a web scraper.

## Quick Start

Add one script tag to your website:

```html
<script type="module">
  import { AIP } from 'https://cdn.aip-spec.dev/aip.js';

  const aip = new AIP({ autoInfer: true });
  aip.start();
  // Your page now broadcasts structured tool schemas to browser agents
</script>
```

## Project Structure

| Repo | Description |
|---|---|
| **[aip-spec](https://github.com/agent-interaction-labs/aip-spec)** | Protocol specification — JSON Schema, TypeScript types, spec docs |
| **[aipjs](https://github.com/agent-interaction-labs/aipjs)** | Reference SDK — tool registry, auto-inference engine, HITL security |

### SDK Packages

```
@aipjs/types      — Protocol type definitions
@aipjs/core       — Tool registry, auto-inference from DOM, event handling
@aipjs/security   — HITL modal, prompt injection sanitizer, audit trail
```

```bash
npm install @aipjs/core @aipjs/security
```

## Protocol Features

| Feature | Description |
|---|---|
| **Auto-Inference** | Zero-config DOM scanning — inputs, selects, and buttons become tools automatically |
| **Risk Classification** | Every tool is `safe` (read-only) or `high_risk` (mutation requiring HITL) |
| **HITL Enforcement** | 4 policies: `always`, `once` per session, `delegated`, `conditional` |
| **Agent Identity** | Agents introduce themselves; sites can allowlist or block |
| **Rate Limiting** | Token-bucket per tool or globally |
| **Structured Errors** | 23 error codes with retry hints, validation details |
| **Streaming** | Partial results for large datasets |
| **Multi-Page Sessions** | Cross-page state for search → detail → cart → checkout |

## Relationship to WebMCP

AIP is the **polyfill layer** for [WebMCP](https://webmachinelearning.github.io/webmcp) (W3C Community Group). When native WebMCP ships in browsers, AIP implementations drop the polyfill layer while keeping the same tool registrations and schemas.

| | WebMCP | AIP |
|---|---|---|
| Transport | Browser-native (planned) | `CustomEvent` (works now) |
| Browser support | Chrome 146+ (flag) | All modern browsers |
| Spec format | W3C CG Report | JSON Schema + TypeScript |

## Contributing

We welcome contributions! See each repo's contributing guide:

- [AIP Specification](https://github.com/agent-interaction-labs/aip-spec) — protocol design, schema changes, specification docs
- [AIP.js SDK](https://github.com/agent-interaction-labs/aipjs) — features, bug fixes, tests, documentation

Schema changes must update both `schema/draft/schema.json` (canonical) and `schema/draft/schema.ts` (TypeScript). Breaking changes require a SEP (Specification Enhancement Proposal).

## About

Agent Interaction Labs builds open protocols and tools for the agentic web. AIP is an open source project under [Apache 2.0](https://github.com/agent-interaction-labs/aip-spec/blob/main/LICENSE).
