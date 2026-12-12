# Specification: Learn, a crash course on the ideas behind Sequeless

- Status: proposed.
- Repositories: a new repository, `learn`, and sequeless.github.io and sequeless-home.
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

Make a new GitHub Pages site, Learn. It is a crash course on the ideas that Sequeless is built from: ontology and semantics, web architecture, linked data, and modelling with OWL and SHACL. It ends with lessons that define types, create objects, run automation and connect an existing system.

The reader is a full-stack web developer. The course answers one question: what must this developer know to understand and use Sequeless?

When the work is complete, these conditions are true:

- `https://sequeless.org/learn/` opens the home page of the course.
- The site uses the brand kit of sequeless.org: the same stylesheet, fonts, colours and brand mark.
- A reader who completes the course can do these tasks with the prototype:
  1. Read `reference.ttl` in sequeless-ontology and tell what each part does.
  2. Write a small Ontology with a type, a SHACL shape and a state machine, and import it.
  3. Add, edit and read objects through the REST API, and fire a transition.
  4. Make an automation that calls a webhook, and send a signal back from outside.
  5. Tell which parts of Sequeless are built and which parts are proposals.
- The site of sequeless.org links to the course, and the course links back.

## Reader

The course expects that the reader knows these things. It does not teach them:

- HTTP requests, methods and status codes, and JSON.
- A CRUD REST API, from the client side and the server side.
- A relational database and SQL.
- A typed language and a validation library, such as TypeScript and Zod, or Java and Bean Validation.

The course expects that the reader does not know these things. It teaches them from zero:

- RDF, IRIs, Turtle, JSON-LD, RDFS, OWL and SHACL.
- Ontologies and the open-world assumption.
- Hypermedia, HATEOAS, Hydra and the Richardson Maturity Model.
- Commands, queries, events and the outbox pattern.

## Reasons

- The site of sequeless.org tells people what Sequeless does. It does not teach the ideas under it. `why-ontologies-for-ai.md` says that an Ontology author must write OWL and SHACL, and it gives RDF one sentence.
- Sequeless joins ideas from fields that a web developer seldom meets together: the semantic web, REST hypermedia and event-driven design. A reader who knows only one field cannot see why the parts fit.
- General tutorials do not tell how Sequeless uses each idea. For example, Sequeless keeps objects in PostgreSQL, not in a triple store, and it makes RDF triples only to validate an object or to write Turtle.
- A web developer learns faster from a known idea. An OWL class is close to a TypeScript interface, and a SHACL shape is close to a Zod schema. The differences are the important part.
- A separate repository keeps the course out of the product site. Each site can change at its own speed.

## Decisions

- **D1.** The repository is `sequeless/learn`. GitHub Pages serves it as a project site under the custom domain of the organization site. Thus the URL is `https://sequeless.org/learn/`. No new DNS record is necessary.
- **D2.** The name is `learn`, not `sequeless-learn` or `learn-rdf`. The URL path is the repository name, and `/learn/` is short and clear. The course covers more than RDF. Like sequeless.github.io, the repository is a site, not a module, so it does not need the `sequeless-` prefix.
- **D3.** sequeless.github.io must not have a page with the permalink `/learn/`. A page there hides the project site.
- **D4.** The site is a Jekyll site that GitHub Pages builds. It uses the same `Gemfile` and plugins as sequeless.github.io: the `github-pages` gem, `webrick`, `jekyll-feed`, `jekyll-seo-tag` and `jekyll-sitemap`.
- **D5.** Do not copy the stylesheet. The layout loads `https://sequeless.org/assets/css/sequeless.css` with an absolute URL. The first line of that file says that other sites under sequeless.org can load it. Thus one change to the brand changes both sites. The course can use the existing classes, such as `.card`, `.compare`, `.note`, `.table` and `.seq`.
- **D6.** Do not use `remote_theme` with sequeless.github.io. That repository is not a theme. Its layout links the navigation with `relative_url`, so under the base URL `/learn` each link opens a page that does not exist.
- **D7.** Copy the brand mark SVG and the structure of the header from `_layouts/default.html` of sequeless.github.io. Change the navigation to the parts of the course. The brand link opens `https://sequeless.org/`.
- **D8.** Put the styles that only the course uses in `assets/css/learn.css`. These styles use only the CSS variables of `sequeless.css`, such as `--brand-600` and `--ink-700`. They declare no new colour, font or radius.
- **D9.** Do not start the repository from sequeless-template. That template makes a Maven repository with a JDK, a parent POM and release workflows. A Jekyll site needs none of these.
- **D10.** Each lesson has these sections, in this order:
  1. "You already know": one web development idea that the reader knows, and how the new idea is the same and different.
  2. "The idea": the general idea, with no Sequeless detail.
  3. "In Sequeless": where Sequeless uses the idea. It names the module, the file, the endpoint or the setting, and links to it.
  4. "Check yourself": the self-check of Rule L7.
- **D11.** All examples use one domain through the course: the types of `reference.ttl` in sequeless-ontology, such as `ex:Task`, `ex:WorkItem` and `ex:Project`. The `ex:Order` example of the product site can appear where a lesson compares with that site.
- **D12.** Hands-on lessons run against sequeless-prototype on the reader's computer. They use `curl` and Turtle files only. They need no SDK and no code in a programming language.
- **D13.** Write the lessons in plain English, with the rules of `docs/agents/readme-standard.md`: sentences of 25 words or fewer, the active voice, no contractions and no em dashes.
- **D14.** Sequeless is at level 3 of the Richardson Maturity Model. Hydra operations are in progress. Lessons 4 and 5 say this.
- **D15.** Do not teach the Spring Boot sync starter of sequeless-home PRs [#1](https://github.com/sequeless/sequeless-home/pull/1) and [#2](https://github.com/sequeless/sequeless-home/pull/2). Do not link to `connect-existing-systems.md`. Add the starter to lesson 20 in a later change.
- **D16.** Do not add the course to the top navigation of sequeless.org. Link to it from the Docs page, the hero buttons and the FAQ only.

If the owner does not agree with a decision, change this section before the work starts.

## Curriculum

The course has six parts and 20 lessons. Each row gives the facts that the "In Sequeless" section must tell. The "You already know" column gives the bridge of Decision D10.

### Part 1: Why Sequeless

| No. | Slug | You already know | The idea | In Sequeless |
|---|---|---|---|---|
| 1 | `the-problem` | Each service has its own model of a "customer", in its tables, DTOs and API docs. | When meaning lives in code, each program defines it again. The definitions drift. People and AI agents guess what data means. | Sequeless defines the types and rules once, in the Ontology. The API, the validation, the queries and the automation all come from it. Introduce the system glossary terms Ontology, Schema, Behaviour and Store. |
| 2 | `ontology-and-semantics` | A database schema says what a column holds. It does not say what the column means. | Semantics is meaning that a machine can read. An ontology is a written model of a domain: its kinds of things, their properties, their relations and their rules. | The Ontology is OWL and SHACL source. It compiles into the Schema and the Behaviour, and each activation is an Ontology version. OWL describes (lessons 11 and 12). SHACL enforces (lesson 13). |

### Part 2: Web architecture

| No. | Slug | You already know | The idea | In Sequeless |
|---|---|---|---|---|
| 3 | `resources-and-methods` | CRUD endpoints such as `GET /users/42`. | REST models a system as resources with URIs. HTTP methods have defined meanings: `GET` is safe, `PUT` and `DELETE` are idempotent, and `POST` is neither. | The generic routes are `/api/objects/{type}` and `/api/objects/{type}/{id}`. One set of routes serves every type that the Ontology defines. Show the method table of `rest-api.md` in sequeless-prototype. |
| 4 | `richardson-maturity-model` | An API that is "RESTful" in name only. | The Richardson Maturity Model has four levels: 0, one endpoint for all calls; 1, resources; 2, HTTP methods and status codes; 3, hypermedia controls. | Sequeless is at level 3. Responses carry links, and a Hydra description generated from the Ontology tells a client what the API serves. Hydra operations, which tell a client what it can do next, are in progress. Name the commit at which the lesson is true. |
| 5 | `hateoas-and-hydra` | A client with hard-coded URLs, made again from OpenAPI after each server change. | HATEOAS: the server tells the client what it can do next, with links in each response. Hydra is an RDF vocabulary that describes these links and operations. | Each response has a `Link` header with the rel `http://www.w3.org/ns/hydra/core#apiDocumentation`. `/api/entrypoint` and `/api/doc` are the Discovery surface. `GET /api/objects/{type}/{id}/transitions` lists the transitions with `available` and `reason`. Hydra operations are in progress (Decision D14). Link to `apis.md` on the product site for OpenAPI and Hydra. |
| 6 | `http-semantics` | Optimistic locking with a version column, and an error body that each API shapes in its own way. | Content negotiation with `Accept`. Conditional requests with `ETag` and `If-Match`. Problem details (RFC 9457) as one shape for errors. | A response can be JSON, JSON-LD or Turtle. An object has an `ETag`. `PUT` and the transition `POST` need a version and return 428 without one, and 409 `stale-object` when it is old. Errors are `ProblemDetail` bodies. A validation error has `source` and `violations`. |

### Part 3: Linked data

| No. | Slug | You already know | The idea | In Sequeless |
|---|---|---|---|---|
| 7 | `triples-and-graphs` | A row in a table, and a foreign key. | A fact is a triple: a subject, a predicate and an object. A set of triples is a graph. Any program can merge two graphs. | The hero of the product site shows the triple `ex:Order42`, `ex:total`, `129.00`. Sequeless keeps each object as a JSONB row in PostgreSQL, not in a triple store. It makes triples when it needs them (lessons 10 and 13). |
| 8 | `iris-and-literals` | A URL, and a primary key that only one database understands. | An IRI names a thing everywhere. A prefix makes an IRI short. A literal has a datatype, such as `xsd:decimal`. | The `sq:` namespace is `https://sequeless.org/ns/meta#`, and its page is `/ns/meta/`. Each type and each property has an IRI. Facets are keyed by property IRI. During validation an object becomes `urn:uuid:<id>`. |
| 9 | `turtle` | A YAML file, or a SQL `CREATE TABLE` script. | Turtle is a text syntax for triples. It has prefixes, `a`, `;` and `,`, and blank nodes in `[ ]`. | An Ontology is a Turtle document. `POST /api/ontology` with `text/turtle` imports it, and `GET /api/ontology` exports it. Use a short part of `reference.ttl` as the example. |
| 10 | `json-ld` | A JSON response, and a mapping from JSON fields to class fields. | JSON-LD is JSON that is also RDF. A context maps each short JSON key to an IRI. `@id` and `@type` give the identity and the type. | Each type has a Context document at `/api/types/{type}/context`, served as `application/ld+json`. An object response is plain JSON and JSON-LD at the same time. With `Accept: text/turtle`, `JsonLdTurtleConverter` writes the same data as Turtle. |

### Part 4: Modelling

| No. | Slug | You already know | The idea | In Sequeless |
|---|---|---|---|---|
| 11 | `rdfs-and-owl` | A TypeScript interface that extends another interface. | RDFS and OWL describe types: `owl:Class`, `rdfs:subClassOf`, properties, domains, ranges and restrictions such as `owl:maxCardinality`. | The Jena adapter in sequeless-ontology compiles the classes into the Schema. In `reference.ttl`, `ex:Task` is a subclass of `ex:WorkItem`, and `owl:maxCardinality 1` makes a property a single value. |
| 12 | `open-world-and-reasoning` | A type checker that rejects a missing field. | OWL uses the open-world assumption: a missing fact is unknown, not false. A reasoner adds facts that follow from the axioms. OWL does not reject data. | The setting `sequeless.ontology.reasoner` selects `OWL`, `RDFS` or `NONE`. Show why `rdfs:domain` assertions combine by intersection, the hazard that `sq-vocabulary.md` in sequeless-prototype describes. |
| 13 | `shacl` | A Zod schema or Bean Validation annotations. | SHACL shapes are closed-world rules that data must satisfy. A validator returns a report with each violation. | Before the Store accepts an add or an edit, the Jena adapter builds a graph for that one object and validates it. The graph types the object with all its supertypes, because the validator runs no reasoner. Use the `total` of `-5` rejection from `why-ontologies-for-ai.md`. |
| 14 | `the-sq-vocabulary` | Decorators or annotations that tell a UI how to show a field. | An annotation property adds data that is not a logical axiom, such as `rdfs:label`. A vocabulary groups such terms under one namespace. | The `sq:` terms add labels, display order, facets, filter and sort hints, and derived properties. Link to the Vocabulary page at `https://sequeless.org/ns/meta/`. |
| 15 | `state-machines-and-guards` | An order `status` column, and `if` statements in a service that check who may change it. | A state machine has states, one initial state, and transitions. A guard is a condition that must be true before a transition fires. | `sq:StateMachine`, `sq:State` and `sq:Transition`, attached to a type with `sq:appliesTo`. A guard is an Expression, such as `self.owner == principal`, with a `sq:guardMessage`. `POST /api/types/{type}/transitions/{name}/dry-run` tests a guard and changes nothing. |

### Part 5: Behaviour and architecture

| No. | Slug | You already know | The idea | In Sequeless |
|---|---|---|---|---|
| 16 | `commands-queries-events` | One service class that reads and writes the same tables. | Split the side that changes state (commands) from the side that reads it (queries). Record each change as an event. The outbox pattern writes the event in the same transaction as the change. | Use the glossary terms Command side, Query side, Store Command and Store event. Only Store Commands change a Store. The Store writes an outbox entry for each change. Mention ports and adapters in one paragraph, and link to `design-preferences.md` in sequeless-home. |
| 17 | `automation` | A cron job, a database trigger, and a webhook handler. | Event-driven automation: a trigger starts an action. The action changes data or calls something outside. | The four trigger kinds: `sq:UserAction`, `sq:OnChange`, `sq:Timer` and `sq:ExternalSignal`. The four action kinds: `sq:SetProperty`, `sq:CreateObject`, `sq:Webhook` and `sq:Log`. A Run records each fired or failed automated transition, at `/api/automation/{type}/runs`. |
| 18 | `querying` | `WHERE` clauses, and a search page with filters and counts. | A query language that only reads, and facets that count values across matches. | Browse and Read. The filter language, for example `region is 'EU' and state is 'Paid'`. Facets and Facet buckets. `GET /api/objects/{type}` with `filter`, `facets`, `sort` and `page`. |

### Part 6: Hands-on

| No. | Slug | What the reader does | In Sequeless |
|---|---|---|---|
| 19 | `build-your-first-model` | Starts the prototype. Writes a Turtle file with one type, one SHACL shape and one state machine with a `sq:Webhook` action. Imports it with a dry run first. Adds an object, reads it as JSON-LD and as Turtle, sends an edit that fails validation, and fires a transition. Reads the Run. | The commands of the README of sequeless-prototype. `POST /api/ontology?mode=dryRun`, then `POST /api/ontology`. `POST /api/objects/{type}`, `GET /api/objects/{type}/{id}`, `PUT` with `If-Match`, and `POST .../transitions/{name}`. |
| 20 | `connect-your-systems` | Learns the ways to connect a system that Sequeless has now. | Built: a client calls the REST API; a `sq:Webhook` action calls the system; the system sends `POST /api/objects/{type}/{id}/signals/{name}` to fire an `sq:ExternalSignal` transition, and gets 202. Proposed: the MCP server over Hydra ([#5](https://github.com/sequeless/sequeless-home/pull/5)). Do not teach the Spring Boot sync starter (Decision D15). |

### Rules for the lessons

- **L1.** Each lesson teaches at most one new idea. If a lesson needs more, split it.
- **L2.** Each code example is a valid document of its syntax. A Turtle example declares its prefixes, or the lesson says which prefixes it uses.
- **L3.** Each "In Sequeless" fact names a file, a type, an endpoint or a setting that a reader can find. Link to the file on GitHub at a commit, not at `main`, so that the link does not break.
- **L4.** Use the terms of the system glossary with their meaning, such as Ontology, Schema, Behaviour, Store and Context document. Do not define these terms again. Link to them with the full URL, for example `https://github.com/sequeless/sequeless-home/blob/main/GLOSSARY.md#ontology-and-what-is-compiled-from-it`.
- **L5.** Say what Sequeless does not do when a reader can expect it. At the commits above, Sequeless has no triple store, no SPARQL endpoint, and no login. Hydra operations are in progress: teach them only when they are built.
- **L6.** Mark each proposal with the `.note` box and the text "Proposed, not built", as `connect-existing-systems.md` does.
- **L7.** Each lesson ends with two or three questions, with the answers in a `<details>` element. The self-check needs no script.
- **L8.** The hands-on lessons (19 and 20) give each command and the expected response. Run each command against the prototype at the commit that the lesson names before the merge.

## Files

All files are in the new repository, except where the table names another repository.

| Path | Action |
|---|---|
| `_config.yml` | New. `title: Learn Sequeless`, `url: "https://sequeless.org"`, `baseurl: "/learn"`, `github_org: "https://github.com/sequeless"`, `site_home: "https://sequeless.org"`, the plugins of D4 and the `exclude` list of sequeless.github.io. |
| `Gemfile` | New. A copy of the `Gemfile` of sequeless.github.io. |
| `.gitignore` | New. A copy of the `.gitignore` of sequeless.github.io. |
| `_layouts/default.html` | New. The header of D7, the stylesheet of D5, then `assets/css/learn.css`. |
| `_layouts/lesson.html` | New. It extends `default`. It shows the part, the lesson number, the title, the content, and the links to the previous and the next lesson. |
| `_data/lessons.yml` | New. One entry for each lesson, in order: `part`, `slug`, `title` and `summary`. The home page and the lesson links read this file. |
| `index.html` | New. The home page: who the course is for, what the reader must know first (the Reader section), and the six parts with their lessons. |
| `lessons/*.md` | New. One file for each lesson of the Curriculum. |
| `examples/*.ttl` | New. The Turtle files of lesson 19, so that a reader can download them. |
| `glossary.md` | New. The terms that the course teaches and that the system glossary does not define, such as triple, IRI, shape and HATEOAS. It links to the system glossary for the Sequeless terms. |
| `assets/css/learn.css` | New. The styles of D8. |
| `404.html` | New. The same page as in sequeless.github.io. |
| `README.md` | New. It follows `docs/agents/readme-standard.md` in sequeless-home. |
| `CLAUDE.md` and `AGENTS.md` | New. `CLAUDE.md` contains `@AGENTS.md`. `AGENTS.md` says to start at sequeless-home, and gives Decisions D5, D8, D10 and D13 and Rules L1 to L8. |
| sequeless.github.io: `docs.html` | Change. Add a section "Learn" before "APIs", with one card. The label is "Take the course", the title is "Learn Sequeless", and the text is "A crash course for web developers: semantics, REST and hypermedia, RDF, OWL and SHACL, then your first model." |
| sequeless.github.io: `why-ontologies-for-ai.md` | Change. In the answer to "Do I need to know OWL or RDF?", add a link to Part 3 of the course. |
| sequeless.github.io: `index.html` | Change. Add a third button, "Learn the ideas", to the hero actions. It opens `https://sequeless.org/learn/`. |
| sequeless-home: `AGENTS.md` | Change. Add `learn` to the list of other repositories. |

## Steps

1. Create the repository `sequeless/learn`, public, with no template.
2. In the repository settings, set GitHub Pages to deploy from the `main` branch, folder `/`.
3. Add the files of the table, except the lessons. Add Part 1. Run the checks. Merge. Make sure that `https://sequeless.org/learn/` opens.
4. Add Parts 2 to 6, one pull request for each part. Part 6 needs the prototype, so do it last.
5. After Part 6 is on `main`, change sequeless.github.io and sequeless-home as the table says.

## Checks

1. Run `bundle exec jekyll build`. Make sure that it completes without errors.
2. Run `bundle exec jekyll serve`. Open `http://localhost:4000/learn/`. Make sure that the fonts, the colours and the brand mark are the same as on `https://sequeless.org/`.
3. Run `grep -nE '#[0-9a-fA-F]{3,8}\b|rgb|hsl' assets/css/learn.css`. Make sure that it finds no colour value (Decision D8).
4. Click each link in the header and in each lesson. Make sure that no link opens the 404 page.
5. Parse each Turtle example with a Turtle parser, for example Jena `riot --validate`. Make sure that each example is valid (Rule L2).
6. Read each lesson against the commit that its links name. Make sure that each "In Sequeless" fact is true at that commit (Rule L3).
7. Do lessons 19 and 20 from start to end against the prototype. Make sure that each response is the same as the lesson shows (Rule L8).
8. Give Part 1 and Part 3 to one web developer who does not know RDF. Record the questions that the lessons do not answer, and change the lessons.
9. After the merge, open `https://sequeless.org/learn/` and one lesson. Make sure that GitHub Pages serves them over HTTPS.

## Out of scope

- An interactive editor or a Turtle playground in the browser.
- SPARQL, named graphs, RDF-star and other RDF ideas that Sequeless does not use.
- Lessons for contributors to the Sequeless modules, such as how to write an adapter. `writing-an-adapter.md` in sequeless-prototype covers this.
- A change to the stylesheet of sequeless.github.io.
- A shared Jekyll theme for the two sites. Do this only if a third site needs the brand kit.
- A test that compares the lesson facts with the code.
- Translations.

## Open items for the owner

None. The owner settled the earlier open items as Decisions D14, D15 and D16.
