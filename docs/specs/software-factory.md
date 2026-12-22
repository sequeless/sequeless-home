# Specification: a software factory for the Sequeless repositories

- Status: proposed. The owner approves only the sections **Intent**, **Spec format** and **Now**.
- Language: this specification uses ASD-STE100 Simplified Technical English. Technical names stay as they are.
- Source: sequeless-prototype at `faa621a`. Nobody built or ran a part of the factory.

This file is a stack. Only the first slice has detail. Each later slice gets its detail when it moves to **Now**.

## Intent

Agents change a GitHub issue into small, checked pull requests (PRs). The owner does as little as possible:

| Work | Actions of the owner |
|---|---|
| Two-way | Open the issue. |
| One-way | Open the issue. Sign the spec with a passkey. |

At all times, the owner can comment on a proposal, pin an item in the queue, close a PR or stop all work.

The factory does the work between these actions. The spec is the most important part, because it defines "correct".

**Strategy.** Deliver small changes with low risk, and deliver frequently. Learn from each slice, then change or remove the later slices.

**Limits for all slices**

1. Work starts only from an issue that the owner opened, or from a bot proposal for that work. A bot proposal never approves itself.
2. One-way work needs an approval that only the owner can give. The approval applies to one commit SHA.
3. An agent never has a credential, and never approves, merges or releases. The bot, not the agent, turns on auto-merge. GitHub merges only when all required checks pass. A CI job, not the bot, decides the door and checks the approval. The factory acts on GitHub as a bot account. The project does not build a GitHub App.
4. An agent cannot change the checks that judge its work.
5. Evidence comes from the factory or from CI, never from the text of an agent.
6. The owner can stop all work immediately.

**Not a goal:** automatic releases, work for persons who are not the owner, and a general product for other teams.

## Overview

```mermaid
flowchart TB
    gh[GitHub<br/>issues, sub-issues, PRs, CI,<br/>private Project: the queue]
    subgraph build[What we build]
        rec[Receiver<br/>the only public part]
        fac[Factory<br/>controls each step]
        page[Private page<br/>passkey and stop switch<br/>Tailscale only]
        run[Runner<br/>agents work here]
    end
    you([Owner])
    ai[AI models]
    gh -- events --> rec --> fac
    fac -- sub-issues, PRs --> gh
    fac --> page
    fac --> run
    you --> page
    you --> gh
    run --> ai
```

```mermaid
flowchart TB
    issue([Owner opens an issue<br/>author ID approves])
    split[Agent splits it into sub-issues<br/>and orders the global queue]
    pin([Owner can pin items<br/>on the private Project])
    spec[Slot open: spec item<br/>draft PR, spec commit]
    sign([One-way: owner signs<br/>the spec SHA with a passkey])
    reorder[Agent orders the queue again<br/>size and door now known]
    code[Slot open: build item<br/>code commit, spec locked]
    gates[Gate check, factory checks, CI]
    readyF[Bot marks ready<br/>and turns on auto-merge]
    gate[CI door gate<br/>one-way: passkey signature]
    merge[GitHub merges<br/>merge commit, checks pass]

    issue --> split --> pin --> spec
    spec -- two-way --> reorder
    spec -- one-way --> sign --> reorder
    reorder --> code --> gates
    gates --> readyF --> gate --> merge
    merge -- agent updates proposals --> split
```

```mermaid
sequenceDiagram
    actor O as Owner
    participant G as GitHub and CI
    participant F as Factory and page
    participant A as Agent

    Note over O,A: Stop switch and cost limit work at all times

    O->>G: Open an issue
    G->>F: Event: issue opened
    F->>F: Check the author ID
    F->>A: Split the issue
    A-->>F: Items
    F->>G: Open public sub-issues (bot)
    F->>A: Order the global queue
    A-->>F: Order around the pins

    opt The owner objects
        O->>G: Move an item in the Project (this pins it)
        O->>G: Comment (read only from the owner ID)
    end

    Note over F: Spec item, when a slot is open
    F->>A: Write the spec and tests
    A-->>F: Spec
    F->>G: Open a draft PR with the spec commit
    opt One-way
        O->>F: Passkey signs the spec SHA
    end
    F->>A: Order the queue again

    Note over F: Build item, when a slot is open
    F->>A: Write the code
    A-->>F: Patch
    F->>F: Reject changes to spec, test, build and .github files
    F->>F: Door rules again on the code diff
    F->>F: Clean container: tests fail before, pass after
    F->>G: Read branch protection (gate check)
    F->>G: Push the code commit
    G->>G: CI runs the required checks and reports the test IDs
    G->>F: Event: check_suite completed

    F->>G: Mark ready, turn on auto-merge
    G->>G: CI door gate: door from the diff
    opt One-way
        G->>G: Verify the passkey signature of the spec
    end
    G->>G: Checks pass, merge commit
    G->>F: Event: merged
    F->>A: Update the proposals, order the queue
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
- After each merge, an agent proposes to keep, change, split or remove each remaining item. The owner objects only if necessary. A proposal stays in the scope of the parent issue. The factory posts each proposal as a comment on its sub-issue, so GitHub sends an alert. A removed item is closed with the label `removed`, and the owner can open it again.

## Spec format

A spec is a directory. It is the first commit of a draft PR. The code is the second commit of the same PR.

```text
docs/specs/<name>/
  spec.md        Markdown: why, what, limits, rollback. One page maximum.
  formal/        Contracts and models. Optional, from slice S5.
<target path>    Each acceptance test, at the path where the build runs it.
```

The spec commit adds each acceptance test at its `target` path. Thus, CI on the spec commit must fail for each `test` check. That failure is the "fail before" evidence.

Each part has a different purpose.

| Part | It answers | Checked by |
|---|---|---|
| Markdown | Why do we do this, and what is outside the scope? | The owner |
| Unit test | Does this example give the correct result? | JUnit |
| OpenJML contract | Is this method correct for all permitted inputs? | OpenJML, from S5 |
| TLA+ model | Is the design safe for each order of events? | TLC, from S5 |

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
    target: sequeless-app/src/test/java/org/sequeless/app/WriteLimitTest.java
  - id: A2
    says: "The error text is clear to a user."
    kind: owner
```

- Each acceptance item has one sentence in `says` and one check. The owner reads the sentence first, then the check.
- `kind` is `test` or `owner` until S5. `owner` means that a person examines the item. A spec has one `test` minimum.
- The orchestrator rejects a `kind` that it does not know. It never ignores one.
- If the sentence and the check do not agree, the spec is incorrect. The run stops and the owner corrects the spec.
- CI reports the ID of each test that ran and passed, from the JUnit XML. The factory compares these IDs with the `test` checks. A missing ID is a failure, also when CI is green.
- Use the weakest check that is sufficient. Use a test for an example, a contract for a critical decision, and a model for parallel work.

The `kind` field keeps the format open. A new tool adds a new kind and does not change an old spec.

**The door.** The agent proposes `door`, but the factory decides it with fixed rules. A change is one-way if it touches a public API, stored data, a migration, a release file or a repository that is released. The agent cannot make work two-way with a label.

- A change is two-way only if each path that it changes is on the allowlist of the repository. All other changes are one-way. The allowlist starts small.
- The factory applies the rules to the spec, and again to the diff of the code commit. If the second result is one-way, the item stops and waits for the owner.

## Now

### S1. One issue makes a global queue and one draft spec PR

**Result.** The owner opens an issue in the intake repository. The agent splits it into public sub-issues and orders one global queue in a private GitHub Project. When a slot is open, the factory takes the top item and opens one draft PR that contains only the spec commit.

**Question that this slice answers.** Do the order and the spec of the agent need few corrections from the owner?

**Door:** two-way. Stop the instance and close the sub-issues and PRs. **Exposure:** only the owner uses it.

This slice builds no code from a spec. The owner can already give the small spec to Claude Code by hand, so the slice is useful without S3.

**Acceptance items**

| Item | Check |
|---|---|
| **A1.** An issue that the owner opens gives sub-issues and a new order of the queue. The same event two times gives one set of sub-issues. | test |
| **A2.** Nothing starts for an event with an incorrect secret, an author who is not on the list, or the bot as author. The factory ignores comments from other accounts. | test |
| **A3.** The private Project shows the global queue. A move by the owner pins the item, and a new order keeps all pins. Only the owner and the bot can open the Project. A device outside the Tailscale network, or a login that is not the owner, cannot open the private page. | test |
| **A4.** The factory takes the top item only when a slot is open. It opens one draft PR with only the spec commit, in the format of this file. | test |
| **A5.** The runner contains no credential and can connect only to the egress proxy. The stop switch stops the running container, prevents a new run and turns off auto-merge on open PRs. At the daily cost limit, the proxy stops the run. | test |

**Structure**

- The receiver is a Cloud Run service. It verifies the webhook secret and puts the event in a Pub/Sub queue. It has no GitHub token.
- One Compute Engine instance has the orchestrator, the private page, the egress proxy and one runner container at a time. It has no public port.
- The runner uses the container pattern of `bbartolome/tride`, with these changes: no home directory mounts, no `docker.sock` and no Tailscale network. Its only network is an internal Docker network to the egress proxy. The proxy allows the model API and the package registries, for example Maven Central.
- The orchestrator, not the runner, starts the clean test container. The test container has the same limits as the runner.
- The egress proxy adds the model key, counts the tokens and stops a run at the daily cost limit.
- The private page uses `tailscale serve --https` on the full `ts.net` name. The owner sets this name one time, because a passkey works only with its name. The page accepts a request only when the Tailscale identity header is the login of the owner.
- The stop switch is on the private page.
- The owner opens all issues in one intake repository. The `repository` field of each item names the target repository.
- The factory uses the issue text from the `opened` event. An edit has an effect only if the sender ID is on the author list, because other accounts with write access can edit an issue.
- GitHub does not send a failed event again automatically. Thus, each hour the factory reads the open issues and comments in the intake repository and compares them with SQLite. It processes each one that it did not see. This needs only read access, not access to webhook settings.
- The runner reads issues and comments as text that is not trusted. The page shows all text from an issue or an agent as plain text.
- The bot account opens the sub-issues and the PRs, It is a machine user. It uses a fine-grained personal access token for the intake repository and each target repository, with only these permissions: contents, issues and pull requests (write), and administration (read, for the gate check). For the organization: projects (write). The token has an expiry date, and the owner renews it. The token stays in the orchestrator.
- A comment from the owner on a sub-issue, before the spec starts, makes the agent change the item. A comment from the owner on a draft PR makes the agent change the spec. A changed spec has a new SHA, and an old signature does not apply to it.
- The program is in a new private repository, `sequeless-factory`.

**Where the items live**

| Place | It holds | Why |
|---|---|---|
| Public sub-issues | The text of each item and the comments of the owner | GitHub sends alerts, and the owner can comment from a phone. |
| Private GitHub Project | The order of all sub-issues and PRs, the pins, and a `Status` field that shows the item state | The order stays private, and one place holds it. The owner sees the queue on GitHub, also from a phone. |
| Private page | The passkey signature and the stop switch | These need Tailscale and a passkey. |

- Each new issue starts a new order. After the factory creates sub-issues, it starts the new order itself. It does not wait for the events of the sub-issues, because the factory ignores events from the bot. A new order creates no issues, so it cannot start a loop.
- The agent orders only the items that are not pinned. The owner can unpin an item.
- Only the owner and the bot have access to the Project. Thus, each move that the bot did not make is a move by the owner, and it pins the item. A `Pinned` field shows the pin. The owner clears the field to unpin.
- The factory learns about moves from the `projects_v2_item` event of an organization webhook. Each hour, it also compares the Project with the last order that the bot wrote.
- The Project shows the state. SQLite keeps the state that the factory uses, and the attempts. If they do not agree, SQLite is correct, and the factory writes the Project again.
- An item in a slot does not move.
- The order gives no permission. The author ID, the door rules and the passkey do.

**Item states**

SQLite keeps the state of each item. Only the states with a slot use a slot.

| State | Slot | Next state |
|---|---|---|
| queued | no | spec |
| spec | yes | awaiting signature (one-way), queued for build (two-way), blocked |
| awaiting signature | no | queued for build |
| queued for build | no | build |
| build | yes | gates, blocked |
| gates | no | ready, blocked |
| ready | no | merged, blocked |
| blocked | no | queued, when the owner comments or moves the item |
| merged | no | |

An item gets the number of attempts in the settings for each state with a slot. Then it goes to `blocked`, the factory comments on the sub-issue, and the slot opens. S1 uses only `queued`, `spec`, `blocked` and `queued for build`.

**Settings**

| Setting | Default |
|---|---|
| Slots, the number of items that run at the same time | 1 |
| Authors whose issues start work | The owner |
| Daily cost limit | The owner gives it |
| Attempts before an item goes to `blocked` | 1 |

**Decisions that this slice delays**

| Port | First adapter | Possible later adapters |
|---|---|---|
| Items | Sub-issues, with the order in a private GitHub Project | |
| Approval | Passkey on the private page, from S4 | |
| Agent | Claude Code | opencode with Ollama |
| Check | JUnit, from S3 | OpenJML, TLC, Playwright, OpenAPI |

**Before the work starts, the owner gives:**

- the daily cost limit
- the numeric GitHub IDs of the authors
- the intake repository
- the bot account, with a fine-grained token for the intake and target repositories
- the Tailscale name of the private page
- a private GitHub Project, with access only for the owner and the bot
- an organization webhook for `projects_v2_item` events, to the receiver

## Next

The order is a proposal. The result of S1 can change it.

- **S2. The checks that judge the work are in place and can fail.** This slice comes before the first code commit. A gate-check program reads the target repository before each build item. Branch protection on `main` must require the listed CI checks and permit merge commits. Each called workflow must be pinned by commit SHA. sequeless-prototype now calls `sequeless-build` by the tag `workflows-v0.1.5`, and a tag can move. Each day, and after each change to a workflow, the factory sends one known-bad patch for each check, and CI must reject it. The program has read access only. A failure sends an alert and stops automatic merges. The check is also useful for PRs that the owner makes by hand. Question: do the present checks reject a bad patch?
- **S3. A two-way spec item gets a code commit and merges.** When a slot is open, the agent adds the code commit to the draft PR. The factory rejects a commit that changes a file from the spec commit, an acceptance test, a build file (for example `pom.xml`) or `.github/`. It applies the door rules again to the diff. The tests must fail before the code commit and pass after it, in a clean container. A different model reviews the change (see **Open questions**). Then the factory marks the PR ready and turns on auto-merge. GitHub merges with a merge commit when the required checks pass. A squash is not permitted, because it removes the spec commit. The factory records each automatic merge with its result, and a revert counts as a bad result. The first target is sequeless-prototype, because it is not released or deployed. Question: can an agent complete a small spec when the owner gives only this format?
- **S4. One-way work with a passkey.** The private page shows the spec at one SHA, with each sentence beside its check. The owner signs that SHA with a passkey. The owner signs only the spec, before the code exists. The owner does not examine the code. A commit from the GitHub web interface does not prove this, because GitHub signs it with its own key. The bot adds the signature to the PR. After the code commit, the bot marks the PR ready and turns on auto-merge, as for two-way work. The required CI job `door-gate` in the pinned workflow of `sequeless-build` decides if the PR can merge. It applies the door rules to the diff. For one-way work, it verifies the signature with the public key of the owner, which is in a protected path. It also verifies that the spec files at the head of the PR are the same as the files at the signed SHA. The check is a CI job, not a commit status from the bot, because branch protection can require that GitHub Actions is the source of a check. Any account with write access can post a commit status. One-way items wait in the queue until this slice works. Question: is approval from a phone safe and fast?
- **S5. Formal checks.** Add the kinds `jml` and `tla`. Try them on one critical decision class. The gate rejects JML text in a Java file from the agent, because `assume` can hide an error. Each formal check has a broken example that must fail. Question: does the owner understand a contract quickly enough to approve it?

## Open questions

The owner did not decide these items. Each one is a proposal.

- **The reviewer.** In S3 the reviewer is an agent: a different AI model, not a person. Proposal: the reviewer can send the work back one time, but it can never make the work pass. Limit 5 says that the text of an agent is not evidence.
- **The review check.** A commit status `factory/review` from the bot can be copied by any account with write access. Proposal: CI reads the result of the reviewer, or the reviewer stays advisory.
- **The review setting.** If branch protection requires an approving review, auto-merge never starts. Proposal: the S2 gate check examines this setting.
- **A revert.** Proposal: one revert of an automatic merge turns off auto-merge until the owner turns it on again.

## Later

- opencode and Ollama through Tailscale for small tasks.
- Full policy rules for migrations, public Java types and release files. S3 has only the allowlist.
- Blockers between items.
- Library repositories, where each change needs a release that the owner merges.
- Canary releases, when an application is deployed.

Earlier commits in [PR #19](https://github.com/sequeless/sequeless-home/pull/19) contain more detail. Commit `78cb862` has a full page for the code slice, and commit `999ffa8` has most of the items in this list. Use them as a source of ideas, not as an approved design.
