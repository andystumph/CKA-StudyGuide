# Getting Started Lab (CKA)

A quick “speedrun” to build the core muscle memory you’ll use everywhere.

## Rules
- Timebox: **20 minutes**
- Work in a dedicated namespace.
- Use: imperative → `--dry-run=client -o yaml` → edit → apply → verify.

---

## Setup
```sh
kubectl create ns gs
kubectl config set-context --current --namespace=gs
```

---

## Task 1 — Create Deployment + Service from generated YAML

### Goal
Create a `web` deployment + service and verify it’s reachable.

### Steps
```sh
kubectl create deploy web --image=nginx:1.27 --dry-run=client -o yaml > deploy.yaml
kubectl create svc clusterip web --tcp=80:80 --dry-run=client -o yaml > svc.yaml

kubectl apply -f deploy.yaml
kubectl apply -f svc.yaml
```

### Verify
```sh
kubectl get deploy,po,svc -o wide
kubectl get endpointslices -l kubernetes.io/service-name=web

kubectl run -it --rm curl --image=curlimages/curl:8.6.0 --restart=Never -- \
  sh -c 'curl -sS http://web:80 | head'
```

### Expected Results
- Deployment: `READY 1/1`, `AVAILABLE 1`
- Pod: `STATUS Running`, `READY 1/1`
- Service: Type `ClusterIP`, Port `80/TCP`, Selector `app=web`
- EndpointSlices: Should show pod endpoint (e.g., `10.244.0.2:80`)
- curl: Returns nginx HTML welcome page

---

## Task 2 — Break/fix: Service selector mismatch

### Goal
Intentionally break the Service selector, observe failure, then fix it.

### Steps
```sh
# Check current state
kubectl get pods --show-labels
kubectl get svc web -o yaml | grep -A 2 selector

# Break it: change selector to non-matching label
kubectl patch svc web -p '{"spec":{"selector":{"app":"broken"}}}'

# Observe endpoints disappear
kubectl get endpointslices -l kubernetes.io/service-name=web
kubectl describe svc web

# Fix it back to correct selector
kubectl patch svc web -p '{"spec":{"selector":{"app":"web"}}}'

# Verify endpoints return
kubectl get endpointslices -l kubernetes.io/service-name=web
```

### Expected Observations
**When broken (selector mismatch):**
- EndpointSlices shows no endpoints
- Service description shows "Endpoints: <none>"
- curl or any client would fail to connect

**When fixed:**
- EndpointSlices reappear with pod IP
- Service description shows correct endpoint
- Traffic works again

### Key Lesson
Services use label selectors to find backend pods. When selector doesn't match pod labels, zero endpoints exist and traffic cannot flow.

---

## Task 3 — Debug practice (events + logs)

### Goal
Practice the first 60 seconds of troubleshooting.

### Steps
```sh
# 1. Get events (newest last)
kubectl get events --sort-by=.metadata.creationTimestamp

# 2. Describe pod for status and recent events
kubectl describe pod -l app=web

# 3. View application logs
kubectl logs -l app=web --tail=50

# 4. Follow logs in real time (Ctrl+C to stop)
kubectl logs -f -l app=web
```

### Expected Output Examples

**Events:**
```
NAMESPACE   LAST SEEN   TYPE     REASON             OBJECT
gs          5m          Normal   Scheduled          pod/web-5dbd6c574c-2nzxl
gs          5m          Normal   Pulling            pod/web-5dbd6c574c-2nzxl
gs          5m          Normal   Pulled             pod/web-5dbd6c574c-2nzxl
gs          5m          Normal   Created            pod/web-5dbd6c574c-2nzxl
gs          5m          Normal   Started            pod/web-5dbd6c574c-2nzxl
```

**Pod describe (relevant sections):**
```
Name:         web-5dbd6c574c-2nzxl
Status:       Running
Ready:        True
Containers:
  nginx:
    State:    Running (started at 2025-12-28T12:30:00Z)
    Ready:    True
```

**Logs:**
```
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt...
nginx: master process started
2025/12/28 12:30:01 [notice] 1#1: nginx/1.27 started
```

### Debugging Workflow Summary
1. **Events first** - Shows what happened (pulls, starts, restarts)
2. **Describe second** - Shows current state, resource usage, and conditions
3. **Logs last** - Shows application output (only if container started)

### Why This Order?
- Events tell you the story: "Was the image pulled? Did the container start?"
- Describe shows current health: "Is the pod Ready? Any warnings?"
- Logs show application health: "Did the app actually start? Any errors?"

---

## Cleanup
```sh
kubectl delete ns gs
```
