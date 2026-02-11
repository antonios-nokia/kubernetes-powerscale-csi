# Deployment Steps: Dell CSI PowerScale on Vanilla Kubernetes with 2 Access Zones

## Key Differences from OpenShift

| Concern | OpenShift | Vanilla Kubernetes |
|---------|-----------|-------------------|
| CSM Operator install | OperatorHub (web UI) | `git clone` + `scripts/install.sh` OR Helm |
| VolumeSnapshot CRDs | Pre-installed (OCP 4.4+) | Must install manually |
| Snapshot controller | Pre-installed (OCP 4.4+) | Must install manually |
| CLI | `oc` | `kubectl` |
| Security | SCCs (auto-managed by operator) | No SCCs needed |
| Container images | Same | Same (quay.io) |
| Secret, StorageClass, CSM CR | Identical | Identical |
| Test pod image | `ubi9/ubi-minimal` | `busybox` (or any image) |

The manifests (Secret, StorageClass, ContainerStorageModule CR) are **identical**.
The only extra work on vanilla Kubernetes is installing the VolumeSnapshot CRDs,
snapshot-controller, and the CSM Operator itself.

---

## Prerequisites

- Kubernetes 1.28+ cluster
- `kubectl` configured with cluster-admin access
- `git` available on your workstation
- Helm 3.x (if using Option B)
- Network connectivity: worker nodes must reach PowerScale on:
  - PAPI port (8080) from controller pods
  - NFS port (2049) from all worker nodes to SmartConnect IPs

---

## Step 1: Install VolumeSnapshot CRDs and Snapshot Controller

OpenShift ships these out of the box. On vanilla Kubernetes you must install
them yourself. This is a one-time cluster-wide operation.

```bash
# Clone the external-snapshotter repository
git clone https://github.com/kubernetes-csi/external-snapshotter.git
cd external-snapshotter
git checkout v8.1.0

# Install the VolumeSnapshot CRDs
kubectl kustomize client/config/crd | kubectl create -f -

# Install the snapshot controller in kube-system
kubectl -n kube-system kustomize deploy/kubernetes/snapshot-controller | kubectl create -f -

cd ..
```

Verify:

```bash
# CRDs should exist
kubectl get crd | grep volumesnapshot

# Snapshot controller should be running
kubectl get pods -n kube-system | grep snapshot-controller
```

Expected CRDs:
```
volumesnapshotclasses.snapshot.storage.k8s.io
volumesnapshotcontents.snapshot.storage.k8s.io
volumesnapshots.snapshot.storage.k8s.io
```

---

## Step 2: Install the CSI Driver

Choose ONE of the two options below.

### Option A: CSM Operator (same approach as OpenShift)

Install the operator, then apply the ContainerStorageModule CR.

```bash
# Clone the CSM operator
git clone -b v2.16.0 https://github.com/dell/csm-operator.git
cd csm-operator

# Install the operator (creates dell-csm-operator namespace)
bash scripts/install.sh

cd ..
```

Verify operator is running:

```bash
kubectl get pods -n dell-csm-operator
```

Then continue to Step 3 (create namespace, secrets) and apply
`03-csm-powerscale.yaml` in Step 5.

### Option B: Helm (Dell's recommended approach for non-OpenShift)

Install the CSI driver directly via Helm, without the operator.

```bash
# Clone the CSI PowerScale driver repo
git clone -b v2.13.0 https://github.com/dell/csi-powerscale.git
cd csi-powerscale
```

Create your values file (see Step 3-4 for secrets first, then):

```bash
# Download the values template
wget -O my-isilon-settings.yaml \
  https://raw.githubusercontent.com/dell/helm-charts/main/charts/csi-isilon/values.yaml

# Edit my-isilon-settings.yaml with your settings:
#   - Set controller.replicas to 2
#   - Set ISI_SKIP_CERTIFICATE_VALIDATION as needed
#   - Set ISI_QUOTA_ENABLED, ISI_ACCESS_ZONE, ISI_VOLUME_PATH_PERMISSIONS
#   - Adjust image tags if needed

# Install using Dell's installer script
bash dell-csi-helm-installer/csi-install.sh \
  --namespace isilon \
  --values my-isilon-settings.yaml
```

If using Helm directly instead of the Dell script:

```bash
helm install isilon dell/csi-isilon \
  --namespace isilon \
  --values my-isilon-settings.yaml
```

If you use Option B (Helm), skip `03-csm-powerscale.yaml` — Helm deploys
the driver directly without a ContainerStorageModule CR.

---

## Step 3: Create the Namespace

```bash
kubectl apply -f 00-namespace.yaml
```

---

## Step 4: Create Secrets

Edit `01-secret-isilon-creds.yaml` with your actual PowerScale values:

| Field | Value |
|-------|-------|
| clusterName | Logical name (e.g. "my-powerscale") |
| username | PAPI user |
| password | PAPI password |
| endpoint | PAPI management FQDN/IP |
| endpointPort | PAPI port (default 8080) |

```bash
kubectl apply -f 01-secret-isilon-creds.yaml
kubectl apply -f 02-secret-isilon-certs.yaml
```

---

## Step 5: Deploy the CSI Driver

### If you chose Option A (CSM Operator):

```bash
kubectl apply -f 03-csm-powerscale.yaml
```

### If you chose Option B (Helm):

You already installed it in Step 2B. Skip this file.

---

Wait for driver pods to be ready:

```bash
# Controller pods (2 replicas)
kubectl get pods -n isilon -l app=isilon-controller

# Node pods (one per worker node)
kubectl get pods -n isilon -l app=isilon-node

# Wait
kubectl wait --for=condition=Ready pods -l app=isilon-controller -n isilon --timeout=300s
kubectl wait --for=condition=Ready pods -l app=isilon-node -n isilon --timeout=300s
```

Verify the CSIDriver object was registered:

```bash
kubectl get csidriver csi-isilon.dellemc.com
```

---

## Step 6: Create StorageClasses for Each Access Zone

Edit the StorageClass files with your actual values:

| Field | StorageClass AZ1 | StorageClass AZ2 |
|-------|-----------------|-----------------|
| AccessZone | Zone name in OneFS | Zone name in OneFS |
| IsiPath | Volume base path for AZ1 | Volume base path for AZ2 |
| AzServiceIP | SmartConnect FQDN for AZ1 | SmartConnect FQDN for AZ2 |
| ClusterName | Must match secret entry | Must match secret entry |

```bash
kubectl apply -f 04-storageclass-az1.yaml
kubectl apply -f 05-storageclass-az2.yaml
```

Verify:

```bash
kubectl get sc | grep powerscale
```

---

## Step 7: (Optional) Create VolumeSnapshotClasses

```bash
kubectl apply -f 06-volumesnapshotclass.yaml
```

---

## Step 8: Test - Create PVCs

```bash
kubectl apply -f 07-test-pvc-az1.yaml
kubectl apply -f 08-test-pvc-az2.yaml
```

Verify both PVCs become Bound:

```bash
kubectl get pvc test-pvc-az1 test-pvc-az2
```

If a PVC is stuck in Pending:

```bash
kubectl describe pvc test-pvc-az1
kubectl logs -l app=isilon-controller -n isilon -c driver --tail=50
```

---

## Step 9: Test - Deploy a Pod

```bash
kubectl apply -f 09-test-pod.yaml
```

Wait and verify:

```bash
kubectl wait --for=condition=Ready pod/test-powerscale --timeout=120s

# Check both volumes are mounted
kubectl exec test-powerscale -- df -h /mnt/az1 /mnt/az2

# Write and read test files
kubectl exec test-powerscale -- sh -c "echo 'az1 test' > /mnt/az1/hello.txt"
kubectl exec test-powerscale -- sh -c "echo 'az2 test' > /mnt/az2/hello.txt"
kubectl exec test-powerscale -- cat /mnt/az1/hello.txt
kubectl exec test-powerscale -- cat /mnt/az2/hello.txt
```

---

## Step 10: Verify on PowerScale

On the PowerScale CLI or web UI:

```bash
ls /ifs/data/az1/csi/
ls /ifs/data/az2/csi/
isi nfs exports list --zone=az1
isi nfs exports list --zone=az2
```

---

## Architecture

```
                   Vanilla Kubernetes Cluster
  ┌─────────────────────────────────────────────────────┐
  │                                                     │
  │  [dell-csm-operator namespace]  (Option A only)     │
  │    └─ CSM Operator pod                              │
  │                                                     │
  │  [isilon namespace]                                 │
  │    ├─ isilon-controller (2 replicas)                │
  │    │   └─ driver + provisioner + snapshotter        │
  │    └─ isilon-node (DaemonSet, 1 per worker)         │
  │        └─ driver + registrar                        │
  │                                                     │
  │  [kube-system namespace]                            │
  │    └─ snapshot-controller (manually installed)      │
  │                                                     │
  │  StorageClass: powerscale-az1 ──────────────────────┼──► PowerScale AZ1
  │  StorageClass: powerscale-az2 ──────────────────────┼──► PowerScale AZ2
  └─────────────────────────────────────────────────────┘
```

---

## Cleanup

```bash
# Test resources
kubectl delete pod test-powerscale
kubectl delete pvc test-pvc-az1 test-pvc-az2

# StorageClasses and SnapshotClasses
kubectl delete sc powerscale-az1 powerscale-az2
kubectl delete volumesnapshotclass powerscale-az1-snapclass powerscale-az2-snapclass

# CSI driver (Option A)
kubectl delete containerstoragemodule isilon -n isilon

# OR CSI driver (Option B - Helm)
# bash dell-csi-helm-installer/csi-uninstall.sh --namespace isilon
# OR: helm uninstall isilon -n isilon

# Secrets and namespace
kubectl delete secret isilon-creds isilon-certs-0 -n isilon
kubectl delete namespace isilon

# CSM Operator (Option A only)
# cd csm-operator && bash scripts/uninstall.sh

# Snapshot controller and CRDs (cluster-wide, only if no other CSI drivers need them)
# kubectl -n kube-system kustomize deploy/kubernetes/snapshot-controller | kubectl delete -f -
# kubectl kustomize client/config/crd | kubectl delete -f -
```
