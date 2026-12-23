# Software factory: S1 slice

## S1. One issue makes a global queue and one draft spec PR

**Result.** The owner opens an issue in `sequeless-home` with the label `factory`. The agent splits it into public sub-issues and orders one global queue in a private GitHub Project. When a slot is open, the factory takes the top item and opens one draft PR that contains only the spec commit.

**Question that this slice answers.** Do the order and the spec of the agent need few corrections from the owner?

**Door:** two-way. Stop the instance and close the sub-issues and PRs. **Exposure:** preview (only the owner uses it).

### Checks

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

### Owner steps

1. Create the public repository `sequeless/sequeless-factory`, push one empty commit to `main` (`git commit --allow-empty -m "chore: init"`), and set rebase as the only merge method.
2. Create the label `factory` on `sequeless-home`. The INTAKE-1 live check needs it.
3. Put the owner values in two local files that are never committed: the git-ignored `factory/config/settings.local.json`, and `$HOME/.config/factory/owner-values.txt` (mode 600, in a directory of mode 700). Record the name of homelab's Tailscale container as `HOMELAB_TS_CONTAINER`. Every live check needs them.
4. In the Tailscale admin console, enable MagicDNS and HTTPS certificates. Write the access policy: the grant from `autogroup:member` to `tag:factory` on TCP 443, the grant from `tag:factory` to `tag:llm-proxy` on TCP 11434, the `funnel` attribute for `tag:factory`, the tag owners, and a test for each grant. Remove the allow-all rule for tagged nodes only. Pre-approve tagged devices, or approve `factory-host` when it first joins. Add a second tailnet login (a shared device or a test user) for the DEPLOY-1 access check.
5. Create two reusable, tagged, non-ephemeral auth keys with a 90-day expiry. Add the instance key to Secret Manager as a new version with `factory-gcp up --tailscale-key-file <file>` (mode 600). Put the home key in `infra/llm-proxy/.env` (mode 600) as `TS_AUTHKEY=<key>`. Renew both keys before they expire.
6. Create the bot account, and have an org owner approve one fine-grained token for it: contents, issues and pull requests (write) on `sequeless-home` and `sequeless-prototype`, and organization Projects (write), with no administration permission. Store the token with `factory-gcp up --github-token-file <path>` (mode 600). After step 7, run one test write: create a draft item titled `factory test write` in the Project, set its fields, then delete it. If the write is refused, the default applies: the factory keeps the order in SQLite and comments on the parent.
7. Create the organization Project with the text fields `Pinned` and `Factory state`. Only the owner and the bot are members.
8. After the first deploy, add a repository webhook on `sequeless-home` with the payload URL `https://factory-host.<tailnet>.ts.net:8443/webhook`, content type `application/json`, the events `Issues` and `Issue comments`, and the secret from `factory-webhook-secret`, pasted into GitHub and not saved to a file.

### Work items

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

### States and settings

S1 uses four states, and these transitions are the only ones it makes.

| From | To | When | Slot | Attempts |
|---|---|---|---|---|
| (none) | queued | the sub-issues exist (their `subNodeId` is stored), and the order is written | no | 0 |
| queued | spec | the top `queued` item is taken, a slot is free, and no STOP file exists | yes | unchanged |
| spec | queued_for_build | the draft PR is open (ORCH-1 step 9) | no | unchanged |
| spec | queued | the run returned `killed`, the model endpoint was unreachable, or startup recovery found the item in `spec` | no | not charged |
| spec | queued | the run returned `timeout` or `error`, the spec failed validation, or a tracker or store call threw in the spec path, and attempts are below `attempts` | no | +1 |
| spec | blocked | the same failures, and attempts reached `attempts`; one comment on the sub-issue | no | +1 |
| spec | blocked | `ciAccepted` is not `true` (ORCH-1 step 9); one comment on the sub-issue | no | unchanged |
| blocked | queued | the owner comments on the sub-issue, or moves the item in the Project | no | reset to 0 |

Not used in S1: `awaiting_signature`, `build`, `gates`, `ready`, `merged`. A `queued_for_build` item waits for S3.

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

### Delayed decisions

- **Items:** sub-issues, with the order in a private GitHub Project.
- **Approval:** a passkey on the private page, from S4.
- **Agent:** opencode with Ollama.
- **Check:** JUnit, from S3. It needs a `sequeless-build` release with JUnit reporting.

### Rollback

Stop the instance. Close the sub-issues and the draft PRs.
