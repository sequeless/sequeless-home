# Domain Docs: Layout and Consumer Rules

## Layout

**Single-context:** Each Sequeless repo has one `GLOSSARY.md` and one `docs/adr/` directory, both at its root. `sequeless-prototype` also keeps an older DR-NN decision log; its own `docs/agents/domain.md` covers that.

### Locations

- **Glossary**: `GLOSSARY.md` (root)
- **Architecture Decision Records**: `docs/adr/` (root)

## Consumer rules

Skills and agents reading domain docs follow these rules:

1. **Glossary first**: Always read `GLOSSARY.md` before an ADR. The glossary defines the terms.
2. **One glossary**: Each repo has one glossary for the whole repo.
3. **ADR structure**: Each ADR is a Markdown file in `docs/adr/` with a kebab-case name (e.g., `0001-event-sourcing.md`). Use the Nygard format of the template file in that repo's `docs/adr/`. Status values: proposed, accepted or superseded.
4. **Linking**: ADRs may reference each other. Use relative links (e.g., `[0002](0002-caching-strategy.md)`).

## For humans

Edit `GLOSSARY.md` to define domain terms and concepts. Create ADRs in `docs/adr/` to record decisions about architecture, tech choices, and design trade-offs. The skills read these files to learn the project language and reasons.
