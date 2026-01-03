# Storage (10%)

Source for competency names: Linux Foundation CKA page (curriculum).

## Competency map (use as a checklist)
- [ ] Understand StorageClasses and dynamic volume provisioning
- [ ] Understand volume mode, access modes, and reclaim policies
- [ ] Manage PersistentVolumes (PV) and PersistentVolumeClaims (PVC)
- [ ] Configure applications with persistent storage

---

## Baseline commands (memorize)
```sh
kubectl get sc
kubectl get pv
kubectl get pvc -A

kubectl describe pvc <pvc>
kubectl describe pv <pv>

kubectl describe pod <pod>   # volume mount/provision events show here
kubectl get events --sort-by=.metadata.creationTimestamp
```

---

## 1) PV/PVC binding (static vs dynamic)

### What to know
- **Dynamic provisioning**: PVC references a StorageClass (explicitly or via default SC) and the CSI provisioner creates a PV.
- **Static provisioning**: admin creates PV; PVC binds when it matches size/access/class/selector.

### Fast checks
```sh
kubectl get pvc
kubectl describe pvc <name>

kubectl get pv
kubectl describe pv <name>

kubectl get sc
```

### Worked Example: Static provisioning (pre-created PV)
```yaml
# First, create the PersistentVolume
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-local
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/data

---
# Then create the PersistentVolumeClaim
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 5Gi

---
# Use the PVC in a Pod
apiVersion: v1
kind: Pod
metadata:
  name: storage-pod
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "echo 'data' > /mnt/storage/file.txt; sleep 3600"]
    volumeMounts:
    - name: data
      mountPath: /mnt/storage
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: my-pvc
```

### Worked Example: Dynamic provisioning with StorageClass
```yaml
# Define a StorageClass
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: kubernetes.io/host-path
volumeBindingMode: WaitForFirstConsumer
parameters:
  type: pd-ssd

---
# Create a PVC that references the StorageClass
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
spec:
  storageClassName: fast-ssd
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi

---
# Use the PVC in a Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-with-storage
spec:
  replicas: 1
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: nginx:1.27
        volumeMounts:
        - name: data
          mountPath: /data
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: dynamic-pvc
```

---

## 2) StorageClasses & dynamic provisioning

### What to know
- StorageClass params are CSI-driver specific.
- `volumeBindingMode: WaitForFirstConsumer` delays binding until the pod is scheduled.

### Fast checks
```sh
kubectl get sc -o yaml
kubectl get pvc <name> -o yaml
```

Common failure patterns:
- No default StorageClass and PVC doesn’t specify one.
- Provisioner missing/broken ⇒ PVC stays Pending.

---

## 3) Access modes / volume mode / reclaim policy

### High-yield reminders
- Access modes: **RWO / ROX / RWX** (driver-dependent)
- Volume mode: **Filesystem** (default) vs **Block**
- Reclaim policy (PV): **Delete** vs **Retain**

What shows up on the exam:
- “Why is this PVC Pending?” (mismatch)
- “Mount this PVC into a pod.”

---

## 4) PVC Pending diagnosis playbook

### Fast path
1. Describe the PVC (events)
2. Check StorageClass (exists? default?)
3. Check PVs (any matches?)
4. If `WaitForFirstConsumer`, create the pod and check scheduling events

Commands:
```sh
kubectl describe pvc <pvc>
kubectl get sc
kubectl describe sc <sc>

kubectl get pv
kubectl describe pv <pv>

kubectl describe pod <pod>
```

### Worked Example: Troubleshooting a Pending PVC
```yaml
# Common Issue 1: No StorageClass specified and no default SC
# Solution: Create a default StorageClass or reference one explicitly

apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: default-storage
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: kubernetes.io/host-path

---
# Common Issue 2: PVC size doesn't match available PV
# Solution: Create PVC with size that matches available PV

apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: correct-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: default-storage
  resources:
    requests:
      storage: 5Gi  # Must match or be less than PV size

---
# Common Issue 3: Access mode mismatch
# Solution: Ensure accessModes match between PV and PVC

apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-correct
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce   # Must match PVC
    - ReadOnlyMany
  persistentVolumeReclaimPolicy: Delete
  hostPath:
    path: /data
```

**Diagnostic commands:**
```sh
# Check if PVC is Pending
kubectl get pvc my-pvc
# Expected: if Pending, describe for details
kubectl describe pvc my-pvc

# Check if default StorageClass exists
kubectl get sc
# If none marked as default, one must be specified in PVC

# Check available PVs
kubectl get pv
# Look for matching size, access modes, and class
```

---

## 5) Pod mount failures playbook

### Symptoms
- Pod stuck `ContainerCreating`
- Events show mount/provision errors

### Fast path
```sh
kubectl describe pod <pod>
kubectl describe pvc <pvc>

kubectl get events --sort-by=.metadata.creationTimestamp
```

Common causes:
- Wrong claim name
- PVC not bound yet
- CSI driver/node plugin issues

---

## Exam-style timed scenarios (10–15 min each)
1. Create a PVC and mount it into a pod at `/data`.
2. Diagnose a Pending PVC (no SC / wrong SC / no matching PV).
3. Fix a pod stuck mounting a volume by reading events.

See also: `labs\\04-Storage\\README.md`.

---

## Review checklist (weekly)
- [ ] PVC Pending: `describe pvc` → check SC/default SC → check PV matches.
- [ ] Mount failures: `describe pod` + events; confirm claimName + bound PVC.
- [ ] Know the meanings: RWO/RWX, Delete vs Retain, Filesystem vs Block.
- [ ] Be able to mount a PVC into a pod quickly.
