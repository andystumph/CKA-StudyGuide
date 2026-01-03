# Services & Networking (20%)

Source for competency names: Linux Foundation CKA page (curriculum).

## Competency map (use as a checklist)
- [ ] Understand host networking configuration on cluster nodes
- [ ] Understand connectivity between Pods
- [ ] Define and enforce NetworkPolicies
- [ ] Use Service types (ClusterIP/NodePort/LoadBalancer) and endpoints
- [ ] Use Ingress resources / controllers (and/or Gateway API, depending on curriculum)
- [ ] Configure and use CoreDNS
- [ ] Choose an appropriate CNI plugin (conceptual)

---

## Baseline commands (memorize)
```sh
kubectl get pods -o wide
kubectl get svc,endpointslices
kubectl describe svc <svc>

kubectl get netpol
kubectl describe netpol <name>

kubectl -n kube-system get pods -l k8s-app=kube-dns
kubectl -n kube-system logs -l k8s-app=kube-dns
```

---

## 1) Service types, selectors, and endpoints

### What to know
- Service routing works only when **selectors match labels** and **endpoints exist**.
- Always validate **targetPort** matches the container port.

### Fast path
```sh
kubectl get svc <svc> -o yaml
kubectl get endpointslices -l kubernetes.io/service-name=<svc>
kubectl get pods --show-labels
kubectl describe svc <svc>
```

### Common failures
- Selector mismatch ⇒ endpoints empty
- Wrong `targetPort` ⇒ endpoints exist but traffic fails

### Worked Example: Service with ClusterIP
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-1
spec:
  labels:
    app: web
    tier: frontend
  containers:
  - name: nginx
    image: nginx:1.27
    ports:
    - containerPort: 80
      protocol: TCP

---
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: ClusterIP
  selector:
    app: web
    tier: frontend
  ports:
  - port: 80
    targetPort: 80
    protocol: TCP
```

### Worked Example: Service with NodePort
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
spec:
  type: NodePort
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
```

### Worked Example: Service exposing multiple ports
```yaml
apiVersion: v1
kind: Service
metadata:
  name: multi-port-svc
spec:
  type: ClusterIP
  selector:
    app: api
  ports:
  - name: http
    port: 80
    targetPort: 8080
  - name: metrics
    port: 9090
    targetPort: 9090
```

---

## 2) Pod-to-pod / pod-to-service connectivity

### Debug pod pattern
Use a dedicated debug pod to test DNS + HTTP quickly.
```sh
kubectl run -it --rm curl --image=curlimages/curl:8.6.0 --restart=Never -- sh
# inside:
# nslookup kubernetes.default
# curl -sv http://<service>.<ns>.svc.cluster.local:80/
```

### What to check when traffic fails
- Are pods Ready? (`kubectl get pods`)
- Are endpoints present? (EndpointSlice)
- Is DNS resolving? (CoreDNS)
- Is NetworkPolicy blocking? (netpol)

---

## 3) CoreDNS (service discovery)

### Fast path
```sh
kubectl -n kube-system get pods -l k8s-app=kube-dns
kubectl -n kube-system get svc kube-dns

kubectl run -it --rm dns --image=busybox:1.36 --restart=Never -- nslookup kubernetes.default
```

### If DNS is broken
- Check CoreDNS pod logs.
- Confirm the requesting pod has working networking (node Ready, CNI OK).

---

## 4) NetworkPolicies (enforcement)

### What to know
- Policies are namespace-scoped.
- Once a pod is selected by a policy, traffic becomes **deny-by-default** for the specified direction.

### Debug
```sh
kubectl get netpol
kubectl describe netpol <name>
kubectl get pods --show-labels
```

Rule of thumb:
- Start with a narrow allow (namespace + label selector + port) and iterate.

### Worked Example: Deny all ingress, then allow from specific pods
```yaml
# Deny all ingress for pods with label app=db
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-default-deny
spec:
  podSelector:
    matchLabels:
      app: db
  policyTypes:
  - Ingress

---
# Allow ingress on port 5432 from pods with label app=api
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-allow-api
spec:
  podSelector:
    matchLabels:
      app: db
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: api
    ports:
    - protocol: TCP
      port: 5432
```

### Worked Example: Deny all ingress and egress (strict isolation)
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: strict-isolation
spec:
  podSelector:
    matchLabels:
      tier: restricted
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: database
    ports:
    - protocol: TCP
      port: 3306
  # Allow DNS
  - to:
    - podSelector:
        matchLabels:
          k8s-app: kube-dns
    ports:
    - protocol: UDP
      port: 53
```

---

## 5) Ingress (and/or Gateway API)

### What to know
- Ingress requires an IngressController installed (nginx/traefik/etc.).
- Validate the full chain: Ingress → Service → EndpointSlice → Pods.

### Checks
```sh
kubectl get ingress -A
kubectl describe ingress <name>

kubectl get svc,endpointslices
kubectl get pods -A | Select-String -Pattern "ingress"
```

### Worked Example: Basic HTTP Ingress
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-svc
spec:
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 8080

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: example.com
    http:
      paths:
      - path: /web
        pathType: Prefix
        backend:
          service:
            name: web-svc
            port:
              number: 80
```

### Worked Example: Multiple backends with TLS
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: tls-secret
type: kubernetes.io/tls
data:
  tls.crt: <base64-encoded-cert>
  tls.key: <base64-encoded-key>

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: multi-ingress
spec:
  tls:
  - hosts:
    - api.example.com
    secretName: tls-secret
  ingressClassName: nginx
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /v1
        pathType: Prefix
        backend:
          service:
            name: api-v1-svc
            port:
              number: 8080
      - path: /v2
        pathType: Prefix
        backend:
          service:
            name: api-v2-svc
            port:
              number: 8080
```

---

## 6) Host networking on nodes (high level)

What to know for the exam:
- `kube-proxy` (iptables/ipvs) implements Service routing on nodes.
- Most node-level networking issues surface as: pods can’t reach services, DNS issues, or node NotReady.

Useful checks (when you have node access):
- `systemctl status kubelet`
- CNI config under `/etc/cni/net.d/`

---

## 7) Choosing a CNI (conceptual)
- Must support required features (NetworkPolicy enforcement, performance, operations).
- If CNI is missing/broken: nodes often NotReady; pods stuck `ContainerCreating`.

---

## Exam-style timed scenarios (10–15 min each)
1. Service has zero endpoints: fix selector/labels.
2. Service exists but traffic fails: fix `targetPort`.
3. DNS resolution fails from a pod: identify CoreDNS vs general networking.
4. NetworkPolicy blocks traffic: add minimum allow rules.
5. Ingress routes to wrong service/port: fix backend wiring.

---

## Review checklist (weekly)
- [ ] Endpoints: always check EndpointSlices when a Service “doesn’t work”.
- [ ] Debug pod workflow: `nslookup` + `curl` from inside the cluster.
- [ ] CoreDNS: know how to check pods/logs and validate resolution.
- [ ] NetworkPolicy: understand default-deny effect + minimal allow rules.
- [ ] Ingress/Gateway: verify the chain Ingress/Gateway → Service → EndpointSlice → Pods.
