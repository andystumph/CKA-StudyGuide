# Cluster Architecture, Installation & Configuration Labs (CKA)

These drills align to `docs\01-Cluster-Architecture-Installation-Configuration\README.md`.

## Rules (simulate exam conditions)
- Timebox each scenario (**10–20 minutes**).
- Make the smallest change that fixes the requirement.
- Always verify with `kubectl` output.

---

## Lab 1 — RBAC: ServiceAccount can list pods in one namespace
**Timebox:** 10 min

### Goal
Create RBAC so ServiceAccount `app-sa` in namespace `dev` can `get/list/watch` pods **only** in `dev`.

### Steps
```sh
kubectl create ns dev

kubectl -n dev create sa app-sa
kubectl -n dev create role pod-reader --verb=get,list,watch --resource=pods
kubectl -n dev create rolebinding read-pods --role=pod-reader --serviceaccount=dev:app-sa
```

### Verify
```sh
kubectl auth can-i list pods -n dev --as=system:serviceaccount:dev:app-sa
kubectl auth can-i list pods -n default --as=system:serviceaccount:dev:app-sa
```

Expected:
- `dev` => yes
- `default` => no

---

## Lab 2 — RBAC: allow viewing nodes (cluster-scoped)
**Timebox:** 10 min

### Goal
Grant a ServiceAccount read-only access to nodes.

### Steps
```sh
kubectl create ns rbac
kubectl -n rbac create sa node-viewer

kubectl create clusterrole node-reader --verb=get,list,watch --resource=nodes
kubectl create clusterrolebinding node-reader-binding --clusterrole=node-reader --serviceaccount=rbac:node-viewer
```

### Verify
```sh
kubectl auth can-i list nodes --as=system:serviceaccount:rbac:node-viewer
```

---

## Lab 3 — kubeconfig: switch contexts / namespaces safely
**Timebox:** 10 min

### Goal
Demonstrate you can quickly switch contexts and set a default namespace.

### Steps / Verify
```sh
kubectl config get-contexts
kubectl config current-context

kubectl get ns
kubectl config set-context --current --namespace=dev
kubectl config view --minify | Select-String -Pattern "namespace" -Context 0,2
```

---

## Lab 4 — Static pods (kubeadm clusters only)
**Timebox:** 15–20 min

### Prereq
You must have node shell access to a kubeadm control-plane node.

### Goal
Locate the static pod manifests and prove you understand how the control plane is launched.

### Steps
- On the control plane node, inspect the manifest directory (commonly):
  - `/etc/kubernetes/manifests`
- Identify at least: `kube-apiserver`, `kube-scheduler`, `kube-controller-manager`, `etcd`.

### Verify (from kubectl side)
```sh
kubectl -n kube-system get pods -o wide
kubectl -n kube-system describe pod -l component=kube-apiserver
```

---

## Lab 5 — etcd snapshot (kubeadm clusters only)
**Timebox:** 20 min

### Prereq
Node shell access to the control plane and access to etcd cert/key paths.

### Goal
Take an etcd snapshot and validate it.

### Steps (pattern; paths vary)
```sh
export ETCDCTL_API=3

etcdctl snapshot save /tmp/etcd.snapshot \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=<ca.crt> --cert=<server.crt> --key=<server.key>

etcdctl snapshot status /tmp/etcd.snapshot
```

### Verify
- Snapshot file exists and `snapshot status` shows a revision.

---

## Cleanup
```sh
kubectl delete ns dev
kubectl delete ns rbac
kubectl delete clusterrole node-reader
kubectl delete clusterrolebinding node-reader-binding
```
