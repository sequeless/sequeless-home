# Specification: a software factory for the Sequeless repositories

- Status: proposed. The owner approves only the sections **Intent**, **Spec format** and **Now**.
- Language: this specification uses ASD-STE100 Simplified Technical English. Technical names stay as they are.
- Source: sequeless-prototype at `faa621a`. Nobody built or ran a part of the factory.

This file is a stack. Only the first slice has detail. Each later slice gets its detail when it moves to **Now**.

## Intent

Agents change a GitHub issue into small, checked pull requests (PRs). The owner makes three decisions:

1. Which items come first?
2. Is the spec correct?
3. Can the code merge?

The factory does the work between these decisions. Decision 2 is the most important, because the spec defines "correct".

**Strategy.** Deliver small changes with low risk, and deliver frequently. Learn from each slice, then change or remove the later slices.

**Limits for all slices**

1. No build starts without an approval that only the owner can give.
2. An approval applies to one commit SHA. A new commit needs a new approval.
3. An agent never has a credential, and never approves, merges or releases.
4. An agent cannot change the checks that judge its work.
5. The owner can stop all work immediately.

**Not a goal:** automatic releases, work for persons who are not the owner, and a general product for other teams.

## Overview

```mermaid
flowchart TB
    gh[GitHub<br/>issues, specs, code]
    subgraph build[What we build]
        rec[Receiver<br/>the only public part]
        fac[Factory<br/>controls each step]
        page[Private page<br/>Tailscale only]
        run[Runner<br/>agents work here]
    end
    you([Owner])
    ai[AI models]
    gh -- events --> rec --> fac
    fac -- PRs --> gh
    fac --> page
    fac --> run
    you --> page
    you --> gh
    run --> ai
```

```mermaid
sequenceDiagram
    participant G as GitHub
    actor O as Owner
    participant F as Factory
    participant A as Agent

    Note over G,A: Give an idea
    O->>G: Label an issue
    G->>F: Event: issue labeled

    loop Until no items remain
        Note over G,A: Prioritize on the private page
        F->>A: Split the issue, or examine the remaining items
        A-->>F: Small items, or changes to them
        F->>O: Items with risk and a recommendation
        O->>F: Set the order and remove items

        Note over G,A: Approve a small spec
        F->>A: Write the spec for the Now items only
        A-->>F: Markdown and tests
        F->>G: Open the spec PR
        O->>G: Approve
        G->>F: Event: spec approved

        Note over G,A: Build and merge
        F->>A: Build
        A-->>F: Code
        F->>F: Run the checks
        F->>G: Open the code PR
        O->>G: Merge
        G->>F: Event: merged
    end
```

## The stack

The factory uses this method for its work, and this file uses it for the factory.

| Layer | Detail |
|---|---|
| **Now** | One page. The owner approves it. |
| **Next** | One paragraph for each item |
| **Later** | One line for each item |
| **Removed** | Kept in an archive. The owner can restore it. |

- **Now** contains one slice. It has one result, five acceptance items maximum, and one question that it answers.
- A slice delays a decision behind a port when possible. It adds a setting only when the slice uses it.
- Flexible does not mean undecided. Examine public APIs, event formats, stored data, identity and security early, because they are difficult to change.
- One-way steps come as late as possible.
- After each merge, an agent proposes to keep, change, split or remove each remaining item. The owner objects only if necessary.

## Spec format

A spec is a directory. One approval includes all its files.

```text
docs/specs/<name>/
  spec.md        Markdown: why, what, limits, rollback. One page maximum.
  acceptance/    Tests that a tool runs.
  formal/        Contracts and models. Optional, from slice S4.
```

Each part has a different purpose.

| Part | It answers | Checked by |
|---|---|---|
| Markdown | Why do we do this, and what is outside the scope? | The owner |
| Unit test | Does this example give the correct result? | JUnit |
| OpenJML contract | Is this method correct for all permitted inputs? | OpenJML, from S4 |
| TLA+ model | Is the design safe for each order of events? | TLC, from S4 |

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
- `kind` is `test` or `owner` until S4. `owner` means that a person examines the item. A spec has one `test` minimum.
- The orchestrator rejects a `kind` that it does not know. It never ignores one.
- If the sentence and the check do not agree, the spec is incorrect. The run stops and the owner corrects the spec.
- Use the weakest check that is sufficient. Use a test for an example, a contract for a critical decision, and a model for parallel work.

The `kind` field keeps the format open. A new tool adds a new kind and does not change an old spec.

## Now

### S1. One labeled issue makes one small spec

**Result.** The owner labels an issue and prioritizes its items on the private page. One draft spec PR opens for the items in **Now**.

**Question that this slice answers.** Does prioritization make the spec small enough to read and approve quickly?

**Door:** two-way. Stop the instance and close the PRs. **Exposure:** only the owner uses it.

This slice builds no code from a spec. The owner can already give the small spec to Claude Code by hand, so the slice is useful without S2.

**Acceptance items**

| Item | Check |
|---|---|
| **A1.** The label `write-spec` from the owner, on an issue from a listed author, gives a list of small items. The same event two times gives one list. | test |
| **A2.** Nothing starts for an event with an incorrect secret, a label from a different person, or an author who is not on the list. | test |
| **A3.** The owner can move, split, remove and restore items on the page. A device outside the Tailscale network cannot open the page. | test |
| **A4.** The spec PR contains only the items in **Now**, in the format of this file. The items and their order do not appear on GitHub. | test |
| **A5.** The runner contains no credential and can connect only to the egress proxy. The stop switch and the daily cost limit prevent a new run. | test |

**Structure**

- The receiver is a Cloud Run service. It verifies the webhook secret and puts the event in a Pub/Sub queue. It has no GitHub token.
- One Compute Engine instance has the orchestrator, the private page, the egress proxy and one runner container at a time. It has no public port.
- The factory uses the issue text and the sender ID from the event. A later edit of the issue has no effect until the owner adds the label again.
- GitHub does not send a failed event again automatically. Thus, the factory asks GitHub for failed events each hour and requests them again.
- The runner reads the issue as text that is not trusted. The page shows all text from an issue or an agent as plain text.
- The bot account opens the PR. Its token stays in the orchestrator, and the proxy adds the model key.
- The program is in a new private repository, `sequeless-factory`.

**Open choice: where do the items live?** S1 starts with the private page. The alternative is one GitHub issue for each item, where a label approves it. Issues need less software and give notifications. But issues in this repository are public, and any account with sufficient access can add a label. The owner explores this choice before S1 starts.

**Decisions that this slice delays**

| Port | First adapter | Possible later adapters |
|---|---|---|
| Items | Private page and SQLite | GitHub issues |
| Approval | Git commit with the key of the owner, from S2 | Passkey on the private page |
| Agent | Claude Code | opencode with Ollama |
| Check | JUnit, from S2 | OpenJML, TLC, Playwright, OpenAPI |

**Before the work starts, the owner gives:**

- the answer to the open choice
- the daily cost limit
- the list of issue authors
- write access for the bot account

## Next

The order is a proposal. The result of S1 can change it.

- **S2. One approved spec makes one code PR.** The owner signs the spec commit on a local computer, and the factory accepts only that key. The tests must fail before the patch and pass after it, in a clean container. The factory rejects a patch that changes an acceptance file or `.github/`. The first target is sequeless-prototype, because it is not released or deployed. Question: can an agent complete a small spec when the owner gives only this format?
- **S3. Approval with a passkey.** The private page shows the spec at one SHA, with each sentence beside its check. The owner approves with a passkey, so a local computer is not necessary. Question: is approval from a phone safe and fast?
- **S4. Formal checks.** Add the kinds `jml` and `tla`. Try them on one critical decision class. The gate rejects JML text in a Java file from the agent, because `assume` can hide an error. Each formal check has a broken example that must fail. Question: does the owner understand a contract quickly enough to approve it?

## Later

- A second agent reviews each PR.
- Questions with a recommendation, where the owner objects only if necessary.
- opencode and Ollama through Tailscale for small tasks.
- Policy rules for migrations, public Java types and release files.
- More than one ticket for each slice, with blockers and parallel runs.
- Library repositories, where each change needs a release that the owner merges.
- Trust levels and automatic merge for documents.
- Canary releases, when an application is deployed.

Two commits in [PR #19](https://github.com/sequeless/sequeless-home/pull/19) contain earlier detail. Commit `78cb862` has a full page for S2, and commit `999ffa8` has most of the items in this list. Use them as a source of ideas, not as an approved design.
