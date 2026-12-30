# Syncraft Labs

Local-first state synchronization for TypeScript, React, and Vue. Built for offline-capable web apps without cloud lock-in.

[![npm version](https://img.shields.io/npm/v/%40syncraft-labs%2Fcore?style=flat-square&logo=npm&label=%40syncraft-labs%2Fcore)](https://www.npmjs.com/package/@syncraft-labs/core)
[![GitHub Discussions](https://img.shields.io/badge/discussions-open-2f81f7?style=flat-square&logo=github)](https://github.com/orgs/syncraftlabs/discussions)

### Packages

| Package | Description | Release |
| :--- | :--- | :--- |
| [**`@syncraft-labs/core`**](https://github.com/syncraftlabs/syncraft-labs) | Zero-dependency local-first sync engine for TypeScript, React, and Vue. | `v0.8.x` |

### Why Syncraft

- **Local-first storage:** Instant reads and writes backed by IndexedDB, syncing when connectivity is available.
- **Multi-tab consistency:** Real-time cross-tab state synchronization via `BroadcastChannel`.
- **Auditable sync queue:** Built-in outbox audit trails to inspect, replay, and debug mutations.
- **Encrypted at rest:** Native Web Crypto `AES-GCM` encryption for sensitive client-side state.
- **Zero runtime dependencies:** Strict TypeScript types with a predictable bundle footprint.

### Community & Security

- **Questions & RFCs:** Start a thread in [GitHub Discussions](https://github.com/orgs/syncraftlabs/discussions).
- **Vulnerabilities:** Report privately through our [Security Policy](https://github.com/syncraftlabs/.github/blob/main/SECURITY.md).
