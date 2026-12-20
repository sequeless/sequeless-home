# Specification: a software factory for the Sequeless repositories

- Status: proposed. The owner approves only the sections **Intent**, **Spec format** and **Now**.
- Language: this specification uses ASD-STE100 Simplified Technical English. Technical names stay as they are.
- Source: sequeless-prototype at `faa621a`. Nobody built or ran a part of the factory.

This file is a stack. Only the first slice has detail. Each later slice gets its detail when it moves to **Now**.

## Intent

Agents change an approved spec into a pull request (PR). The owner approves the specification, because it defines "correct". The gates check the remaining work.

**Strategy.** Deliver small changes with low risk, and deliver frequently. Learn from each slice, then change or remove the later slices.

**Limits for all slices**

1. No build starts without an approval that only the owner can give.
2. An approval applies to one commit SHA. A new commit needs a new approval.
3. An agent never has a credential, and never approves, merges or releases.
4. An agent cannot change the checks that judge its work.
5. The owner can stop all work immediately.

**Not a goal:** automatic releases, work for persons who are not the owner, and a general product for other teams.

## The stack

```mermaid
flowchart LR
    later[Later<br/>one line] --> next[Next<br/>one paragraph]
    next --> now[Now<br/>one page]
    now -- owner approves --> build[Build and merge]
    build --> learn[Learn]
    learn -- keep, change,<br/>split or remove --> next
    learn --> later
```

- **Now** contains one slice. It has one result, five acceptance items maximum, and one question that it answers.
- A slice delays a decision behind a port when possible. It adds a setting only when the slice uses it.
- Flexible does not mean undecided. Examine public APIs, event formats, stored data, identity and security early, because they are difficult to change.
- One-way steps come as late as possible.

## Spec format

A spec is a directory. One approval includes all its files.

```text
docs/specs/<name>/
  spec.md        Markdown: why, what, limits, rollback. One page maximum.
  acceptance/    Tests that a tool runs.
  formal/        Contracts and models. Optional, from slice S2.
```

Each part has a different purpose.

| Part | It answers | Checked by |
|---|---|---|
| Markdown | Why do we do this, and what is outside the scope? | The owner |
| Unit test | Does this example give the correct result? | JUnit |
| OpenJML contract | Is this method correct for all permitted inputs? | OpenJML, from S2 |
| TLA+ model | Is the design safe for each order of events? | TLC, from S2 |

`spec.md` starts with this block:

```yaml
slice: limit-writes
repository: sequeless-prototype
door: two-way
exposure: disabled     # disabled, preview or enabled
rollback: "Revert the PR."
checks:
  - id: A1
    says: "A write above the limit is rejected."
    kind: test
    file: acceptance/WriteLimitTest.java
    target: sequeless-app/src/test/java/org/sequeless/app/WriteLimitTest.java
  - id: A2
    says: "The error text is clear to a user."
    kind: owner
```

- Each acceptance item has one sentence in `says` and one check. The owner reads the sentence first, then the check.
- `kind` is `test` or `owner` in the first slice. `owner` means that a person examines the item. A spec has one `test` minimum.
- The orchestrator rejects a `kind` that it does not know. It never ignores one.
- If the sentence and the check do not agree, the spec is incorrect. The run stops and the owner corrects the spec.
- Use the weakest check that is sufficient. Use a test for an example, a contract for a critical decision, and a model for parallel work.

The `kind` field keeps the format open. A new tool adds a new kind and does not change an old spec.

## Now

### S1. One approved spec makes one draft PR

**Result.** The owner marks a signed spec PR in this repository as ready. One draft PR with code opens in sequeless-prototype.

**Question that this slice answers.** Can an agent complete a small spec when the owner gives only this format?

**Door:** two-way. Stop the instance and close the PRs. **Exposure:** only the owner uses it.

```mermaid
sequenceDiagram
    actor O as Owner
    participant G as GitHub
    participant F as Orchestrator
    participant R as Runner
    O->>G: Push a signed spec and mark it ready
    F->>G: Look for spec PRs each minute
    F->>F: Verify the key and the format
    F->>R: Start the tests without a change
    R-->>F: The tests fail, as necessary
    F->>R: Start the agent
    R-->>F: Patch
    F->>R: Start the tests in a clean container
    R-->>F: The tests pass
    F->>G: Open a draft PR with the results
    O->>G: Examine and merge
```

**Acceptance items**

| Item | Check |
|---|---|
| **A1.** A spec PR that is ready and has only commits with the key of the owner makes exactly one draft PR. This is also true after a restart. | test |
| **A2.** Nothing starts for a PR from a fork, or for a commit with no signature, a different key or the GitHub website key. | test |
| **A3.** The runner contains no credential. It can connect only to the egress proxy. | test |
| **A4.** A PR opens only if each `test` fails before the patch and passes after it. A patch that changes an acceptance file or `.github/` is rejected. | test |
| **A5.** The stop switch and the daily cost limit prevent a new run. | test |

**Structure**

- One Google Compute Engine instance has the orchestrator, the egress proxy and one runner container at a time. It has no public port.
- The orchestrator is in a new private repository, `sequeless-factory`.
- The bot account opens the PR. Its token stays in the orchestrator.
- The egress proxy adds the model key. The runner does not see it.
- The orchestrator fills a Maven repository before the run. The parent POM is in GitHub Packages, and a read needs a token.
- If the spec is not clear, the run ends with one comment on the spec PR. The owner corrects the spec and signs it again.

**Decisions that this slice delays**

| Port | First adapter | Possible later adapters |
|---|---|---|
| Approval | Git commit with the key of the owner | Passkey on a private page |
| Event source | Look at GitHub each minute | Webhook |
| Agent | Claude Code | opencode with Ollama |
| Check | JUnit | OpenJML, TLC, Playwright, OpenAPI |
| Run store | SQLite | PostgreSQL |

**Before the work starts, the owner gives:** the daily cost limit, the public signing key, and write access for the bot account.

## Next

The order is a proposal. The result of S1 can change it.

- **S2. Formal checks.** Add the kinds `jml` and `tla`. Try them on the ticket decision class of the orchestrator. The gate rejects JML text in a Java file from the agent, because `assume` can hide an error. Each formal check has a broken example that must fail. Question: does the owner understand the contract quickly enough to approve it?
- **S3. Private approval page.** Tailscale Serve shows the spec at one SHA, with each sentence beside its check. The owner approves with a passkey. Question: is approval from a phone safe and fast?
- **S4. Private board.** The page shows Now, Next and Later. The owner can move, split, remove and restore a slice. An agent proposes a change after each merge. An idea that nobody touches for 30 days goes to the archive.

This repository is public. From S4, the items in Next and Later stay in `sequeless-factory`, and only an approved slice comes here.

## Later

- An agent drafts a spec from an issue with the `write-spec` label and a listed author.
- A second agent reviews each PR.
- Questions with a recommendation, where the owner objects only if necessary.
- opencode and Ollama through Tailscale for small tasks.
- Webhooks, if one minute is too slow.
- Policy rules for migrations, public Java types and release files.
- More than one ticket for each slice, with blockers and parallel runs.
- Library repositories, where each change needs a release that the owner merges.
- Trust levels and automatic merge for documents.
- Canary releases, when an application is deployed.

Commit `999ffa8` in [PR #19](https://github.com/sequeless/sequeless-home/pull/19) contains earlier detail for most of these items. Use it as a source of ideas, not as an approved design.
