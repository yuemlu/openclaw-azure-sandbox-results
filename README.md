# OpenClaw on Azure: AKS and ACA Results

Deployment, storage, snapshot/restore, cross-node recovery, and concurrent
restore findings from November 28-29, 2026. All elapsed times are **seconds**.
This repository is private because it contains subscription and resource
identifiers. No gateway token, kubeconfig, snapshot contents, or credentials
are published.

## Results and backing resource URIs

- [Per-operation ACA restore results: 170 attempts](aca-restore-operations.csv)
- [Benchmark and snapshot summary](results.json)
- [Verified Azure ARM, portal, Blob, and sandbox API URIs](azure-resources.json)

Subscription: `38e8f546-bd96-4cb6-8b34-2444bdb5eda3`
(`Xstore_PM_AungOO_SubContainer`).

## Deployment and architecture

| | AKS Agent Sandbox | ACA Sandbox |
|---|---|---|
| Region | Central US | Sweden Central |
| Hosting resource | `aks-openclaw-sandbox` | `sandbox-group-fa3a` |
| Resource group | `rg-openclaw-sandboxes-20261128` | `yuemlu-aca-sandbox` |
| Runtime | Kata VM isolation v2 | Service-managed isolated microVM |
| Configuration | Kubernetes 1.35; Agent Sandbox 1.0.7; Pod Snapshot 0.1.1 | 1 CPU, 2 GiB memory, 20 GiB disk |
| Nodes | Two system and two Kata nodes, `Standard_D4as_v6`, Azure Linux 3.0 | No customer-managed nodes |
| OpenClaw sizing | Requests 250m/512 MiB, limits 1 CPU/2 GiB | 1 CPU/2 GiB |
| Gateway | Token-authenticated, loopback port 18789; no public ingress | Token-authenticated, loopback port 18789; no published ports |
| Final observed state | Original and cross-node test agents Running | Original/restored agents Stopped; benchmark copies deleted |

```text
AKS: Entra/RBAC -> Kubernetes API -> Agent Sandbox controller -> Sandbox
     -> Pod on Kata v2 node -> isolated microVM -> OpenClaw.
     Pod Snapshot worker -> scoped broker identity -> dedicated Blob storage.

ACA: authenticated regional management/exec API -> sandbox group
     -> isolated sandbox microVM -> OpenClaw + local root disk.
     Explicit snapshots and imported disk images are service-managed.
```

AKS uses Azure CNI Overlay, managed Entra authentication, Azure RBAC, and disabled
local accounts. Its Kubernetes API is not private. The ACA group and connector
gateway were pre-existing; the test did not create or attach new connectors.
ACI deployment was separately blocked by pending preview approval; no ACI
agent or benchmark was created.

## Where the workspace landed

Both agents use `/home/node/.openclaw/workspace`; state is under
`/home/node/.openclaw`.

- **AKS:** container overlay mounted at `/`; no PVC or Kubernetes hostPath.
  Live node/hypervisor inspection established that image cache and writable
  guest disk share the node's **128-GiB managed Premium LRS OS disk**.
  `kubeletDiskType=OS`, no VMSS data disks; `/dev/disk/azure/os` maps to
  `/dev/nvme0n1`, with root ext4 on `/dev/nvme0n1p3`.
  Cached images reside under `/var/lib/containerd`; the restored guest uses
  a separate 10-GiB logical `rwlayer.img` under
  `/var/lib/kata/snapshots/.restore/...`.
- **ACA:** local ext4 root disk `/dev/vdb`, mounted at `/`, with no external
  workspace volume. Memory-mode suspend/resume preserved tested state.
  Deleting the sandbox removes local workspace state.

Disk-backed does not mean persistent across pod/container replacement.
Explicit retained snapshots are recovery points, not continuous persistence
or application-consistent backups of arbitrary hostPath/PVC/external data.

## Single snapshot and restore measurements

| Test | Capture (seconds) | Restore to gateway ready (seconds) | Snapshot size |
|---|---:|---:|---|
| AKS initial, same-node restore | **64.815** | **87.467** | **4,398,620,356 bytes** (~4.10 GiB) |
| AKS independent cross-node retest | **71.960** | **72.428** | **4,332,715,868 bytes** (~4.04 GiB) |
| ACA new sandbox from snapshot | **14.393** | **6.938** | **604 MB**, API `sizeInMB` |

Snapshot size denotes the retained artifact, not workspace size or allocated
guest disk capacity. AKS sizes are exact reported Blob bytes; ACA's API does
not provide an exact byte count or define equivalent snapshot-component
accounting.

Client monotonic timers include CLI/authentication, network and API overhead.
AKS capture waits through Ready and Blob replication. Both AKS restore timings
include foreground source Sandbox shutdown, replacement and gateway readiness.
ACA restore creates a new sandbox and does not delete the original. Setup,
snapshot infrastructure provisioning and post-readiness validation are excluded.
These are single samples with different scopes, not an apples-to-apples
hypervisor performance comparison.

## AKS cross-node workspace recovery

- Source node: `aks-katapoolv2-28787209-vmss000001`.
- Forced destination: `aks-katapoolv2-28787209-vmss000000`.
- Snapshot: `ps-39f667f8869ca179`.
- Same named test Sandbox: `openclaw-crossnode`; original `openclaw` untouched.
- New Pod UID: `e9f5721d-f1ca-4503-905b-50c83bacfa24`.
- Hard hostname selector enforced the destination; no node was cordoned/drained.
- Authenticated gateway health passed, Ready/zero restarts, `AKSPodRestored`.
- Gateway uptime: 60,023 ms before capture and 260,141 ms after restore.

Marker path:

```text
/home/node/.openclaw/workspace/crossnode-validation-64ce48be-5a3f-4287-89a2-8890ef2e35c0.json
```

Source contents recorded before capture and restored contents read with `cat`
matched exactly, including a trailing newline:

```json
{"purpose":"AKS cross-node snapshot persistence validation","createdUtc":"2026-11-29T07:05:45.274Z","nonce":"c5de573f96e8a1d1c496f86474278a439c1c9ee05e0b153267d0802fb9305cff"}
```

SHA-256:
`848df11eac76c2c32d04d1190d5743c9c25726b94731ef5d6239d4dd3e0b6886`.
The nonce is test data, not a credential. The file was not rewritten after
restore. The source test Pod was deleted during restoration; the source
comparison uses its pre-capture record, not a later live read.

## ACA concurrent restores from one snapshot

Snapshot: `0a60332b-8962-4b3c-8795-8f0cd1a6a0a2`.
Each copy: 1 CPU, 2 GiB RAM, 20 GiB local disk.
One pilot was excluded. Cohorts were concurrent client workflows, run
sequentially with scoped cleanup between them.

### Primary: create launch through gateway readiness and workspace check

| Attempts | Successful | Failed | Reused snapshot size | Average (seconds) | P99 (seconds) | P99.9 (seconds) |
|---:|---:|---:|---|---:|---:|---:|
| 20 | 20 | 0 | 604 MB | **15.336** | **23.870** | **23.870** |
| 50 | 50 | 0 | 604 MB | **32.038** | **39.321** | **39.321** |
| 100 | 99 | 1 | 604 MB | **58.688** | **70.501** | **70.501** |

### Secondary: synchronous CLI create completion only

| Attempts | Successful samples | Reused snapshot size | Average (seconds) | P99 (seconds) | P99.9 (seconds) |
|---:|---:|---|---:|---:|---:|
| 20 | 20 | 604 MB | 6.441 | 14.885 | 14.885 |
| 50 | 50 | 604 MB | 11.565 | 22.794 | 22.794 |
| 100 | 99 | 604 MB | 22.443 | 49.012 | 49.012 |

- Index 24 of the 100 cohort failed during create with CLI `Not authenticated`.
  It was not retried into the distribution; its failure is retained separately.
- Percentiles are nearest-rank over successful samples: `ceil(p*n)`.
  With 20, 50 and 99 samples, P99 and P99.9 both equal the observed maximum.
  These do **not** reliably estimate long-run P99.9.
- Timings include local CLI process startup, Azure authentication, polling,
  network, sandbox GET and exec overhead; not service-only restore latency.
- Dispatch spans: 0.324, 1.227 and 4.255 seconds.
- Each success verified the snapshot reference, ready/coreReady, and workspace
  marker `snapshot-validation-20261129`; no marker was rewritten.
- Cleanup initially did not enumerate all 50 created IDs. It was corrected to
  reconcile recorded IDs and scoped listings; the run resumed at 100 without
  changing the completed measurements.
- All **169** created cohort instances and the pilot were deleted. All three
  pre-existing ACA instances were preserved and Stopped; final core usage zero.

## Why AKS's snapshot is larger

The original GHCR image and version-pinned Docker Hub `2026.11.10` image have
identical manifests/layers. ACA's actual runtime reports the same version and
revision; import metadata retains only `latest`, not the original resolved
digest, so historical import identity cannot independently be recovered.

| Representation | Original AKS upstream | Matching ACA upstream |
|---|---:|---:|
| Compressed OCI layers, 46 | 679,483,373 bytes | 679,483,373 bytes |
| Raw decompressed layer archives | 1,884,127,232 bytes | 1,884,127,232 bytes |

Raw archive bytes were measured by decompressing the cached layers; they are
not flattened filesystem bytes or a raw VM disk export.

Original AKS staging allocation:

| Component | Allocated bytes |
|---|---:|
| Guest memory | 2,089,209,856 |
| Read-only EROFS image layers | 2,070,528,000 |
| Sparse writable guest disks | 238,600,192 |
| Alignment, descriptors, metadata | 159,744 |
| Total | **4,398,497,792** |
| Blob artifact | **4,398,620,356** |

The staged allocation is within 122,564 bytes of the Blob artifact. Thus
AKS captures image data and memory, not merely workspace changes.
ACA's root filesystem used 2,182,889,472 bytes while its snapshot reports
604 MB and depends on a separately retained base image. ACA's API does not
expose component sizes, raw export size, compression codec or delta/dedup
layout; attributing the precise gap to a specific algorithm would be speculation.

## Limits and caveats

### AKS

The specific [Pod Snapshot preview limitation](https://learn.microsoft.com/azure/aks/pod-snapshot-cluster-extension#limitations):

> When you use the Agent Sandbox and Pod snapshot cluster extensions together,
> you can suspend and resume the same Sandbox. This preview doesn't support
> restoring a single snapshot to multiple independent Sandboxes, including
> those in a snapshot-backed warm pool.

Therefore 20/50/100 **AKS Agent Sandbox fan-out is unsupported**; no latency
distribution was fabricated and raw Pods were not substituted.

- Kubernetes 1.35+, actual Kata v2 capability and compatible region/node image
  (`202611.13.0` or newer) required. Initial nodes needed replacement after
  capability propagation; extension installation alone is insufficient.
- Exact source/destination VM SKU must match. No cross-region/architecture
  portability was established. Runtime validation covers guests up to 32 GiB;
  RuntimeClass adds 32 MiB overhead.
- One runtime per snapshot extension installation; AKS Automatic unsupported.
- Re-snapshotting restored pods with limits is unsupported; the cross-node test
  used a fresh cold-start source instead.
- Incomplete init containers, native sidecars and ephemeral containers are
  unsupported. Restore through Deployments, ReplicaSets and Jobs unsupported.
- Keep container identity/resources compatible and service links disabled.
  Restore intent is immutable; admission/provenance must not be bypassed.
- Controller needs snapshot-specific restore RBAC. Blob staging is not durable
  storage; retain the dedicated Blob snapshot artifact.
- The attempted PVC layout failed this configuration's ownership/temp-path
  requirements; not a general finding that all PVCs are unsupported.
- Preview is not production qualification or an SLA guarantee. Four nodes
  remain billable.

### ACA and shared conclusions

- Live Sweden Central quota: **2,000 Sandbox Cores**, usage 0 before/after.
  Documentation's 300-core default can differ from assigned quota.
- Documented API limit: **3,000 requests/minute per region/subscription**.
  Max sandboxes/group: **100,000**; other listed resource types: **1 million
  each**. Limits were not independently stress-tested.
- Actual lifecycle setting: 600-second Memory-mode auto-suspend. Stopped is
  deliberate cost control, not a restore failure.
- Snapshots depend on their original disk image. Networking/egress/ingress/VNet
  settings are not automatically cloned.
- The inspected snapshot schema reports `sizeInMB`, not a separate Ready/status
  field. Blocking capture plus successful restore established usability.
- Earlier ingress CLI behavior did not guarantee authentication from omitted
  flags; all published ports were removed.
- Snapshots may capture credentials. Restore/storage/data-plane permissions
  must be restricted. No credentials are included in these results.
- Process state does not guarantee external connections/leases remain valid.
  Model credentials and successful model-backed conversation were not tested.
- Regions, guest image formats and timing scopes differ. No cold-start,
  image-preloading, sustained-load or service-only benchmark was performed.
- Client/server clocks can differ; durations use monotonic client timers,
  not subtraction across those clocks.

## Backing resources and access

The [resource inventory](azure-resources.json) includes full resource IDs,
Azure portal links, exact AKS Blob URIs, Kubernetes snapshot API URIs, and ACA
snapshot/disk/sandbox management URIs. These are references, not public endpoints
or anonymous download links.

AKS storage account: **`oclawsnap38e8f5461129`**, container `pod-snapshots`.
Initial Blob:

```text
https://oclawsnap38e8f5461129.blob.core.windows.net/pod-snapshots/openclaw/2976fbde-bf3b-4794-b5b6-5379dc1b5821/snapshot.psrext
```

Cross-node Blob:

```text
https://oclawsnap38e8f5461129.blob.core.windows.net/pod-snapshots/openclaw/2b047b97-7f9d-4a5d-8dc4-103ec2ddde0a/snapshot.psrext
```

No SAS is published. Shared-key/public Blob access is disabled. The CLI
identity was denied Blob reads; viewing size in the portal requires appropriate
Blob data-plane permission, such as Storage Blob Data Reader.

ACA: [Sandboxes portal](https://sandboxes.azure.com/sandbox-groups) ->
`sandbox-group-fa3a` -> Snapshots -> `openclaw-checkpoint-20261129`.
ACA snapshot storage is service-managed, with no customer-accessible backing
Blob link.

Official references:
[AKS Pod Snapshot](https://learn.microsoft.com/azure/aks/pod-snapshot-cluster-extension),
[AKS Agent Sandbox](https://learn.microsoft.com/azure/aks/agent-sandbox-cluster-extension),
[ACA snapshots](https://sandboxes.azure.com/docs/sandboxes/snapshots),
[ACA limits](https://sandboxes.azure.com/docs/sandboxes/limits).
