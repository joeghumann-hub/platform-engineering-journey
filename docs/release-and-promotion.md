# Release and Environment Promotion Strategy

This document defines how code moves from development to production using a **single `main` branch**, **immutable versioned builds**, and **GitHub Environments** (`dev` → `qa` → `uat` → `prod`).

## Core Principle: Build Once, Promote Everywhere

- **One repository, one `main` branch:** We do not maintain separate repositories or long-lived environment branches (`dev`, `qa`, `uat`) for application code.
- **Immutable artifacts:** When code merges to `main`, CI builds a single versioned artifact (e.g., a Docker image tagged with the Git SHA or semantic tag `v1.0`). That exact artifact is promoted across environments—only environment variables and secrets change.
- **Environment gates:** `dev` and `qa` deploy automatically for fast feedback; `uat` and `prod` require explicit approval in GitHub Environments.

## Environment Matrix

| Environment | Trigger | Approval Gate | Config & Secrets Scope |
| :--- | :--- | :--- | :--- |
| **Dev** | Automatic on merge to `main` | None | Dev DB, Dev LLM/API keys |
| **QA** | Automatic after Dev succeeds | None | QA DB, QA LLM/API keys |
| **UAT** | Manual promotion or release tag | Required reviewer | UAT DB, UAT LLM/API keys |
| **Prod** | Manual promotion from UAT (`main` / `v*` only) | Required reviewer | Prod DB, Prod LLM/API keys |

## Handling Unpromoted Changes

Suppose **UAT and Prod** are running **`v1.0`**, and a new feature merges to `main` (**`v1.1`**), deploying to **Dev** and **QA**, where the team decides **not** to promote **`v1.1`**. UAT and Prod remain safely on **`v1.0`**. Depending on why the release was held back, follow one of these four workflows:

### 1. Found a bug in QA → Fix forward (most common)

1. Reject (or leave unapproved) the `v1.1` deployment at the `uat` gate so UAT and Prod stay on `v1.0`.
2. Open a new PR to `main` with the fix, which builds **`v1.2`** and deploys to Dev → QA.
3. Once QA passes, approve **`v1.2`** to promote through UAT → Prod.

### 2. Decided to cancel the feature → Revert the PR

1. Open the merged PR in GitHub and click **Revert** (or run `git revert <commit>` locally).
2. GitHub opens a new PR that cleanly undoes the feature's commits on `main` without rewriting history.
3. Merge the revert PR so Dev and QA return in sync with UAT and Prod.

### 3. Urgent Prod hotfix while `main` has unapproved QA code → Branch from the Prod tag

Because Prod runs an immutable tag (`v1.0`), never deploy `main` (`v1.1`) directly to Prod if `main` contains untested or unapproved changes:

```bash
# 1. Branch directly from the live Prod tag
git checkout -b hotfix/v1.0.1 v1.0

# 2. Apply the minimal fix, commit, and tag v1.0.1
git add .
git commit -m "fix: resolve critical prod issue"
git tag v1.0.1
git push origin hotfix/v1.0.1 --tags
```

1. Promote **`v1.0.1`** through UAT → Prod.
2. Open a PR from `hotfix/v1.0.1` into `main` (or cherry-pick the fix) so Dev and QA receive the hotfix as well.

### 4. Merging unfinished features safely → Feature flags

Wrap in-progress capabilities (such as a new LangGraph agent node or model router) behind an environment variable:

- Set `ENABLE_NEW_AGENT=true` in **Dev** and **QA** Environments.
- Set `ENABLE_NEW_AGENT=false` in **UAT** and **Prod** Environments.

This keeps `main` continuously deployable without exposing unfinished behavior in production.
