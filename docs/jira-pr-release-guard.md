# PR Staleness & Release Readiness Guard for Jira Cloud — Official Documentation

**Vendor:** ODIN Systems (`desk@odinsystems.in` · `https://studio.odinsystems.in`)  
**Platform:** Atlassian Forge Native UI Kit (`nodejs22.x` · `@forge/react` · `@forge/kvs`)  
**Supported Products:** Jira Cloud & Jira Service Management Cloud

---

## 1. Overview
**PR Staleness & Release Readiness Guard** adds a native **Release Readiness** issue panel directly inside Jira Cloud issues. Whenever engineering teams paste GitHub Pull Request links (`https://github.com/<owner>/<repo>/pull/<number>`) into a Jira issue description or issue comments, the panel automatically audits every linked PR and flags:
- **`READY TO RELEASE`** when all linked pull requests are cleanly merged.
- **`MERGE CONFLICT`** when `mergeable === false` or `mergeable_state === "dirty"`.
- **`STALE (48h+)`** when an open pull request has received no updates in 48 hours or more.
- **`DRAFT`** when an unmerged draft pull request is still blocking release sign-off.
- **Diff Blast Radius:** Changed file count and line additions/deletions (`+additions / -deletions`) alongside author handle and hours since last update.

---

## 2. Quick Start & Private Repository Setup
1. Install **PR Staleness & Release Readiness Guard** from the Atlassian Marketplace onto your Jira Cloud site.
2. Open any Jira issue and click the **PR Staleness & Release Readiness Guard** issue panel icon.
3. Paste any public GitHub Pull Request URL (`https://github.com/org/repo/pull/123`) into the Jira issue description or a comment and click **Refresh** — public repositories work immediately with zero configuration.
4. *(Optional — Private GitHub Repositories)*:
   - Generate a **Fine-Grained Personal Access Token** on GitHub (`Settings → Developer settings → Personal access tokens → Fine-grained tokens`) scoped strictly to **Pull requests: Read-only**.
   - In the Jira issue panel, click **Connect Private Repo**, paste your `github_pat_...` token, and click **Save Encrypted Token**.
   - Your token is stored exclusively inside Atlassian Forge's encrypted Key-Value Secret Storage (`@forge/kvs` `kvs.setSecret`) within your Atlassian Cloud tenant. To remove a token at any time, open **Private Repo Token ✓**, leave the input blank, and click **Save Encrypted Token**.

---

## 3. Data Security, Scopes & Privacy Statement
- **Atlassian Scopes Used:**
  - `read:jira-work`: Reads the current Jira issue `summary`, `description`, and `comment` fields strictly at render time to locate linked GitHub PR URLs.
  - `storage:app`: Stores optional encrypted fine-grained GitHub tokens inside Atlassian Forge's tenant-isolated secret vault (`@forge/kvs`).
- **External Egress (`api.github.com`):** Queries `https://api.github.com/repos/<owner>/<repo>/pulls/<number>` solely to retrieve PR metadata (`title`, `state`, `merged`, `draft`, `mergeable`, `additions`, `deletions`, `changed_files`, `updated_at`).
- **Zero External Persistence & Zero PII Storage:** ODIN Systems operates **zero external backend servers** for this app. No Jira issue text, customer PII, user emails, or source code is ever copied, logged, or persisted outside Atlassian Cloud.
- **Privacy Policy:** `https://studio.odinsystems.in/privacy`

---

## 4. Customer Support & SLA
- **Support Email:** `desk@odinsystems.in`
- **Support Portal / Website:** `https://studio.odinsystems.in`
- **Support Hours & Response SLA:** Monday – Friday, 24-hour initial response SLA for all licensed and trial customers.
