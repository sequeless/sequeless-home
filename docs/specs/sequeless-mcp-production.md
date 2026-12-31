# sequeless-mcp: the production repository

- Status: draft, for review
- New repository: `sequeless/sequeless-mcp`, published as `@sequeless/mcp`.
- Builds on: the proposal [sequeless-mcp](sequeless-mcp.md) and the proposed [repository setup](sequeless-mcp-repository-setup.md). Both are proposed, not accepted. This page does not replace them. It records what a plain JavaScript prototype taught, as decisions on top of them. Where it differs from the proposal, this page wins and the table in "Changes to the proposal" says so.
- Depends on: the production Hydra operations, recorded in ADR 0004 (`docs/adr/0004-hydra-operations-production-decisions.md`) in sequeless-prototype [pull request 368](https://github.com/sequeless/sequeless-prototype/pull/368), merged to `main` on 2026-12-29 (UTC). The ADR is on `main`, and its own status is still "proposed". [ADR 0005](https://github.com/sequeless/sequeless-prototype/blob/main/docs/adr/0005-delete-requires-version.md), also "proposed", revises it for delete: a delete requires a version. It came in through [pull request 376](https://github.com/sequeless/sequeless-prototype/pull/376), merged on 2026-12-30. This page does not restate them. The prerequisite for the prototype is [Hydra Operations in sequeless-prototype](prototype-hydra-operations.md).
- Prototype: `sequeless-mcp/` on `main` of `sequeless-prototype`. It came in through pull request 368, which contains the commits of pull request 349, rebased, and later fixes. Pull request 349 is closed, superseded by 368. Plain JavaScript, three tools, no `init`. It is read, not reused: the production package is a rewrite.

## Goal

Ship `@sequeless/mcp` with the three tools of the proposal: `discover_operations`, `describe_operation` and `call_operation`. Fix, before any code, the eleven points on which the prototype showed that the proposal was silent or wrong. Each point below is a decision with its reason, or an open question.

## Decisions

### 1. SDK and zod

- **Pin.** `@modelcontextprotocol/server` at exactly `2.4.0`, with no range. Renovate may open a pull request for a newer version. It never merges one by itself, because the 2.x line is young and its API moved between minors. The organization preset automerges patch and minor updates, so this repository's `renovate.json` needs an override that sets automerge to false for this package. The [repository setup](sequeless-mcp-repository-setup.md) lists it.
- **Low-level server.** The adapter builds a `Server` and registers `tools/list` and `tools/call` with `setRequestHandler`. `serveStdio(factory)` starts it over stdio, with the SDK's own transport (decision 7). The higher-level tool registration helpers are not used.
- **Raw JSON Schema.** A tool's `inputSchema` is a plain JSON Schema object written in the adapter. This is what the proposal needs anyway: `describe_operation` derives schemas at run time, so no schema can be declared in code.
- **Rule about zod.** `zod` (^4.2.0) is a dependency of the SDK, not of this package.
  - `package.json` does not list `zod`.
  - No file in this repository imports `zod`. A dependency-cruiser rule and an ESLint `no-restricted-imports` rule both forbid it.
  - Nothing outside `src/adapters/mcp` imports the SDK, as the proposal already says.
  - The repository setup page says the runtime dependencies include "its schema library". That line is wrong for this package and is struck by this decision.
- **Reason.** One source of truth for shapes: the Hydra surface. A second, hand-written schema layer would drift from it. It would also tie our release to a zod major that the SDK controls.

### 2. JSON-LD

- **Pin.** `jsonld` on the 8 line, written `~8.x.y` at the exact minor the lockfile holds on the day of setup. Version 9 is out and is not adopted. Renovate is told not to propose the major: `renovate.json` needs a second override, which disables major updates of `jsonld`. The [repository setup](sequeless-mcp-repository-setup.md) lists it too. Moving to 9 is its own issue and pull request, started by reading the 9 changelog against the two tests below.
- **Reason.** The prototype expands its discovery fixtures with 8.x. Those fixtures are written by hand. Its test on captured documents is skipped, because the captures are not in the repository. A major bump is a change of the one parser the whole package depends on, so it needs its own evidence.
- **Test that proves JSON-LD 1.1 expansion.** A fixture context uses features that exist only in 1.1: `"@version": 1.1`, a type-scoped context, a property-scoped context and `@protected`. The test expands the fixture and compares the output with the expected expanded document. A 1.0 processor either rejects the fixture or yields different output, so a downgrade fails the test. The processing mode is set to `json-ld-1.1` explicitly in the call and the test asserts that too.
- **Test that proves remote context loading is refused.** The document loader passed to `expand` always rejects. Two cases:
  - A document whose `"@context"` is the URL of a local test server makes expansion fail. The server counts every request. The test asserts the failure and asserts that the server counted zero requests. See the testing rules.
  - A document with an inline context expands, and the loader was never called.
- The rule is stated once more here because it is easy to lose: the loader is injected by the code that calls `expand`, never left as the library default.

### 3. URI templates

- **Three forms only.** The package supports `{x}`, `{x,y}` and `{?x,y}`. This narrows the proposal's "RFC 6570 level 4". Every template the prerequisite spec emits fits these three forms.
- **Any other form** (`{+x}`, `{#x}`, `{/x}`, `{;x}`, `{.x}`, modifiers `*` and `:n`) puts its operation out of the catalogue with a warning on standard error, as a variable and body key clash already does.
- **No template library.** Three forms take about forty lines and a test table. The proposal's "RFC 6570 library" runtime dependency is dropped. That is one dependency fewer to pin and audit.
- **Resolution.** `new URL(template, documentUrl)` percent-encodes the braces and the comma, and the template is spoiled. So the code:
  1. Cuts the template at the first `{`. The part before it is the prefix.
  2. Resolves the prefix against the URL of the document that holds it (RFC 3986).
  3. Expands the rest by hand, and appends it to the resolved prefix as a string.
  A template with no brace is resolved whole. A brace may not appear in the prefix of a form the package does not support, so a `{` is always the start of an expression.
- **Encoding.** Every character except the RFC 3986 unreserved set (`A-Z a-z 0-9 - . _ ~`) is percent-encoded, as UTF-8. `encodeURIComponent` leaves `! ' ( ) *` alone, so those five are encoded by hand.
- **Expansion rules.**
  - `{x}` and `{x,y}`: a missing variable is skipped, with its comma. A required variable that is missing was already an error before expansion.
  - `{?x,y}`: each present variable gives `name=value`, joined by `&`, behind one `?`. When none is present, nothing is appended, not even the `?`.
  - A value is a string, a number or a boolean, turned into text. An object or an array is an error that names the key. An empty string is present: it gives `x=`.
- **Dot segments.** A template variable whose value is `.` or `..` is an error that names the key. A URL parser removes such a segment, encoded or not, so the request would reach another address.
- **Test.** A table test with these rows at least: the three forms; the values `.` and `..`; a missing variable; a space, `/`, `?`, `#`, `&`, `%`, a non-ASCII letter and each of `! ' ( ) *` in a value; a relative prefix with a base path; an absolute prefix; and the proof that the braces of the template are never percent-encoded.

### 4. Expanded JSON-LD: read through helpers

- Expansion wraps every scalar as `[{"@value": …}]`, every IRI as `[{"@id": …}]`, and every key is a full IRI. Code that reads the output by hand gets this wrong in small ways.
- **Decision.** `src/core/internal/jsonld.ts` is the only file that knows these shapes. It exports small functions: `nodes(node, iri)`, `one(node, iri)`, `string`, `integer`, `boolean`, `id`, `types`. A missing value gives `undefined`, never an exception.
- **Rule.** No other file contains the text `@value`, `@id` or `@type`. ESLint's `no-restricted-syntax` forbids those string literals outside `jsonld.ts`, its test, and test fixtures with the tests that read them (see the testing rules).
- **Reason.** The format has one wrapper rule. Keeping it in one file means a change of processor, or of the way lists are expanded, touches one place.

### 5. Value schemas: the form that `api:multiple` gives

- **The problem.** The server takes a list for a property that allows more than one value and a bare scalar for one that does not. It refuses the other form.
- **Decision.** Each property of `api:T.Properties` carries `api:multiple`. Inside the `properties` object of an input, `true` gives `{"type": "array", "items": <scalar schema>}` and `false` gives `<scalar schema>`. A `format` goes in the scalar schema.
- **No marker.** When a property carries no `api:multiple`, its schema is `{"anyOf": [<scalar schema>, {"type": "array", "items": <scalar schema>}]}`, because the package cannot tell.
- **Envelope keys keep plain schemas.** The template variables (`id` and the query variables) and the envelope keys of the expected class (`version`, `expectedVersion`) sit at the top of the input and keep `{"type": "string"}` or `{"type": "integer"}`, as in the proposal. The server knows their cardinality.
- **Values pass through unchanged.** The package does not wrap a scalar in an array, unwrap an array, or coerce a type. It sends what the model sent. The server validates, as the proposal says.
- **Reason.** The schema then shows the one form the server accepts, so a model does not spend a call to find out.
- **Test.** One property with `api:multiple: true`, one with `false` and one without the marker.

### 6. No HTTP in tool input

- **Rule.** No tool input schema exposes `method`, `url`, `path`, `template`, `header`, `headers` or `status` as a property name. This holds for the three tools and for every schema `describe_operation` builds.
- **Scope.** The check covers the keys the package writes itself: the tool inputs, the output envelope of `describe_operation`, and the top-level keys of a built input (template variables and expected class envelope keys). It does not cover the names of Ontology properties under `properties`: those are data, and an Ontology may legitimately have a property called `status`. See open question 3.
- **Variables.** An operation whose template variable or envelope key is on the list is left out of the catalogue with a warning, like a name clash. The API does not promise to avoid these names, so the package makes the check itself.
- **Tool output may contain small leaks.** The proposal's test that no output holds a URL, method or Hydra term is relaxed to: no tool *input schema* and no tool *description* holds one. Outputs are shaped as the proposal says (the `@` keys, and `type`, `status` and `instance` of a problem, are removed) but are not scanned. Data values may hold anything the user stored, including text that looks like a URL.
- **Test.** The in-memory client lists the tools and walks each `inputSchema`, and walks the `input` of `describe_operation` for every operation of the fixture, and fails on a denied key at the scoped levels. A second test builds an operation with a variable called `url` and asserts it is absent from the catalogue.

### 7. Stdio: the SDK default at shutdown

- **Decision.** The package adds no shutdown code. It uses the SDK's stdio transport as it is, and it installs no signal handler.
- **What happens.** When stdin closes, the SDK closes its transport, even while a `call_operation` is waiting on the API. The answer to a request in flight is lost, and the process exits with code 0. The API can still finish the call, so a write can take effect without the host knowing. A signal or a crash loses the answer in the same way.
- **Why this is accepted.**
  - Edit, fire and delete need a version. When one of them took effect, a repeat with the same input carries an old version, so the API answers 409 and changes nothing.
  - A host that closes stdin is usually stopping, and probably does not read a late answer.
  - Waiting for open requests does not cover a crash, a forced stop or a network failure.
- **Known limit.** An add has no version. A repeated add can make a second object.
- **What the model is told.** The description of `call_operation` gains two sentences: "If a call times out or ends without an answer, the change may still have been saved. Look for the object before you add it again."
- **Rejected: answer every open request before exit.** An earlier draft of this page tracked the id of each open request behind a wrapped transport, and waited for the answers. It depends on how the SDK queues requests and closes its transport, so each SDK update could break it. Its wait could reach 155 seconds at the default timeout, and a host can stop the process before that.
- **Revisit** when one of these is seen:
  - Duplicate objects in real use. The answer is then an add in the API that is safe to repeat, because it also covers a crash.
  - A host that waits for a late answer and reads it. The answer is then a short, fixed wait for open requests.
- **Check with a real host.** How a host behaves is not tested. Before the release, start a slow add in Claude Code, close the session before it ends, and record in `docs/architecture.md` whether the host waited for the answer. The result does not block the release.
- **Test.** Start the built `bin` as a child process, list the tools, close stdin with no request open, and assert exit code 0 and that stdout held protocol messages only. A second test asserts that the description of `call_operation` holds the two sentences.

### 8. The cursor

- **Form.** A decimal offset into the filtered, ordered operation list, as a string: `0`, `50`, `100`. It matches `^(0|[1-9][0-9]*)$`. The first page has no cursor.
- **Page.** At most 50 operations. `nextCursor` is the offset after the page, or `null` when the page reaches the end of the list.
- **Offset equal to the count** returns an empty `operations` list and `nextCursor: null`. It is the natural end of a walk.
- **Offset above the count** is an error: title "Invalid cursor", detail "The cursor is past the end of the list."
- **A string that does not match** the form is the same error with the detail "The cursor is not one this server gave."
- **Reason.** A number is the smallest cursor that works, and it needs no state. An opaque token would add encoding and no benefit.
- **Known cost.** The catalogue can be rebuilt between two pages, and then offsets can shift. The package accepts that. The cursor is an offset, not a snapshot.
- **Test.** Offsets 0, 50, count, count + 1, `-1`, `1.5`, `abc`, `05` and the empty string.

### 9. Errors keep their extensions

- **Shape.** `error` is `{title, detail?, ...extensions}`. `title` and `detail` come from the problem document. Every other member of the problem document stays, at the same level, except `type`, `status` and `instance`, which are removed. `@` keys are removed at any depth, as for results.
- **Example.** A stale write gives
  ```json
  { "ok": false, "error": { "title": "Stale object version", "detail": "Stale version for ObjectId[value=<id>]: expected 4", "expectedVersion": 4 } }
  ```
  `expectedVersion` is the version the caller sent, not the current one. To retry, the model reads the object again and takes its version. The API sends `currentVersion` only for a conflict on an ontology import. The prototype already keeps extensions, and its tests cover that. The `ObjectId[value=…]` text is a defect in the message: see [sequeless-store issue 28](https://github.com/sequeless/sequeless-store/issues/28).
- **A member named `title` or `detail`** in the extensions cannot exist, since they are the problem's own members.
- **A response that is not a problem document** (empty, or not JSON) gives the fixed title "The request failed." and no `detail`. The HTTP reason phrase is not used, because it can be empty. The status number stays out, per rule 6.
- **A network error or a timeout** gives a one-line `title` and no `detail`, as the proposal says.
- **Errors raised by the package itself** (unknown operation, missing variable, unknown key, bad cursor) use the same shape, and add one extension where it helps: `key` for a missing or unknown key, `name` for an unknown operation.
- **All errors** come back as a tool result with `isError: true`, not as a protocol error. A protocol error is for a malformed MCP request only.
- **Test.** A fixture problem document with extensions of each JSON type, including a nested object that holds an `@id`.

### 10. Results: structured and text

- **Decision.** Every tool result, success or failure, carries `structuredContent` and exactly one `content` item of type `text`. The text is `JSON.stringify` of the same object that is `structuredContent`, with no indentation. Hosts that read only text and hosts that read only structured data see the same thing.
- **No `outputSchema`.** The tools declare none. The shapes vary by operation, and a declared schema would make the SDK reject our own results. Revisit in open question 5.
- **Size limit.** `SEQUELESS_MCP_MAX_RESULT_BYTES` (default 262144) limits the raw response body of a call, in bytes, before the `@` keys are removed. The body is read as a stream with a cap. The reader stops at `limit + 1` bytes. When the cap is passed, the stream is cancelled and the body is never parsed. Within the limit, the body is parsed, its `@` keys are removed, and the result is returned. Nothing is cut.
  - **A read over the limit** is an error, with `isError: true`: title "The result is too large", a `detail` that says how to ask for less, and the extension `limitBytes`. The detail is "Ask for less: a smaller page, fewer facets, no expanded relationships or a narrower filter." The extension `sizeBytes` is added only when the response has a `Content-Length` header and no `Content-Encoding` header. `Content-Length` is the compressed size of a compressed body, so it is not reported otherwise.
  - **A successful add, edit or fire over the limit** is a success, because the change is saved. The output is `ok: true`, a `message`, and the `id` and `version`, with no `result`. An error here would make the model repeat the write. The sources are: add takes the `id` from the last path segment of the `Location` header; edit and fire take it from the URL the caller sent; all three take the `version` from the `ETag` header.
    ```json
    { "ok": true, "message": "The change was saved. The result is too large to show. Do not repeat the call.", "id": "<id>", "version": 5 }
    ```
  - **A failed call stays an error**, for a read and for a write. When its body is within the limit, the rules of decision 9 apply. When its body is over the limit, the body is not parsed, so the title is the fixed "The request failed.", with no `detail` and no other extensions. The extension `limitBytes` is added.
  - These outputs follow the first rule of this decision: the text is the same JSON as `structuredContent`.
  - **Discovery documents** use the same streaming reader with their own cap of 4 MiB, the prototype's `DOCUMENT_MAX_BYTES`. Over the cap, discovery fails with its own read error, and the catalogue is not built. Nothing is cut.
- **Reason.** Streaming bounds the memory a response can use to the limit. The limit still bounds what the tool returns to the model and the host, and only partial output loses data.
- **Why nothing is cut.** An edit replaces all properties. A model that reads a shortened list and sends it back deletes the missing values. The version is current, so the version check passes, and the store does not keep the old values. [Issue 24](https://github.com/sequeless/sequeless-home/issues/24) holds the finding and the operations that can cause it. For a write, this decision replaces its proposal to return an error.
- **Test.** For every tool and every outcome: `JSON.parse(content[0].text)` deep-equals `structuredContent`, and `content.length === 1`. For the limit, with a stub API that streams:
  - A stub sends far more than the limit. The reader stops at `limit + 1` bytes, and the test counts the bytes it pulled.
  - A browse and a read over the limit each give the error, with `limitBytes` and no `result`. With a `Content-Length` header, `sizeBytes` is present too.
  - A compressed body over the limit gives the error with no `sizeBytes`.
  - An add, an edit and a fire over the limit each give `ok: true`, the message, the `id` and the `version`, and no `result`.
  - A failed write whose body is over the limit gives `ok: false`, the title "The request failed.", and `limitBytes`.
  - A body of exactly the limit is returned whole.

### 11. Packaging: TypeScript stays

- **Decision.** The production package is TypeScript on Node.js, as the proposal and the repository setup say. The prototype's plain JavaScript is not carried over.
- **Reasons.**
  - `npx @sequeless/mcp` is the install path, and consumers get `.d.ts` files if they ever embed the core.
  - The hexagonal layout of the proposal (`api`, `spi`, `internal`, enforced by dependency-cruiser) needs types to say what a port is. In JavaScript the `spi` folder would be a comment.
  - The organization's Angular UI already uses TypeScript 6, ESLint, Prettier and Vitest.
  - The part of the code that went wrong in the prototype is the shape of expanded JSON-LD and of Hydra documents. Types, with the helpers of decision 4, make that class of error a compile error.
- **What it costs.**
  - A build step. The `bin` runs `dist/cli.js`, not source. Node's built-in type stripping does not work for files under `node_modules`, so `dist/` is always shipped.
  - A larger toolchain than the prototype's: `tsconfig` files, type-checked ESLint, `publint`, a pack check. The repository setup already budgets for it, but it is more to keep current than a bare `package.json`.
  - Friction at the JSON-LD edge. The parser returns `unknown`-shaped data. Every read goes through a helper with a narrowing step, and `exactOptionalPropertyTypes` makes the helpers stricter than a JavaScript author would write.
  - A rewrite, not a port. The prototype's code cannot be copied over without typing it. The prototype's tests can be, and are the best fixtures.
  - Slower start for a contributor who knows JavaScript but not strict TypeScript.
- **Rejected alternative.** JavaScript with JSDoc types checked by `tsc --checkJs`. It would drop the build step but keep most of the typing cost, and it would fight the declared layer rules and the SDK's types. It is not chosen.

## Kept from the proposal

Two rules of the proposal are easy to lose in a rewrite. Each needs a test.

- **Token.** `Authorization` goes only to the origin of the configured entry point. A template can point at another origin when `sequeless.api.base-iri` is set.
- **Degraded discovery.** A catalogue built from a response with `Cache-Control: no-store` is not cached. The prototype does not do this yet, so one fault can hide every operation until the catalogue expires.

## Testing rules

- **Test names are sentences.** A test name states a behaviour, such as "a read over the limit is an error that names the limit". The test report then reads as the contract of the package.
- **Contract tests** live under `test/contracts`. They check what a caller can rely on: the tool list and its annotations, the input shapes, the result rules, the exit of the stdio server, and the dependency pins. Unit tests sit beside their source, as the repository setup says.
- **Red first.** The tests of a unit are committed and seen to fail before the code that passes them. The commit history shows red, then green.
- **Remote context.** The test of decision 2 points the context at a local test server that counts requests. It does not use a host that does not resolve.
- **Fixtures.** The lint rule of decision 4 does not apply to test fixtures or to the tests that read them.
- **Packed package.** The `npx` check installs a tarball made by `npm pack`, because the registry does not hold the package before release.

## Changes to the proposal

| Place | Proposal or setup says | This page |
|---|---|---|
| Template expansion | RFC 6570 level 4, an RFC 6570 library | Three forms, hand-written, no library (3) |
| Runtime dependencies | MCP SDK, its schema library, JSON-LD processor, RFC 6570 library | `@modelcontextprotocol/server` 2.4.0 and `jsonld` 8.x only (1, 2, 3) |
| Input shape for a value | `{"type": "string"}` and the like | A list or a scalar inside `properties`, as `api:multiple` says, plain at the envelope (5) |
| MCP adapter | "The three tools on the MCP TypeScript SDK" | The low-level `Server`, raw JSON Schema, no zod (1) |
| Tests of the MCP adapter | No output holds a URL, a method or a Hydra term | Input schemas and descriptions only (6) |
| Error output | `title`, `detail` and extensions | The same, with extensions pinned as a rule and tested (9) |
| Result text | "The same JSON as text content" | Pinned: one text item, the same serialisation (10) |
| Result over the size limit | The body is cut and the output gains `"truncated": true` | Replaced. The body is streamed with a cap and never cut: a read is an error, and a saved write is a success without the object (10) |
| Discovery documents | Not stated | Streamed with their own 4 MiB cap, separate from the result limit. Over the cap, discovery fails. Nothing is cut (10) |
| Repository settings | Squash merge only | Rebase merge only, and every commit is a Conventional Commit (Repository settings) |
| Decision records | ADRs in `docs/adr/` of the new repository | `docs/architecture.md` holds the decisions of this page. No ADR is written for them (Delivery order, step 2) |
| Shutdown | not stated | The SDK default. An answer in flight is lost (7) |
| Description of `call_operation` | Two sentences | Two more, on a call that times out or ends without an answer (7) |
| First release | `0.1.0` holds the two read-only tools | `0.1.0` holds all three tools, writes included, and `init` |
| Paging | `nextCursor`, 50 per page | The cursor is a decimal offset, with edge rules (8) |

## Layout additions

These add to the layout of the proposal and keep its dependency rules.

| File | Purpose |
|---|---|
| `src/core/internal/jsonld.ts` | The helpers of decision 4. The only reader of `@value`, `@id` and `@type`. |
| `src/core/internal/template.ts` | Parse, resolve and expand the three forms (3). |
| `src/core/internal/cursor.ts` | Parse and print the cursor (8). |
| `src/core/internal/problem.ts` | Shape a problem document into an error (9). |
| `src/core/internal/result.ts` | The result decisions of 10: read or write, over or under the limit. Pure functions of the status, the body size, the limit and the operation kind. |
| `src/adapters/http/` | The streaming reader of 10, with its cap, and the token and redirect rules. It never parses a body over the cap. |
| `src/adapters/mcp/result.ts` | `structuredContent` and text (10). |
| `test/contracts/` | Contract tests: what a caller can rely on (testing rules). |
| `docs/architecture.md` | The decisions of this page, and the result of the host check (delivery order, step 2 and step 8). |

## Repository settings

- **Merge.** Rebase merge only. Merge commits and squash merges are off, and branches are deleted on merge. The existing Sequeless repositories `sequeless-store`, `sequeless-kernel` and `sequeless-template` use the same settings.
- **Commits.** Rebase merges keep every commit on `main`, so each commit needs a Conventional Commit message. commitlint checks the commits as well as the PR title.
- **Rules.** `main` is protected before any child session opens a pull request. A ruleset requires a pull request and the checks `CI`, `CodeQL` and `PR title`.

## Delivery order

This replaces the order of the proposal. The first release holds the full package: all three tools, writes included, and `init`.

1. Done: the production Hydra operations are merged in `sequeless-prototype` (pull request 368), and a delete requires a version (pull request 376).
2. Set up `sequeless/sequeless-mcp` from the repository setup on the branch of pull request #5, `docs/specs/sequeless-mcp-repository-setup.md`, with these changes: rebase merge only; no ADR folder, `new-adr` script or make target; no Sonar file; no devcontainer. `@modelcontextprotocol/server` is pinned to 2.4.0, with no `zod`. The contract tests pin the SDK, the `jsonld` line, the absence of `zod` and the Renovate rules. Write `docs/architecture.md` with the decisions of this page. This step ends with `make verify` green.
3. `src/core`: the JSON-LD helpers, template expansion, cursor and problem shaping, each test first.
4. `src/core`: the catalogue, the input shapes and the result decisions, each test first. The result decisions are pure functions of the status, the body size, the limit and the operation kind.
5. `src/adapters/http`: the streaming reader, and the token and redirect rules.
6. `src/adapters/mcp`: the three tools, the stdio transport and the `bin`, with the error and result rules of decisions 9 and 10 and the tests of decision 7.
7. `init`. It runs in parallel with steps 3 to 6, once step 2 is merged.
8. Run the package against the production prototype, as "Done when" says. Do the host check of decision 7, and record its result in `docs/architecture.md`.
9. Release `0.1.0`. A person merges the release pull request. The merge publishes to npm and cannot be undone, so no one merges it until steps 2 to 8 are done.
10. Add `sequeless-mcp` to `AGENTS.md` in this repository.

**Stacking.** Step 2 comes first. Step 3 stacks on step 2, step 4 on step 3, step 5 on step 4, and step 6 on step 5. Step 7 stacks on step 2 and runs in parallel with steps 3 to 6. Each child session rebases its branch onto `main` after its base merges.

## Done when

- Every test named in decisions 1 to 10 exists and is green on `make verify`.
- The packed tarball installs and answers `tools/list` through `npx`, on the lowest and highest Node.js version that `engines` allows.
- `zod` is absent from `package.json`, and a repository search finds no import of it.
- A first run against the production prototype lists, describes and calls one read-only and one writing operation, before the release.
- The result of the host check of decision 7 is recorded in `docs/architecture.md`.
- `0.1.0` is on npm with all three tools and `init`.

## Open questions

1. Settled: `jsonld` stays on the 8 line, as decision 2 says. A major bump changes the one parser the whole package depends on, so there is no schedule for it. Revisit when a security advisory names the 8 line, or when the package needs a feature that only 9 has. The move is then its own issue and pull request, and the two tests of decision 2 must pass unchanged.
2. Settled: `discover_operations` does not return the input shape when its result holds one operation. Tools stay single-purpose, and the shape of a result does not change with the count. `init` stays non-interactive and flag-driven, with `--entrypoint`, `--name`, `--file` and `--force`. It never asks which file to use, even in an interactive shell, so it behaves the same in a terminal and in a script.
3. Settled: the check of decision 6 covers the envelope the package writes: tool inputs, the output envelope of `describe_operation`, and the top-level keys of a built input. `describe_operation` does not warn about property names. Names under `properties` are data, so an Ontology may have a property called `status`.
4. Settled: a result over the limit is never cut, as decision 10 says. The reader stops at `limit + 1` bytes, so the memory of a response is bounded by the limit. A read is an error that says how to ask for less. A saved write is a success without the object, so the model does not repeat it. Still open in [issue 24](https://github.com/sequeless/sequeless-home/issues/24): whether 262,144 bytes is the right limit, and whether the API should limit facet buckets, repeated related objects or the size of one object. None of these blocks the release.
5. Settled: tools declare no `outputSchema`. Result shapes vary by operation, so a declared schema would either reject the package's own results or teach hosts nothing. Revisit when the result shapes are stable. Adding the schema later is additive, so nothing here blocks it.
6. Settled: the package keeps the SDK default at shutdown, as decision 7 says. There is no wait and no new setting. Revisit on duplicate objects in real use, or on a host that reads a late answer.
7. Settled: this package stops a template with an unsupported form, by skipping the operation. ADR 0004 does not forbid such forms, and the templates it describes need only the three supported ones.
8. Settled: `engines` stays at `>=22`. `@modelcontextprotocol/server` 2.4.0 states `node >=20`, which is below it.
9. Settled: a delete must carry a version. Its template becomes `/objects/T/{id}{?version}`, with `version` required, and `If-Match` still works in its place. No version gives 428, as for edit. An old version gives 409 and deletes nothing. The model then reads the object again and decides whether to delete it. It does not retry by itself with the new version. This package needs no change, because it already supports the template form. The API does this since [pull request 376](https://github.com/sequeless/sequeless-prototype/pull/376), and ADR 0005 records it.
10. Settled: the SDK pin stays at 2.4.0, the version that the prototype used. At setup, read the changelogs up to the latest version (2.6.0 on 2026-12-29). Move the pin only for a security fix or a protocol feature that a host needs.
11. Settled: the API does not return the current version on a stale object write. The model reads the object again, so it sees what changed. The field can be added later without a change here, because this package keeps extensions.
