# Specification: sequeless.org namespace, shared glossary and Vocabulary page

- Status: proposed.
- Repositories: sequeless-ontology, sequeless-query, sequeless-store, sequeless-automation, sequeless-build, sequeless-prototype, sequeless-home and sequeless.github.io.
- Language: this specification uses ASD-STE100 Simplified Technical English. Technical names, such as file names, IRIs and Java types, stay as they are.
- Source: the facts in this specification come from these commits. Nobody ran a build, a test or a server for this specification.

| Repository | Commit |
|---|---|
| sequeless-ontology | `3e78383` |
| sequeless-query | `3276ae1` |
| sequeless-store | `4407553` |
| sequeless-automation | `5deaa45` |
| sequeless-build | `54ab205` |
| sequeless-prototype | `4ac9c2e` |
| sequeless-home | `63613be` |
| sequeless.github.io | `cf0ae6b` |

## Goal

This specification has three parts:

1. Part A changes the Sequeless IRIs from `https://sequeless.dev/` to `https://sequeless.org/`.
2. Part B moves the system glossary from sequeless-prototype to sequeless-home.
3. Part C adds a Vocabulary page for the `sq:` terms to the site at sequeless.org.

When the work is complete, these conditions are true:

- No file in a Sequeless repository contains `sequeless.dev`, except the records of Rule A3.
- When a person opens `https://sequeless.org/ns/meta` in a browser, the browser shows the Vocabulary page.
- All repositories find the system terms in one file: `GLOSSARY.md` in sequeless-home.

## Reasons

- sequeless.org is the domain of the GitHub Pages site of the organization. The `CNAME` file in sequeless.github.io sets it.
- No repository configures a site at sequeless.dev. Thus the IRIs of the `sq:` terms do not open a page now.
- When an IRI opens a page, a person or a client can find the meaning of a term from its IRI.
- The system terms apply to all repositories. sequeless-prototype is one application, so the glossary must not stay there.

## Decisions

- **D1.** Change all IRIs under `https://sequeless.dev/`. Keep the path after the domain. For example, `https://sequeless.dev/ns/meta#label` becomes `https://sequeless.org/ns/meta#label`.
- **D2.** Do not keep the old IRIs as aliases. All Sequeless modules are before version 1.0, so a breaking change is permitted.
- **D3.** Change the stored ontology documents with one Flyway migration in sequeless-store. The migration changes only the `sq:` IRI, `https://sequeless.dev/ns/meta`. Tenant namespaces are tenant data, so the migration does not change them.
- **D4.** The Vocabulary page has the permalink `/ns/meta/`. Thus the namespace IRI opens the page, and each term IRI opens the row of that term.
- **D5.** The page shows the terms from a data file, `_data/vocabulary.yml`. The Docs page uses the same method with `_data/modules.yml`.
- **D6.** Copy the glossary into sequeless-home without a change to the text. Correct the differences between the glossaries in a different unit of work.

If the owner does not agree with a decision, change this section before the work starts.

## Part A: the namespace

### Scope

At the commits above, these files contain `sequeless.dev`:

| Repository | Files | In `src/main` |
|---|---|---|
| sequeless-ontology | 20 | 9 |
| sequeless-query | 1 | 1 |
| sequeless-store | 9 | 2 |
| sequeless-automation | 2 | 0 |
| sequeless-prototype | 97 | 9 |

The IRIs are in these groups:

| IRIs | What they identify | Main code |
|---|---|---|
| `https://sequeless.dev/ns/meta` and `https://sequeless.dev/ns/meta#` | The `sq:` vocabulary. sequeless-ontology owns it. | sequeless-ontology: `ImportResolver.java` (`SQ_META_IRI`), `SqVocabulary.java`, `sq-schema.ttl`, `sq-behaviour.ttl` |
| `https://sequeless.dev/ns/query#state` | The state field of the Query side. | sequeless-query: `StateField.java` (`StateField.IRI`, a public API constant) |
| `https://sequeless.dev/ns/api#` | The JSON-LD terms of the REST API. | sequeless-prototype: `TypeContexts.java`, `JsonLdDecorator.java`, `JsonLdTurtleConverter.java`, `VocabularyCatalogue.java` |
| `https://sequeless.dev/problems/<slug>` | The problem types in `application/problem+json` responses. | sequeless-prototype: `ApiExceptionAdvice.java`, `OntologyApiExceptionAdvice.java`, `ExpressionErrorAdvice.java`, `JsonLdNotAcceptableAdvice.java`, and `PROBLEM_PREFIX` in `sequeless-ui/projects/core-api/src/lib/errors/api-error.ts` |
| `https://sequeless.dev/ns/ref#` and the other test namespaces | Fixtures and tests. | sequeless-ontology: `ontology-testfixtures`. sequeless-store: `store-testkit`. The tests of each repository. |

### Rules

- **A1.** Replace the text `https://sequeless.dev/` with `https://sequeless.org/`. Also replace `http://sequeless.dev/` in `rule-inspector.spec.ts` in sequeless-ui. Do not change other text.
- **A2.** A change to a public IRI is a breaking change. Use the commit type `feat!:`, so that release-please makes a new minor version.
- **A3.** Do not change the records of finished work. These are `docs/specs/` and `docs/extraction/` in sequeless-prototype, the ADRs and the `CHANGELOG.md` files. They tell what was true at that time.
- **A4.** Change the documents that tell the current state. In sequeless-prototype, these are `docs/architecture/sq-vocabulary.md`, `docs/architecture/derived-properties.md` and `docs/overview/contracts/rest-api.md`.
- **A5.** An ontology document can import the old IRI after the change. Then `OntModelBuilder` gives an `ERROR` `OntologyIssue`. The message of that issue must give the new IRI.

### Steps

Do the steps in this order. Start a step only after the release of the step before it.

1. sequeless.github.io: Do Part C. Then the new namespace IRI opens a page before code uses it.
2. sequeless-ontology:
   1. Change `SQ_META_IRI`, `SqVocabulary.java`, `sq-schema.ttl` and `sq-behaviour.ttl`.
   2. Change the fixtures in `ontology-testfixtures` and the tests in `schema-contract`.
   3. Add the message of Rule A5. Add a test that imports the old IRI and expects that message.
   4. Merge the release PR. The release makes new versions of `ontology-jena-adapter` and `ontology-testfixtures`.
3. sequeless-query: Change `StateField.IRI`. Merge the release PR of `query-field`.
4. sequeless-store:
   1. Change `Fixtures.java` and `unknown-plugin.ttl` in `store-testkit`, and change the tests.
   2. Add the next Flyway migration, `V13`, to the Command set in `store-postgres-jsonb-adapter`.
   3. In `sq_ontology_document.content`, the migration changes `https://sequeless.dev/ns/meta` to `https://sequeless.org/ns/meta`.
   4. If `PostgresMigrationFrozenSetsTest` needs a new frozen migration set, add it.
   5. Merge the release PR.
5. sequeless-automation: Change the two tests in `automation-core`. This change does not need a release.
6. sequeless-build: Change the BOM to the new versions of steps 2 to 4. Read `CLAUDE.md` first: you cannot undo a merged release PR.
7. sequeless-prototype:
   1. Change the version of the BOM.
   2. Change the main code in the table above.
   3. Copy `reference.ttl` from the released `ontology-testfixtures`. `OntologyFixtureDriftTest` compares the two files byte for byte.
   4. Change the tests and the documents of Rule A4.

### Checks

1. In each repository, run its gate. For sequeless-prototype, the gate is `mvn spotless:apply && mvn -B -Prelease verify`.
2. In each repository, run `grep -rIl 'sequeless\.dev' --exclude-dir=.git .`. Make sure that it finds only the files of Rule A3.
3. Put an ontology document from before the change in the database. Start sequeless-prototype. Make sure that the migration changes the document and that the document loads.

## Part B: the glossary

### Rules

These rules replace the layout rules in `docs/agents/domain.md` in sequeless-home:

- **B1.** The system glossary is `GLOSSARY.md` in sequeless-home. It defines the terms that more than one repository uses.
- **B2.** A repository can have its own `GLOSSARY.md` for terms that only it uses. It must not define a term of the system glossary again. It can link to that term.
- **B3.** Read the system glossary first. Then read the glossary of the repository, then its ADRs.

### Steps

1. sequeless-home:
   1. Copy `GLOSSARY.md` from sequeless-prototype at `4ac9c2e` to the root of sequeless-home. Do not change the text.
   2. Change `docs/agents/domain.md`. Use Rules B1 to B3.
   3. Change the "Domain docs" item in `AGENTS.md`. It must say that the system glossary is `GLOSSARY.md` in this repository.
   4. In the sequeless-prototype item of `AGENTS.md`, remove the sentence about its `GLOSSARY.md`.
2. sequeless-prototype, after step 1 is on `main`:
   1. Remove `GLOSSARY.md`.
   2. Change the glossary link in `sequeless-ui/README.md`, `sequeless-ui/projects/objects/README.md` and `sequeless-ui/projects/ontology/README.md`. The new target is `https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md`.
   3. In `docs/overview/ontology.md`, change the four section links to the same file. Keep the line references such as `GLOSSARY.md:9-10`. The page says that they refer to commit `df7cb6b`.
   4. Change `CLAUDE.md` and `docs/agents/domain.md`. They must refer to the system glossary in sequeless-home.

### Checks

1. In sequeless-prototype, run `grep -rn 'GLOSSARY.md' --exclude-dir=.git --exclude-dir=node_modules .`. Make sure that each result links to sequeless-home or is a file of Rule A3.
2. On GitHub, open these anchors in `GLOSSARY.md` of sequeless-home: `#ontology-and-what-is-compiled-from-it`, `#reading-and-changing-state`, `#automation` and `#expressions`. Make sure that each anchor opens its section.

## Part C: the Vocabulary page

### Files

All files are in sequeless.github.io.

| Path | Action |
|---|---|
| `_data/vocabulary.yml` | New. One entry for each declared `sq:` term. |
| `vocabulary.md` | New. The page, with `layout: page`, `title: Vocabulary` and `permalink: /ns/meta/`. |
| `docs.html` | Change. Add a second card to the `APIs` section. |
| `_layouts/default.html` | Change. The Docs item of the navigation is also active on `/ns/meta/`. |
| `README.md` | Change. Say that the Vocabulary page is the namespace document of `sq:`. |

### Content

Each entry in `_data/vocabulary.yml` has these keys:

| Key | Value |
|---|---|
| `term` | The local name, for example `label`. |
| `group` | `Schema` or `Behaviour`. |
| `kind` | The RDF type, for example `owl:AnnotationProperty`. |
| `applies_to` | The domain of the term. |
| `value` | The range of the term. |
| `default` | The value when the term is not there. Leave it empty if the term has no default. |
| `meaning` | One or two sentences. |

The page has these sections, in this order:

1. A summary of two or three sentences. `sq:` is a small annotation vocabulary on top of OWL. It gives the data that the application shows and enforces, and that OWL cannot give.
2. The namespace IRI `https://sequeless.org/ns/meta#`, the prefix `sq:` and the import `owl:imports <https://sequeless.org/ns/meta>`.
3. One table for the Schema terms and one table for the Behaviour terms. The `id` of each row is the local name of its term. Thus `https://sequeless.org/ns/meta#label` opens the row of `sq:label`.
4. Links to `sq-schema.ttl` and `sq-behaviour.ttl` in sequeless-ontology, and to the system glossary in sequeless-home.

### Rules

- **C1.** Show only the terms that `sq-schema.ttl` and `sq-behaviour.ttl` declare. At `3e78383`, `sq-schema.ttl` declares 42 terms and `sq-behaviour.ttl` declares 33 terms.
- **C2.** Do not show `sq:permission`. `sq-vocabulary.md` in sequeless-prototype plans it, but no Turtle file declares it.
- **C3.** Get the meaning and the default of each term from `rdfs:comment` in the Turtle files and from `sq-vocabulary.md`. Write the text again in ASD-STE100.
- **C4.** Do not show the Java types. `sq-vocabulary.md` in sequeless-prototype keeps the map from terms to Java types.
- **C5.** The new card on the Docs page has the label "Read the page" and the title "The sq: vocabulary". Its text is: "The terms that an Ontology author uses to add labels, facets, state machines and automation to OWL types."

### Checks

1. Run `bundle exec jekyll build`. Make sure that it completes without errors.
2. Run `bundle exec jekyll serve`. Open `/ns/meta/#label`. Make sure that the browser shows the row of `sq:label`.
3. Make sure that the page has 75 rows: one row for each `sq:` subject in the two Turtle files.
4. After the merge, open `https://sequeless.org/ns/meta` without the last slash. Make sure that GitHub Pages opens the page.

## Out of scope

- Correct the differences between the system glossary and the glossaries of sequeless-store and sequeless-automation. These are the terms "Business object", "Store event" and "Side effect".
- Move `sq-vocabulary.md` from sequeless-prototype to sequeless-ontology.
- Add pages for the `ns/api#` and `ns/query#` IRIs.
- Add a test that compares `_data/vocabulary.yml` with the Turtle files.
- Send Turtle from the namespace IRI. GitHub Pages cannot select the format from the `Accept` header.

## Open items for the owner

1. Does the organization own the domain sequeless.dev? If yes, redirect it to sequeless.org. If no, a different person can buy it and serve content at the old IRIs.
2. Agree to D2 and D3, or select a different method before Part A starts.
