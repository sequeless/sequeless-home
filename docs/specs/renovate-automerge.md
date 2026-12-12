# Renovate auto-merge for patch and minor updates

**Status of this document.** Draft. It records the state of the repositories on 2026-12-11.

## 1. Problem

The shared preset (`default.json` in `sequeless-build`) sets `automerge: true` for patch and minor updates.
Some of those pull requests still wait for a person.
The problem is worst in `sequeless-filter`.

## 2. Goal

A patch or minor Renovate pull request merges without a person when all required checks pass.
The exclusions in section 4 stay.

## 3. Evidence

| Pull request | State at the time | Result |
|---|---|---|
| filter #32 | Auto-merge on, checks passed 2026-11-16, no newer commit on `main` | Merged by a person 6 days later |
| filter #34 | Auto-merge on, checks passed, no newer commit on `main` | Merged by a person 4 minutes later |
| filter #45 | Auto-merge on, checks passed, no newer commit on `main` | Merged by a person 9 hours later |
| build #93, #58 | Checks passed | Merged by Renovate |
| template #10, #11, #12 | Checks passed | Merged by Renovate |

So the preset works. In `sequeless-filter`, a repository setting stopped GitHub from merging.

## 4. Pull requests that wait by design

These are not faults. The preset or the update type excludes them.

- `org.sequeless:**` updates, such as build #94. The preset sets `automerge: false`.
- Changes to `sequeless-bom/pom.xml`. The preset sets `automerge: false`.
- `digest` and `pinDigest` updates, such as template #21 and filter #52. The rule matches only `patch` and `minor`.
- Major updates, such as template #22 and filter #53.

## 5. Cause

### 5.1 Main cause: the `main-restrict-updates` ruleset

The ruleset has the `update` rule. Only the repository admin role can bypass it.
Renovate is not on the bypass list, so it cannot update `main`.

This is an inference. Ruleset history was not readable, so past enforcement is not confirmed.

| Repository | `main-restrict-updates` on 2026-12-11 |
|---|---|
| `sequeless-filter` | Disabled. Last changed 2026-12-06. |
| `sequeless-ontology` | Disabled. Last changed 2026-12-06. |
| `sequeless-store` | **Active.** |

No patch or minor Renovate pull request has merged in `sequeless-filter` since that change.
The fix is therefore not yet proven.

### 5.2 Secondary causes

- **Strict status checks.** `filter`, `ontology` and `store` require an up-to-date branch. After one merge, the next pull request must wait for Renovate to rebase it.
- **Manual rebases.** When a person rebases or updates a Renovate branch, Renovate stops rebasing it. See the "Edited/Blocked" comments on filter #35 and ontology #20.
- **Failed builds.** Some pull requests need a real fix. Ontology #34 needed a version pin from a person.
- **Slow merges without GitHub auto-merge.** In `build` and `template`, Renovate merges on a later run, hours after the checks pass.

## 6. Changes

1. In `sequeless-store`, disable `main-restrict-updates`. The `main` ruleset still requires a pull request and passing checks.
2. Keep the ruleset disabled in `filter` and `ontology`.
3. Do not enable it in other repositories.

Disabling the ruleset also lets every account with write access merge pull requests.
The other rules on `main` still apply to them, except where `main-pr-bypass` allows a bypass.

### 6.1 Alternative: keep the restriction

Add the Renovate app to the bypass list of `main-restrict-updates`.
Also set `platformAutomerge: false` in the preset, because GitHub auto-merge may not use a bypass.
Renovate then merges on a later run. This path is untested.

### 6.2 Related gap: repositories without required checks

`template`, `kernel`, `expression`, `query`, `automation` and `knowledge` have no required status checks.
Add required checks to each before anyone enables "Allow auto-merge" there.
Without them, GitHub can merge a pull request before its checks finish.

## 7. Verification

The preset schedules new branches before 6am on Monday, America/Toronto. The next run is 2026-12-14.

1. The `sequeless-filter` dashboard lists Maven 3.10.3 and Node 22.24.0 as awaiting schedule.
2. Do not update or rebase those branches by hand.
3. Pass: Renovate or GitHub merges each pull request after the checks pass.
4. Fail: a pull request stays open with passing checks for more than 24 hours. Then record the text of its merge box.

`sequeless-store` has had no Renovate pull request yet. Check its first patch or minor update the same way.

## 8. Open questions

- Should `digest` updates also auto-merge? The current answer in the preset is no.
- Is `require_extra_approval_for_unattributed_changes` safe for Renovate? It is on in `store` and in the `ontology` bypass ruleset. No evidence shows that it blocks.
