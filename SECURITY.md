# Security Policy

Because Syncraft Labs packages handle client-side persistence, synchronization outboxes, and AES-GCM encryption at rest, security issues are treated with high priority.

## Supported Versions

Only the latest minor release line receives security patches.

| Version | Supported |
| :--- | :--- |
| `0.8.x` | Yes |
| `< 0.8.0` | No |

## Reporting a Vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

Use GitHub's Private Vulnerability Reporting feature on the affected repository:

- Go to the repository's **Security** tab and click **Report a vulnerability** (`https://github.com/syncraft-labs/syncraft-labs/security/advisories/new`).

Please include:
1. Affected package and version.
2. Clear reproduction steps or a minimal proof of concept.
3. Potential impact (e.g., plaintext leak, key handling flaw, outbox tampering, XSS/storage vector).

## Response Timeline

- **Acknowledgment:** within 72 hours.
- **Triage & Assessment:** within 7 days.
- **Fix & Disclosure:** coordinated privately before a public advisory and npm release are published.
