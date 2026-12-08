# Historical MR Review Lessons & OpenShift Storage Domain Rules

This reference is distilled from reading `docs/design/template.md`, all 26 design documents across `docs/design/` (`5.0/`, `5.1/`, current root, and open MRs), and every human review thread across Merge Requests `!18` through `!53` in `openshift-storage/ocp-storage-devel`.

Read this file before drafting or reviewing any design document.

---

## Table of Contents

1. [Document Archetypes in `ocp-storage-devel`](#1-document-archetypes-in-ocp-storage-devel)
2. [Mistakes Caught in Past MR Reviews (And How to Avoid Them)](#2-mistakes-caught-in-past-mr-reviews-and-how-to-avoid-them)
3. [OpenShift Storage Architecture & Domain Facts](#3-openshift-storage-architecture--domain-facts)
4. [Section-by-Section Writing Checklist](#4-section-by-section-writing-checklist)

---

## 1. Document Archetypes in `ocp-storage-devel`

Before writing, classify the epic into one of these seven established archetypes from the repository:

| Archetype | When to Use | Historical Examples | Key Characteristics |
| :--- | :--- | :--- | :--- |
| **A. Downstream Feature Gate Graduation (DP → TP → GA)** | Promoting an upstream K8s or CSI feature in OCP (`openshift/api`, CRDs, sidecars, rebases, tests). | `STOR-2900` (CBT TP), `STOR-2901` (VolumeGroupSnapshot GA), `STOR-3089` (SELinuxMount GA), `STOR-3091` (PVC last-used GA) | Includes both `Status` and `History and current plan` tables (K8s + OCP versions). Links upstream KEP instead of repeating it. Focuses Proposal on rebase, `openshift/api` feature gate flip, CRD version rules, and `[OCPFeatureGate:X]` test tagging. |
| **B. CSI Driver / Cloud Platform Enablement or Graduation** | Adding or graduating CSI driver support for a new cloud variant, disk type, or HyperShift/HCP topology. | `STOR-2968` (GCP Dedicated), `STOR-2905`/`2906` (Azure self-managed HCP GA), `STOR-2907` (GCP PD HCP OSD), `STOR-3135` (AWS EFS S3 Files) | Clear separation between what Storage owns vs. what Platform/HyperShift/OSD teams own (with exact `CORS-*`/`CNTRLPLANE-*`/`OCPSTRAT-*` links). Test Plan reuses `openshift-tests run openshift/csi` certification suite + CSI TestDriver `manifest.yaml`. |
| **C. Cross-Operator Plumbing / Security / Compliance** | Applying a cluster-wide requirement across CSO, `csi-operator`, `cluster-csi-snapshot-controller-operator`, and OLM operators (`LSO`, `aws-efs`, `samba`, `gcp-filestore`). | `STOR-2954` (TLS adherence + scanner), `STOR-3144` (`tlsSecurityProfile.groups`), `STOR-1459` (CSO fine-grained RBAC), `STOR-2975` (OLM NetworkPolicies) | Distinguishes the operator categories: (1) CVO-injected operators, (2) CSO-managed 9 payload CSI driver operators, (3) `local-storage-operator` (`controller-runtime`), and (4) OLM-installed day-2 CSI operators. Tracks external blockers (`library-go`, `kube-rbac-proxy`, `DPTP-*` scanner). |
| **D. Test, CI, or Docs-Only Validation Epic** | Feature already works in the CSI driver/operator; epic is purely to validate, add CI job/manifest, and document support. | `STOR-3137` (GCP N4 Hyperdisk Throughput), `STOR-3149` (vSphere storage after VMO migration) | Sets `Developer: N/A (test and docs only)` and `QE: <person>`. Very concise (~100–170 lines). Explicitly states in Summary and Non-Goals that no operator/driver code changes are planned unless testing uncovers a bug. |
| **E. OpenShift Console Storage UI** | Adding OpenShift Console (`openshift/console`) pages/forms for storage APIs. | `STOR-2991` (VolumeGroupSnapshot UI, MR `!49`) | Very compact (~105 lines). Lists Routes/Pages table, Create/Detail/Restore flows, RBAC `SelfSubjectAccessReview` flags (e.g., hiding cluster-scoped `*Content` resources when user lacks permissions), and Playwright + Jest tests. |
| **F. Upstream-Only Cycle Tracking** | Tracking upstream Kubernetes / kOps / CSI spec work before it lands in OCP (when team chooses to write a doc). | `STOR-2719` (SELinuxMount upstream GA), `STOR-3088` (SELinuxMount kOps GA), `STOR-3106` (Volume Health 1.38) | Sets `Target status in OCP: N/A (upstream-only)`. Links upstream KEP/issue for design details and lists only the concrete upstream deliverables Red Hat engineers are driving in this cycle. |
| **G. 12-Line OCP Enhancement Pointer Stub** | When a feature introduces a new OpenShift API or requires a full enhancement PR in `openshift/enhancements`. | `STOR-2771` (SELinuxMount upgrade block), `STOR-3096` (csi-volume-device-exporter) | Only 12 lines: Title, Status table with `OCP enhancement: https://github.com/openshift/enhancements/pull/XXXX`, and Summary: `"This is just link to <URL> with a real enhancement."` |

---

## 2. Mistakes Caught in Past MR Reviews (And How to Avoid Them)

Every bullet below comes directly from review comments in MRs `!18`–`!53`:

### A. AI Verbosity, Repetition, and Scope Bloat
- **"Please tone down your AI. Less text is more!" (`!27`, `@jsafrane`)**:
  - Do not write 600-line documents explaining *how* to write Go code or how to add a sidecar container in `csi-operator`. Engineers and AI agents already know how to find that in code. State *what* needs to change in 1–3 sentences per task.
- **Repeating content across sections (`!27`, `!47`, `!48`, `@jsafrane`)**:
  - Do not put `Proposal` tasks inside `Summary` or `Motivation`.
  - Do not write step-by-step test procedures in `Proposal` (or an extra `E2E testing` section) and then repeat the same steps in `Test scenarios`. Put a 1-sentence summary in `Proposal` and the concrete steps/scenarios once in `Test scenarios`.
- **Adding a Jira story breakdown / implementation schedule table (`!27`, `@jsafrane`)**:
  - *"Not sure why is it here. It will age very quickly. See the epic for list of stories."* Never include a table of Jira stories or sprint schedules in the design doc.
- **Copying upstream KEP sections verbatim (`!26`, `!35`, `@jsafrane`)**:
  - *"IMO, a link to the upstream KEP would be enough. Plus `Proposal` chapter with details what exactly will we (as Red Hat employees) do in 5.0"* and *"Maybe for future designs, a link to upstream enhancement could be enough [for Risks and Mitigations]."*
- **Leaving local scratch file references (`!42`, `@jsafrane`)**:
  - Never reference local temporary files like `stories.md` or unlinked phrases like `"per docs"` without an actual URL.

### B. Hallucinated Technical Artifacts (Always Verify in Code!)
- **Hallucinated test file paths (`!35`, `@jsafrane` / `@rbednar`)**:
  - An earlier TP design doc listed `test/e2e/storage/pvc_unused_condition.go`, which had been moved during the upstream PR review to `test/e2e/storage/csimock/csi_pvc_unused_condition.go`. Always verify file paths in the actual repository rather than trusting an older design doc or memory.
- **Hallucinated Prometheus metrics from unmerged PRs (`!35`, `@jsafrane` / `@rbednar`)**:
  - An agent claimed Kubernetes emitted a PVC unused metric that was discussed in a closed/unmerged PR and never existed in `k8s.io/kubernetes`. Always check merged code before claiming a metric exists.
- **Hallucinated `openshift/api` feature gates (`!35`, `@jsafrane`)**:
  - Distinguish between an **upstream Kubernetes feature gate** (defined in `k8s.io/kubernetes`) and an **OpenShift feature gate** (registered in `openshift/api/features/features.go`). Some upstream Alpha features are never registered in `openshift/api` (so they are NOT in `TechPreviewNoUpgrade` in OCP) and then become enabled by default automatically when OCP rebases to the K8s version where the gate graduated to Beta default-on!
- **Hallucinated `service-ca-operator` capabilities (`!27`, `@jsafrane`)**:
  - `service-ca-operator` only injects CA bundles into specific built-in resource types (Secrets, ConfigMaps, APIServices, Validating/MutatingWebhookConfigurations, CRDs) annotated with `service.beta.openshift.io/inject-cabundle=true`. It does **not** automatically inject CA bundles into custom CRs like `SnapshotMetadataService` without a custom controller.
- **Hallucinated RBAC / Kustomize structure (`!27`, `!47`, `@jsafrane`, `@mpatlaso`)**:
  - `csi-operator` does **not** use kustomize to define shared sidecar ClusterRoles. Shared sidecar ClusterRoles (`openshift-csi-main-attacher-role`, `openshift-csi-main-provisioner-role`, etc.) live in `cluster-storage-operator` (which uses kustomize for 6 drivers and flat YAML for 3 drivers), and `csi-operator` creates `ClusterRoleBinding`/`RoleBinding` objects (using the RBAC `bind` verb on `resourceNames`) to bind the driver's ServiceAccount to those global roles.
  - Verify exact ClusterRole names (e.g., `cluster-storage-operator-role`, not `cluster-storage-operator-storage-role`).
- **Hallucinated VolumeGroupSnapshot UI restore (`!49`, `@jsafrane`)**:
  - In Kubernetes `groupsnapshot.storage.k8s.io/v1`, there is **no "group restore" API**. Taking a `VolumeGroupSnapshot` creates individual member `VolumeSnapshot` objects (linked via `ownerReferences`), and restoring is done per individual `VolumeSnapshot` into a new PVC (`dataSource` is always `VolumeSnapshot`). Furthermore, regular namespace users do not have RBAC permissions to read cluster-scoped `VolumeGroupSnapshotContent`.

### C. Testing, CI, and Observability Pitfalls
- **Over-enumerating standard CSI test cases (`!21`, `@jsafrane`)**:
  - *"All these can be replaced by 'run the CSI certification suite' - it has many tests, incl. dynamic provisioning, snapshots, cloning, volume attachments..."* When validating a CSI driver on a new platform/topology, reference the CSI certification suite (`openshift-tests run openshift/csi`) instead of writing 8 separate rows for basic volume operations.
- **Splitting one multi-step test into multiple rows (`!48`, `@jsafrane`)**:
  - *"This is a single scenario with 3 steps, not 3 scenarios."* Keep a single end-to-end workflow (e.g., disable CSI → migrate vCenter → re-enable CSI & verify PVC) as one scenario row.
- **Proposing an automated test just to check feature gate enablement (`!35`, `@jsafrane`)**:
  - *"This would be the first automated test that checks a feature gate is enabled. Would a manual test be good enough?"* Verifying that a feature gate is enabled by default in a cluster is a **Manual** verification item.
- **Confusing upstream Kubernetes conformance with OCP GA criteria (`!35`, `@jsafrane`)**:
  - *"OCP has no requirement to have 'conformance' tests at GA time. This paragraph is very confusing in the OCP context. 'We don't plan any OCP specific tests because existing upstream unit and e2e coverage is sufficient for OCP GA.'?"*
- **Confusing regular OCP e2e suite with storage CSI suite (`!22`, `@jsafrane`)**:
  - The regular OpenShift e2e suite has almost no storage tests (basically creates a StatefulSet on the default StorageClass and deletes it). Real storage testing happens in the CSI suite (`openshift/csi`).
- **Forgetting CI debugging buffer for new clouds/platforms (`!22`, `!47`, `@jsafrane`, `@mpatlaso`)**:
  - New cloud environments (like GCP Dedicated or Azure Stack Hub) or less-frequently run driver CI jobs (`e2e-openstack-cinder-csi`, `e2e-openstack-manila-csi`, `e2e-ibmcloud-csi`, PowerVS multiarch nightlies) often have infra flakiness or broken jobs. Mention fixing/debugging CI as an explicit risk and include a time buffer (~1 week) when estimating effort.
- **Not building isolated storage CI for cluster-wide features (`!39`, `@jsafrane`)**:
  - For cluster-wide topology modes (like zero-worker HCP clusters), building a storage-only CI job when the rest of OpenShift doesn't have zero-worker CI yet is wasteful because unrelated components may fail. Prefer manual testing or hooking into a shared platform CI job.
- **Filler tasks in `Metrics / alerts` and `Must-gather` (`!22`, `@jsafrane`)**:
  - *"I am not sure we need to validate that existing must-gather works... This chapter serves as a reminder to gather any new objects introduced by the feature, because we did forget in the past."*
  - *"This chapter serves as a reminder to create a new metric for the feature... This feature does not need new metrics, I think."*
  - If no **new** metrics or **new** API objects/CRDs are introduced, write `N/A` or `None`.
- **Filler tasks in `Docs` (`!21`, `@jsafrane`)**:
  - *"I think we don't document existing storage classes on standalone clusters. We should not need to document anything. Storage should work exactly the same as in standalone clusters. We need to document only any deviations."*

---

## 3. OpenShift Storage Architecture & Domain Facts

Use these verified facts when writing sections on Topologies, Operators, Upgrades, Feature Gates, and Testing:

1. **OCP ↔ Kubernetes Version Mapping**:
   - OCP 4.22 was followed directly by **OCP 5.0**.
   - **OCP 5.0** = Kubernetes **1.36**
   - **OCP 5.1** = Kubernetes **1.37**
   - **OCP 5.2** = Kubernetes **1.38**
   - **OCP 5.3** = Kubernetes **1.39**
   - **OCP 5.4** = Kubernetes **1.40**
   - Always check `origin/master:docs/design/template.md` and recent MRs to confirm which OCP release `main`/`master` branches on GitHub currently target.

2. **Storage Operators Inventory & Categories**:
   - **CVO-managed core storage operators** (in release payload):
     - `cluster-storage-operator` (CSO)
     - `cluster-csi-snapshot-controller-operator`
   - **9 CSO-managed CSI driver operators** (in release payload, deployed by CSO into `openshift-cluster-csi-drivers`):
     - Built from `openshift/csi-operator` monorepo (kustomize-based assets in CSO): `aws-ebs`, `azure-disk`, `azure-file`, `gcp-pd`, `openstack-cinder`, `openstack-manila`, plus `ibm-powervs-block` / `vmware-vsphere`.
     - Note: in CSO's RBAC assets, 6 drivers use kustomize (`aws-ebs`, `azure-disk`, `azure-file`, `gcp-pd`, `openstack-cinder`, `openstack-manila`) and 3 use flat YAML (`ibm-vpc-block`, `powervs-block`, `vmware-vsphere`), plus `vsphere-problem-detector`.
   - **OLM-managed Day-2 CSI driver operators** (NOT deployed by CSO; installed on demand by cluster admin via OLM):
     - `aws-efs-csi-driver-operator` (built from `openshift/csi-operator`)
     - `samba-csi-driver-operator` / SMB (built from `openshift/csi-operator`)
     - `gcp-filestore-csi-driver-operator`
     - `secrets-store-csi-driver-operator`
   - **Local Storage Operator (`openshift/local-storage-operator`, LSO)**:
     - OLM-managed day-2 operator.
     - Uses **`controller-runtime`** (and `openshift/controller-runtime-common` for TLS), **not** `library-go` `GenericOperatorConfig`! Whenever a cross-operator epic touches TLS, metrics, or flags, LSO requires a separate `controller-runtime` code path and diskmaker sidecar handling.
   - **OLM NetworkPolicy rule (`HPSTRAT-278`, `STOR-2975`)**:
     - OLM operators can be installed in shared namespaces (like `openshift-operators`). Their `NetworkPolicy` manifests must **never** use a namespace-wide deny-all (`podSelector: {}`); they must always use **label-scoped `podSelector`s** targeting only the operator's/operand's own pods and unique policy names.

3. **Feature Gate Promotion & Rebase Timing**:
   - **Do not create an `openshift/enhancements` KEP for standard upstream K8s features (`!27`)**: `openshift/api` feature gates can point their enhancement URL directly to the upstream `https://github.com/kubernetes/enhancements/...` KEP. An OCP enhancement is only needed when introducing new OpenShift APIs (e.g. `config.openshift.io`) or complex OCP-specific architecture.
   - **Promote GA feature gates in `openshift/api` BEFORE waiting for the K8s rebase (`STOR-3089`)**: K8s rebases often land close to feature freeze, which is too late to accumulate test runs for `/test verify-feature-promotion`. Flip the gate in `openshift/api` early if the feature is already in OCP behind TP.
   - **Promotion test requirements (`!27`, `!41`)**: Promoting a feature gate in `openshift/api` requires **5 automated e2e tests** tagged with `[OCPFeatureGate:<GateName>]` or `[FeatureGate:<GateName>]` in the test name (running across standalone clouds + HyperShift on AWS), or an architect-approved exception. Upstream Ginkgo `[Feature:<name>]` tags do **not** satisfy `[OCPFeatureGate:<GateName>]`.
   - **Test skipping on Default clusters (`!27`)**: `filterByFeatureGates` in `openshift/kubernetes` (`openshift-hack/cmd/k8s-tests-ext/environment_selectors.go`) automatically skips tests labeled `[FeatureGate:X]` or `[OCPFeatureGate:X]` on clusters where gate `X` is disabled. Note that upstream `csi-driver-hostpath` tests may also require an environment variable (like `CSI_PROW_ENABLE_SNAPSHOT_METADATA=true`) in `-techpreview` CI jobs.

4. **Upgrades, `TechPreviewNoUpgrade`, and Conversion Webhooks**:
   - Clusters running `DevPreviewNoUpgrade` or `TechPreviewNoUpgrade` **are not upgradeable by design (`!27`, `STOR-2901`)**.
   - When a feature graduates from DP (`v1alpha1`) to TP (`v1beta1`) or from TP (`v1beta1`/`v1beta2`) to GA (`v1`), **there is no cluster upgrade path** from the TP cluster to the GA cluster — users destroy the TP cluster and create a new one. Therefore, OCP does **not** ship CRD conversion webhooks for APIs that only existed in `TechPreviewNoUpgrade`, and removes beta CRD versions (via `<carry>` patch if upstream still keeps them) so GA clusters only expose `v1`.
   - For standard upgradeable clusters, every cloud has an upgrade CI job where the initial cluster runs **Prometheus with a PVC/PV**; Prometheus surviving the upgrade is the baseline canary proving storage survived the upgrade (`!22`, `STOR-3089`).

5. **Topology Rules (HyperShift / Standalone / SNO / MicroShift)**:
   - **HyperShift / Hosted Control Planes (HCP)**:
     - Control-plane operators (`cluster-storage-operator`, CSI driver operators, `cluster-csi-snapshot-controller-operator`) and CSI controller pods (`provisioner`, `attacher`, `resizer`, `snapshotter`) run in the **management cluster** inside the hosted control-plane namespace (`clusters-<name>`).
     - CSI node plugin pods (DaemonSet) and storage CRDs/StorageClasses run in the **hosted (guest) cluster**.
     - `cluster-kube-controller-manager-operator` **does not exist in HyperShift** (`!41`, `!53`) — HyperShift uses `control-plane-operator` and configures KCM via `hostedCluster.spec.configuration.controllerManager`, which **only accepts `v1` (compatibility level 1) APIs** (not `v1alpha1`).
     - TLS profiles in HCP are read from `HostedControlPlane.spec.configuration.apiServer.tlsSecurityProfile` (rendered into `GenericControllerConfig` ConfigMap by `control-plane-operator`), not from the guest `APIServer` CR (`STOR-3144`).
     - Always consider linking prior art: `https://github.com/openshift/enhancements/blob/master/enhancements/storage/storage-hypershift.md` (`!21`).
   - **MicroShift**:
     - **OCP storage operators and `cluster-kube-controller-manager-operator` do NOT run on MicroShift** (`!27`, `!41`, `STOR-3144`). MicroShift runs KCM as an internal goroutine in a unified binary, and users must deploy CSI CRDs/drivers manually if needed.

6. **OpenShift Tests Extension (OTE) & CSI Certification Suite**:
   - **CSI Certification Suite**: Executed via `openshift-tests run openshift/csi`, driven by declarative CSI TestDriver `manifest.yaml` files (`TEST_CSI_DRIVER_FILES` / `TEST_OCP_CSI_DRIVER_FILES`) in `openshift/csi-operator` (`assets/overlays/<driver>/testing/manifest.yaml`).
   - **OTE (`openshift-eng/openshift-tests-extension`, `STOR-2974`)**: Used when embedding upstream driver-specific Ginkgo tests into a driver payload image (`/usr/bin/<driver>-test.gz`) and registering in `openshift/origin`'s `pkg/test/extensions/binary.go`. Requires a separate Go module (`cmd/openshift-tests-extension/go.mod`) using `openshift/onsi-ginkgo`, renaming upstream `_test.go` files to `.go` (carry patch), and gating Helm install/uninstall behind `SKIP_DRIVER_INSTALL=true` because OTE clears `BeforeSuite`/`AfterSuite`.

---

## 4. Section-by-Section Writing Checklist

When filling in `template.md`, ensure each section satisfies these criteria:

1. **Title & Metadata Tables**:
   - Title links the Jira epic: `# [STOR-XXXX](https://redhat.atlassian.net/browse/STOR-XXXX): <Title> — OCP <version>`
   - Includes `Status for the upcoming OCP release` table and `History and current plan` table (unless it's a 12-line pointer stub).
   - If test/docs-only, sets `Developer | N/A (test and docs only)` and names the QE owner.
2. **Summary `[mandatory]`**:
   - Exactly 1 concise paragraph (3–6 sentences) suitable as a starting point for release notes.
3. **Motivation `[mandatory]`**:
   - Explains *why* this matters to users/customers or cluster security/reliability.
   - `User Stories [optional]`: `"As a <role>, I want to <action> so that <goal>."`
   - `Goals [mandatory]`: Outcome-oriented goals for this release.
   - `Non-Goals [mandatory]`: Explicitly excludes deferred phases, sibling epics (e.g. UI vs backend, upstream GA vs downstream GA), and untouched operator classes (e.g. OLM operators vs CSO operators).
4. **Proposal `[mandatory]`**:
   - High-level list of proposed changes per component/repository for **this release**.
   - If multi-release, clearly separates what is done in this release vs. future releases.
   - `Workflow Description [optional]`: Step-by-step actor flow (or `"No special workflow"` if transparent).
   - `API Extensions [optional]`: Any new/modified CRDs, config types, or conditions (or `"None"`). Include a short YAML example if a new CR/StorageClass is central to the feature.
   - `Topology Considerations [optional]`: Covers *HyperShift / Hosted Control Planes*, *Standalone Clusters*, and *Single-node Deployments or MicroShift* accurately.
   - `Implementation Details/Notes/Constraints [optional]`: Concrete repo/file touchpoints, external dependencies (`CORS-*`, `DPTP-*`, `library-go`, `kube-rbac-proxy`), or tricky migration sequence (like `v1beta2` → `v1` without breaking CI).
   - `Risks and Mitigations [optional]` & `Drawbacks [optional]`: Real technical/CI/cross-team risks (or link to upstream KEP risks). For user-opt-in safety flags, remember **discoverability** (educating CSI driver vendors in vendor-facing docs).
5. **Test Plan `[mandatory]`**:
   - `Test scenarios [mandatory]`: Markdown table (`| Test scenario | Type | Where | Test link | Notes |`).
   - `Test configurations [mandatory]`: Target clouds, topologies (standalone, HCP), special modes (FIPS, multi-arch, N4, etc.), and regression jobs.
   - `Not necessary to be tested [optional]`: Explicitly state what matrices or third-party drivers do not need testing and why.
6. **Upgrade / Downgrade Strategy `[optional]`**:
   - Non-upgradeable for `TechPreviewNoUpgrade` / `DevPreviewNoUpgrade`.
   - For GA/default features, explain upgrade behavior (default values, operator rollout, Prometheus PVC canary in upgrade CI) and downgrade behavior (older control plane ignores new fields/conditions).
7. **Observability and support `[mandatory]`**:
   - `Metrics / alerts`, `Telemetry`, `Must-gather`: Only **new** items; otherwise `N/A` or `None`.
8. **Open items `[optional]`**:
   - Unresolved questions, pending PM/architect decisions, or unmerged external blockers.
9. **Docs `[mandatory]`**:
   - Release notes, feature docs, known limitations, or vendor-facing docs (or `"No new documentation required"` if behavior is identical to existing standalone storage).
10. **Implementation history**:
    - Bullet list or table of prior releases/epics (`STOR-*`) and what was delivered in each.
11. **Additional Info `[optional]`**:
    - Links to KEPs, PRs, RFEs, parent `OCPSTRAT-*` epics, KCS articles, and Slack channels.
