# nexaflow-api

[![CI](https://github.com/arponganapati7-byte/nexaflow-api/actions/workflows/ci.yml/badge.svg)](https://github.com/arponganapati7-byte/nexaflow-api/actions/workflows/ci.yml)

Versioned OpenAPI snapshots, documentation and developer guides for the **NexaFlow** API.

This repository contains no running application. The backend
([nexaflow-backend](https://github.com/arponganapati7-byte/nexaflow-backend)) generates the
OpenAPI document from its route definitions and is the only author of the contract. This
repository stores validated snapshots of that output. Snapshots are never edited by hand.

## Status

Repository foundation. The first OpenAPI snapshot, linting and the documentation build
arrive in the next changes.

## How a contract change flows

1. Change the API in the backend and export the document with `pnpm openapi:export`.
2. Open a pull request here that updates the snapshot, the changelog and any guides.
3. Regenerate the API clients in the web and frontend repositories from the new snapshot.

## Requirements

- Node.js 24 or newer
- pnpm (the exact version is pinned in `package.json`)

## Scripts

| Command             | What it does                |
| ------------------- | --------------------------- |
| `pnpm format`       | Formats files with Prettier |
| `pnpm format:check` | Checks formatting           |
| `pnpm check`        | Runs all checks used by CI  |

## Workflow

Changes go through a feature branch and a pull request. `main` requires the CI and secret
scan checks to pass. Commits follow [Conventional Commits](https://www.conventionalcommits.org/).

## License

To be decided.
