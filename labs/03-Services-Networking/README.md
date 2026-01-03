# Services & Networking Labs (CKA)

These drills align to `docs\03-Services-Networking\README.md`.

## Rules (simulate exam conditions)
- Timebox each scenario (**10–15 minutes**).
- Use a debug pod to prove connectivity.
- Fix the smallest thing that makes the chain work.

---

## Setup namespace
```sh
kubectl create ns net
```

---

## Scenario 1 — Service selector mismatch (zero endpoints)

### Goal
Fix a Service so it has endpoints and routes traffic.

### Create broken resources
```sh
cat <<'YAML' | kubectl -n net apply -f -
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
    app: weeb  # wrong
  ports:
  - port: 80
    targetPort: 80
YAML
```

### Verify (should fail first)
```sh
kubectl -n net get endpointslices -l kubernetes.io/service-name=web
# Expected: no resources found

kubectl -n net get svc web -o yaml | grep -A 5 selector
# Should show app: weeb (wrong)
```

### Fix
```sh
# Change selector from app: weeb to app: web
kubectl -n net patch svc web -p '{"spec":{"selector":{"app":"web"}}}'
```

### Verify Success
```sh
kubectl -n net get endpointslices -l kubernetes.io/service-name=web
# Expected: now shows endpoints with pod IPs

kubectl -n net run -it --rm curl --image=curlimages/curl:8.6.0 --restart=Never -- \
  sh -c 'curl -sS http://web:80 | head'
```

### Expected Output After Fix
```
NAME           ENDPOINTS                        AGE
web-xxx-yyy    10.244.1.2:80,10.244.2.3:80     1m

# curl returns nginx welcome HTML
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
```

### Lesson
- Selector mismatch = zero endpoints = traffic fails
- Always check labels match selector: `kubectl get pods --show-labels`

---

## Scenario 2 — Wrong targetPort (endpoints exist, traffic fails)

### Goal
Fix a Service where endpoints exist but traffic fails due to wrong `targetPort`.

### Create broken resources
```sh
cat <<'YAML' | kubectl -n net apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 1
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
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
  name: api
spec:
  selector:
    app: api
  ports:
  - port: 80
    targetPort: 81  # wrong
YAML
```

### Evidence
```sh
kubectl -n net get endpointslices -l kubernetes.io/service-name=api
kubectl -n net run -it --rm curl --image=curlimages/curl:8.6.0 --restart=Never -- \
  sh -c 'curl -sv http://api:80/ 2>&1 | head -n 20'
```

### Fix & Verify
```sh
# Fix: change targetPort from 81 to 80 to match container port
kubectl -n net patch svc api -p '{"spec":{"ports":[{"port":80,"targetPort":80}]}}'

# Verify: curl should now work
kubectl -n net run -it --rm curl --image=curlimages/curl:8.6.0 --restart=Never -- \
  sh -c 'curl -sS http://api:80/ | head'
```

### Key Insight
- **Port**: exposed port on the Service (80)
- **TargetPort**: port on the container the Service routes to (must match)
- **Endpoints exist**: doesn't guarantee traffic works if ports are wrong

---

## Scenario 3 — DNS validation from a pod

### Goal
Prove DNS works and collect evidence if it doesn’t.

### Steps
```sh
kubectl -n kube-system get pods -l k8s-app=kube-dns
kubectl -n net run -it --rm dns --image=busybox:1.36 --restart=Never -- \
  nslookup kubernetes.default
```

If it fails, gather evidence:
```sh
kubectl -n kube-system logs -l k8s-app=kube-dns
kubectl -n kube-system get svc kube-dns
```

---

## Scenario 4 — NetworkPolicy blocks traffic

### Goal
Create a default-deny ingress policy, then add a minimal allow rule.

### Create workloads
```sh
cat <<'YAML' | kubectl -n net apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webnp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: webnp
  template:
    metadata:
      labels:
        app: webnp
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
  name: webnp
spec:
  selector:
    app: webnp
  ports:
  - port: 80
    targetPort: 80
YAML
```

### Apply default deny (ingress)
```sh
cat <<'YAML' | kubectl -n net apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-webnp
spec:
  podSelector:
    matchLabels:
      app: webnp
  policyTypes:
  - Ingress
YAML
```

### Verify blocked
```sh
kubectl -n net run -it --rm curl --image=curlimages/curl:8.6.0 --restart=Never -- \
  sh -c 'curl -m 3 -sv http://webnp:80/ 2>&1 | head -n 25'
```

### Fix: allow ingress on TCP/80 from same namespace
```sh
cat <<'YAML' | kubectl -n net apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-webnp-80
spec:
  podSelector:
    matchLabels:
      app: webnp
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector: {}
    ports:
    - protocol: TCP
      port: 80
YAML
```

### Verify allowed
```sh
kubectl -n net run -it --rm curl --image=curlimages/curl:8.6.0 --restart=Never -- \
  sh -c 'curl -sS http://webnp:80 | head'
```

---

## Scenario 5 — Ingress routing (requires an IngressController)
**Timebox:** 15–20 min

### Notes
- This lab only works if your cluster has an IngressController installed (nginx/traefik/etc.).
- If you don’t, you can still practice creating the YAML + inspecting it.

### Goal
Route `http://<any-host>/` to a Service in the `net` namespace.

### Create app + service
```sh
cat <<'YAML' | kubectl -n net apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ing-web
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ing-web
  template:
    metadata:
      labels:
        app: ing-web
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
  name: ing-web
spec:
  selector:
    app: ing-web
  ports:
  - port: 80
    targetPort: 80
YAML
```

### Create Ingress
```sh
cat <<'YAML' | kubectl -n net apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ing-web
spec:
  rules:
  - host: ing-web.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: ing-web
            port:
              number: 80
YAML
```

### Verify
```sh
kubectl -n net get ingress ing-web
kubectl -n net describe ingress ing-web
kubectl -n net get svc,endpointslices
```

(Optional) If you can reach your IngressController from your machine:
- Add `ing-web.local` to your hosts file pointing at the Ingress IP.
- `curl -H 'Host: ing-web.local' http://<ingress-ip>/`

---

## Scenario 6 — Gateway API routing (optional; requires a Gateway controller)
**Timebox:** 15–25 min

### Notes
- This lab only works if your cluster has a **Gateway API controller** installed.
- You can still practice writing the YAML and inspecting resources even if routes won’t become “Programmed”.

### Discover what’s available
```sh
kubectl get gatewayclass
kubectl api-resources | Select-String -Pattern "gateway|httproute" -Context 0,1
```

### Goal
Route HTTP traffic to `ing-web` via **Gateway + HTTPRoute**.

### Create a Gateway (pick a real GatewayClass)
```sh
cat <<'YAML' | kubectl -n net apply -f -
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: web-gw
spec:
  gatewayClassName: <your-gatewayclass>
  listeners:
  - name: http
    protocol: HTTP
    port: 80
    hostname: gw-web.local
YAML
```

### Create an HTTPRoute to the Service
```sh
cat <<'YAML' | kubectl -n net apply -f -
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: web-route
spec:
  hostnames:
  - gw-web.local
  parentRefs:
  - name: web-gw
  rules:
  - backendRefs:
    - name: ing-web
      port: 80
YAML
```

### Verify
```sh
kubectl -n net get gateway,httproute
kubectl -n net describe gateway web-gw
kubectl -n net describe httproute web-route
```

(Optional) If your Gateway gets an address and is reachable:
- `kubectl -n net get gateway web-gw -o yaml` (find `.status.addresses`)
- `curl -H 'Host: gw-web.local' http://<gateway-address>/`

---

## Cleanup
```sh
kubectl delete ns net
```
