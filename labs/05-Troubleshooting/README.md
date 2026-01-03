# Troubleshooting Labs (CKA)

These are **break/fix** style drills aligned to `docs\05-Troubleshooting\README.md`.

## Rules (simulate exam conditions)
- Timebox each scenario (suggested: **10–15 minutes**).
- Don’t “recreate everything” — apply the **smallest fix**.
- Always prove the fix with an explicit verification step.

## Recommended setup
- Any cluster you can administer.
- Helpful aliases (optional):
  - `k=kubectl`
  - `kgp='kubectl get pods'`

---

## Scenario 1 — CrashLoopBackOff (bad command/args)
**Timebox:** 10 min

### Goal
Fix a crashing pod so it becomes **Running** and **Ready**.

### Create the broken workload
```sh
kubectl create ns tshoot

cat <<'YAML' | kubectl -n tshoot apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: crashy
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh","-c","exit 1"]
YAML
```

### What to do
- Use `describe` + `logs --previous` to identify the issue.
- Fix it by editing the Pod (or replacing it) to run a long-lived command.

### Verify
```sh
kubectl -n tshoot get pod crashy -o wide
kubectl -n tshoot describe pod crashy
kubectl -n tshoot logs crashy
kubectl -n tshoot logs crashy --previous
```

### Expected After Fix
```
NAME     READY   STATUS    RESTARTS   AGE
crashy   1/1     Running   0          2m

# describe shows:
State:      Running
Ready:      True

# logs shows no errors, command running
```

### Common Issues
- **Still restarting**: Command still exits (use `sleep 3600` or similar to keep alive)
- **CrashLoopBackOff persists**: Old logs show the original error (check with `--previous`)

---

## Scenario 2 — ImagePullBackOff (typo)
**Timebox:** 10 min

### Goal
Fix an ImagePullBackOff and get the pod Running.

### Create the broken workload
```sh
cat <<'YAML' | kubectl -n tshoot apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: badimage
spec:
  containers:
  - name: app
    image: nginx:does-not-exist
YAML
```

### What to do
- Use `kubectl describe pod badimage` and read the pull error.
- Fix the image tag to a valid one.

### Verify
```sh
kubectl -n tshoot get pod badimage
kubectl -n tshoot describe pod badimage
kubectl -n tshoot logs badimage
```

### Expected After Fix
```
NAME      READY   STATUS    RESTARTS   AGE
badimage  1/1     Running   0          1m

# describe shows no pull errors:
State:      Running
Ready:      True

# Events show successful pull:
Normal  Pulled  1m  kubelet  Successfully pulled image "nginx:1.27"
Normal  Created  1m  kubelet  Created container app
Normal  Started  1m  kubelet  Started container app
```

### Diagnostic Tips
- **ImagePullBackOff**: Image doesn't exist (wrong tag, wrong repo)
- **Always check**: `kubectl describe pod` shows the exact error message
- **Registry issues**: Private registries need imagePullSecrets

---

## Scenario 3 — Service has zero endpoints (selector mismatch)
**Timebox:** 15 min

### Goal
Make a Service route traffic to pods by fixing labels/selectors.

### Create the broken workload
```sh
cat <<'YAML' | kubectl -n tshoot apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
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
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: weeb  # <- wrong on purpose
  ports:
  - port: 80
    targetPort: 80
YAML
```

### What to do
- Confirm endpoints are empty.
- Fix the Service selector so it matches the pod labels.

### Verify
```sh
kubectl -n tshoot get pods --show-labels
kubectl -n tshoot get svc web -o yaml | grep -A 2 selector
kubectl -n tshoot get endpointslices -l kubernetes.io/service-name=web

kubectl -n tshoot run -it --rm curl --image=curlimages/curl:8.6.0 --restart=Never -- \
  sh -c 'curl -sS http://web:80 | head'
```

### Expected After Fix
```
NAME                   READY   STATUS    AGE    LABELS
web-xxxxx-yyyyy        1/1     Running   2m    app=web
web-xxxxx-zzzzz        1/1     Running   2m    app=web

# Service selector should match:
selector:
  app: web

# EndpointSlices should show pods:
NAME           ENDPOINTS                            AGE
web-xxxxx-yyy  10.244.1.2:80,10.244.2.3:80          1m

# curl should return nginx welcome page
<!DOCTYPE html>
```

### Verification Steps
1. **Labels match selector**: Compare `get pods --show-labels` with service selector
2. **Endpoints present**: Confirm EndpointSlices shows pod IPs
3. **Traffic works**: curl returns expected content

### Lesson
- Selectors are case-sensitive and must match exactly
- Empty EndpointSlices = service can't find matching pods
- Always verify: labels → selector → endpoints → traffic

---

## Scenario 4 — Pod Pending (FailedScheduling due to requests)
**Timebox:** 15 min

### Goal
Get a pending pod scheduled by fixing an unrealistic resource request.

### Create the broken workload
```sh
cat <<'YAML' | kubectl -n tshoot apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: too-big
spec:
  containers:
  - name: app
    image: nginx:1.27
    resources:
      requests:
        cpu: "100"
        memory: "100Gi"
YAML
```

### What to do
- Use `describe` to see **FailedScheduling**.
- Fix requests to something reasonable for your cluster.

### Verify
```sh
kubectl -n tshoot describe pod too-big
kubectl -n tshoot get pod too-big -o wide
kubectl -n tshoot get nodes -o wide
```

### Expected After Fix
**Before (Pending with FailedScheduling event):**
```
Status: Pending
Events:
  Warning  FailedScheduling  2m  default-scheduler  Insufficient cpu
```

**After (Running with reduced requests):**
```
NAME     READY   STATUS    RESTARTS   AGE   IP
too-big  1/1     Running   0          1m    10.244.1.5
```

### Diagnostic Workflow
1. **Read events**: `kubectl describe pod` shows exact resource shortage
2. **Check node capacity**: `kubectl describe node <node>` shows available resources
3. **Adjust and retry**: Reduce requests until pod schedules

### Common Request Values
```yaml
# Too high (won't schedule on most clusters)
requests: {cpu: "100", memory: "100Gi"}

# Reasonable defaults
requests: {cpu: "100m", memory: "128Mi"}
limits: {cpu: "500m", memory: "256Mi"}
```

---

## Scenario 5 — DNS check (validate CoreDNS from a pod)
**Timebox:** 10 min

### Goal
Prove DNS works (or gather evidence if it doesn't).

### Steps
```sh
# Check CoreDNS is running
kubectl -n kube-system get pods -l k8s-app=kube-dns

# Test DNS resolution from inside the cluster
kubectl -n tshoot run -it --rm dns --image=busybox:1.36 --restart=Never -- \
  nslookup kubernetes.default
```

### Expected Output (Success)
```
Name:      kubernetes.default
Address:   10.96.0.1

# Service discovery:
nslookup web.tshoot.svc.cluster.local
Name:      web.tshoot.svc.cluster.local
Address:   10.96.123.456
```

### If DNS fails, diagnose
```sh
# Check CoreDNS logs
kubectl -n kube-system logs -l k8s-app=kube-dns | grep -i error

# Verify CoreDNS service
kubectl -n kube-system get svc kube-dns

# Verify pod status
kubectl -n kube-system describe pod -l k8s-app=kube-dns

# Verify requesting pod network connectivity
kubectl -n tshoot get pod -o wide
```

### Success Indicators
- CoreDNS pod: `Running`, `1/1 Ready`
- nslookup returns IPs for `kubernetes.default`
- Service FQDNs resolve

### DNS Troubleshooting Checklist
- [ ] CoreDNS pod running in `kube-system`
- [ ] CoreDNS service exists and has endpoint IP
- [ ] No NetworkPolicy blocking port 53/UDP
- [ ] Pod can reach CoreDNS IP

---

## Cleanup
```sh
kubectl delete ns tshoot
```

---

## Scenario 5 — DNS check (validate CoreDNS from a pod)
**Timebox:** 10 min

### Goal
Prove DNS works (or gather evidence if it doesn’t).

### Steps
```sh
kubectl -n kube-system get pods -l k8s-app=kube-dns
kubectl run -n tshoot -it --rm dns --image=busybox:1.36 --restart=Never -- \
  nslookup kubernetes.default
```

### If it fails (evidence collection)
```sh
kubectl -n kube-system logs -l k8s-app=kube-dns
kubectl -n kube-system get svc kube-dns
kubectl -n tshoot get pod -o wide
```

---

## Cleanup
```sh
kubectl delete ns tshoot
```
