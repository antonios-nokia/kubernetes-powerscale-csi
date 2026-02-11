# Testing Dell CSI PowerScale on Vanilla Kubernetes

## Prerequisites

Ensure driver pods are healthy:

```bash
kubectl get pods -n isilon
kubectl get csidriver csi-isilon.dellemc.com
kubectl get sc | grep powerscale
```

---

## 1. Verify Driver Health

```bash
# Controller pods should be Running with all containers Ready
kubectl get pods -n isilon -l app=isilon-controller

# Node pods should be Running on every worker
kubectl get pods -n isilon -l app=isilon-node -o wide

# Verify the CSIDriver is registered
kubectl get csidriver csi-isilon.dellemc.com -o yaml
```

---

## 2. Test PVC Provisioning - Access Zone 1

```bash
kubectl apply -f 07-test-pvc-az1.yaml

# Watch until Bound
kubectl get pvc test-pvc-az1 -w
```

Expected: STATUS = `Bound` within a few seconds.

If Pending, debug:
```bash
kubectl describe pvc test-pvc-az1
kubectl logs -l app=isilon-controller -n isilon -c driver --tail=50
```

---

## 3. Test PVC Provisioning - Access Zone 2

```bash
kubectl apply -f 08-test-pvc-az2.yaml

kubectl get pvc test-pvc-az2 -w
```

---

## 4. Test Pod Mount with Both Zones

```bash
kubectl apply -f 09-test-pod.yaml

kubectl wait --for=condition=Ready pod/test-powerscale --timeout=120s
```

### Verify mounts exist

```bash
kubectl exec test-powerscale -- df -h /mnt/az1 /mnt/az2
```

### Write and read test

```bash
# Write
kubectl exec test-powerscale -- sh -c "echo 'hello from az1' > /mnt/az1/test.txt"
kubectl exec test-powerscale -- sh -c "echo 'hello from az2' > /mnt/az2/test.txt"

# Read
kubectl exec test-powerscale -- cat /mnt/az1/test.txt
kubectl exec test-powerscale -- cat /mnt/az2/test.txt
```

### Verify RWX - scale to multiple pods

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: test-powerscale-2
  namespace: default
spec:
  containers:
    - name: test
      image: busybox:latest
      command: ["sleep", "infinity"]
      volumeMounts:
        - name: data-az1
          mountPath: /mnt/az1
        - name: data-az2
          mountPath: /mnt/az2
  volumes:
    - name: data-az1
      persistentVolumeClaim:
        claimName: test-pvc-az1
    - name: data-az2
      persistentVolumeClaim:
        claimName: test-pvc-az2
EOF

kubectl wait --for=condition=Ready pod/test-powerscale-2 --timeout=120s

# Verify the first pod's files are visible from the second pod
kubectl exec test-powerscale-2 -- cat /mnt/az1/test.txt
kubectl exec test-powerscale-2 -- cat /mnt/az2/test.txt
```

---

## 5. Test Volume Expansion

```bash
kubectl patch pvc test-pvc-az1 -p '{"spec":{"resources":{"requests":{"storage":"10Gi"}}}}'

kubectl get pvc test-pvc-az1 -w
```

---

## 6. Test Volume Snapshot

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: test-snap-az1
  namespace: default
spec:
  volumeSnapshotClassName: powerscale-az1-snapclass
  source:
    persistentVolumeClaimName: test-pvc-az1
EOF

kubectl get volumesnapshot test-snap-az1 -w
```

Expected: `READYTOUSE = true`

### Restore from snapshot

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: restored-from-snap-az1
  namespace: default
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 5Gi
  storageClassName: powerscale-az1
  dataSource:
    name: test-snap-az1
    kind: VolumeSnapshot
    apiGroup: snapshot.storage.k8s.io
EOF

kubectl get pvc restored-from-snap-az1 -w
```

---

## 7. Verify on PowerScale

```bash
ls /ifs/data/az1/csi/
ls /ifs/data/az2/csi/
isi nfs exports list --zone=az1
isi nfs exports list --zone=az2
isi quota quotas list --path=/ifs/data/az1/csi
```

---

## Cleanup

```bash
kubectl delete pod test-powerscale test-powerscale-2
kubectl delete pvc test-pvc-az1 test-pvc-az2 restored-from-snap-az1
kubectl delete volumesnapshot test-snap-az1
```
