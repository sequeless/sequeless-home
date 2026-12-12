# Specification: a GitHub Pages site that teaches RDF

- Status: proposed.
- Repositories: a new repository, `learn-rdf`, and sequeless.github.io.
- Language: this specification uses ASD-STE100 Simplified Technical English. Technical names, such as file names, IRIs and Java types, stay as they are.
- Source: the facts in this specification come from these commits. Nobody ran a build, a test or a server for this specification.

| Repository | Commit |
|---|---|
| sequeless-home | `b0e40b9` |
| sequeless.github.io | `b803158` |
| sequeless-ontology | `6b52ded` |
| sequeless-store | `4407553` |
| sequeless-prototype | `4ac9c2e` |
| sequeless-template | `4a1fce3` |

## Goal

Make a new GitHub Pages site that teaches RDF. The site starts from zero knowledge. Each lesson teaches one RDF idea and then shows where Sequeless uses that idea.

When the work is complete, these conditions are true:

- `https://sequeless.org/learn-rdf/` opens the home page of the site.
- The site uses the brand kit of sequeless.org: the same stylesheet, fonts, colours and brand mark.
- A reader who completes the lessons can read the reference ontology `reference.ttl` in sequeless-ontology and tell what each part does in Sequeless.
- The site of sequeless.org links to the new site, and the new site links back.

## Reasons

- The site of sequeless.org tells people what Sequeless does. It does not teach RDF. The FAQ on `why-ontologies-for-ai.md` says that an Ontology author must write OWL and SHACL, and it gives RDF only one sentence.
- An Ontology is Turtle. Thus an author must know triples, IRIs, OWL classes and SHACL shapes before the author can define a type.
- The RDF ideas are general, but Sequeless uses them in specific ways. For example, Sequeless keeps objects in PostgreSQL, not in a triple store. A general tutorial does not tell these facts.
- A separate repository keeps the teaching pages out of the product site. Each site can change at its own speed.

## Decisions

- **D1.** The repository is `sequeless/learn-rdf`. GitHub Pages serves it as a project site under the custom domain of the organization site. Thus the URL is `https://sequeless.org/learn-rdf/`. No new DNS record is necessary.
- **D2.** The site is a Jekyll site that GitHub Pages builds. It uses the same `Gemfile` as sequeless.github.io: the `github-pages` gem and `webrick`. It uses the same plugins: `jekyll-feed`, `jekyll-seo-tag` and `jekyll-sitemap`.
- **D3.** Do not copy the stylesheet. The layout loads `https://sequeless.org/assets/css/sequeless.css` with an absolute URL. The first line of that file says that other sites under sequeless.org can load it. Thus one change to the brand changes both sites.
- **D4.** Do not use `remote_theme` with sequeless.github.io. That repository is not a theme. Its layout links the navigation with `relative_url`, so under the base URL `/learn-rdf` each link opens a page that does not exist.
- **D5.** Copy the brand mark SVG and the structure of the header from `_layouts/default.html` of sequeless.github.io. Change the navigation to the lesson links of the new site. The brand link opens `https://sequeless.org/`.
- **D6.** Put the styles that only the lessons use in `assets/css/learn.css`. These styles use only the CSS variables of `sequeless.css`, such as `--brand-600` and `--ink-700`. They declare no new colour, font or radius.
- **D7.** Do not start the repository from sequeless-template. That template makes a Maven repository with a JDK, a parent POM and release workflows. A Jekyll site needs none of these.
- **D8.** Each lesson has two parts in this order: "The idea", then "In Sequeless". The second part names the module, the file or the endpoint that uses the idea, and links to it.
- **D9.** All examples use the prefixes and the types of `reference.ttl` in sequeless-ontology, such as `ex:Task` and `ex:WorkItem`, or the `ex:Order` example of the product site. Thus a reader sees the same examples on both sites.
- **D10.** Write the lessons in plain English, with the rules of `docs/agents/readme-standard.md`: sentences of 25 words or fewer, the active voice, no contractions and no em dashes.

If the owner does not agree with a decision, change this section before the work starts.

## Files

All files are in the new repository, except where the table says sequeless.github.io.

| Path | Action |
|---|---|
| `_config.yml` | New. `title: Learn RDF with Sequeless`, `url: "https://sequeless.org"`, `baseurl: "/learn-rdf"`, `github_org: "https://github.com/sequeless"`, `site_home: "https://sequeless.org"`, the plugins of D2 and the `exclude` list of sequeless.github.io. |
| `Gemfile` | New. A copy of the `Gemfile` of sequeless.github.io. |
| `.gitignore` | New. A copy of the `.gitignore` of sequeless.github.io. |
| `_layouts/default.html` | New. The header of D5, the stylesheet of D3, then `assets/css/learn.css`. |
| `_layouts/lesson.html` | New. It extends `default`. It shows the lesson number, the title, the content, and the links to the previous and the next lesson. |
| `_data/lessons.yml` | New. One entry for each lesson, in order: `slug`, `title` and `summary`. The home page and the lesson links read this file. |
| `index.html` | New. The home page. |
| `lessons/*.md` | New. One file for each lesson in the next section. |
| `glossary.md` | New. The RDF terms that the lessons use. It links to the system glossary for the Sequeless terms. |
| `assets/css/learn.css` | New. The styles of D6. |
| `404.html` | New. The same page as in sequeless.github.io. |
| `README.md` | New. It follows `docs/agents/readme-standard.md` in sequeless-home. |
| `CLAUDE.md` and `AGENTS.md` | New. `CLAUDE.md` contains `@AGENTS.md`. `AGENTS.md` says to start at sequeless-home, and gives the rules of D3, D6, D8 and D10. |
| sequeless.github.io: `docs.html` | Change. Add a section "Learn" with one card. The label is "Read the lessons", the title is "Learn RDF", and the text is "Triples, IRIs, OWL and SHACL, and where Sequeless uses each one." |
| sequeless.github.io: `why-ontologies-for-ai.md` | Change. In the answer to "Do I need to know OWL or RDF?", add a link to the new site. |
| sequeless-home: `AGENTS.md` | Change. Add `learn-rdf` to the list of other repositories. |

## Lessons

The site has these lessons, in this order. Each row gives the facts that the "In Sequeless" part must tell.

| No. | Slug | The idea | In Sequeless |
|---|---|---|---|
| 1 | `triples` | A fact is a triple: a subject, a predicate and an object. A set of triples is a graph. | The hero of the product site shows the triple `ex:Order42`, `ex:total`, `129.00`. Sequeless keeps each object as a row in PostgreSQL, not as triples in a triple store. It makes triples when it needs them (lessons 4 and 6). |
| 2 | `iris-and-prefixes` | An IRI names a thing everywhere. A prefix makes an IRI short. A literal has a datatype, such as `xsd:decimal`. | The `sq:` namespace is `https://sequeless.org/ns/meta#`, and its page is `/ns/meta/`. Each property has an IRI. Facets are keyed by property IRI. During validation an object becomes `urn:uuid:<id>`. |
| 3 | `turtle` | Turtle is a text syntax for triples. It has prefixes, `a`, `;` and `,`, and blank nodes in `[ ]`. | An Ontology is a Turtle document. `POST /ontology` with `text/turtle` imports it, and the export returns Turtle. Use a short part of `reference.ttl` as the example. |
| 4 | `json-ld` | JSON-LD is JSON that is also RDF. A context maps each short JSON key to an IRI. | Each object type has a Context document, served as `application/ld+json`. An object response is plain JSON and JSON-LD at the same time. A client that asks for `text/turtle` gets the same data as Turtle: `JsonLdTurtleConverter` writes it with Jena. |
| 5 | `rdfs-and-owl` | RDFS and OWL describe types: `owl:Class`, `rdfs:subClassOf`, properties, and restrictions such as `owl:maxCardinality`. A reasoner adds the facts that follow from the axioms. | The Jena adapter in sequeless-ontology compiles the classes into the Schema. In `reference.ttl`, `ex:Task` is a subclass of `ex:WorkItem`, and `owl:maxCardinality 1` makes a property a single value. The setting `sequeless.ontology.reasoner` selects `OWL`, `RDFS` or `NONE`. |
| 6 | `shacl` | SHACL shapes are rules that a graph must satisfy. A validator returns a report with each violation. | Before the Store accepts an add or an edit, the Jena adapter builds a small graph for that one object and validates it with the shapes. The graph types the object with all its supertypes, because the validator runs no reasoner. Use the `total` of `-5` rejection from `why-ontologies-for-ai.md` as the example. |
| 7 | `annotations` | An annotation property adds data that is not a logical axiom, such as `rdfs:label`. | The `sq:` vocabulary adds labels, facets, state machines and automation to OWL types. These compile into the Schema and the Behaviour. Link to the Vocabulary page at `https://sequeless.org/ns/meta/`. |
| 8 | `from-turtle-to-running-system` | Summary of lessons 1 to 7. | One diagram, in the `.seq` style of `apis.md`: Turtle document, then Ontology version, then Schema and Behaviour, then Store Commands with SHACL validation, then responses as JSON-LD, Turtle and Hydra. Link to `how-it-works` and `apis` on the product site. |

### Rules for the lessons

- **L1.** Each lesson has at most one new idea. If a lesson needs more, split it.
- **L2.** Each code example is a valid document of its syntax. A Turtle example declares its prefixes, or the lesson says which prefixes it uses.
- **L3.** Each "In Sequeless" fact names a file, a type, an endpoint or a setting that a reader can find. Link to the file on GitHub at a commit, not at `main`, so that the link does not break.
- **L4.** Use the terms of the system glossary with their meaning, such as Ontology, Schema, Behaviour, Store and Context document. Do not define these terms again. Link to them with the full URL, for example `https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#ontology-and-what-is-compiled-from-it`.
- **L5.** Say what Sequeless does not do when a reader can expect it. At the commits above, Sequeless has no triple store and no SPARQL endpoint.
- **L6.** Each lesson ends with one short self-check: two or three questions, with the answers in a `<details>` element. The self-check needs no script.

## Steps

1. Create the repository `sequeless/learn-rdf`, public, with no template.
2. In the repository settings, set GitHub Pages to deploy from the `main` branch, folder `/`.
3. Add the files of the table, except the lessons. Add lesson 1 as the first lesson.
4. Run the checks. Merge. Make sure that `https://sequeless.org/learn-rdf/` opens.
5. Add lessons 2 to 8, one pull request for each lesson.
6. After lesson 8 is on `main`, change sequeless.github.io and sequeless-home as the table says.

## Checks

1. Run `bundle exec jekyll build`. Make sure that it completes without errors.
2. Run `bundle exec jekyll serve`. Open `http://localhost:4000/learn-rdf/`. Make sure that the fonts, the colours and the brand mark are the same as on `https://sequeless.org/`.
3. Run `grep -nE '#[0-9a-fA-F]{3,8}\b|rgb|hsl' assets/css/learn.css`. Make sure that it finds no colour value (Decision D6).
4. Click each link in the header and in each lesson. Make sure that no link opens the 404 page.
5. Parse each Turtle example with a Turtle parser, for example Jena `riot --validate`. Make sure that each example is valid (Rule L2).
6. Read each lesson against the commit that its links name. Make sure that each "In Sequeless" fact is true at that commit (Rule L3).
7. After the merge, open `https://sequeless.org/learn-rdf/` and one lesson. Make sure that GitHub Pages serves them over HTTPS.

## Out of scope

- An interactive editor or a Turtle playground in the browser.
- SPARQL, named graphs, RDF-star and other RDF ideas that Sequeless does not use.
- A change to the stylesheet of sequeless.github.io.
- A shared Jekyll theme for the two sites. Do this only if a third site needs the brand kit.
- A test that compares the lesson facts with the code.

## Open items for the owner

1. Is `learn-rdf` the correct name? All other repositories, except sequeless.github.io, start with `sequeless-`. A name such as `sequeless-learn-rdf` makes the URL `https://sequeless.org/sequeless-learn-rdf/`.
2. Must the site be in the navigation of sequeless.org, or only on the Docs page? This specification adds it only to the Docs page.
