# Sprint Readiness & Scope Creep Guard for Jira Cloud — Official Documentation

**Vendor:** ODIN Systems Cloud (`desk@odinsystems.in` · `https://studio.odinsystems.in`)  
**Platform:** 100% Runs on Atlassian · Native Forge UI Kit (`nodejs22.x` · `@forge/react` · `@forge/kvs` · **Zero External Data Egress**)  
**Supported Products:** Jira Cloud & Jira Service Management Cloud

---

## 1. Overview
**Sprint Readiness & Scope Creep Guard** adds a native **Sprint Readiness** issue panel directly inside Jira Cloud issues. It automatically audits tickets against your project's customizable **Definition of Ready (DoR)** before sprint commitment and tracks **mid-sprint scope creep & handoff churn** after work begins:

- **Live Definition-of-Ready (DoR) Scorecard (`0–100%`):**
  - **Specification Depth:** Verifies issue description meets minimum specification word depth (`>= 18` words).
  - **Acceptance Criteria / Testable Checklist:** Detects checklist/bullet items (`>= 2` items) or `Given / When / Then` / `Acceptance Criteria` blocks in Atlassian Document Format (ADF).
  - **Single Accountable Owner:** Verifies an active `Assignee` is assigned.
  - **Effort Estimate or Target Due Date:** Verifies original time estimate (`timeoriginalestimate`) or `duedate` is populated.
  - **Zero Unresolved Inward Blockers:** Flags active inward `"is blocked by"` issue links whose status category is not `Done`.
- **Mid-Sprint Scope Creep & Handoff Churn Radar:**
  - Inspects native Jira issue `changelog` history to count **post-kickoff description/summary rewrites** after transitioning into active development (`In Progress`), **assignee ping-pong handoffs**, and **schedule/estimate slips**, badging tickets as `LOW CHURN`, `MODERATE CHURN`, or `HIGH SCOPE CHURN`.
- **Customizable Per-Project DoR Policy:**
  - Click **`Policy (<PROJECT_KEY>)`** inside the panel to toggle required Definition-of-Ready gates per Jira project, persisted exclusively inside Atlassian Forge KVS.

---

## 2. 100% Runs on Atlassian — Data Security, Scopes & Privacy Statement
- **Zero External Network Egress (`100% Runs on Atlassian`):**
  - This app declares **zero external `fetch` domains**, **zero remote servers**, and **zero third-party analytics**. Every computation and policy setting runs 100% inside Atlassian's managed Forge runtime and tenant-isolated Forge Key-Value Store (`@forge/kvs`).
- **Minimal Atlassian Scopes:**
  - `read:jira-work`: Reads current issue fields (`summary`, `description`, `status`, `assignee`, `duedate`, `timeoriginalestimate`, `issuelinks`) and `changelog` strictly at render time.
  - `storage:app`: Stores project-level boolean Definition-of-Ready policy toggles (`dor_policy_<PROJECT_KEY>`) inside Atlassian Forge KVS (zero personal data or PII stored).
- **Privacy Policy:** `https://studio.odinsystems.in/privacy`

---

## 3. Customer Support & SLA
- **Support Email:** `desk@odinsystems.in`
- **Support Website:** `https://studio.odinsystems.in`
- **Support SLA:** Monday – Friday, 24-hour initial response SLA for all trial and paid customers.
