# Git Learning Project

A small learning repo for Git, GitHub and basic front-end workflows: a Vite + React app with tests, CI, Git hooks and reusable AI-agent instructions. Kept simple and beginner-friendly.

**[Open interactive walkthrough](docs/architecture/walkthrough.html)** · Try the browser exercises or follow a change through pull-request checks.
On GitHub, select **Download raw file** (the down arrow), open the saved HTML in your browser and press **Play**. From a checkout, open `docs/architecture/walkthrough.html` directly. It runs offline.

## Quick start

```
pnpm install
pnpm run dev
```

Checks you can run locally:

| Command | Runs |
| --- | --- |
| `pnpm test` | Unit and component tests (Vitest) |
| `pnpm run test:e2e` | Browser tests (Playwright) |
| `pnpm run lint` | ESLint |
| `pnpm run build` | Production build |

## What is in here

- A Vite + React app (`src/`) with math helpers and a GraphQL-style demo.
- Tests: Vitest in `test/`, Playwright in `playwright-tests/`.
- GitHub Actions for CI, CodeQL, secret scanning, Snyk dependency scanning, SonarQube source analysis, and Telegram notifications, plus Dependabot, in `.github/`.
- Husky Git hooks in `.husky/`.
- Project AI guidance in AGENTS.md and [shared skill setup](docs/skills/README.md).

## How the examples work

Follow two numbers through React, see why the GraphQL preview works locally, and trace the checks that run on a pull request.

[Architecture notes and sources](docs/architecture/README.md)

<details>
<summary>Static architecture diagram</summary>

<img src="docs/architecture/overview.svg" width="580" alt="React uses five math helpers and local GraphQL demo objects. Pull request checks exercise the modules and the rendered page.">
</details>

## Documentation

Detailed docs are in [docs/](docs/README.md), organised by repo area with a separate section for cross-cutting learning notes:

- [Function helpers](docs/src/function/README.md)
- [GraphQL demo](docs/src/graphql/README.md)
- [Unit tests](docs/test/README.md)
- [E2E tests](docs/playwright-tests/README.md)
- [GitHub setup: CI, Telegram notifications, Dependabot, templates](docs/.github/README.md)
- [Git hooks](docs/.husky/README.md)
- [Skills](docs/skills/README.md)
- [Learning tracker](docs/learning/README.md)

## Contributing

Branch from `dev`, name it `<type>/<short-description>`, and open a PR. Commit messages must start with your git username, see [Git hooks](docs/.husky/README.md).
