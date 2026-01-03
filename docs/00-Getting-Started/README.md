# Getting Started

## Goals
- Build a fast, repeatable workflow for creating/editing Kubernetes objects.
- Get comfortable with docs navigation + `kubectl`/`kubeadm` muscle memory.
- Practice solving tasks under time pressure.

## Recommended local setup
- A Linux shell (or WSL) is ideal.
- A practice cluster:
  - **kind** / **k3d** for fast iteration
  - **minikube** if you prefer a single-node VM-like feel
  - A multi-node VM lab if you want realistic `kubeadm`/control-plane practice

---

## Exam workflow (how to be fast)

### 1) Always start by scoping yourself
```sh
kubectl config current-context
kubectl config get-contexts
kubectl get ns
kubectl config set-context --current --namespace=<ns>
```

### 2) Prefer imperative → YAML → edit → apply
```sh
kubectl create deploy web --image=nginx:1.27 --dry-run=client -o yaml > deploy.yaml
kubectl create svc clusterip web --tcp=80:80 --dry-run=client -o yaml > svc.yaml

kubectl apply -f deploy.yaml
kubectl apply -f svc.yaml
```

Useful generators:
```sh
kubectl run tmp --image=busybox:1.36 --restart=Never --dry-run=client -o yaml > pod.yaml
kubectl create job hello --image=busybox:1.36 --dry-run=client -o yaml > job.yaml
```

### 3) Verify immediately (don’t assume)
```sh
kubectl get pods -o wide
kubectl describe pod <pod>
kubectl get <resource> <name> -o yaml
```

### 4) Debug quickly using events + logs
```sh
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl describe pod <pod>
kubectl logs <pod> --all-containers
kubectl logs <pod> --previous
```

---

## kubectl commands you should know cold
- `get`, `describe`, `logs`, `exec`
- `apply`, `create`, `delete`
- `edit`, `patch`
- `rollout status|history|undo`
- `api-resources`, `api-versions`, `explain`

---

## YAML editing tips (avoid silly mistakes)
- Always check: `metadata.name`, `metadata.namespace`, labels/selectors, ports.
- For Services: confirm selector matches pod labels + `targetPort` matches container port.
- After `apply`: validate with `kubectl get ... -o yaml` and read events if anything is off.

---

## Docs navigation strategy
- Bookmark the 10–15 Kubernetes docs pages you use most (see resources links).
- Use `kubectl explain <kind> --recursive | more` when you can’t remember a field.

## Resources
See: [docs/resources/links.md](../resources/links.md)
