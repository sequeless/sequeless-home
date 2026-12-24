# Specification: a software factory for the Sequeless repositories

- Status: proposed. Round 3 revision. The owner approves only the sections **Intent**, **Spec format** and **Now**.
- Language: this specification uses ASD-STE100 Simplified Technical English. Technical names stay as they are.
- Source: sequeless-prototype at `faa621a`, where CI job `build / maven` failed (run 50009053689). S1 needs no green CI, because it opens draft PRs and merges nothing; S3 needs green CI. Nobody built or ran a part of the factory.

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
    merge[GitHub merges<br/>rebase merge, checks pass]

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

    Note over O,A: Stop switch and run timeout work at all times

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
    G->>G: Checks pass, rebase merge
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

> Round 3 changed this section. Owner approval needed.

A spec is a directory. It is the first commit of a draft PR. The code is the second commit of the same PR.

```text
docs/specs/<name>/
  README.md      Markdown: why, what, limits, rollback. One page maximum.
  formal/        Contracts and models. Optional, from slice S5.
<target path>    Each acceptance test, at the path where the build runs it.
```

Each README starts with a top-level title that names the spec, for example `# UX implementation spec: <title>`.

The spec commit adds each acceptance test at each target path. Thus, CI on the spec commit must fail for each `test` check. That failure is the "fail before" evidence.

Each part has a different purpose.

| Part | It answers | Checked by |
|---|---|---|
| Markdown | Why do we do this, and what is outside the scope? | The owner |
| Unit test | Does this example give the correct result? | JUnit |
| OpenJML contract | Is this method correct for all permitted inputs? | OpenJML, from S5 |
| TLA+ model | Is the design safe for each order of events? | TLC, from S5 |

`README.md` starts with this block:

```yaml
slice: limit-writes
repository: sequeless-prototype
door: two-way
exposure: disabled
rollback: "Revert the PR."
checks:
  - id: S1-A1
    says: "A write above the limit is rejected."
    kind: test
    targets: [sequeless-app/src/test/java/org/sequeless/app/WriteLimitTest.java]
  - id: S1-A2
    says: "The error text is clear to a user."
    kind: owner
```

- Each acceptance item has one sentence in `says` and one check. The owner reads the sentence first, then the check.
- `kind` is `test` or `owner` until S5. `owner` means that a person examines the item. A spec has one `test` minimum.
- The orchestrator rejects a `kind` that it does not know. It never ignores one.
- If the sentence and the check do not agree, the spec is incorrect. The run stops and the owner corrects the spec.
- CI reports the ID of each test that ran and passed, from the JUnit XML. This needs a `sequeless-build` release with JUnit reporting; the `workflows-v0.1.5` tag has none. The factory compares these IDs with the `test` checks. A missing ID is a failure, also when CI is green.
- Use the weakest check that is sufficient. Use a test for an example, a contract for a critical decision, and a model for parallel work.

The `kind` field keeps the format open. A new tool adds a new kind and does not change an old spec.

**The door.** The agent proposes `door`, but the factory decides it with fixed rules. A change is one-way if it touches a public API, a service provider interface (SPI), stored data (for example a migration), a release file, or a repository that is released. The agent cannot make work two-way with a label.

- A change is two-way only if each path that it changes is on the allowlist of the target repository, kept in the factory repository. All other changes are one-way. The allowlist is a factory file, added by the S3 slice.
- The factory applies the rules to the spec, and again to the diff of the code commit. If the second result is one-way, the item stops and waits for the owner.

## Now

> Round 3 changed this section. Owner approval needed.

### S1. One issue makes a global queue and one draft spec PR

**Result.** The owner opens an issue in `sequeless-home` with the label `factory`. The agent splits it into public sub-issues and orders one global queue in a private GitHub Project. When a slot is open, the factory takes the top item and opens one draft PR that contains only the spec commit.

**Question that this slice answers.** Do the order and the spec of the agent need few corrections from the owner?

**Door:** two-way. Stop the instance and close the sub-issues and PRs. **Exposure:** preview (only the owner uses it).

This slice builds no code from a spec. The owner can already give the small spec to Claude Code by hand, so the slice is useful without S3.

**Acceptance items**

The checks use the format of **Spec format**. Each test target is a test file in `sequeless-factory`.

```yaml
slice: s1-one-issue-queue
repository: sequeless-factory
door: two-way
exposure: preview
rollback: "Stop the instance; close the sub-issues and draft PRs."
checks:
  - id: S1-A1
    says: "One issue gives one set of sub-issues and one new order of the queue, and the same event twice gives the same result."
    kind: test
    targets: [factory/test/order/split.test.ts, factory/test/tracker/tracker.test.ts, factory/test/orchestrator/orchestrator.test.ts]
  - id: S1-A2
    says: "Nothing starts for an event with an incorrect secret, an author who is not on the list, the bot as author, or no label `factory`, and the factory ignores comments from other accounts; the receiver accepts `issue_comment` events, which include comments on pull requests."
    kind: test
    targets: [factory/test/intake/rules.test.ts, factory/test/intake/receiver.test.ts, factory/test/intake/poll.test.ts, factory/test/orchestrator/orchestrator.test.ts]
  - id: S1-A3
    says: "The private Project shows the global queue, a move by the owner pins the item, a new order keeps all pins, and a request that lacks the owner's identity header, or that carries another login, gets no private page."
    kind: test
    targets: [factory/test/order/pins.test.ts, factory/test/order/queue.test.ts, factory/test/tracker/tracker.test.ts, factory/test/page/page.test.ts, factory/test/orchestrator/orchestrator.test.ts]
  - id: S1-A4
    says: "The factory takes the top item only when a slot is open, and it opens one draft PR with only the spec commit, in the format of the spec."
    kind: test
    targets: [factory/test/tracker/tracker.test.ts, factory/test/orchestrator/orchestrator.test.ts]
  - id: S1-A5
    says: "The runner has no credential and can connect only to the egress proxy; the stop switch stops the running containers and prevents new runs; and the run timeout stops a run."
    kind: test
    targets: [factory/test/agent/isolation.test.ts, factory/test/egress/proxy.test.ts, factory/test/page/page.test.ts, factory/test/orchestrator/orchestrator.test.ts]
```

**Structure**

- The receiver is a service on the factory instance, reached through Tailscale Funnel. It verifies the webhook signature and puts the event in the factory's queue. It has no GitHub token. It is the only public part of the factory.
- One Compute Engine instance has the orchestrator, the private page, the egress proxy and one runner container at a time. Its one public port is the webhook receiver's, through Tailscale Funnel.
- The runner uses its own image, with opencode as the agent. It has no home directory mount, no `docker.sock`, and it is not on the tailnet. Its only network is `factory-runner-net`, an internal network whose only other member is the egress proxy. The proxy forwards only the model's HTTP paths to the Ollama endpoint on the tailnet, and no other host.
- From S3, the orchestrator, not the runner, starts the clean test container. The test container has the same limits as the runner.
- The egress proxy adds no key. It forwards only to the Ollama endpoint.
- The private page uses `tailscale serve --https` on the full `ts.net` name. The owner sets this name one time, because a passkey works only with its name. The page accepts a request only when the Tailscale identity header is the login of the owner.
- The stop switch is on the private page.
- The owner opens all issues in `sequeless-home`, with the label `factory`. The `repository` field of each item names the target repository.
- The factory uses the issue text from the `opened` event. An edit has an effect only on an issue that the owner opened (the issue's author ID is on the author list), because other accounts with write access can edit an issue.
- GitHub does not send a failed event again automatically. Thus, each hour the factory reads the open issues and comments in `sequeless-home` and compares them with SQLite. It processes each one that it did not see. This needs only read access, not access to webhook settings.
- The runner reads issues and comments as text that is not trusted. The page shows all text from an issue or an agent as plain text.
- The bot account opens the sub-issues and the PRs. It is a machine user. It uses a fine-grained personal access token for `sequeless-home` and each target repository, with only these permissions: contents, issues and pull requests (write). For the organization: Projects (write). The S1 token has no administration permission; the S2 gate check adds it. If a Project write is refused, the order stays in SQLite, and each parent gets a comment. The token has an expiry date, and the owner renews it. The token stays in the orchestrator.
- A comment from the owner on a sub-issue changes the item only when the item is blocked, and then the item goes back to the queue. A comment on a draft PR changes nothing in S1. A changed spec has a new SHA, and an old signature does not apply to it.
- The program is in a new public repository, `sequeless-factory`.

**Work items**

Each item is one agent's job, in the new repository `sequeless-factory`.

- **CORE-1.** The TypeScript package type-checks and tests on the Node major in `factory/.nvmrc` and an in-memory double for each port.
- **GCP-1.** `infra/gcp/factory-gcp` has five subcommands: `up`, `status`, `deploy`, `stop` and `resume`.
- **HOME-1.** On the owner's Mac, compose project `llm-proxy` runs a Tailscale node, `llm-proxy`, with `tag:llm-proxy`, and a forwarder.
- **INTAKE-1.** The receiver is a service on the factory instance, reached through Tailscale Funnel (owner, 2026-12-22).
- **TRACK-1.** `createTracker` implements the `Tracker` port with the GitHub REST and GraphQL APIs: sub-issues, the Project rows, the draft PR, comments, and the open-issue list.
- **ORDER-1.** Pure functions that split an issue into sub-issue titles and bodies, order the queue around pins, and detect owner moves.
- **AGENT-1.** `createOpencodeAgent` runs one agent task in a runner container.
- **EGRESS-1.** A reverse proxy and the runner's only route.
- **PAGE-1.** A page on port 8088 that shows the queue as plain text, only to the owner.
- **ORCH-1.** The process that joins the adapters and runs S1: startup recovery, a durable intake queue, a worker that decides and handles each event, the spec runs with their attempts and run timeout, the STOP file, and the hourly reconcile.
- **DEPLOY-1.** One compose project on the instance runs the orchestrator, the page and the egress proxy.

**Where the items live**

| Place | It holds | Why |
|---|---|---|
| Public sub-issues | The text of each item and the comments of the owner | GitHub sends alerts, and the owner can comment from a phone. |
| Private GitHub Project | The order of all sub-issues and PRs, the pins, and a `Factory state` field that shows the item state | The order stays private, and one place holds it. The owner sees the queue on GitHub, also from a phone. |
| Private page | The passkey signature and the stop switch | These need Tailscale and a passkey. |

- Each new issue starts a new order. After the factory creates sub-issues, it starts the new order itself. It does not wait for the events of the sub-issues, because the factory ignores events from the bot. A new order creates no issues, so it cannot start a loop.
- The agent orders only the items that are not pinned. The owner can unpin an item.
- Only the owner and the bot have access to the Project. Thus, each move that the bot did not make is a move by the owner, and it pins the item. A `Pinned` field shows the pin. The owner clears the field to unpin.
- The factory learns about moves by comparing the Project with the last order that the bot wrote, before each Project write and once an hour.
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

An item gets the number of attempts in the settings for each state with a slot. Then it goes to `blocked`, the factory comments on the sub-issue, and the slot opens. S1 uses four states, and these transitions are the only ones it makes:

| From | To | When | Slot | Attempts |
|---|---|---|---|---|
| (none) | queued | the sub-issues exist, and the order is written | no | 0 |
| queued | spec | the top `queued` item is taken, a slot is free, and no STOP file exists | yes | unchanged |
| spec | queued_for_build | the draft PR is open | no | unchanged |
| spec | queued | the run returned `killed`, the model endpoint was unreachable, or startup recovery found the item in `spec` | no | not charged |
| spec | queued | the run returned `timeout` or `error`, the spec failed validation, or a tracker or store call threw in the spec path, and attempts are below `attempts` | no | +1 |
| spec | blocked | the same failures, and attempts reached `attempts`; one comment on the sub-issue | no | +1 |
| spec | blocked | `ciAccepted` is not `true`; one comment on the sub-issue | no | unchanged |
| blocked | queued | the owner comments on the sub-issue, or moves the item in the Project | no | reset to 0 |

Not used in S1: `awaiting_signature`, `build`, `gates`, `ready`, `merged`. A `queued_for_build` item waits for S3.

**Settings**

The settings file is one JSON object. The owner values are set in the local settings file and are never committed.

| Setting | Value |
|---|---|
| `org` | `sequeless` (committed default) |
| `intakeRepo` | `sequeless/sequeless-home` (committed default) |
| `targetRepo` | `sequeless/sequeless-prototype` (committed default) |
| `label` | `factory` (committed default) |
| `slots` | 1 (committed default): the number of items that run at the same time |
| `attempts` | 1 (committed default): the attempts of an item before it goes to `blocked` |
| `runTimeoutMin` | 60 (committed default): the run timeout, in minutes; the orchestrator stops a run after it |
| `model` | `qwen-agent:latest` (committed default; the owner may override it in the local file) |
| `ownerLogin`, `authorIds`, `botId`, `projectNumber`, `ollamaBase` | owner values, set in the local file |

**Decisions that this slice delays**

| Port | First adapter | Possible later adapters |
|---|---|---|
| Items | Sub-issues, with the order in a private GitHub Project | |
| Approval | Passkey on the private page, from S4 | |
| Agent | opencode with Ollama | Claude Code |
| Check | JUnit, from S3 | OpenJML, TLC, Playwright, OpenAPI |

**Owner steps**

Before the work starts, the owner does steps 1 to 3. The other steps come before the live checks.

1. Create the public repository `sequeless/sequeless-factory`, push one empty commit to `main` (`git commit --allow-empty -m "chore: init"`), and set rebase as the only merge method.
2. Create the label `factory` on `sequeless-home`. The INTAKE-1 live check needs it.
3. Put the owner values in two local files that are never committed: the git-ignored `factory/config/settings.local.json`, and `$HOME/.config/factory/owner-values.txt` (mode 600, in a directory of mode 700). Record the name of homelab's Tailscale container as `HOMELAB_TS_CONTAINER`. Every live check needs them.
4. In the Tailscale admin console, enable MagicDNS and HTTPS certificates. Write the access policy: the grant from `autogroup:member` to `tag:factory` on TCP 443, the grant from `tag:factory` to `tag:llm-proxy` on TCP 11434, the `funnel` attribute for `tag:factory`, the tag owners, and a test for each grant. Remove the allow-all rule for tagged nodes only. Pre-approve tagged devices, or approve `factory-host` when it first joins. Add a second tailnet login (a shared device or a test user) for the DEPLOY-1 access check.
5. Create two reusable, tagged, non-ephemeral auth keys with a 90-day expiry. Add the instance key to Secret Manager as a new version with `factory-gcp up --tailscale-key-file <file>` (mode 600). Put the home key in `infra/llm-proxy/.env` (mode 600) as `TS_AUTHKEY=<key>`. Renew both keys before they expire.
6. Create the bot account, and have an org owner approve one fine-grained token for it: contents, issues and pull requests (write) on `sequeless-home` and `sequeless-prototype`, and organization Projects (write), with no administration permission. Store the token with `factory-gcp up --github-token-file <path>` (mode 600). After step 7, run one test write: create a draft item titled `factory test write` in the Project, set its fields, then delete it. If the write is refused, the default applies: the factory keeps the order in SQLite and comments on the parent.
7. Create the organization Project with the text fields `Pinned` and `Factory state`. Only the owner and the bot are members.
8. After the first deploy, add a repository webhook on `sequeless-home` with the payload URL `https://factory-host.<tailnet>.ts.net:8443/webhook`, content type `application/json`, the events `Issues` and `Issue comments`, and the secret from `factory-webhook-secret`, pasted into GitHub and not saved to a file.

Two exceptions were accepted by the owner. Agent-written acceptance tests run in the target repository's CI, with the secrets that CI inherits (owner, 2026-12-22). Implementing sessions push with the owner's git credentials, and the owner reviews and merges each pull request (owner, 2026-12-23). The Intent limit on agents concerns the factory's runtime agents, and these exceptions do not change it.

## Next

The order is a proposal. The result of S1 can change it.

- **S2. The checks that judge the work are in place and can fail.** This slice comes before the first code commit. A gate-check program reads the target repository before each build item. Branch protection on `main` must require the listed CI checks and permit rebase merges. Each called workflow must be pinned by commit SHA. sequeless-prototype now calls `sequeless-build` by the tag `workflows-v0.1.5`, and a tag can move. Each day, and after each change to a workflow, the factory sends one known-bad patch for each check, and CI must reject it. The program has read access only. A failure sends an alert and stops automatic merges. The check is also useful for PRs that the owner makes by hand. Question: do the present checks reject a bad patch?
- **S3. A two-way spec item gets a code commit and merges.** When a slot is open, the agent adds the code commit to the draft PR. The factory rejects a commit that changes a file from the spec commit, an acceptance test, a build file (for example `pom.xml`) or `.github/`. It applies the door rules again to the diff. The tests must fail before the code commit and pass after it, in a clean container. A different model reviews the change (see **Open questions**). Then the factory marks the PR ready and turns on auto-merge. GitHub rebase-merges when the required checks pass. A squash is not permitted, because it removes the spec commit. The factory records each automatic merge with its result, and a revert counts as a bad result. The first target is sequeless-prototype, because it is not released or deployed. Question: can an agent complete a small spec when the owner gives only this format?
- **S4. One-way work with a passkey.** The private page shows the spec at one SHA, with each sentence beside its check. The owner signs that SHA with a passkey. The owner signs only the spec, before the code exists. The owner does not examine the code. A commit from the GitHub web interface does not prove this, because GitHub signs it with its own key. The bot adds the signature to the PR. After the code commit, the bot marks the PR ready and turns on auto-merge, as for two-way work. The required CI job `door-gate` in the pinned workflow of `sequeless-build` decides if the PR can merge. It applies the door rules to the diff. For one-way work, it verifies the signature with the public key of the owner, which is in a protected path. It also verifies that the spec files at the head of the PR are the same as the files at the signed SHA. The check is a CI job, not a commit status from the bot, because branch protection can require that GitHub Actions is the source of a check. Any account with write access can post a commit status. One-way items wait in the queue until this slice works. Question: is approval from a phone safe and fast?
- **S5. Formal checks.** Add the kinds `jml` and `tla`. Try them on one critical decision class. The gate rejects JML text in a Java file from the agent, because `assume` can hide an error. Each formal check has a broken example that must fail. Question: does the owner understand a contract quickly enough to approve it?

## Open questions

The owner did not decide these items. Each one is a proposal.

- **The reviewer.** In S3 the reviewer is an agent: a different AI model, not a person. Proposal: the reviewer can send the work back one time, but it can never make the work pass. Limit 5 says that the text of an agent is not evidence.
- **The review check.** A commit status `factory/review` from the bot can be copied by any account with write access. Proposal: CI reads the result of the reviewer, or the reviewer stays advisory.
- **The review setting.** If branch protection requires an approving review, auto-merge never starts. Proposal: the S2 gate check examines this setting.
- **A revert.** Proposal: one revert of an automatic merge turns off auto-merge until the owner turns it on again.

## Later

- Full policy rules for migrations, public Java types and release files. S3 has only the allowlist.
- Blockers between items.
- Library repositories, where each change needs a release that the owner merges.
- Canary releases, when an application is deployed.

Earlier commits in [PR #19](https://github.com/sequeless/sequeless-home/pull/19) contain more detail. Commit `78cb862` has a full page for the code slice, and commit `999ffa8` has most of the items in this list. Use them as a source of ideas, not as an approved design.
