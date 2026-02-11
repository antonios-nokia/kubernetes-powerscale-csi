# Helm Installation Steps: Dell CSI PowerScale on Vanilla Kubernetes

## Prerequisites

- Kubernetes 1.28+ cluster
- `kubectl` configured with cluster-admin access
- Helm 3.x installed
- `git` available on your workstation
- Network connectivity from worker nodes to PowerScale:
  - PAPI port (8080) for controller pods
  - NFS port (2049) for all worker nodes to SmartConnect IPs

---

## Step 1: Install VolumeSnapshot CRDs and Snapshot Controller

Skip this step if already installed in your cluster.
OpenShift has these pre-installed; vanilla Kubernetes does not.

```bash
git clone https://github.com/kubernetes-csi/external-snapshotter.git
cd external-snapshotter && git checkout v8.1.0

# Install CRDs
kubectl kustomize client/config/crd | kubectl create -f -

# Install snapshot controller
kubectl -n kube-system kustomize deploy/kubernetes/snapshot-controller | kubectl create -f -

cd ..
```

Verify:

```bash
kubectl get crd | grep volumesnapshot
kubectl get pods -n kube-system | grep snapshot-controller
```

---

## Step 2: Create Namespace

```bash
kubectl create namespace isilon
```

---

## Step 3: Create Secrets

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

## Step 4: Add Dell Helm Repository

```bash
helm repo add dell https://dell.github.io/helm-charts
helm repo update
```

Verify the chart is available:

```bash
helm search repo dell/csi-isilon
```

---

## Step 5: Download and Edit the Values File

```bash
helm show values dell/csi-isilon > my-isilon-values.yaml
```

Edit `my-isilon-values.yaml` with the following key fields:

```yaml
# Controller replica count
controller:
  replicas: 2

# PowerScale connection settings
isiPort: "8080"
isiPath: "/ifs/data/csi"
isiAccessZone: "System"
isiQuotaEnabled: true
isiAuthType: 0                         # 0 = basic auth

# TLS - set to false in production and provide real certs
isiSkipCertificateValidation: true

# Volume name prefix on PowerScale
volumeNamePrefix: "csipscale"

# Must match how many isilon-certs-N secrets you created
certSecretCount: 1
```

All other values can stay at their defaults. Do NOT set access zones
or SmartConnect IPs here — those are configured per-StorageClass.

---

## Step 6: Install the CSI Driver

```bash
helm install isilon dell/csi-isilon \
  --namespace isilon \
  --values my-isilon-values.yaml
```

---

## Step 7: Wait for Driver Pods

```bash
# Controller pods (2 replicas)
kubectl get pods -n isilon -l app=isilon-controller -w

# Node pods (one per worker)
kubectl get pods -n isilon -l app=isilon-node -w

# Or wait with timeout
kubectl wait --for=condition=Ready pods -l app=isilon-controller -n isilon --timeout=300s
kubectl wait --for=condition=Ready pods -l app=isilon-node -n isilon --timeout=300s
```

Verify the CSIDriver object was registered:

```bash
kubectl get csidriver csi-isilon.dellemc.com
```

---

## Step 8: Create StorageClasses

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

## Step 9: (Optional) Create VolumeSnapshotClasses

```bash
kubectl apply -f 06-volumesnapshotclass.yaml
```

---

## Step 10: Verify the Full Stack

```bash
echo "=== CSI Driver ==="
kubectl get csidriver csi-isilon.dellemc.com

echo "=== Driver Pods ==="
kubectl get pods -n isilon

echo "=== StorageClasses ==="
kubectl get sc | grep powerscale

echo "=== VolumeSnapshotClasses ==="
kubectl get volumesnapshotclass | grep powerscale
```

---

## Quick Smoke Test

```bash
# Create test PVCs
kubectl apply -f 07-test-pvc-az1.yaml
kubectl apply -f 08-test-pvc-az2.yaml

# Verify both become Bound
kubectl get pvc test-pvc-az1 test-pvc-az2

# Deploy test pod
kubectl apply -f 09-test-pod.yaml
kubectl wait --for=condition=Ready pod/test-powerscale --timeout=120s

# Write and read from both zones
kubectl exec test-powerscale -- sh -c "echo 'az1 works' > /mnt/az1/test.txt"
kubectl exec test-powerscale -- sh -c "echo 'az2 works' > /mnt/az2/test.txt"
kubectl exec test-powerscale -- cat /mnt/az1/test.txt
kubectl exec test-powerscale -- cat /mnt/az2/test.txt

# Cleanup test resources
kubectl delete pod test-powerscale
kubectl delete pvc test-pvc-az1 test-pvc-az2
```

---

## Upgrade the Driver

```bash
helm repo update
helm upgrade isilon dell/csi-isilon \
  --namespace isilon \
  --values my-isilon-values.yaml
```

---

## Uninstall

```bash
# Remove StorageClasses
kubectl delete sc powerscale-az1 powerscale-az2
kubectl delete volumesnapshotclass powerscale-az1-snapclass powerscale-az2-snapclass

# Uninstall the driver
helm uninstall isilon --namespace isilon

# Remove secrets and namespace
kubectl delete secret isilon-creds isilon-certs-0 -n isilon
kubectl delete namespace isilon

# (Optional) Remove snapshot controller and CRDs if no other CSI drivers need them
# kubectl -n kube-system kustomize deploy/kubernetes/snapshot-controller | kubectl delete -f -
# kubectl kustomize client/config/crd | kubectl delete -f -
```

---

## Summary

```
Step 1: VolumeSnapshot CRDs + snapshot-controller  (one-time)
Step 2: Namespace
Step 3: Secrets
Step 4: helm repo add
Step 5: Download + edit values file
Step 6: helm install                ← deploys CSI driver
Step 7: Wait for pods
Step 8: StorageClasses              ← one per access zone
Step 9: VolumeSnapshotClasses       (optional)
Step 10: Verify
```
