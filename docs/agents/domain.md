# Domain Docs: Layout and Consumer Rules

## Layout

**Two levels:** The system glossary defines the terms that more than one repo uses. A repo can have its own glossary for the terms that only it uses. Each repo has one `docs/adr/` directory at its root. `sequeless-prototype` also keeps an older DR-NN decision log; its own `docs/agents/domain.md` covers that.

### Locations

- **System glossary**: `GLOSSARY.md` in `sequeless-home` (root)
- **Repository glossary**: `GLOSSARY.md` (root), optional
- **Architecture Decision Records**: `docs/adr/` (root)

`sequeless-home` has the system glossary and no repository glossary.

## Consumer rules

Skills and agents reading domain docs follow these rules:

1. **System glossary first**: Read the system glossary in `sequeless-home` first. It defines the terms that more than one repo uses.
2. **Repository glossary second**: Then read the repo's `GLOSSARY.md`, if it has one. It defines the terms that only this repo uses.
3. **ADRs last**: Then read the ADRs in `docs/adr/`.
4. **No second definition**: A repository glossary must not define a system term again. It can link to that term with its full URL, for example `https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#automation`. A relative link cannot reach another repo.
5. **ADR structure**: Each ADR is a Markdown file in `docs/adr/` with a kebab-case name (e.g., `0001-event-sourcing.md`). Use the Nygard format of the template file in that repo's `docs/adr/`. Status values: proposed, accepted or superseded.
6. **Linking**: ADRs may reference each other. Use relative links (e.g., `[0002](0002-caching-strategy.md)`).

## For humans

Edit the system glossary in `sequeless-home` to define terms that more than one repo uses. Edit a repo's `GLOSSARY.md` to define terms that only that repo uses. Create ADRs in `docs/adr/` to record decisions about architecture, tech choices, and design trade-offs. The skills read these files to learn the project language and reasons.
