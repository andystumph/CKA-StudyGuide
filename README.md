# CKA Study Guide (Markdown Project)

This repository is a **markdown-first** study guide for the **Certified Kubernetes Administrator (CKA)** exam, organized by the official exam domains.

## Exam domains (official weights)
Source: Linux Foundation CKA page.

- **Cluster Architecture, Installation & Configuration** — 25%
- **Workloads & Scheduling** — 15%
- **Services & Networking** — 20%
- **Storage** — 10%
- **Troubleshooting** — 30%

## How to use this repo
- Start with **docs\00-Getting-Started\README.md** (setup + exam workflow).
- Study one domain at a time under **docs\01-...** through **docs\05-...**.
- Do hands-on practice in **labs\README.md** (task-style drills).

## Suggested study loop (per topic)
1. Read the concept summary.
2. Memorize the key `kubectl`/`kubeadm` commands.
3. Do 2–5 timed drills.
4. Write down mistakes + shortcuts.

## Quick tips for the CKA exam (practical)
- Optimize for **speed with correctness**: use `-o yaml`, `--dry-run=client`, and `kubectl explain`.
- Prefer imperative commands + `--dry-run=client -o yaml > file.yaml` then edit.
- Bookmark Kubernetes docs pages you use most (kubectl, networking, storage).

## Contents
- docs\00-Getting-Started\README.md
- docs\01-Cluster-Architecture-Installation-Configuration\README.md
- docs\02-Workloads-Scheduling\README.md
- docs\03-Services-Networking\README.md
- docs\04-Storage\README.md
- docs\05-Troubleshooting\README.md
- docs\resources\links.md
- labs\README.md
