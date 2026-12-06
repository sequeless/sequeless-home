# README standard

Every README in the sequeless org follows this layout. Leave out a section that does not apply. Keep the section names and their order. A repo can add one section for its own content, such as `## Public contracts`. Place that section after `## Use it` and before `## Status`.

## Layout

1. `# <repo-name>`: the exact repository name.
2. Summary: one to three sentences. Say what the repo is and what it does. Name the artifact type, such as a Java library, a Spring Boot starter, a GitHub template or a Jekyll site.
3. `## Use it`: who uses the repo and how. For a published library, give one dependency snippet. Write `VERSION` inside the version tags, for example `<version>VERSION</version>`, so that the XML stays valid. Point to the Status section for the version. Leave out this section when the repo publishes nothing.
4. `## Modules`: a table with the columns `Module` and `Purpose`. Link each module to its directory. Use this section only when the repo has more than one module.
5. `## Status`: the maturity (for example, pre-1.0), where the artifacts are published and where the versions come from. Put version numbers only in this section. When the repo has `.release-please-manifest.json`, name it as the source of the versions.
6. `## Build and test`: the prerequisites (for example, JDK 25 and the Maven wrapper), then one `bash` block. The first command builds and verifies the repo.
7. `## Documentation`: links to `docs/`, `GLOSSARY.md`, the architecture decision records and `CONTRIBUTING.md`. Include only the links whose files exist.
8. `## Related repositories`: one bullet for each repo this one uses or serves. Write each bullet as `` `sequeless-<name>`: one line on the relationship ``.
9. `## License`: one line that links `LICENSE`. Leave out this section when the repo has no `LICENSE` file.

## Rules

- Write short sentences. Each sentence has at most 25 words. Use the active voice. Do not use contractions or em dashes. Follow the style of `docs/` in sequeless-prototype.
- Check every version, module name, command, path and link against the repo at the time of the change. Use the POM, the manifest or the file tree as the source. Do not state a fact that you cannot check.
- Do not delete a fact to make the README shorter. Move reference detail to a page under `docs/`, and link to it from the README.
- Put the contributor process in `CONTRIBUTING.md`. The README is for people who use the repo.
- Do not write session IDs, model names, personal paths or `@` mentions.
