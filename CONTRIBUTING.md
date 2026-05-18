# Contributing to WhisperQueue

Thanks for your interest. Bug reports, fixes, and feature contributions are all welcome.

## Where to Start

- **Bug reports / feature requests** — open an issue in the relevant repository
- **Questions / discussion** — join the [Discord](https://discord.gg/QK4hMAtm)
- **Email** — [whisperqueue@axmdev.app](mailto:whisperqueue@axmdev.app)

## Repositories

| Repo | Purpose |
|---|---|
| [`whisperqueue-api`](https://github.com/WhisperQueue/whisperqueue-api) | Core server |
| [`whisperqueue-ts`](https://github.com/WhisperQueue/whisperqueue-ts) | TypeScript SDK |
| [`whisperqueue-site`](https://github.com/WhisperQueue/whisperqueue-site) | Documentation site |

## Development Setup

### whisperqueue-api

Requires [Bun](https://bun.sh) >= 1.2 and Docker with the NVIDIA Container Toolkit.

```bash
git clone https://github.com/WhisperQueue/whisperqueue-api.git
cd whisperqueue-api
bun install       # also installs git hooks via lefthook
cp .env.example .env
bun dev
```

### whisperqueue-ts

Requires [Bun](https://bun.sh) >= 1.2.

```bash
git clone https://github.com/WhisperQueue/whisperqueue-ts.git
cd whisperqueue-ts
bun install
bun test
```

## Submitting Changes

1. Fork the repository and create a branch from `main`
2. Make your changes
3. Ensure all checks pass: `bun check && bun test`
4. Commit using [Conventional Commits](https://www.conventionalcommits.org): `feat:`, `fix:`, `chore:`, etc.
5. Open a pull request against `main`

Git hooks run automatically on commit — they lint and type-check your staged files.

## Code Standards

- **TypeScript** — strict mode, no `any`, proper types always
- **Formatter / linter** — [Biome](https://biomejs.dev) (runs automatically via git hook)
- **Commits** — Conventional Commits, enforced via commitlint
- **Tests** — all changes should include or update tests

## Reporting Security Issues

Do not open a public issue for security vulnerabilities. See [SECURITY.md](SECURITY.md).
