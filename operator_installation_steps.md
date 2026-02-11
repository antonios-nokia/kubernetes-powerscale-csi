# CSM Operator Installation Steps: Dell CSI PowerScale on Vanilla Kubernetes

## Prerequisites

- Kubernetes 1.28+ cluster
- `kubectl` configured with cluster-admin access
- `git` available on your workstation
- Network connectivity from worker nodes to PowerScale:
  - PAPI port (8080) for controller pods
  - NFS port (2049) for all worker nodes to SmartConnect IPs

---

## Step 1: Install VolumeSnapshot CRDs and Snapshot Controller

Skip this step if already installed in your cluster.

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

## Step 2: Install the CSM Operator

```bash
git clone -b v2.16.0 https://github.com/dell/csm-operator.git
cd csm-operator

# Install the operator (creates dell-csm-operator namespace automatically)
bash scripts/install.sh

cd ..
```

Verify the operator is running:

```bash
kubectl get pods -n dell-csm-operator
```

Expected output:

```
NAME                                READY   STATUS    RESTARTS   AGE
dell-csm-operator-xxxxxxxxx-xxxxx  1/1     Running   0          30s
```

Verify the CRD was registered:

```bash
kubectl get crd | grep containerstoragemodules
```

---

## Step 3: Create Namespace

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

## Step 5: Deploy the CSI Driver via ContainerStorageModule CR

Review `03-csm-powerscale.yaml` and adjust env vars if needed:

| Env Var | Purpose | Default |
|---------|---------|---------|
| X_CSI_ISI_PORT | PAPI port | 8080 |
| X_CSI_ISI_PATH | Default volume base path | /ifs/data/csi |
| X_CSI_ISI_SKIP_CERTIFICATE_VALIDATION | Skip TLS check | true |
| X_CSI_ISI_QUOTA_ENABLED | Enforce quotas | true |
| X_CSI_ISI_ACCESS_ZONE | Default access zone | System |
| X_CSI_ISI_VOLUME_PATH_PERMISSIONS | Directory permissions | 0777 |

```bash
kubectl apply -f 03-csm-powerscale.yaml
```

---

## Step 6: Wait for Driver Pods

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

## Step 7: Create StorageClasses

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

## Step 8: (Optional) Create VolumeSnapshotClasses

```bash
kubectl apply -f 06-volumesnapshotclass.yaml
```

---

## Step 9: Verify the Full Stack

```bash
echo "=== CSM Operator ==="
kubectl get pods -n dell-csm-operator

echo "=== CSI Driver ==="
kubectl get csidriver csi-isilon.dellemc.com

echo "=== Driver Pods ==="
kubectl get pods -n isilon

echo "=== ContainerStorageModule ==="
kubectl get containerstoragemodule -n isilon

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

Edit `03-csm-powerscale.yaml` with the new version and re-apply:

```bash
# Update spec.version in the CR, then:
kubectl apply -f 03-csm-powerscale.yaml
```

The operator detects the change and rolls out the new driver version
automatically.

---

## Uninstall

```bash
# Remove StorageClasses
kubectl delete sc powerscale-az1 powerscale-az2
kubectl delete volumesnapshotclass powerscale-az1-snapclass powerscale-az2-snapclass

# Remove the CSI driver (operator handles teardown)
kubectl delete containerstoragemodule isilon -n isilon

# Remove secrets and namespace
kubectl delete secret isilon-creds isilon-certs-0 -n isilon
kubectl delete namespace isilon

# Remove the CSM operator
cd csm-operator
bash scripts/uninstall.sh
cd ..

# (Optional) Remove snapshot controller and CRDs if no other CSI drivers need them
# cd external-snapshotter
# kubectl -n kube-system kustomize deploy/kubernetes/snapshot-controller | kubectl delete -f -
# kubectl kustomize client/config/crd | kubectl delete -f -
```

---

## Summary

```
Step 1: VolumeSnapshot CRDs + snapshot-controller   (one-time)
Step 2: CSM Operator install (git clone + install.sh)
Step 3: Namespace
Step 4: Secrets
Step 5: kubectl apply -f 03-csm-powerscale.yaml     ← deploys CSI driver
Step 6: Wait for pods
Step 7: StorageClasses                               ← one per access zone
Step 8: VolumeSnapshotClasses                        (optional)
Step 9: Verify
```

## Comparison with Helm Approach

```
                    Helm                          Operator
                    ────                          ────────
Install driver:     helm install                  kubectl apply -f 03-csm-powerscale.yaml
Config lives in:    my-isilon-values.yaml         03-csm-powerscale.yaml (env vars in CR)
Upgrade driver:     helm upgrade                  edit CR + kubectl apply
Uninstall driver:   helm uninstall                kubectl delete containerstoragemodule
Extra component:    none                          CSM Operator pod in dell-csm-operator ns
Day-2 management:   manual                        operator reconciles desired state
```

The operator approach adds a running controller that watches your CR and
reconciles — if a driver pod is deleted it gets recreated, if you change
the CR the operator rolls out the change. Helm is fire-and-forget.
