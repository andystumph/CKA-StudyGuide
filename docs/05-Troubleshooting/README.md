# Troubleshooting (30%)

Source for competency names: Linux Foundation CKA page (curriculum).

## Competency map (use as a checklist)
- [ ] Evaluate cluster and node logging
- [ ] Understand how to monitor applications (basic signals)
- [ ] Manage container stdout & stderr logs
- [ ] Troubleshoot application failure
- [ ] Troubleshoot cluster component failure
- [ ] Troubleshoot networking issues

---

## The fast triage flow (CKA style)
1. **Scope**: app vs service vs DNS vs node vs control plane
2. **Symptom**: Pending / CrashLoopBackOff / ImagePullBackOff / NotReady / no endpoints / timeouts
3. **Evidence**: `describe` + events + logs + endpoints
4. **Fix**: smallest change, then re-check

Time savers:
- Always start with: `kubectl describe ...` (events are the exam’s “answer key”).
- If it’s networking: check **endpoints** then run a **debug pod**.

---

## Baseline commands (memorize)
```sh
# overview
kubectl get pods -A -o wide
kubectl get nodes -o wide
kubectl get events -A --sort-by=.metadata.creationTimestamp

# evidence
kubectl describe pod <pod>
kubectl logs <pod> -c <container>
kubectl logs <pod> --previous

# service/network
kubectl get svc,endpointslices
kubectl describe svc <svc>

# control plane
kubectl -n kube-system get pods -o wide
```

---

## 1) Evaluate cluster & node logging

### What to know
- For most CKA tasks you’ll use **Kubernetes events** + **pod logs**.
- For node/control-plane issues (kubeadm clusters), you may need node-level logs:
  - `journalctl -u kubelet`
  - container runtime logs

### Commands
```sh
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl describe node <node>

# (node shell) common:
# journalctl -u kubelet -n 200 --no-pager
# systemctl status kubelet
```

### Typical signals
- Node `NotReady`: kubelet down, CNI broken, disk pressure, cert issues.

---

## 2) Monitor applications (basic signals)

### What to know
In the exam you’re mostly “monitoring” via:
- Readiness/availability: `READY`, `AVAILABLE`, endpoints present
- Resource pressure: scheduling failures, OOMKills

### Quick checks
```sh
kubectl get deploy,rs,po -o wide
kubectl describe deploy <deploy>
kubectl get hpa
```

Look for:
- `UnavailableReplicas` on deployments
- probe failures in events
- `OOMKilled` in container status

---

## 3) Manage container stdout/stderr logs

### Commands
```sh
kubectl logs <pod>
kubectl logs <pod> -c <container>
kubectl logs <pod> --previous

# Follow logs (useful for quick confirmation)
kubectl logs -f <pod> -c <container>
```

### If logs are empty
- Container may not start (check events / describe).
- App logs may go to a file, not stdout (then `exec` + inspect).

---

## 4) Troubleshoot application failure (playbooks)

### A) CrashLoopBackOff
Fast path:
```sh
kubectl describe pod <pod>
kubectl logs <pod> --previous
kubectl get pod <pod> -o yaml
```
Common causes:
- bad command/args, missing env var, missing mounted file
- probes too strict (readiness/liveness)

Fix patterns:
- correct image/tag, command/args
- relax/fix probes
- fix ConfigMap/Secret keys

### Worked Example: Debugging CrashLoopBackOff
```yaml
# Problematic pod: bad command
apiVersion: v1
kind: Pod
metadata:
  name: crashing-app
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "nonexistent-command && sleep 3600"]
    # This will crash immediately

---
# Fixed pod: correct command
apiVersion: v1
kind: Pod
metadata:
  name: working-app
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "echo 'Running' && sleep 3600"]

---
# Example with readiness probe that's too strict
apiVersion: v1
kind: Pod
metadata:
  name: probe-failure
spec:
  containers:
  - name: app
    image: nginx:1.27
    readinessProbe:
      httpGet:
        path: /health
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 10
    # If /health endpoint doesn't exist, pod won't become Ready
```

### B) ImagePullBackOff
Fast path:
```sh
kubectl describe pod <pod>   # look for image pull error text
```
Common causes:
- typo in image name/tag
- missing imagePullSecret for private registry

### Worked Example: ImagePullBackOff with private registry
```yaml
# Create ImagePullSecret for private registry
apiVersion: v1
kind: Secret
metadata:
  name: regcred
type: kubernetes.io/dockercfg
data:
  .dockercfg: <base64-encoded-config>

---
# Pod with correct image and ImagePullSecret
apiVersion: v1
kind: Pod
metadata:
  name: private-image-pod
spec:
  imagePullSecrets:
  - name: regcred
  containers:
  - name: app
    image: private-registry.example.com/myapp:latest
```

### C) Pending (FailedScheduling)
Fast path:
```sh
kubectl describe pod <pod>   # events show exactly why
kubectl get nodes
```
Common causes:
- requests too large
- nodeSelector/affinity mismatch
- taints without tolerations
- PVC pending (storage)

### Worked Example: FailedScheduling due to resource limits
```yaml
# Problematic: requests exceed node capacity
apiVersion: v1
kind: Pod
metadata:
  name: oversized-pod
spec:
  containers:
  - name: app
    image: nginx:1.27
    resources:
      requests:
        cpu: 100
        memory: 100Gi
    # These requests are too large for typical nodes

---
# Fixed: reasonable requests
apiVersion: v1
kind: Pod
metadata:
  name: reasonable-pod
spec:
  containers:
  - name: app
    image: nginx:1.27
    resources:
      requests:
        cpu: 100m
        memory: 128Mi
      limits:
        cpu: 500m
        memory: 256Mi
```

---

## 5) Troubleshoot cluster component failure

### Control plane signals (kubeadm-style)
```sh
kubectl -n kube-system get pods -o wide
kubectl -n kube-system describe pod <pod>
kubectl -n kube-system logs <pod>
```

What to know:
- Many control plane components run as **static pods** (kubeadm): `/etc/kubernetes/manifests`.
- If the API server is down, you’ll need node access; `kubectl` won’t work.

### Node NotReady quick checklist
- `kubectl describe node <node>` conditions (MemoryPressure/DiskPressure/NetworkUnavailable)
- kubelet status/logs on the node
- CNI pods healthy (often in `kube-system`)

---

## 6) Troubleshoot networking issues

### A) Service not working
Fast path:
```sh
kubectl get svc <svc> -o yaml
kubectl get endpointslices -l kubernetes.io/service-name=<svc>
kubectl get pods --show-labels
```
Common causes:
- selector mismatch → no endpoints
- wrong `targetPort`

### B) DNS broken
Fast path:
```sh
kubectl -n kube-system get pods -l k8s-app=kube-dns
kubectl -n kube-system logs -l k8s-app=kube-dns
kubectl run -it --rm dns --image=busybox:1.36 --restart=Never -- nslookup kubernetes.default
```

### C) NetworkPolicy blocks traffic
Fast path:
```sh
kubectl get netpol
kubectl describe netpol <name>
kubectl get pods --show-labels
```
Rule of thumb:
- Once a pod is selected by a policy, traffic becomes **deny by default** for that direction.

---

## Exam-style timed scenarios (10–15 min each)
1. **CrashLoopBackOff**: Fix a pod failing due to wrong command/args; verify it becomes Ready.
2. **Service endpoints**: A Service has zero endpoints; fix selector/labels and verify connectivity.
3. **FailedScheduling**: Pod pending due to missing toleration; add toleration and verify scheduled.
4. **DNS**: Pod cannot resolve `kubernetes.default`; confirm with debug pod and identify CoreDNS issue.

## Mini-drills (5 min)
- Find the most recent warning events in a namespace.
- Use `logs --previous` to identify why a container restarted.
- Prove a service routes to the expected pods by checking EndpointSlices.

---

## Review checklist (weekly)
- [ ] Start every issue with: `describe` + events.
- [ ] Know the top symptoms: Pending, CrashLoopBackOff, ImagePullBackOff, NotReady, no endpoints.
- [ ] DNS triage: debug pod `nslookup`, then CoreDNS logs.
- [ ] Service triage: selector/labels + EndpointSlices.
- [ ] Always re-verify after the smallest change.
