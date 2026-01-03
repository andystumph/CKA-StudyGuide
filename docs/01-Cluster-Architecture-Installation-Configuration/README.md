# Cluster Architecture, Installation & Configuration (25%)

Source for competency names: Linux Foundation CKA page (curriculum).

## Competency map (use as a checklist)
- [ ] Manage role based access control (RBAC)
- [ ] Prepare underlying infrastructure for installing a Kubernetes cluster
- [ ] Use kubeadm to install a basic cluster
- [ ] Manage and configure a highly-available Kubernetes cluster
- [ ] Perform version upgrades on a Kubernetes cluster using kubeadm
- [ ] Implement etcd backup and restore
- [ ] Understand extension interfaces (CNI, CSI, CRI)

> Note: curriculum wording can change; keep a bookmark to the official page.

---

## 1) Manage RBAC

### What to know
- **Role/RoleBinding** are namespace-scoped; **ClusterRole/ClusterRoleBinding** are cluster-scoped.
- Most CKA RBAC tasks are: *create SA → create Role/ClusterRole → bind → verify with `can-i`*.

### Commands (fast)
```sh
# ServiceAccount
kubectl -n <ns> create sa app-sa

# Namespaced: read pods
kubectl -n <ns> create role pod-reader --verb=get,list,watch --resource=pods
kubectl -n <ns> create rolebinding read-pods --role=pod-reader --serviceaccount=<ns>:app-sa

# Cluster-scoped: read nodes
kubectl create clusterrole node-reader --verb=get,list,watch --resource=nodes
kubectl create clusterrolebinding node-reader-binding --clusterrole=node-reader --serviceaccount=<ns>:app-sa

# Verify permissions
kubectl auth can-i list pods -n <ns> --as=system:serviceaccount:<ns>:app-sa
kubectl auth can-i list nodes --as=system:serviceaccount:<ns>:app-sa
```

### Common pitfalls
- Binding uses `namespace:name` for service accounts.
- A RoleBinding can reference a ClusterRole (still namespaced).
- If a subject already has wider permissions, your `can-i` tests might still pass—always test a fresh ServiceAccount.

### Worked Example: Namespace-scoped pod reader
```yaml
# ServiceAccount
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-sa
  namespace: dev

---
# Role (namespaced)
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: dev
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]

---
# RoleBinding (namespaced)
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: dev
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
subjects:
- kind: ServiceAccount
  name: app-sa
  namespace: dev
```

### Worked Example: Cluster-scoped node reader
```yaml
# ServiceAccount
apiVersion: v1
kind: ServiceAccount
metadata:
  name: node-reader
  namespace: default

---
# ClusterRole (cluster-scoped)
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-reader
rules:
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get", "list", "watch"]

---
# ClusterRoleBinding (cluster-scoped)
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: node-reader-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: node-reader
subjects:
- kind: ServiceAccount
  name: node-reader
  namespace: default
```

### Mini-drills
- Create a ServiceAccount that can only `get/list/watch` pods in namespace `dev`.
- Create a ClusterRoleBinding that grants read-only node access.

---

## 2) Prepare underlying infrastructure

### What to know (kubeadm-style)
- Networking prerequisites (node-to-node reachability, required ports).
- Disable swap, load kernel modules, sysctls (bridged traffic), install container runtime.

### Quick checks
```sh
# nodes and runtime (from kubectl side)
kubectl get nodes -o wide
kubectl describe node <node> | Select-String -Pattern "Container Runtime Version" -Context 0,2
```

### Mini-drill
- Identify why a node is `NotReady` (CNI missing, runtime down, kubelet not running).

---

## 3) Install a basic cluster with kubeadm

### What to know
- `kubeadm init` creates control plane manifests (often static pods under `/etc/kubernetes/manifests`).
- You need a CNI plugin installed for nodes to become Ready in many setups.

### Commands (typical)
```sh
# Control plane
kubeadm init

# Configure kubectl for admin user (typical)
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Worker join command
kubeadm token create --print-join-command
```

### Mini-drill
- Generate a join command and join a new node; verify with `kubectl get nodes`.

---

## 4) Highly-available (HA) clusters

### What to know
- Multiple control plane nodes + a stable endpoint (often a load balancer VIP / DNS name).
- Know the difference between **stacked etcd** vs **external etcd** at a high level.

### Commands you’ll use while operating HA
```sh
kubectl -n kube-system get pods -o wide
kubectl get nodes
kubectl cordon <node>
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl uncordon <node>
```

---

## 5) Upgrade a cluster with kubeadm

### Typical flow (conceptual)
1. Upgrade control plane node(s)
2. Upgrade kubelet/kubectl on that node
3. Repeat per node; then workers

### Commands (high level)
```sh
kubeadm upgrade plan
kubeadm upgrade apply <version>

kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
# upgrade kubelet package (distro-specific)
kubectl uncordon <node>
```

### Mini-drill
- Perform a control plane upgrade on a lab cluster and verify component versions.

---

## 6) etcd backup & restore

### What to know
- Snapshot operations are done with `etcdctl` and require the correct **endpoint + TLS certs**.
- Exam tasks often include: *take snapshot*, *restore snapshot*, *point etcd to restored data dir*.

### Commands (pattern)
```sh
# (Paths vary per cluster) example pattern:
export ETCDCTL_API=3

# Snapshot
etcdctl snapshot save /tmp/etcd.snapshot \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=<ca.crt> --cert=<server.crt> --key=<server.key>

etcdctl snapshot status /tmp/etcd.snapshot

# Restore creates a new data dir
etcdctl snapshot restore /tmp/etcd.snapshot --data-dir /var/lib/etcd-from-backup
```

### Restore checklist (kubeadm-style, conceptual)
- Stop etcd (or stop kubelet temporarily) before changing data dirs.
- Update the etcd static pod manifest to point at the restored `--data-dir`.
- Bring etcd back, then verify the API server recovers.

### Verify (when kubectl works)
```sh
kubectl get nodes
kubectl get --raw /readyz?verbose
```

### Mini-drills
- Take an etcd snapshot and confirm `snapshot status` shows a valid revision.
- Restore from a snapshot into a new data dir and point etcd at it (lab cluster).

---

## 7) Extension interfaces: CNI / CSI / CRI

### Quick definitions
- **CNI**: pod networking
- **CSI**: storage drivers
- **CRI**: container runtime interface

### Practical troubleshooting angles
- CNI broken: pods stuck `ContainerCreating`, nodes `NotReady`, DNS failing.
- CSI broken: PVCs pending or mount failures.

---

## Exam-style timed scenarios (15–25 min each)
1. **RBAC**: SA can list pods in `dev`, but not in `default`.
2. **Node NotReady after join**: identify missing CNI vs kubelet/runtime.
3. **Upgrade**: drain a node, upgrade control plane component(s), uncordon and verify.
4. **etcd**: take a snapshot and validate it; (advanced) restore and recover API.

## Quick validation commands
```sh
kubectl -n kube-system get pods
kubectl get nodes -o wide
kubectl cluster-info
kubectl get --raw /readyz?verbose
kubectl api-resources | Select-Object -First 30
```

---

## Review checklist (weekly)
- [ ] RBAC: create SA + Role/RoleBinding; verify with `kubectl auth can-i`.
- [ ] kubeadm basics: know where static pod manifests live and how to inspect control plane pods.
- [ ] Upgrades: drain/uncordon flow (conceptual + practice if you have a kubeadm lab).
- [ ] etcd: snapshot command pattern + how to locate cert paths in a kubeadm cluster.
- [ ] CNI/CSI/CRI: recognize symptoms (NotReady, ContainerCreating, PVC Pending).
