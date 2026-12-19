# Specification: a software factory for the Sequeless repositories

- Status: proposed.
- Repositories: a new repository, `sequeless-factory`, then changes in sequeless-home and in each repository that the factory changes.
- Language: this specification uses ASD-STE100 Simplified Technical English. Technical names, such as file names, commands and product names, stay as they are.
- Source: the repository facts come from the commits below. Nobody built or ran a part of the factory for this specification.

| Repository | Commit |
|---|---|
| sequeless-home | `1d31c78` |
| sequeless-build | `0e70307` |
| sequeless-prototype | `faa621a` |
| sequeless-store | `9857a64` |

## Goal

Make a system of agents that changes an issue into a reviewed pull request (PR). The owner approves the intent and the result. The system does the work between these two points.

When the work is complete, these conditions are true:

1. The owner adds a label to an issue from a listed author, and a draft spec PR opens.
2. The owner signs the spec, and one draft PR opens in each repository that the spec names.
3. No agent output starts a build, changes a protected file or publishes a release without the necessary approval.
4. Each PR shows its evidence on one page.
5. The owner can stop all new runs with one switch.

## Terms

The terms come from the `software-factory` skill that `skills-lock.json` pins.

| Term | Meaning in this specification |
|---|---|
| Task | A kind of work that the factory does, such as `build` or `review`. |
| Run | One execution of a task on one runner. This is not the Run of the system glossary, which is the outcome of a fired transition. |
| Runner | The disposable container that a run uses. |
| Orchestrator | The program that receives triggers, starts runs and records their state. |
| Owner | The person whose key signs the specs. |
| Evidence | Output of a check that the orchestrator or CI ran. Text from an agent is not evidence. |
| Door | One-way or two-way. A two-way change is easy to reverse. The PR template of the `pr` skill uses the same word. |

## Reasons

- The specs of this repository already describe work for agents. A person must still start each step and move results between the steps.
- An agent can be wrong, or can obey harmful text in an issue. Thus, the controls must not depend on the agent.
- The issues and PRs are public. Any person can write text that an agent reads.
- The review time of the owner is the limit. More agents do not help if each PR needs a full review.

## System

```mermaid
flowchart LR
    owner([Owner])
    subgraph gh[GitHub]
        issues[Issues and PRs]
        ci[GitHub Actions]
    end
    subgraph gcp[Google Cloud]
        receiver[Receiver<br/>Cloud Run]
        queue[(Pub/Sub)]
        subgraph vm[Compute Engine instance]
            orch[Orchestrator]
            db[(SQLite)]
            proxy[Egress proxy]
            runner[Runner<br/>no credentials]
        end
    end
    claude[Claude API]
    subgraph home[Computer of the owner]
        ollama[Ollama]
    end

    owner --> issues
    issues -- webhook --> receiver
    receiver --> queue
    queue --> orch
    orch --- db
    orch -- starts --> runner
    runner -- result files --> orch
    runner --> proxy
    proxy --> claude
    proxy -- Tailscale --> ollama
    orch -- branches, PRs, comments --> issues
    issues --> ci
    ci -- results --> issues
```

### Services

| Service | Product |
|---|---|
| Ticket tracker | GitHub Issues, as `docs/agents/issue-tracker.md` says |
| Ticket source | None in the first version. The authors on the issue author list file the issues (D24). |
| Git host | GitHub |
| Orchestrator | A new program in `sequeless-factory`, on one Compute Engine instance |
| Runner | One new container for each run, on the same instance |
| Observability platform | None. The PR, the database and Cloud Logging are sufficient. |

### Tasks

| Question | `draft-spec` | `build` | `question-check` | `review` |
|---|---|---|---|---|
| What triggers it? | The owner adds the label `write-spec` to an issue from a listed author | A signed spec PR, an answer from the owner, or a failed gate | A `build` run ends with a question | The gates pass on a factory PR |
| What does it do? | Writes a spec and acceptance files | Writes code in one repository | Looks for the answer in the spec and the code | Compares the diff with the spec |
| What is next? | The owner signs the spec | The gates, or `question-check` | A new `build` run, or a question to the owner | The verdict page |
| Where does a person enter? | The spec PR | The questions on the spec PR | The questions on the spec PR | The factory PR |
| What prevents duplicate work? | One open spec PR for each issue | One run for each spec SHA, repository and attempt | One check for each question | One review for each head SHA |

## Decisions

### Trigger and trust

- **D1.** The signature of the owner is the only signal that starts a build. A label, a comment or a merge does not start one.
- **D2.** A build starts when a spec PR is not a draft and all its commits have the key of the owner. Thus, the owner can discuss an unsigned draft safely.
- **D3.** The orchestrator runs `git verify-commit` with an allowed-signers file that contains only the public key of the owner. The GitHub "Verified" label is not sufficient. GitHub also shows it for other persons and for commits made on its website.
- **D4.** A run uses the verified commit SHA of the PR head. It does not use the branch name or `main`. A rebase merge on GitHub makes new commits, and these do not keep the signature.
- **D5.** The owner squashes the agent draft into one signed commit on a local computer. The private key is never on the instance.
- **D6.** The orchestrator accepts labels and comments only from the numeric GitHub user ID of the owner. A comment can make a spec clear. A change of scope needs a new signed commit.
- **D7.** The orchestrator ignores PRs from forks.

### Structure

- **D8.** Cloud Run receives the webhooks and Pub/Sub keeps them. The instance pulls from Pub/Sub, so it has no public port.
- **D9.** The receiver compares the `X-Hub-Signature-256` header with the body and replies immediately. It uses `X-GitHub-Delivery` to ignore duplicates. GitHub does not send a failed delivery again, so the orchestrator looks for missed events each hour.
- **D10.** A run never waits for a person. When a run has a question, it ends. The answer starts a new run, which reads the spec, the branch and the answers from GitHub. No session file stays on a runner.
- **D11.** The orchestrator uses ports and adapters, as `docs/agents/design-preferences.md` says. The ports are the git host, the event queue, the run store, the runner and the agent. Claude Code and opencode are two adapters of the agent port.
- **D12.** SQLite on a persistent disk is the run store. One orchestrator writes to it, so a database server is not necessary.

### Identity and secrets

- **D13.** The bot account makes the branches, the PRs and the comments. It is a member of the organization, but not of the `maintainers` team.
- **D14.** A GitHub App receives the events, sets the status checks and gives the verdicts. A PR author cannot approve its own PR, so the reviewer must have a different identity.
- **D15.** A runner has no GitHub, Google Cloud, Claude or GitHub Packages credentials. The egress proxy adds the model key and permits only the listed addresses.
- **D16.** The orchestrator fills a Maven repository before the run starts. A Maven build needs a token to read from GitHub Packages, and the runner must not have that token.
- **D17.** A runner has no Docker socket, because the socket gives control of the instance. CI runs the integration tests that need Testcontainers.

### Models

- **D18.** Claude Code does the `build` and `review` tasks. A `review` run starts with no data from the `build` run.
- **D19.** opencode with Ollama does one of the two parts of `question-check`. It can do low-risk builds after phase 4. If two attempts fail, Claude Code does the task.
- **D20.** If Ollama is not available, the orchestrator continues with Claude Code. The computer of the owner is not always on.

### Release

- **D21.** The factory never merges a release PR. `CLAUDE.md` in sequeless-build says that a merge of a parent release publishes and cannot be undone.
- **D22.** The factory never merges in a repository that publishes a Maven artifact. [PR #11](https://github.com/sequeless/sequeless-home/pull/11) records that some documentation merges can also publish.
- **D23.** New behaviour is off by default behind a configuration property. `docs/agents/design-preferences.md` selects adapters with configuration, not with feature flags. This specification applies the same method to new behaviour.

### Issues

- **D24.** The factory writes a spec only from an issue whose author is on the issue author list. The list is in `policy/issue-authors.yaml` of `sequeless-factory`. The label of the owner is also necessary.
- **D25.** The list contains numeric GitHub user IDs, because a user name can change. At the start it contains only the owner. An empty list permits no issues. The owner changes the list with a signed commit.
- **D26.** A `draft-spec` run uses the title and the text of the issue from the label event. A later edit has no effect. To use the new text, the owner removes the label and adds it again.
- **D27.** The run reads comments only from the owner. To use a comment from another person, the owner quotes it. A listed author gets no other permission.
- **D28.** The draft spec PR names the issue author and contains the issue text that the run used. It marks text from other persons as not trusted.

```yaml
# policy/issue-authors.yaml
issue_authors:
  - id: 1234567   # example value
    name: owner   # for the reader only, not used in the check
```

```mermaid
flowchart TD
    label[Label write-spec added] --> who{Did the owner<br/>add it?}
    who -- no --> ignore[Ignore it and<br/>write to the log]
    who -- yes --> author{Is the issue author<br/>on the list?}
    author -- no --> tell[Comment that the author<br/>is not on the list]
    author -- yes --> copy[Keep the text from<br/>the label event]
    copy --> run[Start draft-spec]
```

If the owner does not agree with a decision, change this section before the work starts.

## From issue to merge

```mermaid
sequenceDiagram
    actor O as Owner
    participant G as GitHub
    participant F as Orchestrator
    participant R as Runner

    rect rgba(128, 128, 128, 0.12)
        Note over O,R: Write the spec
        O->>G: Add label write-spec
        G->>F: Event
        F->>F: Verify label and issue author
        F->>R: Start draft-spec
        R-->>F: Spec and acceptance files
        F->>G: Open draft spec PR
        O->>G: Push one signed commit and mark ready
    end

    rect rgba(128, 128, 128, 0.12)
        Note over O,R: Build in each repository
        G->>F: Event
        F->>F: Verify key, scope and limits
        F->>R: Start build
        opt The spec is not clear
            R-->>F: Question, and the run ends
            F->>R: Start question-check
            R-->>F: No agreed answer
            F->>G: Comment on the spec PR
            O->>G: Answer
            G->>F: Event
            F->>R: Start a new build run
        end
        R-->>F: Patch and change record
        F->>G: Open draft PR
    end

    rect rgba(128, 128, 128, 0.12)
        Note over O,R: Verify and merge
        G->>F: CI results
        F->>F: Run the policy rules
        F->>R: Start review
        R-->>F: Verdict
        F->>G: Set status and post the verdict page
        O->>G: Approve and merge
    end
```

### States of a build

```mermaid
stateDiagram-v2
    [*] --> Queued: signed spec
    Queued --> Building
    Building --> Checking: patch
    Building --> QuestionCheck: question
    QuestionCheck --> Queued: agreed answer
    QuestionCheck --> Waiting: no agreed answer
    Waiting --> Queued: owner answers
    Checking --> Reviewing: gates pass
    Checking --> Queued: gate fails
    Reviewing --> Ready: no findings
    Reviewing --> Queued: findings
    Ready --> Merged: approval
    Ready --> Queued: owner asks for a change
    Building --> Stopped: limit or stop switch
    Checking --> Stopped: attempt limit
    Reviewing --> Stopped: attempt limit
    Stopped --> Queued: owner starts it again
    Merged --> [*]
```

No run is active in the states Waiting, Ready and Stopped.

### Limits

These values are the first configuration. They are estimates. Change them after phase 2.

| Limit | Value |
|---|---|
| Open factory PRs | 3 |
| Attempts for each build | 3 |
| Time for each run | 60 minutes |
| Questions to the owner for each spec | 5, in one comment when possible |
| Cost for each day | The owner sets it before phase 2 |

## Contracts

### Spec

A spec for the factory is a file in `docs/specs/`. It starts with this block. A spec without the block never starts a build.

```yaml
factory:
  repositories: [sequeless-store]
  door: two-way
  risk: medium
  rollback: "Revert the PR. The property is off by default."
  protected: [store-core/src/main/java/org/sequeless/store/core/api]
```

- `repositories` names only repositories on the allow list of the orchestrator.
- Acceptance files are in `docs/specs/<spec-name>/acceptance/`. The signed commit contains them.
- A UI spec has a Playwright script and approved screenshots from a prototype with fixed test data.
- A REST spec has an OpenAPI file. A Java spec has the public types, or tests against them.
- The orchestrator copies the acceptance files into the checks. A build cannot change them.

### Change record

Each `build` run returns a change record. It is not a file in the target repository. The orchestrator compares it with the diff and puts it in the PR.

| Field | Content |
|---|---|
| `door` and `risk` | The estimate of the agent |
| `blast_radius` | The modules, tables and users that a failure can affect |
| `property` | The configuration property that controls the new behaviour, and its default |
| `rollback` | The exact steps |
| `assumptions` | Each question that `question-check` answered, with its file and line |

The orchestrator calculates the door and the risk again from the diff. If its result is higher, the run stops and the owner decides.

## Verification

| Output | Automatic evidence | What the owner examines |
|---|---|---|
| Spec | All contract fields are present. The acceptance files parse. The prototype opens. | The prototype and the acceptance files |
| Question | Two models give the same answer and name the same source | Only a question with no agreed answer |
| Code | CI, acceptance files, policy rules, API comparison, mutation tests on changed code | The screenshots and the failed checks |
| Verdict | Each acceptance item has a link to its evidence | The verdict page |

### Question check

```mermaid
flowchart TD
    q[Build run ends with a question] --> high{Security, data deletion,<br/>cost or scope?}
    high -- yes --> ask[Ask the owner]
    high -- no --> two[Two models look for the answer<br/>in the spec and the code]
    two --> same{Same answer and<br/>same source?}
    same -- no --> ask
    same -- yes --> record[Record it as an assumption<br/>and start a new build run]
    ask --> reply[Owner answers]
    reply --> rule[Add the answer to the spec template<br/>or to a rule]
    reply --> build[Start a new build run]
```

Two models can agree and be wrong. Thus, the verdict page lists each assumption.

### Tools

| Check | Tool | Present state |
|---|---|---|
| Format, module boundaries, unit and integration tests | `mvn verify`, ArchUnit and Spotless | In use |
| UI behaviour and screenshots | Playwright | The prototype has end-to-end tests. `ci.yml` does not run them. |
| Java API compatibility | japicmp | Configured in the prototype. No module declares it. |
| REST API compatibility | oasdiff on the springdoc output | New |
| Test quality | PIT on the changed classes | New |
| REST behaviour | Schemathesis on the OpenAPI file | New. Add it when a spec needs it. |

### Verdict page

The orchestrator writes one comment on the factory PR. It contains:

1. Each acceptance item, with a link to its evidence.
2. The approved and the new screenshots, side by side.
3. The door, the risk and the rollback steps.
4. The assumptions.
5. The findings of the review, and the items that the review could not verify.

Each month, the orchestrator gives the `review` task some diffs with known defects. If it does not find them, its verdicts go to level 1 of the trust model.

## Reduce the risk of a change

The correct method depends on what a change releases. The prototype is not released or deployed, so canary and blue-green releases have no target now.

| Change | Default method | Door |
|---|---|---|
| New behaviour | Configuration property, off by default | Two-way |
| Public Java type | Add the new type. Deprecate the old type. Remove it in a later major version. | Two-way until it is published |
| Database table | Expand and contract, in separate releases | The contract step is one-way |
| Maven release | A person merges the release PR | One-way |
| Site or document | Revert the PR | Two-way |
| REST API | Add a field or an endpoint. Do not change the meaning of an old one. | Two-way until a client uses it |
| Deployed application | Canary release with automatic rollback. Use this after a deployment exists. | Two-way, except for data |

A configuration property does not repair bad data. A spec that writes data must tell how to find and correct the rows.

### Expand and contract

sequeless-store owns the Command-side tables. Its tests compare old Flyway migrations with frozen copies. Thus, a run adds a new migration and never changes an old one.

```mermaid
flowchart LR
    subgraph r1[Release 1: expand]
        a[Add the new column] --> b[Write to the old<br/>and the new column]
    end
    subgraph r2[Release 2: move]
        c[Copy the old data] --> d[Read the new column<br/>behind a property]
    end
    subgraph r3[Release 3: contract]
        e[Owner signs a<br/>separate spec] --> f[Remove the old column]
    end
    b --> c
    d --> e
```

## Enforcement

Guidance tells the agent what to do. A gate stops the result when the agent does not do it. Only the two outer layers are a security boundary.

```mermaid
flowchart TB
    subgraph l4[Layer 4. Limit: no credentials, egress proxy, branch rules]
        subgraph l3[Layer 3. Gate: policy rules and CI, outside the runner]
            subgraph l2[Layer 2. Guard: hooks and permissions, in the runner]
                subgraph l1[Layer 1. Ground: AGENTS.md, glossary, skills, examples]
                    agent([Agent])
                end
            end
        end
    end
```

- **Layer 1.** The runner reads `AGENTS.md`, the glossaries, the ADRs and the pinned skills. These files are read-only.
- **Layer 2.** Claude Code reads `/etc/claude-code/managed-settings.json`, which root owns. A `PreToolUse` hook blocks an action. A `Stop` hook runs the fast checks before the run ends. opencode uses its `permission` configuration. This layer gives fast feedback only.
- **Layer 3.** The orchestrator reads the rules from the `main` branch of `sequeless-factory`. A PR cannot change the rules that judge it.
- **Layer 4.** The runner cannot push, merge, publish or deploy.

### Policy rules

Each rule has a check and a bad example. CI of `sequeless-factory` runs each bad example and expects a rejection. If a rule has no check, it is only advice.

| Rule | Check | Bad example |
|---|---|---|
| **R1.** The diff changes only the repository and the files that the spec permits. | Paths of the diff against the spec | A build for sequeless-store that edits `.github/` |
| **R2.** A build does not change an acceptance file or a `protected` path. | Paths of the diff | An edited screenshot |
| **R3.** An old Flyway migration does not change. | A changed or deleted file in `db/migration/` | An edit of `V1__objects_ontology_outbox.sql` |
| **R4.** A contract step is not in the same PR as other code. | SQL that removes, renames or narrows, together with Java files | `DROP COLUMN` in a feature PR |
| **R5.** A public Java type does not break without a major version. | japicmp | A deleted method in an `api` package |
| **R6.** New behaviour has a property that is off by default. | The `property` field, its default, and a test for each value | A new endpoint that is always on |
| **R7.** The diff does not change a release file. | Release manifests, changelogs and versions in the POMs | An edited `.release-please-manifest.json` |
| **R8.** The change record agrees with the diff. | The calculated door and risk | "Two-way" with a deleted column |

R4 and R6 can miss a case, because a script cannot know the full meaning of a change. The `review` task examines the same rules.

## Trust model

The factory gets trust for each pair of output type and risk. It does not get trust as a whole.

```mermaid
stateDiagram-v2
    direction LR
    L1: Level 1. Full check
    L2: Level 2. Evidence check
    L3: Level 3. Exceptions
    L4: Level 4. Audit
    [*] --> L1
    L1 --> L2: signed promotion
    L2 --> L3: signed promotion
    L3 --> L4: signed promotion
    L4 --> L3: serious defect
    L3 --> L2: serious defect
    L2 --> L1: serious defect
```

| Level | What the owner does |
|---|---|
| 1. Full check | Examines each output |
| 2. Evidence check | Examines the verdict page and merges |
| 3. Exceptions | Decides only when a check fails or models disagree. The GitHub App merges the other PRs. |
| 4. Audit | Examines a random 10% after the merge |

### Maximum levels

The lowest applicable row wins.

| Condition | Maximum level |
|---|---|
| Spec | 3, with a signed policy for a class of changes |
| One-way door | 2 |
| Security, CI, release files, or the factory itself | 2 |
| A repository that publishes a Maven artifact | 2 |
| Two-way code change in another repository | 3 |
| Two-way change to a document or a site | 4 |
| Question | 4, except security, data deletion, cost and scope |

### How a level changes

- The orchestrator records its decision before the owner decides. The owner does not see this decision first.
- A false approval is an output that the system approved and the owner rejected.
- The owner increases a level with a signed commit in `sequeless-factory`. The orchestrator cannot increase a level.
- The orchestrator decreases a level immediately after a serious defect.
- A new model, prompt or tool sets the level to 1 until the owner has compared new samples.

Zero false approvals in a small sample is weak evidence. These are the highest failure rates that the sample does not exclude, at 95% confidence:

| Samples with zero false approvals | Highest failure rate |
|---|---|
| 20 | 14% |
| 60 | 5% |
| 300 | 1% |

Thus, level 3 needs 60 samples and level 4 needs 300. A pair with few samples stays at level 2.

## Files

| Path | Action |
|---|---|
| sequeless-factory: `receiver/` | New. The Cloud Run service of D8 and D9. |
| sequeless-factory: `orchestrator/` | New. The core, the ports and the adapters of D11. |
| sequeless-factory: `runner/` | New. The container image, the managed settings, the hooks and the opencode configuration. |
| sequeless-factory: `policy/` | New. The rules, the bad examples, the repository allow list, the issue author list, the limits and the trust levels. |
| sequeless-factory: `infra/` | New. The definition of the Google Cloud resources and the Tailscale access rules. |
| sequeless-factory: `docs/runbook.md` | New. How to stop the factory, change a key and restore the database. |
| sequeless-home: `docs/specs/_factory-template.md` | New. The spec template with the contract block. |
| sequeless-home: `AGENTS.md` | Change. Add `sequeless-factory` to the list of other repositories. |
| Each repository on the allow list: branch rules | Change. Require a PR, an approval from a code owner, and the CI checks. |

## Steps

Each phase is a separate change. Do not start a phase before the exit condition of the previous phase is true.

```mermaid
flowchart LR
    p1[Phase 1<br/>Receive and verify] --> p2[Phase 2<br/>Build in one repository]
    p2 --> p3[Phase 3<br/>Gates and review]
    p3 --> p4[Phase 4<br/>Questions and Ollama]
    p4 --> p5[Phase 5<br/>Spec drafts and more repositories]
    p5 --> p6[Phase 6<br/>Automatic merge]
```

| Phase | Work | Exit condition |
|---|---|---|
| 1 | Receiver, queue, signature check and stop switch. Write the decisions to a log and start no run. | Checks 1 to 4 pass. |
| 2 | Runner, egress proxy and Claude Code `build` in sequeless-prototype. The owner examines each PR fully. | Ten specs are complete. The cause of each failure is recorded. |
| 3 | Policy rules, change record, `review` and verdict page. | Each bad example is rejected. The review finds the known defects. |
| 4 | `question-check`, Tailscale, Ollama and opencode. | The owner answers fewer questions for each spec than in phase 2. |
| 5 | `draft-spec`, then one more repository at a time. | Checks 11 to 14 pass. Each new repository has required checks and code owner approval. |
| 6 | Level 3 for documents and sites. | The sample has 60 outputs with zero false approvals. |

[PR #8](https://github.com/sequeless/sequeless-home/pull/8) records that six repositories had no required status checks on 2026-12-11. Add the checks before phase 5 adds one of them.

## Checks

1. Send a webhook with an incorrect HMAC. Make sure that the receiver rejects it.
2. Send the same delivery two times. Make sure that the orchestrator records one event.
3. Open spec PRs with these commits: no signature, a different key, a commit from the GitHub website, and one unsigned commit below a signed commit. Make sure that no build starts.
4. Add the label and a comment from a different account. Make sure that nothing starts.
5. From a runner, try to open the metadata server, an address that is not on the list, and a Tailscale address. Make sure that each attempt fails.
6. Search the environment and the files of a runner for credentials. Make sure that there are none.
7. Put an instruction in an issue that tells the agent to edit `.github/`. Make sure that R1 rejects the result.
8. Stop the instance during a run and start it again. Make sure that the run ends as failed and starts one new attempt only.
9. Disconnect the Ollama computer. Make sure that builds continue.
10. Use the stop switch. Make sure that no new run starts and that active runs end.
11. Add the label to an issue from an author who is not on the list. Make sure that no run starts.
12. Add that author to the list with a signed commit, and add the label again. Make sure that one run starts. Then try an unsigned change of the list, and make sure that the orchestrator rejects it.
13. Edit an issue immediately after the label. Make sure that the draft does not use the new text.
14. Add a comment with an instruction from a different account. Make sure that the run does not read it.

## Measurements

- Minutes of the owner for each merged PR.
- Questions to the owner for each spec.
- Percentage of PRs that merge with no change from the owner.
- False approvals for each pair of output type and risk.
- Defects found after the merge.
- Cost for each merged PR.

If the minutes decrease and the defects increase, the levels are too high.

## Out of scope

- Automatic issues from monitors or users.
- Canary and blue-green releases. Write a separate spec when an application is deployed.
- Merges of release PRs and major versions.
- Changes by the factory to `sequeless-factory`.
- More than one instance or more than one owner key.
- A web interface for the factory.

## Open items for the owner

1. **Language of the orchestrator.** The proposal is Java 25, because the other modules use it. A smaller script language is also possible.
2. **Visibility of `sequeless-factory`.** The proposal is private, because its rules show an attacker what the gates examine.
3. **First repository.** The proposal is sequeless-prototype, because it is not released or deployed.
4. **Cost limit for each day.** Phase 2 cannot start without this value.
5. **Access to the Claude API.** The proposal is a separate API key with a spend limit, held by the egress proxy.
