# Specification: a software factory for the Sequeless repositories

- Status: proposed. The owner approves only the sections **Intent**, **Spec format** and **Now**.
- Language: this specification uses ASD-STE100 Simplified Technical English. Technical names stay as they are.

## Intent

Agents change a GitHub issue into small, checked pull requests (PRs). The owner does as little as possible:

| Work | Actions of the owner |
|---|---|
| Two-way | Open the issue. |
| One-way | Open the issue. Merge the PR. |

At all times, the owner can comment on a proposal, pin an item in the queue, close a PR or stop all work.

The factory does the work between these actions. The spec is the most important part, because it defines "correct".

**Strategy.** Deliver small changes with low risk, and deliver frequently. Learn from each slice, then change or remove the later slices.

**Limits for all slices**

1. Work starts only from an issue that the owner opened, or from a bot proposal for that work. A bot proposal never approves itself.
2. One-way work needs an approval that only the owner can give. The approval applies to one commit SHA.
3. An agent of the factory never has a credential, and never approves, merges or releases.
4. The bot turns on auto-merge only for two-way work, and GitHub merges only when all required checks pass. The owner merges one-way work. Fixed rules in the factory, not an agent, decide the door. From S6, a CI job decides it.
5. An agent cannot change the checks that judge its work.
6. Evidence comes from the factory or from CI, never from the text of an agent.
7. The owner can stop all work immediately.

**Not a goal:** automatic releases, work for persons who are not the owner, and a general product for other teams.

## Overview

This diagram shows the parts of the factory:

```mermaid
flowchart TB
    gh[GitHub<br/>issues, sub-issues, PRs, CI,<br/>private Project: the queue]
    subgraph build[What we build]
        rec[Receiver<br/>the only public part]
        fac[Factory<br/>controls each step]
        page[Private page<br/>queue and stop switch<br/>Tailscale only]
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

This diagram shows the path of one issue:

```mermaid
flowchart TB
    issue([Owner opens an issue<br/>author ID approves])
    split[Agent splits it into sub-issues<br/>and orders the global queue]
    pin([Owner can pin items<br/>on the private Project])
    spec[Slot open: spec item<br/>draft PR, spec commit]
    reorder[Agent orders the queue again<br/>size and door now known]
    code[Slot open: build item<br/>code commit, spec locked]
    gates[Gate check, factory checks, CI]
    readyF[Two-way: bot marks ready<br/>and turns on auto-merge]
    readyO([One-way: bot marks ready<br/>owner merges by hand])
    merge[GitHub merges<br/>rebase merge, checks pass]

    issue --> split --> pin --> spec
    spec --> reorder
    reorder --> code --> gates
    gates -- two-way --> readyF --> merge
    gates -- one-way --> readyO --> merge
    merge -- agent updates proposals --> split
```

## The stack

The factory uses this method for its work, and this file uses it for the factory.

| Layer | Detail |
|---|---|
| **Now** | One page. The owner approves it. |
| **Next** | One paragraph or one short list for each item |
| **Later** | One line for each item |
| **Removed** | A closed sub-issue with the label `removed`. The owner can open it again. |

- **Now** contains one slice. It has one result, five acceptance items maximum, and one question that it answers.
- A later slice gets its detail when it moves to **Now**.
- A slice delays a decision behind a port when possible. It adds a setting only when the slice uses it.
- Examine public APIs, event formats, stored data, identity and security early, because they are difficult to change.
- One-way steps come as late as possible.
- After each merge, an agent proposes to keep, change, split or remove each remaining item. A proposal stays in the scope of the parent issue.
- The factory posts each proposal as a comment on its sub-issue, so GitHub sends an alert. The owner objects only if necessary.

## Spec format

A spec is a directory. It is the first commit of a draft PR. The code is the second commit of the same PR.

```text
docs/specs/<name>/
  README.md      Markdown: why, what, limits, rollback. One page maximum.
  formal/        Contracts and models. Optional, from slice S5.
<target path>    Each acceptance test, at the path where the build runs it.
```

CI on the spec commit must fail for each `test` check. That failure is the "fail before" evidence.

The acceptance tests that an agent writes run in the CI of the target repository. They run with the secrets that this CI inherits. The owner accepts this risk.

Each part has a different purpose:

| Part | It answers | Checked by |
|---|---|---|
| Markdown | Why do we do this, and what is outside the scope? | The owner |
| Unit test | Does this example give the correct result? | JUnit |
| OpenJML contract | Is this method correct for all permitted inputs? | OpenJML, from S5 |
| TLA+ model | Is the design safe for each order of events? | TLC, from S5 |

`README.md` starts with a top-level title that names the spec, for example `# UX implementation spec: <title>`. This block comes after the title:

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
- If the sentence and the check do not agree, the spec is incorrect. The run stops and the owner corrects the spec.
- `kind` is `test` or `owner` until S5. `owner` means that a person examines the item. A spec has one `test` minimum.
- A new tool, for example Playwright or OpenAPI, adds a new `kind` and does not change an old spec.
- The orchestrator rejects a `kind` that it does not know. It never ignores one.
- CI reports the ID of each test that ran and passed, from the JUnit XML. The factory compares these IDs with the `test` checks. A missing ID is a failure, also when CI is green.
- The report of the IDs needs a `sequeless-build` release with JUnit reporting. The `workflows-v0.1.5` tag has none.
- Use the weakest check that is sufficient. Use a test for an example, a contract for a critical decision, and a model for parallel work.

**The door.** The agent proposes `door`, but fixed rules decide it. The agent cannot make work two-way with a label.

- A change is one-way if it touches one of these items:
  - a public API
  - a service provider interface (SPI)
  - stored data, for example a migration
  - a release file
  - a repository that is released.
- A change is two-way only if each path that it changes is on the allowlist of the target repository. All other changes are one-way. Slice S3 adds the allowlist as a file in the factory repository.
- The factory applies the rules to the spec, and again to the diff of the code commit. If one of the two results is one-way, the factory does not turn on auto-merge. The PR waits for the owner.

## Now

### S1. One issue makes a global queue and one draft spec PR

**Result.** The owner opens an issue in `sequeless-home` with the label `factory`. The agent splits it into public sub-issues and orders one global queue in a private GitHub Project. When a slot is open, the factory takes the top item. It opens one draft PR that contains only the spec commit.

**Question that this slice answers.** Do the order and the spec of the agent need few corrections from the owner?

This slice builds no code from a spec and merges nothing, so it does not need green CI. The owner can give the small spec to Claude Code by hand, so the slice is useful without S3.

**Acceptance items**

```yaml
slice: s1-one-issue-queue
repository: sequeless-factory
door: two-way
exposure: preview # Only the owner uses it.
rollback: "Stop the instance. Close the sub-issues and draft PRs."
checks:
  - id: S1-A1
    says: "One issue gives one set of sub-issues and one new order of the queue, and the same event twice gives the same result."
    kind: test
    targets: [factory/test/order/split.test.ts, factory/test/tracker/tracker.test.ts, factory/test/orchestrator/orchestrator.test.ts]
  - id: S1-A2
    says: |
      The intake obeys these rules:
      - nothing starts for an event with an incorrect secret
      - nothing starts for an event from the bot or from an author who is not on the list
      - nothing starts for an event without the label `factory`
      - the factory ignores comments from other accounts
      - the receiver accepts `issue_comment` events, which include comments on pull requests.
    kind: test
    targets: [factory/test/intake/rules.test.ts, factory/test/intake/receiver.test.ts, factory/test/intake/poll.test.ts, factory/test/orchestrator/orchestrator.test.ts]
  - id: S1-A3
    says: |
      The queue and the private page obey these rules:
      - the private Project shows the global queue
      - a move by the owner pins the item
      - a new order keeps all pins
      - a request without the identity header of the owner, or with a different login, gets no private page.
    kind: test
    targets: [factory/test/order/pins.test.ts, factory/test/order/queue.test.ts, factory/test/tracker/tracker.test.ts, factory/test/page/page.test.ts, factory/test/orchestrator/orchestrator.test.ts]
  - id: S1-A4
    says: "Only when a slot is open, the factory takes the top item and opens one draft PR with only the spec commit, in spec format."
    kind: test
    targets: [factory/test/tracker/tracker.test.ts, factory/test/orchestrator/orchestrator.test.ts]
  - id: S1-A5
    says: |
      The runner obeys these limits:
      - it has no credential
      - it can connect only to the egress proxy
      - the stop switch stops the running containers and prevents new runs
      - the run timeout stops a run.
    kind: test
    targets: [factory/test/agent/isolation.test.ts, factory/test/egress/proxy.test.ts, factory/test/page/page.test.ts, factory/test/orchestrator/orchestrator.test.ts]
```

**Structure**

The program is in a new public repository, `sequeless-factory`. It runs on one Compute Engine instance.

- **Orchestrator.** It controls each step and keeps its data in SQLite. From S3, the orchestrator, not the runner, starts the clean test container. The test container has the same limits as the runner.
- **Receiver.** It verifies the webhook signature and puts the event in the queue of the factory. It has no GitHub token. It is the only public part of the factory, and Tailscale Funnel gives access to it.
- **Runner.** One runner container operates at a time, from its own image. It has no home directory mount and no `docker.sock`, and it is not on the tailnet. Its only network is `factory-runner-net`, an internal network. The only other member of this network is the egress proxy.
- **Agent.** The agent is behind a port. The first adapter is opencode with Ollama. A later adapter can use Claude Code.
- **Egress proxy.** It forwards only the HTTP paths of the model to the Ollama endpoint on the tailnet. It adds no key.
- **Private page.** It uses `tailscale serve --https` on the full `ts.net` name. The owner sets this name one time, because a passkey (S6) works only with its name. The page accepts a request only when the Tailscale identity header is the login of the owner.
- **Bot account.** The factory acts on GitHub as a machine user, not as a GitHub App. The bot opens the sub-issues and the PRs.

The bot uses a fine-grained personal access token, which stays in the orchestrator. The token has an expiry date, and the owner renews it. It has only these permissions:

- contents, issues and pull requests (write), for `sequeless-home` and each target repository
- Projects (write), for the organization.

The S1 token has no administration permission. The S2 gate check adds it.

**Intake**

- The owner opens all issues in `sequeless-home`. The `repository` field of each item names the target repository.
- The factory uses the issue text from the `opened` event. Other accounts with write access can edit an issue. Thus, an edit has an effect only if the author ID of the issue is on the author list.
- GitHub does not send a failed event again automatically. Thus, each hour the factory reads the open issues and comments in `sequeless-home` and compares them with SQLite. It processes each one that it did not see. This needs only read access, not access to webhook settings.
- Text from issues and comments is not trusted. The page shows all text from an issue or an agent as plain text.
- A comment from the owner on a sub-issue has an effect only when the item is blocked. A comment on a draft PR changes nothing in S1.

**Where the items live**

The items are behind a port. The first adapter uses these places:

| Place | It holds | Why |
|---|---|---|
| Public sub-issues | The text of each item and the comments of the owner | GitHub sends alerts, and the owner can comment from a phone. |
| Private GitHub Project | The order of all sub-issues and PRs, the pins, and the item states | The order stays private. The owner sees the queue on GitHub, also from a phone. |
| Private page | The queue and the stop switch | Only the owner has access, through Tailscale. |

- Each new issue starts a new order. After the factory creates sub-issues, it starts the new order itself, because it ignores events from the bot. A new order creates no issues, so it cannot start a loop.
- Only the owner and the bot have access to the Project. Thus, each move that the bot did not make is a move by the owner, and it pins the item.
- To find moves, the factory compares the Project with the last order that the bot wrote. It does this before each Project write and once an hour.
- The `Pinned` field shows the pin. The owner clears the field to unpin the item. The agent orders only the items that are not pinned.
- The `Factory state` field shows the item state. If the Project and SQLite do not agree, SQLite is correct, and the factory writes the Project again.
- If GitHub refuses a Project write, the order stays in SQLite, and the factory comments on each parent issue.
- An item in a slot does not move.
- The order gives no permission. The author ID, the door rules and the approval of the owner do.

**Item states**

Only the states with a slot use a slot.

| State | From slice | Slot | Next state |
|---|---|---|---|
| `queued` | S1 | no | `spec` |
| `spec` | S1 | yes | `awaiting_signature` (one-way, from S6), `queued_for_build`, `queued` (the run did not complete), `blocked` |
| `awaiting_signature` | S6 | no | `queued_for_build` |
| `queued_for_build` | S1 | no | `build` (from S3) |
| `build` | S3 | yes | `gates`, `blocked` |
| `gates` | S3 | no | `ready`, `blocked` |
| `ready` | S3 | no | `merged`, `blocked` |
| `blocked` | S1 | no | `queued` |
| `merged` | S3 | no | |

The `attempts` setting applies to each state with a slot. After the last attempt, the item goes to `blocked`. When an item goes to `blocked`, the factory writes one comment on the sub-issue.

S1 makes only these transitions:

| From | To | When | Attempts |
|---|---|---|---|
| (none) | `queued` | The sub-issues exist, and the order is written. | 0 |
| `queued` | `spec` | The item is the top `queued` item, a slot is open, and no STOP file exists. | unchanged |
| `spec` | `queued_for_build` | The draft PR is open. | unchanged |
| `spec` | `queued` | The run returned `killed`, the model endpoint was unreachable, or startup recovery found the item in `spec`. | unchanged |
| `spec` | `queued` | An attempt failed, and attempts are below the `attempts` setting. | +1 |
| `spec` | `blocked` | An attempt failed, and attempts reached the `attempts` setting. | +1 |
| `spec` | `blocked` | `ciAccepted` is not `true`. | unchanged |
| `blocked` | `queued` | The owner comments on the sub-issue, or moves the item in the Project. | reset to 0 |

An attempt fails in one of these conditions:

- the run returned `timeout` or `error`
- the spec failed validation
- a tracker call or a store call caused an error in the spec path.

**Settings**

The settings file is one JSON object. The defaults are committed. The owner values are only in the local settings file, which is never committed.

| Setting | Default | Meaning |
|---|---|---|
| `org` | `sequeless` | The GitHub organization |
| `intakeRepo` | `sequeless/sequeless-home` | The repository where the owner opens issues |
| `targetRepo` | `sequeless/sequeless-prototype` | The target repository |
| `label` | `factory` | The label that an issue must have |
| `slots` | 1 | The number of items that run at the same time |
| `attempts` | 1 | The attempts of an item before it goes to `blocked` |
| `runTimeoutMin` | 60 | The run timeout, in minutes. The orchestrator stops a run after it. |
| `model` | `qwen-agent:latest` | The Ollama model. The owner can override it in the local file. |
| `ownerLogin`, `authorIds`, `botId`, `projectNumber`, `ollamaBase` | none | Owner values |

**Work items**

Each item is one job for one agent, in `sequeless-factory`. These agents build the factory and are not agents of the factory, so limit 3 does not apply to them. They push with the git credentials of the owner. The owner reviews and merges each PR.

- **CORE-1.** The TypeScript package, with an in-memory double for each port. It type-checks and tests on the Node major in `factory/.nvmrc`.
- **GCP-1.** `infra/gcp/factory-gcp`, with five subcommands: `up`, `status`, `deploy`, `stop` and `resume`.
- **HOME-1.** The compose project `llm-proxy` on the Mac of the owner. It runs a forwarder and a Tailscale node, `llm-proxy`, with `tag:llm-proxy`.
- **INTAKE-1.** The receiver.
- **TRACK-1.** `createTracker`, which implements the `Tracker` port with the GitHub REST and GraphQL APIs. It covers sub-issues, the Project rows, the draft PR, comments and the open-issue list.
- **ORDER-1.** Pure functions that split an issue into sub-issue titles and bodies, order the queue around pins, and detect owner moves.
- **AGENT-1.** `createOpencodeAgent`, which runs one agent task in a runner container.
- **EGRESS-1.** The egress proxy, as a reverse proxy.
- **PAGE-1.** The private page, on port 8088. It shows the queue.
- **ORCH-1.** The process that joins the adapters and runs S1. It has these parts:
  - startup recovery
  - a durable intake queue
  - a worker that decides and handles each event
  - the spec runs, with their attempts and run timeout
  - the STOP file
  - the hourly comparison with GitHub.
- **DEPLOY-1.** One compose project on the instance that runs the orchestrator, the page and the egress proxy.

**Owner steps**

Do steps 1 to 3 before the work starts. Do the other steps before the live checks.

1. Create the factory repository:
   - Create the public repository `sequeless/sequeless-factory`.
   - Push one empty commit to `main` (`git commit --allow-empty -m "chore: init"`).
   - Set rebase as the only merge method.
2. Create the label `factory` on `sequeless-home`. The INTAKE-1 live check needs it.
3. Record the owner values. Each live check needs them.
   - Put the owner values in the git-ignored file `factory/config/settings.local.json`.
   - Put the owner values in `$HOME/.config/factory/owner-values.txt` also. Use mode 600 for the file and mode 700 for its directory. Never commit this file.
   - Record the name of the Tailscale container of homelab as `HOMELAB_TS_CONTAINER`.
4. Set up the tailnet in the Tailscale admin console:
   - Enable MagicDNS and HTTPS certificates.
   - In the access policy, add a grant from `autogroup:member` to `tag:factory` on TCP 443.
   - Add a grant from `tag:factory` to `tag:llm-proxy` on TCP 11434.
   - Add a test for each grant.
   - Add the `funnel` attribute for `tag:factory`, and add the tag owners.
   - Remove the allow-all rule for tagged nodes only.
   - Pre-approve tagged devices, or approve `factory-host` when it first joins.
   - Add a second tailnet login (a shared device or a test user) for the DEPLOY-1 access check.
5. Create two reusable, tagged, non-ephemeral auth keys with a 90-day expiry. Renew the two keys before they expire.
   - Put the instance key in a file with mode 600. Then add it to Secret Manager as a new version with `factory-gcp up --tailscale-key-file <file>`.
   - Put the home key in `infra/llm-proxy/.env` (mode 600) as `TS_AUTHKEY=<key>`.
6. Create the bot account and its token:
   - Create one token with the permissions in **Structure**. The target repository is `sequeless-prototype`.
   - Tell an organization owner to approve the token.
   - Put the token in a file with mode 600. Then store it with `factory-gcp up --github-token-file <path>`.
7. Create the organization Project:
   - Add the text fields `Pinned` and `Factory state`.
   - Make the owner and the bot the only members.
   - Do one test write with the bot token. Create a draft item with the title `factory test write`, set its fields, then delete it.
8. After the first deploy, add a repository webhook on `sequeless-home` with these values:
   - Payload URL: `https://factory-host.<tailnet>.ts.net:8443/webhook`
   - Content type: `application/json`
   - Events: `Issues` and `Issue comments`
   - Secret: the value of `factory-webhook-secret`. Paste it into GitHub, and do not save it to a file.

## Next

The order is a proposal. The result of S1 can change it.

### S2. The checks that judge the work are in place and can fail

This slice comes before the first code commit. A gate-check program with read access only examines the target repository before each build item.

- Branch protection on `main` must require the listed CI checks and permit rebase merges.
- Each called workflow must be pinned by commit SHA. At present, `sequeless-prototype` calls `sequeless-build` by the tag `workflows-v0.1.5`, and a tag can move.
- Each day, and after each change to a workflow, the factory sends one known-bad patch for each check. CI must reject it.
- A failure sends an alert and stops automatic merges.

The check is also useful for PRs that the owner makes by hand.

Question: do the present checks reject a bad patch?

### S3. A spec item gets a code commit and merges

When a slot is open, the agent adds the code commit to the draft PR.

- The factory rejects a code commit that changes one of these items:
  - a file from the spec commit, which includes the acceptance tests
  - a build file, for example `pom.xml`
  - a file in `.github/`.
- The tests must fail before the code commit and pass after it, in a clean container.
- A different model reviews the change (see **Open questions**).
- The `check_suite` event tells the factory that CI is complete, and a merge event tells it that the PR is merged.
- After these checks, the bot marks the PR ready. It turns on auto-merge only if the door rules give two-way for the spec and for the code diff.
- For one-way work, the owner examines the PR and merges it by hand. If the factory cannot decide the door, the work is one-way.
- GitHub does a rebase merge. A squash is not permitted, because it removes the spec commit.
- The factory records each automatic merge with its result. A revert is a bad result.

The first target is `sequeless-prototype`, because it is not released or deployed. This slice needs green CI on the target. At commit `faa621a` of `sequeless-prototype`, the CI job `build / maven` fails.

Question: can an agent complete a small spec when the owner gives only this format?

### S4. Local mode

The owner runs the factory on one computer, without GCP, Tailscale or a webhook. The settings file selects the mode: `gcp` (the default) or `local`.

- One command starts the factory with Docker. It needs the bot token, but no webhook secret.
- The factory reads GitHub only when the owner starts a fetch, with a button on the private page or with a command. The receiver and the hourly comparison do not run.
- A fetch reads the open issues and comments in `sequeless-home`, and the PRs of the factory in the target repository. It uses the same rules and event keys as the webhook, so a second fetch repeats no work.
- For each PR, the fetch reads the CI result, the merge state and the spec files. Thus, an item can continue after a restart.
- `ollamaBase` can name any inference engine that has the Ollama API (`/api/`), on this computer or on the local network. The egress proxy permits no other API, for example `/v1/`, and adds no key.
- The runner keeps all its limits from S1. The egress proxy is still its only connection.
- The private page has no Tailscale identity header in this mode. Thus, it listens only on the loopback address. It refuses a request with a different host name or from a different site.
- Each mode has its own SQLite file. Only one instance can use the GitHub Project at a time, so the owner stops the GCP instance first.

Question: can the owner run one issue from start to merge on one computer?

### S5. Formal checks

Add the kinds `jml` and `tla`. Try them on one critical decision class.

- The gate rejects JML text in a Java file from the agent, because `assume` can hide an error.
- Each formal check has a broken example that must fail.

Question: does the owner understand a contract quickly enough to approve it?

### S6. Approval of the spec for one-way work (optional)

Until this slice works, the owner merges one-way work by hand. The slice is necessary before the factory changes a repository that is released or deployed. It moves the decision about the door from the factory to CI.

- The approval is behind a port. The first adapter is an approving review from the owner on GitHub. A passkey is the second adapter, and the owner adds it only if necessary.
- The factory opens the draft PR with only the spec commit, and the item goes to `awaiting_signature`. The owner approves that commit before the code exists. The owner does not examine the code.
- A review event in `gcp` mode, or a fetch in `local` mode, gives the approval to the factory. The code commit and the auto-merge are then the same as for two-way work.
- The required CI job `door-gate`, in the pinned workflow of `sequeless-build`, applies the door rules to the diff.
- For one-way work, `door-gate` verifies the account ID of the owner and the approved SHA. It also verifies that the spec files at the head of the PR are the same as at that SHA.
- If the code makes a two-way item one-way, the item stops. The owner then approves the head commit of the PR, and `door-gate` runs again.
- The factory only adds commits to the PR branch. A force push can remove the approved SHA.
- Branch protection must not dismiss an approval after a new commit. The S2 gate check examines this setting.
- The gate is a CI job, not a commit status, because any account with write access can post a commit status. Branch protection can require that GitHub Actions is the source of a check.

The passkey adapter has these rules:

- An agent that has a GitHub credential of the owner can approve on GitHub as the owner. A passkey prevents this, because the owner must be present.
- The private page shows the spec at one SHA, with each sentence beside its check. The owner signs that SHA, and the bot adds the signature to the PR.
- `door-gate` verifies the signature with the public key of the owner, which is in a protected path. A GitHub approval alone is then not sufficient for one-way work.

Question: is an approval of only the spec sufficient for one-way work?

## Open questions

These items are not decided. Each one has a proposal.

- **The reviewer.** How much power does the reviewer in S3 have? Proposal: the reviewer can send the work back one time, but it can never make the work pass (limit 6).
- **The review check.** How does the result of the reviewer get to the PR? Any account with write access can copy a commit status `factory/review` from the bot. Proposal: CI reads the result of the reviewer, or the reviewer stays advisory.
- **The review setting.** If branch protection requires an approving review, auto-merge never starts. Proposal: the S2 gate check examines this setting.
- **A revert.** What occurs after a revert of an automatic merge? Proposal: one revert turns off auto-merge until the owner turns it on again.

## Later

- Full policy rules for migrations, public Java types and release files. S3 has only the allowlist.
- Blockers between items.
- Library repositories, where each change needs a release that the owner merges.
- Canary releases, when an application is deployed.
