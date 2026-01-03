# Storage Labs (CKA)

These drills align to `docs\04-Storage\README.md`.

## Rules (simulate exam conditions)
- Timebox each scenario (**10–15 minutes**).
- Always read events: `kubectl describe pvc` and `kubectl describe pod`.

---

## Setup namespace
```sh
kubectl create ns storage
```

---

## Scenario 1 — Create a PVC and mount it into a pod

### Goal
Create a PVC and mount it at `/data`.

### Steps
```sh
# Pick a StorageClass name that exists in your cluster
kubectl get sc

cat <<'YAML' | kubectl -n storage apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 1Gi
  # storageClassName: <your-sc>   # uncomment if your cluster has no default SC
YAML

cat <<'YAML' | kubectl -n storage apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: app
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh","-c","echo hello > /data/hello.txt; cat /data/hello.txt; sleep 3600"]
    volumeMounts:
    - name: v
      mountPath: /data
  volumes:
  - name: v
    persistentVolumeClaim:
      claimName: data
YAML
```

### Verify
```sh
kubectl -n storage get pvc,pod
kubectl -n storage describe pvc data
kubectl -n storage logs app
kubectl -n storage exec app -- sh -c 'ls -l /data && cat /data/hello.txt'
```

### Expected Output
```
NAME                     STATUS   VOLUME             CAPACITY   ACCESS MODES
pvc/data                 Bound    pv-xxxxxx          1Gi        RWO

NAME      READY   STATUS    RESTARTS   AGE
pod/app   1/1     Running   0          10s

# Logs:
hello

# Exec output:
total 4
-rw-r--r-- 1 root root 6 Dec 28 12:30 hello.txt
hello
```

### Success Criteria
- PVC status: `Bound` (not `Pending`)
- Pod status: `Running` (not `ContainerCreating`)
- File written to mount point and readable

### Common Issues
- **PVC Pending**: No StorageClass or default SC not configured
- **Pod stuck**: Wrong `claimName` in volumeMounts

---

## Scenario 2 — Pending PVC diagnosis (no StorageClass)

### Goal
Create a PVC that will likely stay Pending, then diagnose why.

### Steps
```sh
cat <<'YAML' | kubectl -n storage apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pending
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 1Gi
  storageClassName: does-not-exist
YAML
```

### Diagnose
```sh
kubectl -n storage describe pvc pending
kubectl get sc
kubectl get pv
```

### Expected Diagnosis
```
# describe pvc shows:
Status: Pending
Events:
  Type     Reason                Age               From                         Message
  ----     ------                ----              ----                         -------
  Warning  ProvisioningFailed    2m                persistentvolume-controller  no provisioner found for "does-not-exist"

# get sc returns storage classes that DO exist
kubectl get sc
NAME     PROVISIONER             RECLAIM POLICY   DEFAULT

# get pv shows available PVs (none matching)
```

### Fix
```sh
# Option 1: Use existing StorageClass
kubectl -n storage patch pvc pending -p '{"spec":{"storageClassName":"default"}}'

# Option 2: Check what the default SC is
kubectl get sc | grep true
# Then update PVC to reference it

# Option 3: Create a simple local StorageClass
cat <<'YAML' | kubectl apply -f -
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: simple-local
provisioner: kubernetes.io/no-provisioner
YAML
```

### Verify Fix
```sh
kubectl -n storage get pvc pending
# Status should change to Bound (or stay Pending if using no-provisioner)
```

### Lesson
- StorageClass must exist before creating PVC
- Default SC is used if none specified (check with `kubectl get sc`)
- PVC stays Pending if provisioner doesn't exist

---

## Scenario 3 — Pod stuck mounting a PVC (wrong claimName)

### Goal
Fix a pod stuck due to a bad PVC reference.

### Create broken pod
```sh
cat <<'YAML' | kubectl -n storage apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: bad-mount
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh","-c","sleep 3600"]
    volumeMounts:
    - name: v
      mountPath: /data
  volumes:
  - name: v
    persistentVolumeClaim:
      claimName: does-not-exist
YAML
```

### Evidence
```sh
kubectl -n storage describe pod bad-mount
# Look for "Unable to attach or mount volumes" errors

kubectl -n storage get events --sort-by=.metadata.creationTimestamp
# Events show mount failures
```

### Expected Events
```
Type     Reason             Age                From               Message
----     ------             ----               ----               -------
Normal   Scheduled          5m                 default-scheduler  Successfully assigned...
Warning  FailedAttachVolume 4m                 attachdetach-...   AttachVolume.Attach... persistentvolumeclaim "does-not-exist" not found
```

### Fix
```sh
# Check which PVC names exist
kubectl -n storage get pvc

# Update the pod to reference an existing PVC
kubectl -n storage patch pod bad-mount -p '{"spec":{"volumes":[{"name":"v","persistentVolumeClaim":{"claimName":"data"}}]}}'

# Or delete and recreate with correct claimName
kubectl -n storage delete pod bad-mount
# Then recreate with claimName: data
```

### Verify Fix
```sh
kubectl -n storage get pod bad-mount
# Should show Running and 1/1 Ready

kubectl -n storage describe pod bad-mount
# Events should show successful mounting
```

### Lesson
- Pod gets stuck `ContainerCreating` when PVC doesn't exist
- Always verify PVC name matches: `kubectl get pvc`
- Events are crucial for diagnosing mount failures

---

## Cleanup
```sh
kubectl delete ns storage
```
