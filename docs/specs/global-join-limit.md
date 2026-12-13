# Specification: a global limit on joins in filters

- Status: draft. This specification documents a fix. It does not change code.
- Code change: sequeless-prototype. This repository only records the change.
- Language: plain short sentences, active voice, no contractions and no em dashes. Technical names stay as they are.
- Source: the facts come from the commits below. Nobody ran a build, a test or a server for this specification.

| Repository | Commit |
|---|---|
| sequeless-home | `1d31c78` (base of this branch) |
| sequeless-prototype | `27711fd9` (origin/main, 2026-12-13) |
| sequeless-query | `cd98452` (origin/main) |

## Goal

A filter can reach a related object with a one-hop path, such as `assignedTo.name is 'Ada'`. Sequeless resolves the path to a list of ids. Today it refuses a path that matches more than 1000 objects. This fix makes that limit one global setting. It also makes the server read every matching id.

When the work is complete:

- The limit is the setting `sequeless.query.join.max-targets`. Its default is 1000.
- The value `0` removes the limit.
- The target read goes through every page until it has every matching id.
- No application, tenant, type, relationship or request can change the limit.

## Current behaviour

These facts hold at `27711fd9`.

- `PathResolver.java` in `sequeless-app/src/main/java/org/sequeless/app/query/filter/`:
  - Line 33 sets `PAGE_SIZE = 500`. The query port accepts a page size of 500 at most (`query-core/.../api/Page.java:25`).
  - Line 36 sets `MAX_TARGETS = 1000`. No setting changes it.
  - Lines 94 to 106 read page 0. They read page 1 only when the total is over 500. They never read page 2.
  - Lines 97 to 100 refuse a total over 1000 with "Path '...' matches more than 1000 objects; narrow the filter".
- `DefaultObjectQueryService.java:159` creates `new PathResolver(browsePort)`.
- The `sequeless.query` key already exists. `sequeless.query.adapter` selects the query adapter (`docs/configuration.md`).
- The prototype sets no request or database deadline. A search of `sequeless-app` and `docs/configuration.md` finds no timeout setting.

Raising `MAX_TARGETS` alone is wrong. The read stops at page 1. A raised limit would return the first 1000 ids and no error. The loop is part of the same change.

## Name

The key is `sequeless.query.join.max-targets`. `sequeless.query` is the existing namespace of the query port. `join` names the feature, a one-hop path in a filter. `max-targets` matches the constant `MAX_TARGETS` and uses the kebab-case of keys such as `sequeless.api.json-ld.enabled`.

## Decisions

If the owner does not agree with a decision, change this section before the work starts.

- **D1.** One global setting, read at startup. Spring binds it, as it binds the other `sequeless.*` keys. The value reaches `PathResolver` through its constructor.
- **D2.** The default is 1000. An unset key behaves as it does today. Nobody sees a change unless they set the key.
- **D3.** The value `0` means no limit. An empty value is not used, because it looks like "not set" and is easy to confuse with the default. A negative value stops the application at startup.
- **D4.** The limit counts the objects that match one path in one filter. The refusal happens when that count is over the limit.
- **D5.** The refusal names the configured value. The message is "Path '<path>' matches more than <limit> objects; narrow the filter".
- **D6.** The setting is global only. It is not per application, per tenant, per type, per relationship or per request. A registered application cannot change it. The limit protects the server's memory and database work. A per-tenant value would let one tenant use the budget of the whole server.
- **D7.** Page size stays 500. The loop reads pages of 500 until it has every id.
- **D8.** If a page is empty before the total is reached, the matches most likely changed during the read. The read fails. It never returns a partial list. The failure is not the refusal "narrow the filter", because the filter did not cause it.

## Behaviour

| Limit | Matching objects | Result | Browses |
|---|---|---|---|
| unset, or 1000 | 0 to 1000 | every id | pages 0 and 1, as today |
| unset, or 1000 | 1001 or more | refused, names 1000 | page 0 only |
| 1500 | 1500 | every id, in page order | 3 |
| 1500 | 1501 or more | refused, names 1500 | page 0 only |
| 0 | any | every id, no refusal | one for each page of 500 |

## Open item: request deadline

This specification does not add a request deadline. It is a separate item.

With no limit, a filter that matches millions of objects reads every page. It holds every id in memory, then sends one `IN` list to the database. Only a deadline stops such a request early. The prototype has no deadline at `27711fd9`.

A later specification must give a timeout its own error response. The user must see the difference:

- A timeout says that the request ran too long.
- The refusal says that the filter matches too many objects, and asks the user to narrow the filter.

## Code change

The code change belongs to sequeless-prototype. This repository does not change code.

- `PathResolver.java`: the constructor takes the limit. `targetIds` takes the limit as a parameter and loops over pages. The constant `MAX_TARGETS` goes away. A suggested signature is `static List<ObjectId> targetIds(String path, int maxTargets, IntFunction<QueryResult> page)`, where `0` means no limit.
- `DefaultObjectQueryService.java` passes the value on. A properties class binds the key, as `JenaOntologyProperties` does.
- `sequeless-app/src/main/resources/application.yaml`: add `query.join.max-targets: 1000`, with a comment that says `0` removes the limit.
- `docs/configuration.md`: add a short section. The setting is not an adapter property, as the API base path section says.
- `PathResolverTest.java`: update the four existing cases to the new signature.

## Tests

Add these cases to `PathResolverTest`:

1. **Default refuses above 1000.** Limit 1000, total 1001. The refusal names 1000.
2. **Default reads the same pages as today.** Limit 1000, total 600. Two browses. All 600 ids.
3. **Raised limit returns all ids.** Limit 1500, total 1500 over three pages of 500. All 1500 ids in page order. Three browses.
4. **No limit returns all ids.** Limit 0, total 2500 over five pages. All 2500 ids. No refusal.
5. **Refusal names the value.** Limit 1500, total 1501. The message contains `1500`.
6. **Empty page stops the read.** Limit 0, total 1000, page 1 empty. The read fails and returns no ids.
7. **Unset key gives 1000.** Spring context test. Without the key, a total of 1001 is refused.
8. **Negative value stops startup.** Spring context test with `-1`.

## Checks

1. Run the tests above and the existing `PathResolverTest` cases in sequeless-prototype. All pass.
2. Run `git grep MAX_TARGETS` in sequeless-prototype. It finds no match.

## Out of scope

- The request deadline (see above).
- The page size of 500, which the query port sets.
- Per-application, per-tenant or per-relationship limits (D6).
- The filter language.

## Risks

- A raised constant without the loop returns a short list with no error. Test 3 catches this.
- With `0`, memory and database work grow with the number of matches. Until the deadline item lands, operators take this risk.
- A write between two page reads can move rows. A read can then miss or repeat an id. Any paged browse has this issue. This fix does not change it.
