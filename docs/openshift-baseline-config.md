# OpenShift Baseline Configuration

Platform baseline settings and operators that every cluster (or every **hub** cluster) should get after / during Agent-Based Install (ABI). This document defines **what**, **when** (day-0 vs day-2), **order**, and how it maps to this repository’s automation.

## Goals

- Disconnected-friendly cluster bring-up (mirrors + catalogs from the start)
- Consistent trust, security, and operator sources
- Clear **hub vs spoke** behavior (ACM / GitOps only where appropriate)
- A single place to extend `openshift-kvm-bm-cluster-deploy.yaml` → `openshift-cluster-configure.yaml`

## Day-0 vs day-2

| Phase | When | Mechanism in this repo |
|-------|------|-------------------------|
| **Day-0** | Before / during ABI | Manifests under `ocp-install/openshift/` embedded in the Agent ISO; also `install-config.yaml` fields |
| **Day-2** | After `install-complete` | `openshift-cluster-configure.yaml` (imported at end of deploy) and dedicated roles |

**Rule of thumb:** anything the installer and first OLM pulls must trust or resolve belongs in **day-0**. Operators that need a live API, storage, or long waits belong in **day-2**.

---

## Baseline checklist

### 1. ImageDigestMirrorSet (IDMS) + CatalogSource — day-0

**Why:** Nodes and OLM must pull release and operator images from the company mirror/catalog immediately.

**How (this repo today):**

1. Mirroring team runs `oc-mirror` from `vars/<cluster>/imageset-config.yaml` (handoff; not run in-repo).
2. Place returned **IDMS** and **CatalogSource** YAMLs in:

   `src/ocp-cluster-vars/vars/<cluster>/mirror-resources/`

3. On deploy, `deploy/openshift-create-manifest` copies `*.yaml` / `*.yml` into `{{ ocp_install_dir }}/openshift/`.
4. `deploy/openshift-agent-iso-create-and-stage` runs `openshift-install agent create image`, which embeds that directory in the Agent ISO.
5. Bootstrap applies those manifests so the cluster starts with mirrors/catalogs already present.

**Var:** `mirror_cluster_resources_dir` (default `{{ config_dir }}/mirror-resources` in `common.yaml`).

**Do not** use this drop folder for large operator stacks that need readiness waits (see ACM / GitOps below).

---

### 2. OperatorHub — disable default sources — day-0 or early day-2

**Why:** On disconnected / mirrored clusters, Red Hat default OperatorHub sources fail or point at the wrong registries. Disable them and rely on mirrored **CatalogSource** objects.

**Target config (conceptual):**

```yaml
apiVersion: config.openshift.io/v1
kind: OperatorHub
metadata:
  name: cluster
spec:
  disableDefaultSources: true
```

**Automation status:** Not yet a dedicated role; add early in configure (or as a day-0 `openshift/` manifest next to CatalogSources). Prefer applying **after** CatalogSources exist if done day-2.

---

### 3. Company CA certificates — day-0 and/or day-2

**Why:** Registry, API proxies, and corporate TLS endpoints must be trusted by the cluster and by nodes.

| Path | Use |
|------|-----|
| Day-0 `install-config` `additionalTrustBundle` | Trust during install / agent pull |
| Day-2 `ConfigMap` `user-ca-bundle` in `openshift-config` + Proxy `trustedCA` | Cluster-wide trust after install |
| Day-2 `image.config` `additionalTrustedCA` | Registry/mirror-specific trust |

**Automation status:** Day-0 bundle supported via `additional_trust_bundle` / install-config template. Day-2 Proxy / image CA automation should be part of baseline configure if CAs change after install.

---

### 4. etcd encryption — day-2 (early)

**Why:** Encrypts secrets in etcd at rest (API server encryption config).

**Notes:**

- Applied via `APIServer` cluster config (`encryption.type: aescbc` or `aesgcm` per platform policy).
- Triggers kube-apiserver rollout; allow time to settle before heavy operator installs.
- Run after basic API stability; before workloads that assume encryption is already on.

**Automation status:** Not yet implemented; add a small configure role with wait for encryption migration complete.

---

### 5. Hub flag → ACM + OpenShift GitOps — day-2 (hub only)

**Why:** Only the management cluster should run the ACM hub and (typically) cluster GitOps. Spoke clusters are imported into the hub.

**Suggested var:**

```yaml
# vars/<cluster>/vars.yaml
is_hub_cluster: true   # or cluster_role: hub | spoke
```

| `is_hub_cluster` | Behavior |
|------------------|----------|
| `true` | Install RHACM (MultiClusterHub) + OpenShift GitOps operator (and base Argo CD instance if required) |
| `false` / unset | Skip hub operators; optional **ACM managed-cluster import** into the central hub (`acm_import_enabled`) |

**Automation status:**

- RHACM: `configure/openshift-rhacm-install` exists; play in `openshift-cluster-configure.yaml` is currently **commented out** — re-enable behind `is_hub_cluster`.
- ACM spoke import: `deploy/openshift-acm-import-cluster` (gated by `acm_import_enabled`).
- GitOps: **not present** — new role required.

**Do not** drop ACM/GitOps Subscriptions into `mirror-resources` for day-0: they need OLM readiness, storage, and ordered waits.

---

### 6. Cluster Logging + Loki — day-2 (after storage)

**Why:** Baseline observability for platform and app logs.

**Dependencies:** Default StorageClass / sufficient capacity (LVM or ODF in this repo).

**Automation status:** `deploy/openshift-logging-install` exists but is not wired into the main configure playbook — add behind a flag (e.g. `logging_install: true`) after storage plays.

---

## Recommended execution order

### During `openshift-kvm-bm-cluster-deploy.yaml` (new cluster)

```text
[Day-0 — create-manifest / agent ISO]
  1. IDMS + CatalogSource          (mirror-resources → openshift/)
  2. additionalTrustBundle         (install-config, if required)
  3. (optional) OperatorHub CR     (openshift/ manifest)

[Install]
  4. Agent ISO boot, bootstrap, install-complete

[Day-2 — openshift-cluster-configure.yaml]
  5. OperatorHub disableDefaultSources   (if not day-0)
  6. Company CA (Proxy / image)          (if not only day-0)
  7. etcd encryption
  8. Auth / ingress TLS / storage        (existing configure plays)
  9. if is_hub_cluster: ACM + GitOps
 10. Logging + Loki
 11. Remaining platform features         (NMState, MetalLB, Virt, …)
```

Spoke clusters skip step 9 hub installs; use ACM import when joining a hub.

---

## Mapping to this repository

| Baseline item | Repo location | Wired on deploy? |
|---------------|---------------|------------------|
| IDMS + CatalogSource | `mirror-resources/` + `openshift-create-manifest` | Yes |
| OperatorHub `disableDefaultSources` | — | No (todo) |
| Company CA (install-config) | `additional_trust_bundle` / install-config template | Yes (if set) |
| Company CA (Proxy / image) | Partial patterns elsewhere | Todo for baseline |
| etcd encryption | — | No (todo) |
| ACM hub install | `configure/openshift-rhacm-install` | Commented out |
| ACM spoke import | `deploy/openshift-acm-import-cluster` | Optional flag |
| OpenShift GitOps | — | No (todo) |
| Logging | `deploy/openshift-logging-install` | Not in main configure |
| Storage / auth / certs / NMState / MetalLB | Existing `configure/*` roles | Yes (see configure playbook) |

---

## Suggested flags (`vars/<cluster>/vars.yaml`)

```yaml
is_hub_cluster: false
acm_import_enabled: false

# Future baseline toggles
operatorhub_disable_default_sources: true
etcd_encryption_enabled: true
logging_install: true
gitops_install: true          # only honored when is_hub_cluster
```

---

## Out of scope for “baseline” (keep as optional platform features)

- OpenShift Virtualization  
- MetalLB / EVPN / advanced networking  
- ODF vs LVM choice (required dependency for logging, but provider is cluster-specific)  
- HCP / O^3 tenant flows  

Document those in `docs/kvm-bm.md`, `docs/O^3.md`, `docs/hcp.md` as today.

---

## Implementation follow-ups

1. Document OperatorHub + etcd encryption roles; add tags on `openshift-cluster-configure.yaml`.
2. Gate `openshift-rhacm-install` with `is_hub_cluster`; add `configure/openshift-gitops-install`.
3. Wire `openshift-logging-install` after storage with `logging_install`.
4. Optional day-2 CA role (`user-ca-bundle` + Proxy + image `additionalTrustedCA`).
5. Keep day-0 `mirror-resources` limited to **IDMS + CatalogSource** (and similar install-time CRs only).

---

## Related docs

- [KVM / BM ABI deploy](kvm-bm.md) — full deploy and configure flow  
- [O^3](O%5E3.md) — tenant / infra patterns  
- Cluster drop dir: `src/ocp-cluster-vars/vars/<cluster>/mirror-resources/README.md`
