# Shadow Software Platform

**Event-sourced developer infrastructure, harness-agnostic AI agent Systems of Record, and real-time multi-tenant SSE control planes.**

[Official Portal](https://shadow-software-platform.github.io/) · [Number One Docs](https://shadow-software-platform.github.io/numberone/) · [npm (`@shadow-software-platform/numberone`)](https://www.npmjs.com/package/@shadow-software-platform/numberone)

---

## Open-Source Projects

| Repository | Description | License | Links |
| --- | --- | --- | --- |
| [**`numberone`**](https://github.com/Shadow-Software-Platform/numberone) | Harness-agnostic, event-sourced authoritative workspace curator & System of Record (`n1`) with BMAD Party Mode Bridge Crew, Living Whitepaper sync, and MCP integration. | `AGPL-3.0` | [Website & Docs](https://shadow-software-platform.github.io/numberone/) · [npm](https://www.npmjs.com/package/@shadow-software-platform/numberone) |
| [**`numberone-bridge`**](https://github.com/Shadow-Software-Platform/numberone-bridge) | Event-sourced, non-blocking aggregation bridge, real-time SSE control plane, and `bridge-main-viewer` for Number One (`n1`) streams — grouped by Tenant, Group, and Owner with hierarchical RBAC. | `AGPL-3.0` | [Repository](https://github.com/Shadow-Software-Platform/numberone-bridge) |

## Engineering Pillars

- **Deterministic Event Sourcing:** Cryptographically hash-chained journals (`.numberone/`) that preserve decisions, lessons learned, directives, and proof artifacts across sessions and AI harnesses.
- **Harness-Agnostic Interoperability:** Works across CLI, MCP servers, and local developer workflows without vendor lock-in.
- **Multi-Tenant Real-Time Observability:** Non-blocking Server-Sent Events (SSE) aggregation with strict Tenant / Group / Owner RBAC isolation.
- **Hardened Supply Chain:** SHA-256 pinned Alpine container builds, CodeQL SAST, Dependency Review, and non-root read-only container execution.

## Quick Start (`Number One`)

```bash
npm install -g @shadow-software-platform/numberone
n1 --help
```

---

*Shadow Software Platform (`github.com/Shadow-Software-Platform`) — maintained by [@onimurasame](https://github.com/onimurasame).*