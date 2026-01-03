# Workloads & Scheduling (15%)

Source for competency names: Linux Foundation CKA page (curriculum).

## Competency map (use as a checklist)
- [ ] Understand application deployments and how to perform rolling updates and rollbacks
- [ ] Use ConfigMaps and Secrets to configure applications
- [ ] Configure workload autoscaling
- [ ] Understand primitives for robust, self-healing deployments (Deployment/ReplicaSet/StatefulSet/DaemonSet/Jobs)
- [ ] Configure pod scheduling (resource limits, node affinity, taints/tolerations)

---

## Baseline commands (memorize)
```sh
kubectl get deploy,rs,po -o wide
kubectl describe deploy <deploy>
kubectl rollout status deploy/<deploy>
kubectl rollout history deploy/<deploy>

kubectl get cm,secret
kubectl describe cm <cm>

kubectl get nodes -o wide
kubectl describe pod <pod>   # FailedScheduling events
```

---

## 1) Deployments: rolling updates & rollbacks

### Fast path
```sh
kubectl create deploy web --image=nginx:1.27
kubectl scale deploy web --replicas=3

kubectl set image deploy/web nginx=nginx:1.28
kubectl rollout status deploy/web
kubectl rollout history deploy/web

kubectl rollout undo deploy/web
kubectl rollout status deploy/web
```

### Failure playbook
If rollout hangs/fails:
```sh
kubectl describe deploy web
kubectl get rs
kubectl describe pod <pod>
kubectl logs <pod> --previous
```

### Worked Example: Deployment with rolling update
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx:1.27
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 256Mi
```

**Update image:** `kubectl set image deploy/web nginx=nginx:1.28`

---

## 2) ConfigMaps & Secrets (common exam patterns)

### Patterns to know
- Env vars: `envFrom` / `valueFrom`
- Files: mount as a volume

### Commands
```sh
kubectl create configmap app-cm --from-literal=LOG_LEVEL=debug
kubectl create secret generic db-secret --from-literal=password='p@ss'

kubectl get cm,secret
```

Pitfalls:
- Secrets in YAML are base64-encoded.
- Pod won't start if you reference a missing key/name (check events).

### Worked Example: ConfigMap via environment variables
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-cm
data:
  LOG_LEVEL: debug
  APP_ENV: production

---
apiVersion: v1
kind: Pod
metadata:
  name: app-with-config
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "env | grep APP; sleep 3600"]
    envFrom:
    - configMapRef:
        name: app-cm
```

### Worked Example: Secret mounted as a volume
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:
  password: "p@ssw0rd"
  username: "dbuser"

---
apiVersion: v1
kind: Pod
metadata:
  name: app-with-secret
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "cat /secrets/password; sleep 3600"]
    volumeMounts:
    - name: secret-vol
      mountPath: /secrets
      readOnly: true
  volumes:
  - name: secret-vol
    secret:
      secretName: db-secret
```

---

## 3) Autoscaling (HPA)

### What to know
- HPA needs metrics (often metrics-server). In the exam, you may still be asked to create/inspect it.

### Commands
```sh
kubectl autoscale deploy web --cpu-percent=50 --min=1 --max=5
kubectl get hpa
kubectl describe hpa web
```

---

## 4) Workload primitives (when to use what)
- **Deployment**: stateless replicas, rolling updates
- **StatefulSet**: stable identity + ordered rollout + storage patterns
- **DaemonSet**: one pod per node (agents)
- **Job/CronJob**: run to completion / scheduled

Fast list:
```sh
kubectl get deploy,rs,sts,ds,job,cronjob
```

---

## 5) Scheduling controls (playbooks)

### A) Requests/limits
- Requests affect scheduling; limits cap usage.

### B) Node selection
- `nodeSelector` (simple)
- `nodeAffinity` (flexible)

### C) Taints & tolerations
- Taint blocks scheduling by default; toleration opts-in.

### Debug Pending pods
```sh
kubectl describe pod <pod>   # look for FailedScheduling
kubectl get nodes -o wide
```

### Worked Example: Node selector with resource requests
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: disk-intensive
spec:
  nodeSelector:
    disk: ssd
  containers:
  - name: app
    image: nginx:1.27
    resources:
      requests:
        cpu: 500m
        memory: 512Mi
      limits:
        cpu: 1
        memory: 1Gi
```

### Worked Example: Taints and tolerations
```yaml
# Apply to a node first:
# kubectl taint nodes <node> dedicated=ckalab:NoSchedule

apiVersion: v1
kind: Pod
metadata:
  name: tainted-pod
spec:
  tolerations:
  - key: dedicated
    operator: Equal
    value: ckalab
    effect: NoSchedule
  containers:
  - name: app
    image: nginx:1.27
```

### Worked Example: Node affinity (advanced scheduling)
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: affinity-pod
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: disk
            operator: In
            values:
            - ssd
            - nvme
  containers:
  - name: app
    image: nginx:1.27
```

---

## Exam-style timed scenarios (10–15 min each)
1. Roll out a bad image, observe failure, rollback.
2. Inject config via ConfigMap env and verify inside a pod.
3. Mount a Secret as a file and verify content.
4. Fix a Pending pod caused by taints/tolerations.
5. Force a pod onto a labeled node.

See also: `labs\\02-Workloads-Scheduling\\README.md`.

---

## Review checklist (weekly)
- [ ] Deployment rollouts: `set image`, `rollout status/history/undo`.
- [ ] Probes/resources: know where failures show up (events) and common misconfigs.
- [ ] ConfigMaps/Secrets: env + volume patterns; verify inside pod.
- [ ] Scheduling: diagnose Pending pods (requests, taints/tolerations, selectors/affinity).
- [ ] HPA: be able to create/inspect even if metrics are limited.
