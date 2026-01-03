# Hands-on Labs (Task-Style Drills)

These are **practice prompts** you can run on any Kubernetes cluster you control.

## Lab format
- **Timebox**: 5–15 minutes per task
- **Verify**: always prove it works (`curl`, `kubectl get ... -o yaml`, logs)

## Domain lab pages
- Getting Started: [labs\\00-Getting-Started\\README.md](00-Getting-Started/README.md)
- Cluster Architecture, Installation & Configuration: [labs\\01-Cluster-Architecture-Installation-Configuration\\README.md](01-Cluster-Architecture-Installation-Configuration/README.md)
- Workloads & Scheduling: [labs\\02-Workloads-Scheduling\\README.md](02-Workloads-Scheduling/README.md)
- Services & Networking: [labs\\03-Services-Networking\\README.md](03-Services-Networking/README.md)
- Storage: [labs\\04-Storage\\README.md](04-Storage/README.md)
- Troubleshooting: [labs\\05-Troubleshooting\\README.md](05-Troubleshooting/README.md)

## Workloads
1. Create a deployment `api` with 3 replicas running `nginx`.
2. Update the image, then rollback to the previous revision.
3. Create a CronJob that runs every minute and prints the date.

## Scheduling
1. Label a node and schedule a pod to it.
2. Add a taint to a node and schedule a pod using a toleration.

## Services & Networking
1. Expose a deployment via ClusterIP and verify from another pod.
2. Break a service selector on purpose, then fix it.
3. Create a NetworkPolicy that allows only port 80 ingress.

## Storage
1. Create a PVC and mount it into a pod.
2. Diagnose a Pending PVC (fix StorageClass / PV matching).

## Troubleshooting
1. Debug a CrashLoopBackOff by using `describe`, `logs --previous`, and fixing args.
2. Debug an ImagePullBackOff by correcting image name/tag.
