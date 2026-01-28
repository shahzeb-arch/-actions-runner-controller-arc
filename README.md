# 🚀 GitHub Actions Runner Controller (ARC) on Kubernetes

Production-ready setup of **GitHub Actions Runner Controller (ARC)** using **GitHub App authentication** with **autoscaling runner scale sets** at **organization level**.

---

## 🧱 Architecture Overview

```text
GitHub Organization
   ↓
GitHub App (Actions + Self-Hosted Runner access)
   ↓
Kubernetes Secret (arc-runner namespace)
   ↓
ARC Controller (arc-system namespace)
   ↓
Runner Scale Set (arc-runner namespace)
   ↓
Ephemeral Runner Pods (auto-scale & auto-terminate)
```

---
cd charts/gha-runner-scale-set-controller

mkdir arc-configuration
cd arc-configuration

mkdir controller
mkdir runner-scale-set-1
mkdir runner-scale-set-2
cp ../../gha-runner-scale-set-controller/values.yaml controller/values.yaml
kubectl create namespace arc-system
kubectl create namespace arc-runner


## 📂 Repository Structure

```text
charts/
├── gha-runner-scale-set-controller
│   └── arc-configuration
│       ├── controller
│       │   └── values.yaml
│       ├── runner-scale-set-1
│       │   └── values.yaml
│       └── runner-scale-set-2
│           └── values.yaml
├── gha-runner-scale-set
└── actions-runner-controller (legacy)
```

---

## 1️⃣ ARC Controller Configuration (values.yaml)

📍 Path:

```text
charts/gha-runner-scale-set-controller/arc-configuration/controller/values.yaml
```

👉 **Controller ke liye default values use kiye gaye hain**
👉 Koi custom RBAC / resource / image override nahi kiya

### ✅ Controller values.yaml (Default)

```yaml
replicaCount: 1

image:
  repository: ghcr.io/actions/gha-runner-scale-set-controller
  pullPolicy: IfNotPresent
  tag: ""

serviceAccount:
  create: true
  name: ""

flags:
  logLevel: "debug"
  logFormat: "text"
  runnerMaxConcurrentReconciles: 2
  updateStrategy: "immediate"
```

### 🔎 Notes

* **replicaCount: 1** → leader election disabled (simple & stable)
* **logLevel: debug** → troubleshooting ke liye
* **updateStrategy: immediate** → scale-set changes turant apply hote hain
* **watchSingleNamespace** use nahi kiya (multi-namespace setup)

---

## 2️⃣ ARC Controller Install (Helm)

```bash
helm install arc \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller \
  --version 0.13.1 \
  --namespace arc-system \
  --create-namespace \
  -f arc-configuration/controller/values.yaml
```

Verify:

```bash
kubectl get pods -n arc-system
kubectl get sa -n arc-system
```

Expected ServiceAccount:

```text
arc-gha-rs-controller
```

---

## 3️⃣ GitHub App Configuration

GitHub → **Settings → Developer Settings → GitHub Apps**

### 🔐 Permissions Given

#### Repository / Organization Permissions

* **Actions** → Read & Write
* **Administration** → Read & Write
* **Self-hosted runners** → Read & Write

### 📌 Installation

* App installed at **Organization level**
* Installation ID obtained from installation URL

👉 This allows:

* Org-level runner registration
* All repos to use same runner scale set

---

## 4️⃣ Kubernetes Namespaces

```bash
kubectl create namespace arc-system
kubectl create namespace arc-runner
```

* `arc-system` → ARC controller
* `arc-runner` → runner scale sets + runner pods

---

## 5️⃣ GitHub App Secret (Runner Namespace)

⚠️ **Important Rule**
Runner scale set **secret hamesha same namespace me hona chahiye**

```bash
kubectl create secret generic vastra-arc-runner \
  -n arc-runner \
  --from-literal=github_app_id=<APP_ID> \
  --from-literal=github_app_installation_id=<INSTALLATION_ID> \
  --from-file=github_app_private_key=/path/to/private-key.pem
```

Verify:

```bash
kubectl describe secret vastra-arc-runner -n arc-runner
```

---

## 6️⃣ Runner Scale Set Configuration (values.yaml)

📍 Path:

```text
charts/gha-runner-scale-set-controller/arc-configuration/runner-scale-set-1/values.yaml
```

### ✅ Runner Scale Set values.yaml

```yaml
githubConfigUrl: "https://github.com/<ORG_NAME>"

githubConfigSecret: vastra-arc-runner

runnerScaleSetName: "ubuntu-20-04-16g"
runnerGroup: "default"

minRunners: 2
maxRunners: 5

controllerServiceAccount:
  name: arc-gha-rs-controller
  namespace: arc-system
```

---

## 7️⃣ Runner Configuration Explained (Short)

### 🔹 Organization-level Runner

```yaml
githubConfigUrl: https://github.com/<ORG_NAME>
```

* Runner **organization level** pe register hota hai
* All repos use kar sakte hain

---

### 🔹 Runner Group

```yaml
runnerGroup: "default"
```

* GitHub ka **Default runner group** use kiya
* No custom runner groups

---

### 🔹 minRunners

```yaml
minRunners: 2
```

* Minimum **idle runners** always running
* Cold start avoid hota hai

---

### 🔹 maxRunners

```yaml
maxRunners: 5
```

* Maximum runners jo autoscale ho sakte hain
* Parallel jobs limit control hoti hai

---

## 8️⃣ Helm Template Validation (Mandatory)

```bash
helm template test \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set \
  --version 0.13.1 \
  --namespace arc-runner \
  -f runner-scale-set-1/values.yaml > /dev/null
```

✔ No output = config valid

---

## 9️⃣ Runner Scale Set Install

```bash
helm install arc-runner-set \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set \
  --version 0.13.1 \
  --namespace arc-runner \
  -f runner-scale-set-1/values.yaml
```

---

## 🔍 10️⃣ Verification

### Kubernetes

```bash
kubectl get pods -n arc-runner
```

Expected:

* Runner pods in `Running`
* Old runners → `Completed → Terminating`

### GitHub UI

```
Organization → Settings → Actions → Runners
```

Expected:

* Runner scale set **Online**
* Multiple **Idle** runners

---

## ✅ Final Outcome

* ARC Controller running (default config)
* Organization-level runner scale set active
* Autoscaling ephemeral runners
* Jobs complete → runners auto-terminate
* min/max runners enforced

---

## 🧠 Key Takeaways

* Controller values.yaml → **default**
* Runner scale set values.yaml → **custom**
* Secret must be in **runner namespace**
* `gha-runner-scale-set v0.13.1` requires:

  ```yaml
  githubConfigSecret: <secret-name>
  actions-runner-controller-arc % git remote set-url origin git@github.com:shahzeb-arch/-actions-runner-controller-arc.git
git push origin main

Enumerating objects: 132, done.
Counting objects: 100% (132/132), done.
Delta compression using up to 12 threads
Compressing objects: 100% (124/124), done.
Writing objects: 100% (132/132), 264.66 KiB | 1.08 MiB/s, done.
Total 132 (delta 50), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (50/50), done.
To github.com:shahzeb-arch/-actions-runner-controller-arc.git
 * [new branch]      main -> main
pro@MacBookPro -actions-runner-controller-arc % 
  ```
* Cross-namespace setup needs explicit controller ServiceAccount
YouTubeLink:https://www.youtube.com/watch?v=_F5ocPrv6io

---

## 👤 Maintainer

**Shahzeb Khan**
DevOps | Kubernetes | GitHub Actions | Platform Engineering

---
