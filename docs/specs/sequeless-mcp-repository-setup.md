# sequeless-mcp repository setup

- Status: proposed
- Repository: `sequeless/sequeless-mcp`, a TypeScript package published to npm as `@sequeless/mcp`.
- Compared with: `sequeless-template` and `sequeless-build`, read on 2026-12-10.
- Spec of the package itself: [sequeless-mcp](sequeless-mcp.md).

## Goal

`sequeless-mcp` is the first TypeScript repository in the organization. There is no TypeScript template. This page sets its boilerplate to the standard of the Maven repositories made from `sequeless-template`. It keeps the same repository settings, kinds of checks, release flow and documents.

Each Java piece has a TypeScript counterpart below. Where the tools differ, the intent stays the same.

## Repository settings

`scripts/init-repo.sh --github` in `sequeless-template` applies these settings. Apply the same ones by hand or with the same `gh` commands:

- Squash merge only. Merge commits and rebase merges are off.
- The squash commit title is the PR title, and the squash commit message is the PR body.
- Branches are deleted on merge.

Add a ruleset on `main` that requires a pull request and these checks: `CI`, `CodeQL` and `PR title`. This session could not read the settings of the existing repositories. Copy any rule they already have, such as required reviews, so the repositories stay alike.

## Files

| In `sequeless-template` | In `sequeless-mcp` |
|---|---|
| `pom.xml`, `template-core/pom.xml` | `package.json`, `package-lock.json`, `tsconfig.json`, `tsconfig.build.json` |
| `mvnw`, `.mvn/wrapper/` | `.nvmrc` and the `packageManager` field of `package.json` |
| `template-core/src/main/java/.../{api,spi,internal}` | `src/core/{api,spi,internal}`, plus `src/adapters`, `src/install` and `src/cli.ts` |
| `BoundaryRulesTest` (ArchUnit) | `.dependency-cruiser.cjs` |
| Spotless | Prettier (`.prettierrc`), ESLint (`eslint.config.js`) |
| Enforcer | `engines` in `package.json`, `npm ci` against the committed lockfile, `publint` |
| JaCoCo | Vitest coverage with the v8 provider, an `lcov` report and no threshold |
| `Makefile` | `Makefile` with the same targets |
| `commitlint.config.mjs` | the same file, unchanged |
| `.github/workflows/ci.yml`, `codeql.yml`, `pr-title.yml`, `release.yml` | the same four names, see Workflows |
| `release-please-config.json`, `.release-please-manifest.json` | the same files, with release type `node` |
| `renovate.json` | the same file with two added package rules, see Renovate |
| `sonar-project.properties` | the same file, pointed at the `lcov` report |
| `CODEOWNERS` | the same file, with `/package.json` in place of `/pom.xml` |
| `CLAUDE.md` | the same file, unchanged |
| `CONTRIBUTING.md` | the same sections, with the Node.js setup and commands |
| `README.md` | written to `docs/agents/readme-standard.md` |
| `GLOSSARY.md`, `PROVENANCE.md`, `LICENSE` (Apache 2.0) | the same files. `package.json` sets `"license": "Apache-2.0"`. |
| `docs/adr/_template.md`, `0000-record-architecture-decisions.md`, `scripts/new-adr.sh` | the same files, unchanged |
| `.editorconfig`, `.gitattributes`, `.gitignore` | the same files, adjusted for TypeScript |
| `.devcontainer/devcontainer.json` | the same file, with the Node.js feature in place of Java |
| `.github/pull_request_template.md`, `.github/ISSUE_TEMPLATE/*` | the same files, with `make verify` in place of `./mvnw verify` |
| `template-smoke.yml`, `scripts/init-repo.sh` | not needed: this repository is not a template |

## Directory layout

```text
sequeless-mcp/
  .devcontainer/devcontainer.json
  .github/
    ISSUE_TEMPLATE/bug-report.md
    ISSUE_TEMPLATE/feature-request.md
    pull_request_template.md
    workflows/ci.yml
    workflows/codeql.yml
    workflows/pr-title.yml
    workflows/release.yml
  docs/
    adr/_template.md
    adr/0000-record-architecture-decisions.md
    adr/0001-typescript-on-node-and-npm.md
  scripts/check-pack.mjs
  scripts/new-adr.sh
  src/
    core/api/
    core/spi/
    core/internal/
    adapters/http/
    adapters/mcp/
    install/
    cli.ts
  test/
    fixtures/
  .dependency-cruiser.cjs
  .editorconfig
  .gitattributes
  .gitignore
  .nvmrc
  .prettierrc
  .release-please-manifest.json
  CLAUDE.md
  CODEOWNERS
  CONTRIBUTING.md
  GLOSSARY.md
  LICENSE
  Makefile
  PROVENANCE.md
  README.md
  commitlint.config.mjs
  eslint.config.js
  package-lock.json
  package.json
  release-please-config.json
  renovate.json
  sonar-project.properties
  tsconfig.build.json
  tsconfig.json
  vitest.config.ts
```

Unit tests sit beside their source as `*.test.ts`. `test/` holds fixtures and shared helpers only.

## Toolchain

The Angular UI in `sequeless-prototype` already sets the organization's TypeScript tools. This repository uses the same major lines: npm 11 through `packageManager`, TypeScript 6, Vitest, ESLint with `typescript-eslint`, and Prettier with `printWidth` 100 and `singleQuote`.

| Concern | Choice |
|---|---|
| Runtime | Node.js. `.nvmrc` holds the Active LTS line. `engines.node` allows each LTS line still in support. |
| Package manager | npm, with the lockfile committed. CI installs with `npm ci`. |
| Modules | ES modules only: `"type": "module"`, and `module` and `moduleResolution` set to `NodeNext`. |
| Compiler | `tsc` with `strict`, `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes`. `tsconfig.build.json` emits `dist/` with declarations. No bundler. |
| Tests | Vitest, with v8 coverage written as `lcov` for Sonar. |
| Lint | ESLint flat config with the `typescript-eslint` type-checked rules. |
| Format | Prettier. |
| Boundaries | dependency-cruiser, with the rules of the package spec. |
| Package check | `publint`, and a check that `npm pack --dry-run` lists only `dist/`, `README.md`, `LICENSE` and `package.json`. |

The runtime dependencies stay few: the MCP TypeScript SDK, its schema library, a JSON-LD 1.1 processor and an RFC 6570 library. Every other package is a dev dependency.

### `package.json` essentials

```json
{
  "name": "@sequeless/mcp",
  "version": "0.0.0",
  "description": "MCP server that discovers and calls the operations of a Sequeless API through Hydra",
  "license": "Apache-2.0",
  "repository": { "type": "git", "url": "git+https://github.com/sequeless/sequeless-mcp.git" },
  "type": "module",
  "bin": { "sequeless-mcp": "dist/cli.js" },
  "files": ["dist"],
  "engines": { "node": ">=22" },
  "publishConfig": { "access": "public", "provenance": true },
  "scripts": {
    "build": "tsc -p tsconfig.build.json",
    "typecheck": "tsc --noEmit",
    "lint": "eslint .",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "boundaries": "depcruise src",
    "test": "vitest run",
    "test:coverage": "vitest run --coverage",
    "package:check": "publint && node scripts/check-pack.mjs",
    "verify": "npm run format:check && npm run lint && npm run typecheck && npm run boundaries && npm run test:coverage && npm run build && npm run package:check"
  }
}
```

The `repository` field must name this repository, because npm checks it against the provenance statement. release-please owns `version`. Never edit it by hand.

### Makefile

The targets match `sequeless-template`, so a person or an agent uses the same words in every repository.

| Target | Runs |
|---|---|
| `make help` | lists the targets |
| `make verify` | `npm ci` when `node_modules` is missing, then `npm run verify` |
| `make test` | `npm test` |
| `make fmt` | `npm run format` |
| `make new-adr title="..."` | `scripts/new-adr.sh` |

## Workflows

`pr-title.yml` in `sequeless-template` says that a workflow stays local to each repository until two repositories carry it unchanged. Then it moves to `sequeless-build`. The Node.js workflows follow that rule: they start here, and they move to `sequeless-build` as `node-ci.yml` and `node-release.yml` when a second TypeScript repository needs them.

Every workflow pins each action by commit SHA with a version comment, as the template does. Each sets the smallest `permissions` it needs.

| Workflow | Trigger | What it does |
|---|---|---|
| `ci.yml` | push to `main`, pull request to `main` | `npm ci`, then `npm run verify`. A matrix runs the version in `.nvmrc` and the lowest version that `engines` allows. |
| `codeql.yml` | push, pull request, weekly schedule | CodeQL with language `javascript-typescript`. No build step is needed. |
| `pr-title.yml` | pull request | a copy of the template file, unchanged |
| `release.yml` | push to `main` | release-please, then `npm publish` when a release was created |

### Release

`release-please-config.json`:

```json
{
  "$schema": "https://raw.githubusercontent.com/googleapis/release-please/main/schemas/config.json",
  "release-type": "node",
  "include-component-in-tag": true,
  "packages": {
    ".": { "component": "mcp", "package-name": "@sequeless/mcp", "initial-version": "0.1.0" }
  }
}
```

Tags take the form `mcp-v0.1.0`, like the component tags of the Maven repositories. The flow is the same: Conventional Commit titles, a release PR, and a release when that PR is merged.

`release.yml` has two jobs:

1. `release-please`: runs `googleapis/release-please-action` with `RELEASE_PLEASE_TOKEN`, or `GITHUB_TOKEN` when the secret is absent, as `maven-release.yml` does.
2. `publish`: runs only when the first job reports `release_created`. It checks out the release tag, runs `npm ci` and `npm run verify`, then `npm publish`. It has `id-token: write` and `contents: read`.

Publishing uses npm trusted publishing: npm trusts this repository and `release.yml` through OIDC, so no npm token is stored. npm then adds a provenance statement to each version. Set the trusted publisher in the settings of `@sequeless/mcp` on npmjs.com. npm may ask for the package to exist first. In that case an owner of the `@sequeless` npm organization publishes `0.0.0` by hand once, then sets the trusted publisher.

Merging a release PR publishes to npm. npm never allows a published version to be reused. Treat the merge like a Maven release in `sequeless-build`, and read the diff of the release PR first.

## Renovate

`renovate.json` extends the organization preset, as every repository does, and adds two package rules:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>sequeless/sequeless-build"],
  "packageRules": [
    {
      "description": "The MCP SDK is merged by a human, never automerged.",
      "matchPackageNames": ["@modelcontextprotocol/server"],
      "automerge": false
    },
    {
      "description": "Do not propose a jsonld major. It is its own issue and PR.",
      "matchPackageNames": ["jsonld"],
      "matchUpdateTypes": ["major"],
      "enabled": false
    }
  ]
}
```

`sequeless-mcp-production.md` requires both rules. The MCP SDK is young and its API moves between minor versions, so a person merges each update. A new `jsonld` major changes the one parser the package depends on, so it needs its own evidence.

The preset already automerges patch and minor updates and pins action digests. Two rules belong in the preset in `sequeless-build`, as a follow-up there:

- Group npm dev dependencies, as the preset groups Maven dependencies.
- Treat `@sequeless/**` bumps as `fix` and do not automerge them, as the preset does for `org.sequeless:**`.

## Sonar

`sonar-project.properties` sets `sonar.projectKey=sequeless-mcp`, `sonar.organization=sequeless`, `sonar.sources=src`, `sonar.exclusions=**/*.test.ts`, `sonar.tests=src`, `sonar.test.inclusions=**/*.test.ts` and `sonar.javascript.lcov.reportPaths=coverage/lcov.info`. Coverage has no threshold, as in the Maven repositories.

The template keeps this file but runs no Sonar workflow. Do the same here until the organization runs Sonar from a workflow.

## Documents

- `README.md` follows `docs/agents/readme-standard.md`. `## Use it` shows `npx @sequeless/mcp init` first, then the `.mcp.json` entry. There is no `## Modules` section, because the package is one module.
- `CONTRIBUTING.md` keeps the template's sections: Setup, Workflow, Conventional Commits, Recording a decision, Quality gates and Coverage. The Setup section names the Node.js version in `.nvmrc` and `make verify`. No registry token is needed, because the npm registry is public.
- `docs/adr/0001-typescript-on-node-and-npm.md` records why this repository is TypeScript. The reasons are the npm organization, `npx` as the install path for MCP hosts, and the MCP TypeScript SDK.
- `GLOSSARY.md` holds MCP server, Operation and Input shape, from the package spec.
- `PROVENANCE.md` says that the repository was set up from this page, with the date. It lists the files copied from `sequeless-template` and the template commit.
- `.gitignore` keeps the template's IDE, OS, secrets and agent lines, and adds `node_modules/`, `dist/` and `coverage/`.

## Done when

- `make verify` is green on a clean clone with only Node.js installed.
- `CI`, `CodeQL` and `PR title` pass on a first pull request, and the ruleset requires them.
- A first release PR, merged, publishes `@sequeless/mcp` with provenance, and the npm page shows it.
- `renovate.json` produces a Dependency Dashboard issue.

## Open questions

1. Once a second TypeScript repository exists, should this setup become a `sequeless-template-ts` template, as `sequeless-template` serves Maven?
2. Should the Node.js workflows go to `sequeless-build` now, ahead of the two-repository rule, so that they are versioned like the Maven ones?
