# Contributing to Syncraft Labs

Thanks for taking the time to contribute.

## Before Opening a Pull Request

- **Bug fixes:** Open or reference an existing issue with a minimal reproduction.
- **New features or API changes:** Start a thread in [GitHub Discussions](https://github.com/orgs/syncraft-labs/discussions) first to align on scope and keep bundle size minimal.

## Local Workflow

1. Fork the target repository and create a branch from `main` (`feat/...`, `fix/...`, `docs/...`).
2. Keep changes focused and modular. Avoid introducing third-party runtime dependencies in `@syncraft-labs/core`.
3. Add or update unit tests covering your changes, especially around IndexedDB storage, BroadcastChannel sync, outbox state, or encryption edge cases.
4. Run the test suite, typecheck, and linter locally before pushing.

## Commit & PR Conventions

Use clear, conventional commit titles:

- `feat: add outbox compaction helper`
- `fix: handle quota exceeded error in IndexedDB adapter`
- `docs: clarify AES-GCM key rotation behavior`
- `test: cover multi-tab BroadcastChannel conflict resolution`

Pull requests should explain **what** changed, **why** it is needed, and include verification notes.
