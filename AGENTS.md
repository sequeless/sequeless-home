# Sequeless Home

Start here for work on any Sequeless repo. This repo holds the guidance that is
true across all of them. Each repo keeps its own glossary, ADRs and commands.

## Shared guidance

- Issues live in each repo's GitHub Issues. See `docs/agents/issue-tracker.md`.
- Design: hexagonal architecture, minimal and modular, open to evolution.
  See `docs/agents/design-preferences.md`. A repo's own copy, where it has one, wins.
- Domain docs: the system glossary is `GLOSSARY.md` in this repository. A repo can
  have its own `GLOSSARY.md` for the terms that only it uses. Read the system glossary,
  then the repo glossary, then the ADRs in `docs/adr/`. See `docs/agents/domain.md`.
- READMEs follow `docs/agents/readme-standard.md`.
- Cross-repo specs live in `docs/specs/`. `docs/specs/hydra.md` covers how the API uses Hydra and JSON-LD.

## Other Repos

Each repo sits beside this one. Read a repo's `CLAUDE.md` and `CONTRIBUTING.md`
before changing it.

- sequeless-prototype (the full system prototype the modules were extracted from): `../sequeless-prototype`. Clone from git@github.com:sequeless/sequeless-prototype.git if missing. Read its `CLAUDE.md`, then `docs/agents/handoff.md`.
- sequeless-build (parent POM, reusable workflows, Renovate preset and BOM): `../sequeless-build`. Clone from git@github.com:sequeless/sequeless-build.git if missing. Read its `CLAUDE.md` before touching a release: merging a release PR publishes and cannot be undone.
- sequeless-template (template for new Sequeless repos): `../sequeless-template`. Clone from git@github.com:sequeless/sequeless-template.git if missing.
- sequeless-kernel (identity and value types shared by every module): `../sequeless-kernel`. Clone from git@github.com:sequeless/sequeless-kernel.git if missing.
- sequeless-ontology (the domain ontology model): `../sequeless-ontology`. Clone from git@github.com:sequeless/sequeless-ontology.git if missing. It has no `CLAUDE.md`; read `CONTRIBUTING.md`.
- sequeless-filter (filter DSL module): `../sequeless-filter`. Clone from git@github.com:sequeless/sequeless-filter.git if missing. It has no `CLAUDE.md`; read `CONTRIBUTING.md`.
- sequeless-expression (sandboxed JEXL evaluation behind the ExpressionPort SPI): `../sequeless-expression`. Clone from git@github.com:sequeless/sequeless-expression.git if missing.
- sequeless-query (query side: Browse, Read and index preparation): `../sequeless-query`. Clone from git@github.com:sequeless/sequeless-query.git if missing.
- sequeless-store (command side: object state, outbox, validation and the Postgres adapter): `../sequeless-store`. Clone from git@github.com:sequeless/sequeless-store.git if missing.
- sequeless-automation (runtime ingress, timers, trigger evaluator and actions): `../sequeless-automation`. Clone from git@github.com:sequeless/sequeless-automation.git if missing.
- sequeless-knowledge (read-only knowledge deduction over Sequeless data): `../sequeless-knowledge`. Clone from git@github.com:sequeless/sequeless-knowledge.git if missing.
- sequeless.github.io (the organization's GitHub Pages site): `../sequeless.github.io`. Clone from git@github.com:sequeless/sequeless.github.io if missing.
- learn (the Learn course, a crash course on the ideas behind Sequeless, served at https://sequeless.org/learn/): `../learn`. Clone from git@github.com:sequeless/learn.git if missing. It is a Jekyll site. Read its `AGENTS.md` before changing it.
