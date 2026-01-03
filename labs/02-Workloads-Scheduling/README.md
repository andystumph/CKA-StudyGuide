# Workloads & Scheduling Labs (CKA)

These drills align to `docs\02-Workloads-Scheduling\README.md`.

## Rules (simulate exam conditions)
- Timebox each scenario (**10–15 minutes**).
- Prefer: imperative command → `--dry-run=client -o yaml` → edit → apply.
- Verify after every change.

---

## Setup namespace
```sh
kubectl create ns ws
```

---

## Scenario 1 — Deployment rollout + rollback

### Goal
Perform a rollout to a bad image, observe failure, then rollback.

### Steps
```sh
kubectl -n ws create deploy web --image=nginx:1.27
kubectl -n ws scale deploy web --replicas=3
kubectl -n ws rollout status deploy/web

# Break it
kubectl -n ws set image deploy/web nginx=nginx:does-not-exist
kubectl -n ws rollout status deploy/web

# Rollback
kubectl -n ws rollout undo deploy/web
kubectl -n ws rollout status deploy/web
```

### Verify
```sh
kubectl -n ws get pods
kubectl -n ws rollout history deploy/web
kubectl -n ws get rs
```

### Expected Output Sequence
**Step 1 - Initial deployment:**
```
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
web    1/1     1            1           10s
```

**Step 2 - After bad image (should hang):**
```
# Some pods still Running on old image, new ones failing to pull
web    0/1     1            0           15s
```

**Step 3 - After rollback:**
```
# Returns to working version
web    1/1     1            1           20s
```

**Rollout history:**
```
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

### Success Criteria
- First rollout completes successfully
- Bad image causes pods to fail/stay pending
- Rollback returns to previous working version
- Pod goes from `CrashLoopBackOff`/`ImagePullBackOff` back to `Running`

---

## Scenario 2 — ConfigMap via env and verify inside pod

### Goal
Inject config via ConfigMap and verify the env var is present.

### Steps
```sh
kubectl -n ws create configmap app-cm --from-literal=LOG_LEVEL=debug

cat <<'YAML' | kubectl -n ws apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: cm-env
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh","-c","env | sort; sleep 3600"]
    envFrom:
    - configMapRef:
        name: app-cm
YAML
```

### Verify
```sh
kubectl -n ws exec cm-env -- sh -c 'echo $LOG_LEVEL'
kubectl -n ws exec cm-env -- env | grep LOG_LEVEL
kubectl -n ws logs cm-env
```

### Expected Output
```
debug

LOG_LEVEL=debug

LOG_LEVEL=debug
APP_ENV=production
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
...
```

### Success Criteria
- `echo $LOG_LEVEL` returns `debug`
- Env var is injected into container
- Pod is `Running` and logs show sorted environment

### Common Issues
- **Pod CrashLoopBackOff**: ConfigMap might not exist (check `kubectl get cm`)
- **Empty output**: Pod might not be Running (verify with `kubectl get pods`)

---

## Scenario 3 — Secret mount as a file

### Goal
Mount a Secret as a file and verify the content.

### Steps
```sh
kubectl -n ws create secret generic db-secret --from-literal=password='p@ss'

cat <<'YAML' | kubectl -n ws apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: secret-vol
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh","-c","cat /secrets/password; sleep 3600"]
    volumeMounts:
    - name: s
      mountPath: /secrets
      readOnly: true
  volumes:
  - name: s
    secret:
      secretName: db-secret
YAML
```

### Verify
```sh
kubectl -n ws logs secret-vol
kubectl -n ws exec secret-vol -- ls -l /secrets/
kubectl -n ws exec secret-vol -- cat /secrets/password
```

### Expected Output
```
p@ss

total 4
-rw-r--r-- 1 root root 5 Dec 28 12:30 password
-rw-r--r-- 1 root root 8 Dec 28 12:30 username

p@ss
dbuser
```

### Success Criteria
- Secret files are mounted at `/secrets`
- Files are readable by the container
- Password file contains the secret value from Secret
- Pod logs show the password output

### Common Issues
- **Mount point empty**: Secret name mismatch (verify with `kubectl get secrets`)
- **Permission denied**: Volume mount syntax error (check `volumeMounts` vs `volumes`)

---

## Scenario 4 — FailedScheduling (taint/toleration)

### Goal
Taint a node, then schedule a pod there using a toleration.

### Steps
```sh
# Pick a node
kubectl get nodes

# Taint it
kubectl taint nodes <node> dedicated=ckalab:NoSchedule

# Pod without toleration should stay Pending
cat <<'YAML' | kubectl -n ws apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: no-toleration
spec:
  containers:
  - name: app
    image: nginx:1.27
YAML

kubectl -n ws describe pod no-toleration

# Pod WITH toleration should schedule
cat <<'YAML' | kubectl -n ws apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: with-toleration
spec:
  tolerations:
  - key: dedicated
    operator: Equal
    value: ckalab
    effect: NoSchedule
  containers:
  - name: app
    image: nginx:1.27
YAML
```

### Verify
```sh
kubectl -n ws get pods -o wide
```

---

## Scenario 5 — Node selection (label + nodeSelector)

### Goal
Label a node and force a pod onto it.

### Steps
```sh
kubectl label node <node> disk=ssd

cat <<'YAML' | kubectl -n ws apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: node-selected
spec:
  nodeSelector:
    disk: ssd
  containers:
  - name: app
    image: nginx:1.27
YAML
```

### Verify
```sh
kubectl -n ws get pod node-selected -o wide
```

---

## Optional Scenario 6 — HPA (only if metrics are available)

### Goal
Create an HPA and inspect it.

```sh
kubectl -n ws autoscale deploy web --cpu-percent=50 --min=1 --max=5
kubectl -n ws get hpa
kubectl -n ws describe hpa web
```

---

## Cleanup
```sh
kubectl delete ns ws
kubectl taint nodes <node> dedicated=ckalab:NoSchedule-
kubectl label node <node> disk-
```
