# GKE ML Artifact Storage Optimization Plan

**Target Stack:** FastAPI, Celery, PostgreSQL, Redis, Vite/React on Google Kubernetes Engine (GKE)  
**Artifact Path Pattern:** `<projectid>/<subprojectid>/<module>/<moduleid>/artifact`  
**Objective:** Reduce storage cost by **89%–99%** and physical byte footprint by **85%–90%** without rewriting core modeling logic (preprocessing, binning, GAM, ML builds) or risking data loss.

---

## 1. Baseline, Verified Pricing Basis & Pre-Implementation Audit

### 1.1 Reference Workload Baseline (Used for All Worked Examples)
To show concrete, apples-to-apples uplift across every work item, this plan uses a consistent reference workload:
* **Raw Artifact Footprint:** `5 TiB` (`5,120 GiB`) of uncompressed CSV across `250,000` files (average `~21 MiB/file`; `200,000` files $\ge 128\text{ KiB}$ and `50,000` small summary files $< 128\text{ KiB}$).
* **Current Provisioned Volume:** `6 TiB` (`6,144 GiB`) **Filestore Basic HDD** (`ReadWriteMany` NFS) to retain `~17%` operational headroom (Filestore Basic HDD scales up only, never down).
* **Access Decay Profile:** `20%` accessed within 30 days (Active), `20%` aged 30–90 days, `40%` aged 90–365 days, `20%` aged $> 365$ days.
* **Monthly Churn & Duplication:** `5%` monthly artifact deletions/overwrites (`256 GiB/mo`); `35%` duplicate intermediate artifacts across iterative GAM/ML hyperparameter runs.

### 1.2 Verified GCP Unit Pricing Basis (`us-central1` / `us-west1`, 730 hrs/mo, $1\text{ TiB} = 1,024\text{ GiB}$)

| Storage Service / Tier | Verified Unit Rate | Minimum / Billing Model | Monthly Cost for Baseline (`6 TiB` Prov. / `5 TiB` Used) |
| :--- | :--- | :--- | :--- |
| **Filestore Basic HDD** *(Primary Baseline)* | `USD 0.160 / GiB-mo` | Provisioned; `1 TiB` std min (`100 GiB` on GKE CSI adds `~USD 33/mo` fee below `1 TiB`) | **`USD 983.04 / mo`** |
| **Filestore Basic SSD** *(Alt Baseline)* | `USD 0.300 / GiB-mo` | Provisioned; `2.5 TiB` min | `USD 1,843.20 / mo` |
| **Filestore Regional / Enterprise** *(Alt Baseline)* | `USD 0.450 / GiB-mo` | Provisioned; custom perf off | `USD 2,764.80 / mo` |
| **Balanced PD (`pd-balanced`)** *(RWO only)* | `USD 0.100 / GiB-mo` | Provisioned; single-zone (`2x` for Regional PD) | `USD 614.40 / mo` |
| **GCS Standard (Regional)** | `USD 0.020 / GiB-mo` | Pay-per-byte used | `USD 102.40 / mo` (storage only) |
| **GCS Nearline (Regional)** | `USD 0.010 / GiB-mo` | Pay-per-byte; 30-day min (waived by Autoclass) | — |
| **GCS Coldline (Regional)** | `USD 0.004 / GiB-mo` | Pay-per-byte; 90-day min (waived by Autoclass) | — |
| **GCS Archive (Regional)** | `USD 0.0012 / GiB-mo` | Pay-per-byte; 365-day min (waived by Autoclass) | — |
| **GCS Ops (Standard, Flat vs. HNS)** | Class A: `USD 0.005` vs `0.0065` / 1k<br>Class B: `USD 0.0004` vs `0.0005` / 1k | Per 1,000 API calls | `~USD 0.90–1.15 / mo` (at 100k A, 1M B ops) |
| **GCS Autoclass Management Fee** | `USD 0.0025 / 1,000 objects / 30d` | Objects $< 128\text{ KiB}$ & soft-deleted objects exempt | `USD 0.50 / mo` (200k eligible objects) |

> **Verification Mandate (Do Not Assume):** Unit rates above reflect published Google Cloud `us-central1`/`us-west1` SKUs. Before executing, verify your exact GKE cluster region (e.g., `asia-south1`, `europe-west1`) against the GCP Cloud Billing SKU catalog, and audit: (1) current PV StorageClass (`kubectl get pv,pvc`), (2) GKE control plane & node versions (`kubectl version`), (3) actual file size histogram (`find <mount> -type f -printf "%s\n"`), and (4) whether any Python module uses `flock`, in-place CSV appends (`open(..., "a")`), or SQLite files on the PV.

### 1.3 End-to-End Uplift Summary (Baseline: `6 TiB` Filestore Basic HDD)

| Stage | Physical Footprint | Est. Monthly Cost (Incl. Ops & Fees) | Monthly Savings vs. Baseline | Cumulative Cost Drop |
| :--- | :--- | :--- | :--- | :--- |
| **Current State:** Filestore Basic HDD + Raw CSV | `5.00 TiB` (`6 TiB` prov.) | `USD 983.04` | — | — |
| **After Phase 1:** GCS FUSE + HNS (Standard, Raw CSV) | `5.00 TiB` | `USD 103.55` | `USD 879.49` | **89.5%** |
| **After Phase 2:** + GCS Autoclass (Archive) + Soft Delete | `5.00 TiB` | `USD 42.98` | `USD 940.06` | **95.6%** |
| **After Phase 3:** + Parquet/Zstd Wrapper (`6.8x` ratio) | `0.74 TiB` (`753 GiB`) | `USD 7.73` | `USD 975.31` | **99.2%** |
| **After Phase 4:** + Postgres SHA-256 Deduplication (`35%`) | `0.48 TiB` (`490 GiB`) | `USD 5.19` | `USD 977.85` | **99.5%** |

---

## 2. Glossary & Technical Terminologies

| Term | Exact Definition |
| :--- | :--- |
| **PV / PVC** | **PersistentVolume / PersistentVolumeClaim.** Kubernetes abstractions representing provisioned block or network file storage attached to pods. |
| **RWO vs. RWX** | **ReadWriteOnce** (mountable as read-write by a single node, e.g., Persistent Disk) vs. **ReadWriteMany** (simultaneous read-write across multiple pods/nodes, e.g., Filestore or GCS FUSE). |
| **CSI Driver** | **Container Storage Interface Driver.** Standard Kubernetes plugin allowing GKE to mount external storage systems (such as GCS via `gcsfuse.csi.storage.gke.io`). |
| **Cloud Storage FUSE** | User-space file system adapter (`gcsfuse`) that exposes a GCS bucket as a local directory mount inside Linux containers via a GKE-managed sidecar (`gke-gcsfuse-sidecar`). |
| **POSIX Semantics** | Standard Unix filesystem guarantees including byte-range locking (`flock`), in-place partial file writes, atomic renames, and strict read-after-write consistency across hosts. GCS FUSE is **not** strictly POSIX. |
| **HNS** | **Hierarchical Namespace.** A bucket-creation-time GCS layout providing real folder resources, atomic folder renames, and up to $8\times$ higher initial QPS (`40,000` read / `8,000` write vs. `5,000` / `1,000` on flat buckets). |
| **Uniform Bucket-Level Access** | GCS security mode disabling per-object ACLs in favor of centralized IAM policies. Mandatory for HNS buckets. |
| **Autoclass** | Managed GCS lifecycle feature that automatically transitions objects $\ge 128\text{ KiB}$ to colder classes (Nearline at 30d, Coldline at 90d, Archive at 365d) and promotes them back to Standard on read with zero retrieval or early-deletion fees. |
| **Soft Delete** | GCS bucket-level protection retaining deleted or overwritten objects offline for 7–90 days (default: 7 days) so they can be restored. |
| **Object Versioning** | GCS feature retaining overwritten/deleted objects as readable noncurrent generations. **Mutually exclusive with HNS.** |
| **Workload Identity Federation** | GKE authentication mechanism binding a Kubernetes Service Account (KSA) to a Google Service Account (GSA) without static JSON keys. |
| **Apache Parquet + Zstd** | Open columnar binary format paired with Zstandard (`zstd`) compression. Stores data by column with embedded schema/dtypes, dictionary encoding, and row-group min/max statistics. |
| **Columnar Pruning** | Reading only the specific byte ranges of requested columns from a Parquet file without scanning unused columns. |
| **Content-Addressed Storage (CAS)** | Addressing physical files by the cryptographic hash (`SHA-256`) of their contents rather than logical paths, eliminating duplicate storage across identical outputs. |
| **V4 Signed URL** | Time-limited cryptographic URL (max 7 days / `604,800` seconds) granting a browser direct HTTP GET/PUT access to a specific GCS object without routing traffic through FastAPI. |
| **`fsspec` / `gcsfs`** | Python filesystem abstraction (`fsspec`) and its native GCS backend (`gcsfs`), supported natively by Pandas, Polars, and PyArrow to read/write `gs://` URIs without FUSE. |

---

## 3. Workstream 1: Infrastructure Changes

### 3.1 Provision Co-Located Regional GCS Bucket (HNS + Autoclass + Soft Delete)
**Implementation Scope:**
* Create the bucket in the **exact GCP region** of your GKE cluster to guarantee `USD 0.00/GiB` internal network egress.
* Enable **Uniform Bucket-Level Access**, **Autoclass with terminal class `ARCHIVE`** (the default terminal class is `NEARLINE`—it must be overridden to capture Coldline/Archive savings), and **Soft Delete** (7–14 days).
* **Architecture Decision Gate (HNS vs. Flat):** Enable HNS if your pipeline performs folder renames or exceeds `5,000` read / `1,000` write QPS. Use a **Flat bucket** only if regulatory compliance explicitly requires **Object Versioning** or **Bucket Lock** (both are unsupported on HNS).

```bash
gcloud storage buckets create gs://<ARTIFACT_BUCKET> \
  --location=<GKE_REGION> \
  --uniform-bucket-level-access \
  --enable-hierarchical-namespace \
  --enable-autoclass \
  --autoclass-terminal-storage-class=ARCHIVE \
  --soft-delete-duration=7d
```

* **Quantified Uplift (Worked Example):**
  * **Storage Swap (Standard):** `6,144 GiB` Filestore Basic HDD (`USD 983.04/mo`) $\rightarrow$ `5,120 GiB` GCS Standard (`USD 102.40/mo` + `USD 1.15` ops) = **`USD 879.49/mo` saved (`89.5%`)**.
  * **Autoclass Tiering (on `5,120 GiB` raw CSV):**
    $$\text{Storage} = (1024 \times 0.020) + (1024 \times 0.010) + (2048 \times 0.004) + (1024 \times 0.0012) = \text{USD } 40.14/\text{mo}$$
    Add Autoclass fee (`USD 0.50` for 200k objects $\ge 128\text{ KiB}$), Soft Delete 7-day churn (`USD 1.19`), and ops (`USD 1.15`) = **`USD 42.98/mo` (`95.6%` cumulative drop from PV)**.
* **Challenges, Risks & Mitigations:**
  * *Irreversible HNS setting:* HNS can only be enabled at bucket creation. **Mitigation:** Validate compliance needs (Object Versioning / Bucket Lock) before provisioning.
  * *HNS Operation Premium:* HNS Class A/B ops cost `25%–30%` more than flat buckets (`USD 0.0065` vs `USD 0.005` per 1k Class A). **Mitigation:** Enable FUSE metadata caching (Item 1.3) to suppress repetitive `stat`/`list` calls.
  * *Autoclass OLM Conflict:* Buckets with Autoclass cannot use Object Lifecycle Management rules containing `SetStorageClass` or `matchesStorageClass`. **Mitigation:** Use OLM strictly for age-based deletion rules if needed.

### 3.2 Workload Identity Federation & Least-Privilege IAM
**Implementation Scope:**
* Bind FastAPI and Celery Kubernetes Service Accounts (KSA) to a dedicated Google Service Account (GSA) with `roles/storage.objectUser` (plus `roles/storage.folderAdmin` if HNS folder deletion/rename is used) scoped strictly to the artifact bucket—never project-wide `roles/storage.admin`.
* Verify GKE cluster has Workload Identity Federation and GKE Metadata Server enabled (mandatory prerequisite for GCS FUSE CSI).

* **Quantified Uplift:** Eliminates static service account key files (`0` long-lived credentials to rotate) and removes privileged container requirements (`privileged: false` on all application pods).
* **Challenges, Risks & Mitigations:**
  * *STS Quota Exhaustion at Scale:* On GKE clusters running high pod churn or large Celery autoscaling bursts, default CSI bucket access checks consume Security Token Service (STS) quota. **Mitigation:** On GKE $\ge 1.34.1\text{-gke.}3899001$, set `skipCSIBucketAccessCheck: "true"` in volume attributes if STS throttling appears, and ensure GKE patch level is $\ge 1.34.8\text{-gke.}1218000$ / $1.35.3\text{-gke.}2347000$ to avoid metadata-server startup race bugs.

### 3.3 GKE Cloud Storage FUSE CSI Mount Swap & Cache Tuning
**Implementation Scope:**
* Enable the `GcsFuseCsiDriver` add-on on the GKE cluster (requires Linux nodes, GKE $\ge 1.24$; not supported on GKE Sandbox).
* Replace the PV/PVC volume spec on FastAPI and Celery deployments with an ephemeral CSI volume mounted at the **exact same `mountPath`** so existing application paths continue working unchanged.
* Tune sidecar resources and caches using documented sizing formulas:
  * **Stat Cache:** `~1,500 bytes/file`. For `250,000` files: $250{,}000 \times 1{,}500\text{ B} \approx 358\text{ MiB} \rightarrow$ set `stat-cache-max-size-mb:512`.
  * **Type Cache:** `~200 bytes/file` per directory. Default `4 MiB` covers `20,000` files/dir; set `type-cache-max-size-mb:32` for safety.
  * **File Cache:** Mount node ephemeral storage (`emptyDir`) for hot artifact reuse across sequential Celery tasks.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: celery-worker
spec:
  template:
    metadata:
      annotations:
        gke-gcsfuse/volumes: "true"
        gke-gcsfuse/cpu-request: "250m"
        gke-gcsfuse/cpu-limit: "1000m"
        gke-gcsfuse/memory-request: "512Mi"
        gke-gcsfuse/memory-limit: "1Gi"
        gke-gcsfuse/ephemeral-storage-request: "20Gi"
        gke-gcsfuse/ephemeral-storage-limit: "20Gi"
    spec:
      serviceAccountName: ml-app-ksa
      containers:
        - name: celery
          volumeMounts:
            - name: artifacts
              mountPath: /data/artifacts # Exact legacy PV mountPath
      volumes:
        - name: artifacts
          csi:
            driver: gcsfuse.csi.storage.gke.io
            volumeAttributes:
              bucketName: "<ARTIFACT_BUCKET>"
              mountOptions: >-
                implicit-dirs,
                file-cache:max-size-mb:16384,
                file-cache:cache-file-for-range-read:true,
                metadata-cache:stat-cache-max-size-mb:512,
                metadata-cache:type-cache-max-size-mb:32,
                metadata-cache:ttl-secs:60
```

* **Quantified Uplift (Worked Example):**
  * **Hot Read Latency & API Reduction:** 5 hyperparameter-tuning Celery tasks running on the same worker node reading the same `500 MiB` preprocessed file perform **1 GCS fetch** (`~1.5–3.0 s`) + **4 local cache hits** (`~100–250 ms`), cutting repeated read latency by **~85%–90%** and reducing Class B GET calls by **80%**.
  * **Cluster Compute Overhead:** 10 pods $\times$ (`250m` req / `512 MiB` req) adds `2.5 vCPU` and `5 GiB RAM` baseline overhead (default sidecar is `250m` CPU / `256 MiB` RAM / `5 GiB` ephemeral).
* **Challenges, Risks & Mitigations:**
  * *Sidecar OOMKill:* Unbounded metadata cache (`-1`) or high concurrent writes can OOMKill `gke-gcsfuse-sidecar`, unmounting `/data/artifacts` inside the running Celery container. **Mitigation:** Explicitly cap `stat-cache-max-size-mb` below `60%` of `gke-gcsfuse/memory-limit`, and configure a Kubernetes `livenessProbe` checking mount health.
  * *Stale Metadata Across Pods:* A high `metadata-cache:ttl-secs` (e.g., `-1`) can hide newly written artifacts created by Pod A from Pod B. **Mitigation:** Keep `ttl-secs` short (`30–60s`) and set `metadata-cache:negative-ttl-secs:0` so newly created files are immediately visible after write completion.
  * *GKE Autopilot Limit:* Unsetting sidecar limits with `"0"` is disallowed on Autopilot; explicit numeric requests/limits must be specified.

### 3.4 Zero-Data-Loss PV-to-GCS Cutover
**Implementation Scope:**
1. **Pass 1 (Online):** Launch a temporary migration Job mounting the existing PV and run parallel `gcloud storage rsync --recursive /data/artifacts gs://<ARTIFACT_BUCKET>` while the application remains live.
2. **Pass 2 (Maintenance Window):** Pause Celery queues (drain in-flight tasks) and put FastAPI uploads in brief read-only mode. Run incremental `gcloud storage rsync --recursive --checksums-only` (or size+mtime delta) to capture changes since Pass 1.
3. **Validation Gate:** Compare total object count and byte sum between PV and GCS (`find /data/artifacts -type f | wc -l` vs `gcloud storage du --summarize`).
4. **Cutover:** Deploy updated FastAPI/Celery manifests pointing `/data/artifacts` to the GCS FUSE CSI volume; resume queues.

* **Quantified Uplift (Worked Example):**
  * **Downtime Minimization:** Copying `5,120 GiB` at `~250 MiB/s` takes `~5.8 hours` during Pass 1 (**0 downtime**). Pass 2 syncs only the delta (e.g., `20 GiB`), completing in **`< 5 minutes`** of queued maintenance.
* **Challenges, Risks & Mitigations:**
  * *Mid-Sync File Mutation:* A Celery task overwriting a file during Pass 1 can trigger a checksum mismatch. **Mitigation:** Pass 2 runs with Celery queues paused; `gcloud storage rsync` validates MD5/CRC32C checksums automatically on every uploaded object.
  * *No Instant Fallback if PV Deleted Early:* **Mitigation:** Retain the detached PV or a compressed Filestore backup for 14–30 days (detailed in Item 4.4).

---

## 4. Workstream 2: Application Code Changes

### 4.1 Centralized Backward-Compatible Artifact I/O Wrapper (Parquet + Zstd / CSV Fallback)
**Implementation Scope:**
* Do **not** rewrite individual preprocessing, binning, GAM, or ML modules. Replace direct `pd.read_csv()` / `df.to_csv()` calls with a single shared library module (`artifact_io.py`).
* **Read Resolution Order:** Given logical path `base_path` (e.g., `/data/artifacts/p1/sp2/binning/m99/output`), check `output.parquet` $\rightarrow$ `output.csv.zst` $\rightarrow$ legacy `output.csv`.
* **Write Path:** Write new artifacts as **Parquet with Zstandard (`zstd`) compression** (level 3 default balances speed and compression). Preserve existing `.csv` read compatibility for 100% of historical runs.

```python
import os
import shutil
import tempfile
from pathlib import Path
import pandas as pd

def save_artifact(df: pd.DataFrame, logical_path: str) -> str:
    """Writes DataFrame as Parquet+Zstd atomically via local /tmp staging."""
    target = Path(logical_path).with_suffix(".parquet")
    target.parent.mkdir(parents=True, exist_ok=True)
    with tempfile.NamedTemporaryFile(dir="/tmp", suffix=".parquet", delete=False) as tmp:
        tmp_path = tmp.name
    try:
        df.to_parquet(tmp_path, engine="pyarrow", compression="zstd", compression_level=3, index=False)
        shutil.move(tmp_path, str(target)) # Single atomic upload on close
        return str(target)
    except Exception:
        if os.path.exists(tmp_path):
            os.remove(tmp_path)
        raise

def load_artifact(logical_path: str, columns: list[str] | None = None) -> pd.DataFrame:
    """Backward-compatible loader: Parquet -> Zstd CSV -> Legacy CSV."""
    base = Path(logical_path).with_suffix("")
    if (pq := base.with_suffix(".parquet")).exists():
        return pd.read_parquet(pq, engine="pyarrow", columns=columns)
    if (zst := base.with_suffix(".csv.zst")).exists():
        return pd.read_csv(zst, compression="zstd", usecols=columns)
    return pd.read_csv(base.with_suffix(".csv"), usecols=columns)
```

* **Quantified Uplift (Worked Example — Verified Benchmarks):**
  * **Compression Ratio:** Verified benchmarks on real tabular datasets show **6.8x smaller** (MotherDuck: `1.09 GB` NYC taxi CSV $\rightarrow$ `164 MB` Parquet+Zstd, `85.0%` drop) to **8.5x smaller** (Basekick: `10M` row telemetry CSV $\rightarrow$ `88.2%` drop).
  * **Applied Conservatively (`6.8x`) to Baseline:**
    * Footprint drops from `5,120 GiB` $\rightarrow$ **`753 GiB` (`0.74 TiB`)** (**`4.26 TiB` reclaimed**).
    * Monthly GCS Autoclass storage bill drops from `USD 42.98/mo` $\rightarrow$ **`USD 7.73/mo`** (`USD 5.90` storage + `USD 0.50` Autoclass + `USD 0.18` Soft Delete + `USD 1.15` ops) — **`99.2%` total cost reduction vs. Filestore**.
  * **Compute & Latency Uplift:** On a `1.09 GB` (`11.2M` row) artifact, full read time drops **`10x–22x`** and single-column preview/aggregation accelerates **`14x–60x`** via columnar pruning; Celery RAM spikes drop by `~40%–60%` by avoiding CSV string-to-object parsing.
* **Challenges, Risks & Mitigations:**
  * *Dtype & Null Semantics Drift:* CSV treats empty strings and `NaN` inconsistently and coerces zero-padded string IDs (e.g., `"00412"`) into integers unless forced; Parquet preserves exact Arrow types. **Mitigation:** Run golden-dataset parity tests across preprocessing, binning, GAM, and ML modules comparing downstream model predictions ($\Delta < 10^{-9}$) before rollout.
  * *Small-File Overhead:* For tiny config/summary tables (`< 100 KB`), Parquet footer overhead reduces compression gains. **Mitigation:** Keep tiny metadata artifacts as `.json`/`.csv` or accept negligible `~2–4 KB` footer overhead for uniform tooling.

### 4.2 Atomic Write Staging via Pod Ephemeral `/tmp`
**Implementation Scope:**
* Enforce local staging in `/tmp` (node boot disk / `emptyDir`) before moving finished artifacts into `/data/artifacts` (as shown in `save_artifact` above).
* Prohibit streaming line-by-line appends directly onto the GCS FUSE mount.

* **Quantified Uplift:** Converts multi-chunk writes into **1 single GCS PUT** (`USD 0.0000065` on HNS) per artifact and drops partial/corrupted Parquet footer incidents to **0%**.
* **Challenges, Risks & Mitigations:**
  * *Pod Eviction from `/tmp` Exhaustion:* Staging a `10 GiB` file inside a pod with `5 GiB` ephemeral-storage limit causes immediate Kubernetes pod eviction. **Mitigation:** Size `ephemeral-storage` requests/limits on Celery pods to $\ge 2.5\times$ the largest single artifact generated per concurrent worker slot, and always clean up `/tmp` in `finally` blocks.

### 4.3 Content-Addressed Deduplication via PostgreSQL (`SHA-256`)
**Implementation Scope:**
* Preserve your logical path contract (`<projectid>/<subprojectid>/<module>/<moduleid>/artifact`) in Postgres so UI and downstream modules never break, while decoupling the **physical storage key** to `blobs/<sha256[:2]>/<sha256>.parquet`.
* On write: serialize to `/tmp`, compute `SHA-256`, check Postgres `artifact_blobs`. If hash exists, skip GCS upload and increment reference pointer; otherwise upload once and insert metadata.

```sql
CREATE TABLE artifact_blobs (
    sha256       CHAR(64) PRIMARY KEY,
    storage_uri  TEXT NOT NULL,              -- e.g. blobs/a3/a3f9...parquet
    byte_size    BIGINT NOT NULL,
    format       VARCHAR(16) NOT NULL,       -- 'parquet', 'csv.zst', 'csv'
    created_at   TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE artifact_registry (
    logical_path TEXT PRIMARY KEY,           -- <proj>/<subproj>/<mod>/<modid>/artifact
    sha256       CHAR(64) NOT NULL REFERENCES artifact_blobs(sha256),
    created_at   TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_artifact_registry_sha256 ON artifact_registry(sha256);
```

* **Quantified Uplift (Worked Example):**
  * Assuming `35%` duplicate preprocessed/binned artifacts across iterative GAM/ML runs:
    * Physical footprint drops from `753 GiB` $\rightarrow$ **`489.5 GiB` (`0.48 TiB`)** (**`90.4%` total byte reduction from original `5 TiB`**).
    * Monthly GCS bill drops from `USD 7.73/mo` $\rightarrow$ **`USD 5.19/mo`** (`USD 3.84` storage + `USD 0.33` Autoclass + `USD 0.12` Soft Delete + `USD 0.90` ops).
    * **Postgres Overhead:** `250,000` rows $\times$ `~200 bytes/row` $\approx$ **`50 MiB`** total table + B-tree index footprint (`< USD 0.01/mo`).
* **Challenges, Risks & Mitigations:**
  * *Concurrent Write Race Condition:* Two Celery tasks writing identical bytes simultaneously may collide on `INSERT INTO artifact_blobs`. **Mitigation:** Use `INSERT ... ON CONFLICT (sha256) DO NOTHING` after uploading with GCS precondition `if_generation_match=0` (making duplicate uploads idempotent).
  * *Non-Deterministic Parquet Metadata:* Identical DataFrames serialized at different times can differ by embedded timestamps or row-group splits. **Mitigation:** Enforce deterministic sort order and fixed `row_group_size` in `save_artifact()`, or hash canonical Arrow IPC/CSV byte streams.

### 4.4 FastAPI / Vite-React Download Offloading via GCS V4 Signed URLs
**Implementation Scope:**
* Replace FastAPI file-streaming routes (`FileResponse` / `StreamingResponse` reading from PV) with an endpoint that validates user RBAC in Postgres and returns a short-lived **V4 Signed URL** (`expiration=timedelta(minutes=15)`; hard GCS V4 maximum is `7 days` / `604,800 s`).
* Configure bucket CORS rules allowing `GET` requests from your Vite/React origin.

* **Quantified Uplift (Worked Example):**
  * For `10` concurrent users downloading a `200 MiB` artifact:
    * **Before:** FastAPI pods proxy `2,000 MiB` of payload through Uvicorn workers, consuming `~1–2 GiB` peak RAM and saturating pod ingress bandwidth.
    * **After:** FastAPI returns `10` JSON payloads (`~2 KiB` each, `< 20 ms` latency). **99.9% reduction in FastAPI download memory and egress load.**
* **Challenges, Risks & Mitigations:**
  * *IAM Signing Permission:* Workload Identity pods lack a local private key file to sign URLs directly. **Mitigation:** Grant the GSA `roles/iam.serviceAccountTokenCreator` on itself and use IAM Credentials API (`google.auth.compute_engine.IDTokenCredentials` / `service_account_email` + `access_token` in `blob.generate_signed_url(version="v4", ...)`).
  * *End-Users Expecting CSV Downloads:* Business users clicking "Download" in React cannot open `.parquet` in Excel. **Mitigation:** Serve Signed URLs directly for `.parquet` (power-user/API downloads) and provide an async Celery or streaming PyArrow-to-CSV export endpoint strictly when users explicitly click "Export as CSV".

### 4.5 Optional Stage 2: Direct `fsspec` / `gcsfs` for High-Concurrency Celery Tasks
**Implementation Scope:**
* Gradually migrate high-throughput Celery modules from `/data/artifacts/...` (FUSE) to `gs://<ARTIFACT_BUCKET>/...` via `pyarrow`/`pandas` + `gcsfs`.

* **Quantified Uplift:** Eliminates the `gke-gcsfuse-sidecar` container on migrated worker deployments, reclaiming `500m–1000m CPU` and `512 MiB–1 GiB RAM` per pod (`10–20 vCPU` and `10–20 GiB RAM` on a 20-pod Celery pool) while allowing PyArrow to execute native HTTP byte-range requests for Parquet column pruning without downloading full files into local FUSE cache.
* **Challenges, Risks & Mitigations:**
  * *Dual Access Paths:* Maintaining both FUSE paths and `gs://` URIs complicates local developer setups. **Mitigation:** Abstract root prefix via an environment variable (`ARTIFACT_ROOT=/data/artifacts` locally vs `gs://<BUCKET>` in GKE) inside `artifact_io.py`.

---

## 5. Workstream 3: Behavioural Changes

### 5.1 POSIX Filesystem to Object Storage Semantics
* **What Changes:** GCS FUSE does **not** support POSIX file locks (`flock`/`fcntl`), in-place partial file patching, or efficient appending. Concurrent writes from two pods to the same file follow **last-writer-wins**; data is only persisted to GCS when the file handle closes (`close()`).
* **Quantified Impact Example:** A Celery task appending `10,000` model-metric lines directly onto a mounted file causes repeated full-object rewrites or stalls; staging locally in `/tmp` and flushing once keeps write latency at `< 50 ms` for a `10 MiB` file.
* **Challenges, Risks & Mitigations:**
  * *Silent Lock Failure:* Any legacy Python dependency using `filelock` or SQLite on `/data/artifacts` will fail or corrupt data. **Mitigation:** Audit codebase for `fcntl`, `flock`, `filelock`, `sqlite3`, and `mode="a"` before Phase 1 cutover; coordinate cross-worker locks via your existing **Redis** instance (`redis.lock()`).

### 5.2 Autoclass Tiering & Cold-Data Re-Access Behaviour
* **What Changes:** Objects $\ge 128\text{ KiB}$ untouched for 30 / 90 / 365 days silently move to Nearline / Coldline / Archive. Objects $< 128\text{ KiB}$ remain permanently in Standard and incur **no** Autoclass management fee. Reading a Coldline or Archive object promotes it back to Standard immediately (millisecond time-to-first-byte) with **zero retrieval fees**, but incurs **1 Standard Class A operation fee** (`USD 0.0065 / 1,000 objects` on HNS) per promoted object and resets its 30-day Standard clock.
* **Quantified Impact Example:** If a batch audit script accidentally reads `100,000` archived files (`1 TiB`) in one afternoon:
  * Retrieval fee = **`USD 0.00`** (vs. `USD 51.20` on non-Autoclass Archive at `USD 0.05/GiB`).
  * Promotion Class A ops = `100 × USD 0.0065` = **`USD 0.65`**.
  * 30-day Standard promotion cost = `1,024 GiB × (0.020 - 0.0012)` = **`USD 19.25`** extra for that month before cooling again.
* **Challenges, Risks & Mitigations:**
  * *Accidental Full-Bucket Scans:* Running `grep`, antivirus scanners, or recursive file-content checks over `/data/artifacts` promotes every cold object back to Standard. **Mitigation:** Restrict maintenance scripts to metadata-only listing (`storage.objects.list` / `os.scandir` does **not** trigger Autoclass promotion; only reading object bytes does).

### 5.3 Data Recovery Model Shift (Soft Delete vs. Object Versioning)
* **What Changes:** Because **HNS does not support Object Versioning**, accidental overwrite/deletion recovery relies strictly on **GCS Soft Delete** (default 7 days, configurable up to 90 days). Unlike noncurrent object versions (which are directly readable), soft-deleted objects are **offline and unreadable** until explicitly restored by an operator with `roles/storage.admin`.
* **Quantified Impact Example:** Retaining `7 days` of Soft Delete on `5%` monthly churn (`256 GiB/mo` raw CSV or `38 GiB/mo` Parquet) adds only **`USD 1.19/mo`** (raw) or **`USD 0.18/mo`** (Parquet). Extending Soft Delete to `30 days` quadruples churn overhead (`USD 5.12/mo` raw / `USD 0.76/mo` Parquet) and delays cost savings during the historical backfill (Item 4.1).
* **Challenges, Risks & Mitigations:**
  * *Overwrite Without Versioning:* If a buggy Celery task overwrites an existing live artifact path, the previous version moves to Soft Delete for 7 days. **Mitigation:** Enforce immutable `<moduleid>` paths (never overwrite in place) and keep Soft Delete at `7–14 days`. If instant self-service version rollback is mandatory, choose a **Flat bucket** with Object Versioning + OLM rule deleting noncurrent versions after 14 days.

### 5.4 Developer & UI Artifact Consumption Workflow
* **What Changes:** Engineers can no longer SSH into a pod and run `head`/`grep` directly on `.parquet` files. React table previews should query specific columns/row-groups via FastAPI + PyArrow/DuckDB rather than loading full CSVs into memory.
* **Quantified Impact Example:** Previewing the first `100` rows of a `1.09 GB` dataset via `pq.ParquetFile(path).read_row_group(0)` reads `< 15 MB` in **`~40 ms`** vs. streaming/parsing full CSV text.
* **Challenges, Risks & Mitigations:**
  * *Debugging Friction:* **Mitigation:** Bundle `duckdb` CLI or a helper script (`python -m artifact_io inspect <path>`) in container images so developers can run `duckdb -c "SELECT * FROM 'output.parquet' LIMIT 10"`.

---

## 6. Workstream 4: Maintenance & Operational Changes

### 6.1 Historical CSV-to-Parquet Backfill Pipeline
**Implementation Scope:**
* Deploy an idempotent, throttled Kubernetes Job / low-priority Celery queue that scans legacy `.csv` artifacts older than 7 days, writes `.parquet` (Zstd), validates exact **row count + column names + numeric sum/null-count checksums**, updates `artifact_registry`, and only then deletes the original `.csv`.
* **Safety Net:** Soft Delete retains deleted `.csv` files for 7 days after conversion, providing zero-risk rollback if any edge-case schema discrepancy surfaces.

* **Quantified Uplift (Worked Example):**
  * **Runtime:** `4` backfill workers converting at `50 MiB/s` aggregate convert `5,120 GiB` in **`~29.1 hours`**.
  * **One-Time API Cost:** `250,000` Class B reads (`USD 0.13`) + `250,000` Class A writes (`USD 1.63`) + `250,000` free deletes = **`USD 1.76` total**.
  * **Temporary 7-Day Soft Delete Overlap Cost:** Retaining `5,120 GiB` deleted CSVs for 7 days at blended Autoclass rate (`USD 0.00784/GiB-mo`) adds **`~USD 9.37`** one-time overlap cost before monthly storage drops permanently to `USD 7.73/mo`.
* **Challenges, Risks & Mitigations:**
  * *Autoclass Promotion During Backfill:* Reading cold CSVs in Coldline/Archive promotes them to Standard for the 7-day Soft Delete window before expiry (`5,120 GiB × 7/30 × 0.020 ≈ USD 23.89` worst-case one-time overlap). **Mitigation:** Execute Phase 3 backfill **before** or **within the first 30 days** of enabling Autoclass so objects are still in Standard anyway.
  * *Malformed Legacy CSVs:* Mixed types or broken quotes may fail PyArrow inference. **Mitigation:** Catch parse exceptions, log failed paths to a dead-letter table, leave the original `.csv` untouched (the wrapper still reads it seamlessly), and remediate offline.

### 6.2 Deduplicated Blob Garbage Collection (Orphan Sweeper)
**Implementation Scope:**
* When projects or subprojects are deleted in Postgres, delete rows from `artifact_registry` only—do **not** synchronously delete shared `artifact_blobs` files.
* Run a weekly Kubernetes `CronJob` executing a two-phase sweep:
  1. Flag `artifact_blobs` with zero references in `artifact_registry` and `created_at < NOW() - INTERVAL '14 days'`.
  2. Delete the GCS object, then delete the `artifact_blobs` row.

* **Quantified Uplift (Worked Example):** Prevents silent `10%–15%/year` orphan storage creep (`50–75 GiB/yr` on the deduplicated footprint) with `< 5 minutes/week` compute cost.
* **Challenges, Risks & Mitigations:**
  * *Delete-During-Write Race:* Deleting an unreferenced blob at the exact millisecond a new Celery task links to that identical `SHA-256`. **Mitigation:** Enforce the `14-day` grace period before sweeping, and acquire a Postgres advisory lock (`pg_try_advisory_lock`) per hash batch during final unlink.

### 6.3 Observability, FinOps Monitoring & Alerting
**Implementation Scope:**
* Enable built-in GKE Cloud Storage FUSE metrics (enabled by default on GKE $\ge 1.33.0\text{-gke.}2248000$) and Cloud Monitoring dashboards covering:

| Metric | Target / Healthy Range | Alert Threshold & Remediation |
| :--- | :--- | :--- |
| `gcsfuse/file_cache/read_bytes_count` (Hit Ratio) | $> 70\%$ on iterative modeling pods | Alert if $< 40\%$ for 24h $\rightarrow$ increase `file-cache:max-size-mb` or ephemeral disk. |
| `gke-gcsfuse-sidecar` Memory Utilization | $< 75\%$ of `memory-limit` | Alert if $> 85\%$ $\rightarrow$ lower `stat-cache-max-size-mb` or raise sidecar memory limit. |
| `storage.googleapis.com/autoclass/transitioned_bytes_count` | Steady cooling to Nearline/Coldline/Archive | Alert on unexpected upward Standard spike $> 20\%$/day $\rightarrow$ audit rogue scan jobs. |
| GCS Class A/B Operations per 10 min | Baseline $\pm 30\%$ | Alert on $5\times$ spike $\rightarrow$ check for polling loops or `ttl-secs:0` misconfiguration. |
| Soft-Deleted Storage Bytes | $< 5\%$ of total bucket bytes | Alert if $> 15\%$ $\rightarrow$ check for unintended overwrite loops in Celery tasks. |

* **Quantified Uplift:** Catches misconfigured polling loops or runaway cache eviction within `15 minutes`, preventing unexpected `USD 100+` monthly operation or promotion spikes.
* **Challenges, Risks & Mitigations:**
  * *Alert Fatigue on Backfill Days:* Bulk backfill intentionally spikes Class A/B ops and Soft Delete bytes. **Mitigation:** Silence backfill-specific thresholds during scheduled migration windows.

### 6.4 PV Decommissioning & 30-Day Rollback Runbook
**Implementation Scope:**
1. Immediately after Phase 1 cutover, take a final **Filestore Backup** (compressed, stored regionally at verified rate **`USD 0.08 / GiB-month`**) and scale down/delete the live Filestore instance once 72 hours of production traffic on GCS FUSE passes with zero errors.
2. Retain the Filestore backup for **30 days**, then permanently delete it after formal engineering sign-off.

* **Quantified Uplift (Worked Example):**
  * Keeping the `6 TiB` live Filestore Basic HDD idle for 30 days costs **`USD 983.04`**.
  * Converting it to a compressed Filestore Backup (`~1.2 TiB` compressed CSV $\times$ `USD 0.08/GiB-mo`) costs **`~USD 98.30`** for 30 days—saving **`USD 884.74`** during the rollback safety window while retaining 100% disaster recoverability.
* **Challenges, Risks & Mitigations:**
  * *Backup Restore Time:* Restoring a `5 TiB` Filestore backup takes hours, not seconds. **Mitigation:** Keep the live PV mounted read-only (unattached from pods) for the first **72 hours** (`~USD 98` pro-rated) for instant 2-minute YAML rollback, then switch to the compressed Filestore backup for days 4–30.

---

## 7. Phased Execution Roadmap & Exit Criteria

| Phase | Included Items | Code Risk | Key Go / No-Go Exit Criteria | Target Monthly Bill |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 1: Storage Swap** | 1.1 (Bucket), 1.2 (IAM), 1.3 (FUSE CSI), 1.4 (Rsync Cutover), 5.1 (POSIX Audit) | **None** | Zero `flock`/append errors; 100% file count & checksum parity; 72h clean prod run; PV backed up & retired. | **`USD 103.55`** (`-89.5%`) |
| **Phase 2: Tiering & Safety** | 1.1 (Autoclass `ARCHIVE` + Soft Delete), 4.3 (Monitoring) | **None** | Autoclass active; Soft Delete restore tested on dummy object; Cloud Monitoring alerts live. | **`USD 42.98`** (`-95.6%`) |
| **Phase 3: Format Shift** | 2.1 (Parquet/Zstd Wrapper), 2.2 (`/tmp` Staging), 4.1 (Backfill) | **Low** | Golden-dataset model output parity verified across all modules; backfill dead-letter count = `0`. | **`USD 7.73`** (`-99.2%`) |
| **Phase 4: Structural Scale** | 2.3 (SHA-256 Dedup), 2.4 (Signed URLs), 4.2 (Orphan GC), 2.5 (`gcsfs`) | **Low–Med** | Dedup concurrency stress test passed; CORS + Signed URL download verified in React; weekly GC active. | **`USD 5.19`** (`-99.5%`) |