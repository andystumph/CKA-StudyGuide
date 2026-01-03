# Resources / Links

## Official
- Linux Foundation CKA page (domains + curriculum): https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/
- CNCF CKA page: https://www.cncf.io/training/certification/cka/
- Kubernetes docs: https://kubernetes.io/docs/

## Core references (bookmark)
- kubectl reference: https://kubernetes.io/docs/reference/kubectl/
- kubeadm reference: https://kubernetes.io/docs/reference/setup-tools/kubeadm/
- kubectl cheat sheet: https://kubernetes.io/docs/reference/kubectl/cheatsheet/

## Domain links
### Cluster architecture / install / config
- RBAC: https://kubernetes.io/docs/reference/access-authn-authz/rbac/
- kubeadm upgrade: https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/
- etcd backup/restore (kubeadm guide): https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/
- CRI / runtimes: https://kubernetes.io/docs/setup/production-environment/container-runtimes/

### Workloads & scheduling
- Workloads overview: https://kubernetes.io/docs/concepts/workloads/
- Deployments: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
- Jobs/CronJobs: https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/
- ConfigMaps: https://kubernetes.io/docs/concepts/configuration/configmap/
- Secrets: https://kubernetes.io/docs/concepts/configuration/secret/
- Probes: https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
- Resource management: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/
- Assigning pods to nodes (selectors/affinity): https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/
- Taints & tolerations: https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/
- HPA: https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/

### Services & networking
- Services: https://kubernetes.io/docs/concepts/services-networking/service/
- EndpointSlices: https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/
- Ingress: https://kubernetes.io/docs/concepts/services-networking/ingress/
- Gateway API (if covered by your curriculum): https://gateway-api.sigs.k8s.io/
- NetworkPolicy: https://kubernetes.io/docs/concepts/services-networking/network-policies/
- DNS for Services and Pods: https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/
- kube-proxy (concept): https://kubernetes.io/docs/reference/command-line-tools-reference/kube-proxy/

### Storage
- Storage concepts: https://kubernetes.io/docs/concepts/storage/
- PV/PVC: https://kubernetes.io/docs/concepts/storage/persistent-volumes/
- StorageClasses: https://kubernetes.io/docs/concepts/storage/storage-classes/
- Volume snapshots (FYI; usually less tested): https://kubernetes.io/docs/concepts/storage/volume-snapshots/

### Troubleshooting
- Debugging tasks: https://kubernetes.io/docs/tasks/debug/
- Troubleshoot clusters: https://kubernetes.io/docs/tasks/debug/debug-cluster/

## Practice suggestions
- Do timed drills where you must produce working YAML quickly.
- Recreate common objects from memory (Deployment + Service + Ingress + PVC).
- Keep a "mistakes" list and re-do those tasks until they’re automatic.
