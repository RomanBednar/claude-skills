---
name: design-doc
description: "Write, update, or review OpenShift Storage epic design documents for the ocp-storage-devel repository (docs/design/). Combines dynamic inspection of the latest template.md and recent design docs from gitlab.cee.redhat.com/openshift-storage/ocp-storage-devel with historical team standards and MR review lessons. Use this skill whenever invoked via /design-doc or when the user asks to write, draft, create, or update a design doc for a STOR-* epic."
argument-hint: "[STOR-XXXX] [optional notes or links]"
allowed-tools: Read, Write, Edit, Glob, Grep, AskUserQuestion, Agent, WebFetch, Bash(git *), Bash(glab *), Bash(gh *), Bash(jq *), Bash(python3 *), Bash(find *), Bash(ls *), mcp__plugin_atlassian_atlassian__*, mcp__chai_ask_clc__*
---

# OpenShift Storage Epic Design Document Authoring (`/design-doc`)

## Purpose & Core Principles

OpenShift Storage epic design documents live in `docs/design/` inside [`openshift-storage/ocp-storage-devel`](https://gitlab.cee.redhat.com/openshift-storage/ocp-storage-devel/-/tree/master/docs/design). Their goal is to give all OCP engineers, QE, and managers a shared understanding of a feature (**What** it is, **Why** we are adding it to OCP, **What** needs to be implemented at a high level, **How** it will be tested, and **How** it will be documented) at the right level of detail to **estimate development and testing effort for the target OCP release**.

Follow these four non-negotiable principles (distilled from team MR reviews):

1. **Be brief — real humans read and review these docs.** Well-received docs are **100–250 lines** (or a **12-line pointer stub** when a full `openshift/enhancements` PR already exists). Avoid verbose AI prose, repetitive restatements across sections, or step-by-step code walkthroughs that belong in implementation PRs.
2. **Never hallucinate — verify every technical artifact in real code.** Every test file path, feature gate name (`openshift/api` vs. upstream Kubernetes), Prometheus metric name, CLI flag, and RBAC role name cited in the document must be verified against the actual git repository or upstream PR before inclusion.
3. **Focus on OCP downstream — link upstream instead of duplicating.** For upstream Kubernetes features, link directly to the KEP for upstream design/motivation/risks, and focus `Proposal` and `Test Plan` on what Red Hat engineers must do in OpenShift.
4. **Never guess missing context — search actively, show what you found, and interview the user.**

---

## Step 0: Resolve the Epic Key

Check `$ARGUMENTS` for a Jira Epic key (e.g., `STOR-3144`, or multiple paired epics like `STOR-2905`/`STOR-2906`) and any extra links or notes provided by the user.

If no `STOR-*` epic key was provided in `$ARGUMENTS`, call `AskUserQuestion` immediately to ask for the Epic key (and any initial links or context) before proceeding.

---

## Step 1: Dynamic Sync of `ocp-storage-devel` & Template Inspection

The template (`docs/design/template.md`) and release directory layout (`docs/design/5.0/`, `docs/design/5.1/`, etc.) evolve over time. Always inspect the live repository state first:

1. **Locate or fetch `ocp-storage-devel`**:
   - Check `/home/rbednar/git/ocp-storage-devel` (or search `~/git/ocp-storage-devel`).
   - Run `git -C <repo> fetch origin` so `origin/master` has the latest commits without disturbing any checked-out local branch.
   - If no local clone exists, fetch via `GITLAB_HOST=gitlab.cee.redhat.com glab api` from project `openshift-storage%2Focp-storage-devel`.
2. **Read the latest `template.md` from `origin/master`**:
   ```bash
   git -C /home/rbednar/git/ocp-storage-devel show origin/master:docs/design/template.md
   ```
   - Note any new chapters, metadata table fields, or OCP↔K8s release version mappings added to `template.md`.
3. **List all existing design docs and open MRs**:
   ```bash
   git -C /home/rbednar/git/ocp-storage-devel ls-tree -r --name-only origin/master docs/design
   GITLAB_HOST=gitlab.cee.redhat.com glab mr list -R openshift-storage/ocp-storage-devel --state opened
   ```
   - Read 1–2 of the most recently merged design docs in the latest release directory (or root `docs/design/`) that match the epic's archetype so your formatting matches current team conventions.
4. **Read the static historical reference**:
   - Read [`references/review-lessons-and-domain-rules.md`](references/review-lessons-and-domain-rules.md) to load the team's MR review lessons, anti-hallucination rules, and OpenShift Storage architecture facts.

---

## Step 2: Active Multi-Source Context Discovery

Before asking the user questions, autonomously gather as much factual context around the epic as possible. Run independent lookups in parallel:

1. **Jira Epic & Issue Graph (Atlassian MCP)**:
   - Fetch the target epic with `mcp__plugin_atlassian_atlassian__getJiraIssue` (`view: "full"`) to read its summary, description, assignee (Developer), QE contact, target release (`fixVersions` / target version), labels, and issue links.
   - Fetch comments on the epic (`mcp__plugin_atlassian_atlassian__listJiraIssueComments`) — design decisions, scope reductions, and links to Google Docs or PRs are often posted in comments.
   - Search for child stories and linked issues via `mcp__plugin_atlassian_atlassian__searchJiraIssuesUsingJql` (e.g., `"Epic Link" = STOR-XXXX OR parent = STOR-XXXX OR issue in linkedIssues("STOR-XXXX")`).
   - Specifically identify:
     - **Parent strategy / feature items**: `OCPSTRAT-*`, `HPSTRAT-*`, `RFE-*`
     - **Previous or follow-up phase epics**: e.g., earlier DevPreview/TechPreview `STOR-*` epic, upstream tracking `STOR-*` epic, or sibling UI/backend `STOR-*` epic
     - **Cross-team dependencies / blockers**: `CORS-*` (platform/installer/CI), `DPTP-*` (test platform/scanners), `CNTRLPLANE-*` (HyperShift), `OSDOCS-*` (docs), `OCPBUGS-*` (known bugs/blockers)
   - Fetch the summary/description of key linked epics/RFEs/blockers so you understand the upstream motivation and cross-team boundaries.

2. **Historical Design Docs in `ocp-storage-devel`**:
   - Search `origin/master:docs/design/` (across all release subdirectories `5.0/`, `5.1/`, etc.) and open MRs for any prior design doc covering an earlier phase of the same feature (e.g., TP doc when writing GA, upstream cycle doc when writing downstream, or a predecessor epic like `STOR-2954` before `STOR-3144`).
   - If a prior-phase design doc exists, read it in full! The new design doc should build on its `Implementation history` and focus on the delta for the upcoming release.

3. **Upstream & Downstream Code, KEPs, and PRs (`gh` / local git clones)**:
   - If the epic or linked issues mention an upstream Kubernetes KEP (`kubernetes/enhancements`), an OpenShift enhancement (`openshift/enhancements`), or implementation PRs/repos (`openshift/api`, `openshift/cluster-storage-operator`, `openshift/csi-operator`, `openshift/cluster-csi-snapshot-controller-operator`, `openshift/local-storage-operator`, `openshift/release`, `openshift/origin`, `openshift/hypershift`), inspect the referenced files/PRs via `gh` or local clones in `/home/rbednar/git/`.
   - Verify exact feature gate names in `openshift/api` (`features/features.go`), exact CRD versions, exact test file paths, and existing CI jobs in `openshift/release`.

4. **Internal Team / Slack Context (Optional)**:
   - If `mcp__chai_ask_clc__ask_persona` is available and the epic has ambiguous history or Slack discussions referenced, query it with the `STOR-XXXX` key and feature name.

---

## Step 3: Present Discovery Report & Interview User

Before writing the design doc, present a concise, structured **Discovery Report** showing everything you found:

- **Epic Overview**: Key, Title, Target OCP Version (and K8s version), Target Status (`DevPreview` / `TechPreview` / `GA`), Developer, QE.
- **Linked Jira Context**: Parent `OCPSTRAT`/`RFE`, previous-phase `STOR-*` epics, child stories, and cross-team blockers (`CORS-*`, `DPTP-*`, `CNTRLPLANE-*`, `OCPBUGS-*`).
- **Existing Design Docs & Enhancements Found**: Any prior-release design doc in `ocp-storage-devel`, upstream KEP link, or `openshift/enhancements` PR.
- **Technical & Code Artifacts Verified**: Feature gate status in `openshift/api`, affected operators/repos, existing e2e tests or CI workflows found.
- **Detected Archetype**: Which design doc pattern fits best (e.g., *Feature Gate Graduation*, *CSI Driver / Cloud Platform Enablement*, *Cross-Operator Plumbing/Security*, *Test/CI/Docs-Only Validation*, *Console UI*, *Upstream Cycle*, or *12-Line Enhancement Pointer Stub*).

Then call `AskUserQuestion` to:
1. **Ask for any missing resources** the agent might not have seen:
   - Upstream/downstream repos, in-flight PRs, or KEP links
   - Previous epics or related bugs/RFEs
   - Meeting notes, Google Docs, KCS articles, or Slack discussion outcomes
2. **Resolve any genuine ambiguities** discovered during research (e.g., whether an open bug gates GA or ships as a documented limitation, exact scope boundaries/non-goals, QE assignee, or whether a full `openshift/enhancements` PR is planned).

Wait for the user's response and incorporate any additional resources or corrections they provide.

---

## Step 4: Draft the Design Document

Draft the design document using the **exact structure after `--- cut here ---` from the latest `origin/master:docs/design/template.md`**, while applying all rules from [`references/review-lessons-and-domain-rules.md`](references/review-lessons-and-domain-rules.md):

1. **Strip template scaffolding**:
   - Remove the preamble before `--- cut here ---`.
   - Remove all HTML comment blocks (`<!-- ... -->`) from the output.
   - Keep the official section headings (including their markdown links to `https://github.com/openshift/enhancements/blob/master/guidelines/enhancement_template.md#...` where present in `template.md`).
2. **Populate the Header & Both Status Tables**:
   - Title: `# [STOR-XYZ](https://redhat.atlassian.net/browse/STOR-XYZ) <Epic Title> — OCP <version>`
   - **Status for the upcoming OCP release** table:
     - Include `Target status in k8s` only for upstream K8s features (or set to `N/A` for downstream-only features).
     - Set `Developer: N/A (test and docs only)` if the epic has no code changes and is QE/CI/docs-only.
     - Link `Kube enhancement` and `OCP enhancement` (or `N/A` — never invent a new `openshift/enhancements` KEP task for a standard upstream K8s feature!).
   - **History and current plan** table:
     - Map `K8s Version | K8s Status | OCP Version | OCP Status` across releases (remembering OCP version mapping: 4.22 → 5.0 [K8s 1.36] → 5.1 [K8s 1.37] → 5.2 [K8s 1.38] → 5.3 [K8s 1.39]).
     - Omit `K8s Version` / `K8s Status` columns if the feature is purely downstream.
3. **Write Lean, Non-Redundant Sections**:
   - **Summary**: One paragraph (use the Jira epic summary as a starting point; state clearly if the epic is test-only or code + CI).
   - **Motivation / User Stories / Goals / Non-Goals**: State user/admin value in Goals (not low-level implementation tasks); explicitly list deferred work, sibling epics (like UI or upstream GA), and out-of-scope operators (e.g., OLM day-2 operators vs. CSO-managed operators) in Non-Goals.
   - **Proposal**: High-level enumeration of what changes in which component/repo for **this OCP release** and why. Do not include verbose code walkthroughs or repeat the test scenarios table here. For upstream K8s features, link the KEP and state specifically what Red Hat engineers will do in this release.
   - **Topology Considerations**:
     - *HyperShift / Hosted Control Planes*: State whether CSI controllers/operators in the management cluster (`clusters-<name>`) or node DaemonSets in the guest cluster are affected; remember `cluster-kube-controller-manager-operator` does not exist in HCP (`control-plane-operator` + `hostedCluster.spec.configuration` is used, which only accepts `v1` APIs). Link [storage-hypershift.md](https://github.com/openshift/enhancements/blob/master/enhancements/storage/storage-hypershift.md) when relevant.
     - *Standalone Clusters*: State impact.
     - *Single-node Deployments or MicroShift*: Remember that **OCP storage operators do not run on MicroShift** (never claim operator changes apply to MicroShift!).
   - **Test Plan**:
     - Use the Markdown table (`| Test scenario | Type | Where | Test link | Notes |`).
     - Use `"Run the CSI certification suite (openshift-tests run openshift/csi)"` rather than enumerating 10 separate rows for basic provisioning/snapshot/clone/resize.
     - Collapse multi-step single workflows into a single scenario row.
     - Checking that a feature gate is enabled in a cluster is a **Manual** verification row, not a new automated test.
     - For `openshift/api` feature gate promotion (`/test verify-feature-promotion`), note the 5-test requirement with `[OCPFeatureGate:X]` or `[FeatureGate:X]` (upstream `[Feature:X]` does not satisfy it).
   - **Upgrade / Downgrade Strategy**:
     - If the feature is in `TechPreviewNoUpgrade` or `DevPreviewNoUpgrade`, state plainly that **TP/DP clusters are not upgradeable** (users recreate the cluster; no conversion webhook or migration path is needed).
     - For upgradeable features, note standard OCP CI upgrade jobs (which use Prometheus PVC/PV as a canary workload).
   - **Observability and support (`Metrics / alerts`, `Telemetry`, `Must-gather`)**:
     - Only list **new** metrics/alerts, **new** telemetry, or **new** API objects/CRDs that must be added to must-gather. If none are added, write `N/A` or `None` — **never** add filler tasks like "Verify existing must-gather/metrics work."
   - **Docs**:
     - If storage behaves identically to standalone/existing behavior, state `"No new documentation required"` (or release notes / deviations only).
   - **Implementation history**:
     - Summarize prior releases (linking previous `STOR-*` epics and PRs) so a reader comparing `Proposal` and `Implementation history` immediately sees what is new in this release.

---

## Step 5: Mandatory Pre-Output Anti-Mistake Verification Pass

Before showing the draft to the user, audit every line against this checklist (every item below was caught as a real mistake in past `ocp-storage-devel` MRs):

- [ ] **Line count & brevity**: Is the document ~100–250 lines (unless it's a 12-line enhancement stub or a deep PoC)? Did you strip all repetitive paragraphs and AI fluff?
- [ ] **Zero section duplication**: Are implementation tasks in `Proposal` (not `Motivation`), low-level schemas/flags in `Implementation Details`, and test steps in `Test scenarios` (not duplicated in `Proposal`)?
- [ ] **No Jira story breakdown table**: Did you avoid adding a "Stories / Implementation Plan" table at the bottom that duplicates Jira?
- [ ] **Verified paths, gates, metrics, and roles**:
  - Did you verify every `.go` test path, YAML path, metric name, and ClusterRole name against the actual repo? (Never trust paths from an older design doc without checking if the file moved in the PR!)
  - Did you check whether a feature gate actually exists in `openshift/api` vs. only in upstream `k8s.io/kubernetes`?
  - Did you respect CSO vs. `csi-operator` architecture (`cluster-storage-operator` holds kustomize and shared sidecar ClusterRoles; `csi-operator` binds them; 9 CSO-managed payload drivers vs. OLM day-2 operators `aws-efs`, `samba`, `gcp-filestore`, `secrets-store`, and `local-storage-operator` on `controller-runtime`)?
- [ ] **Named cross-team Jira dependencies**: Did you replace any vague `"CI team"` / `"platform team"` references with concrete Jira keys (`CORS-*`, `DPTP-*`, `CNTRLPLANE-*`, `OCPSTRAT-*`) and note that our epic/story should be linked as `blocked by` / `dependent on` them?
- [ ] **No unmerged-PR hallucinations**: If citing a metric, flag, or API from an upstream PR, did you check whether that PR was actually merged or closed/still open?

---

## Step 6: Review, Save to `ocp-storage-devel`, and Optional Git/MR Flow

1. **Save the draft** to `/home/rbednar/git/ocp-storage-devel/docs/design/STOR-XXXX-<short-kebab-slug>.md` (always in the root `docs/design/` directory for the active development release — completed release docs are moved into `docs/design/<version>/` later by release-archival MRs).
2. **Present the file path and a brief summary** to the user, and call `AskUserQuestion` to ask:
   - Whether they want any edits or adjustments to the draft.
   - Once approved, whether they want you to:
     1. **Keep the file on disk only** (no git branch/commit yet)
     2. **Create a branch & commit** in `/home/rbednar/git/ocp-storage-devel` (branching from `origin/master`, e.g., `git checkout -b STOR-XXXX-<slug> origin/master`)
     3. **Create a branch, commit, push, and open a GitLab MR** via `GITLAB_HOST=gitlab.cee.redhat.com glab mr create`
3. **Important Git safety in `ocp-storage-devel`**:
   - Before switching branches in `/home/rbednar/git/ocp-storage-devel`, check `git status --short` and `git branch -vv` to ensure no uncommitted work on another branch is overwritten.
