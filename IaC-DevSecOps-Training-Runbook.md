# IaC DevSecOps Training – Run Instructions (Docker-Based)

This repository is used for **DevSecOps training** to demonstrate **Infrastructure as Code (IaC) security scanning** using:

- **Checkov** – Terraform / IaC scanning
- **OPA** – Policy as Code engine
- **Conftest** – Developer-friendly policy testing

All tools are executed using **Docker**, so **no local installation** is required.

---

## 📦 Repository Structure

```
iac-devsecops-training/
├── exercises/
│   ├── checkov/      # Insecure Terraform (expected to FAIL)
│   ├── opa/          # Insecure Kubernetes YAML
│   └── conftest/     # Insecure Kubernetes Deployment
│
├── solutions/
│   ├── checkov/      # Enterprise-grade secure Terraform
│   ├── opa/          # OPA policies (Rego)
│   └── conftest/     # Conftest policies (Rego)
│
└── instructor-notes/
```

---

## ✅ Prerequisites (Ubuntu)

### Docker Installed
```bash
docker --version
```

If Docker is not installed:
```bash
sudo apt update
sudo apt install -y docker.io
sudo usermod -aG docker $USER
newgrp docker
```

---

## 🧪 MODULE 1: Checkov – Terraform IaC Scanning

### 🔴 Run Insecure Terraform (Expected to FAIL)

```bash
cd exercises/checkov
```

```bash
docker run --rm \
  -v $(pwd):/tf \
  bridgecrew/checkov \
  -d /tf
```

Failures are **intentional** and used for learning.

---

### ✅ Run Secure Terraform (Expected to PASS)

```bash
cd ../../solutions/checkov
```

```bash
docker run --rm \
  -v $(pwd):/tf \
  bridgecrew/checkov \
  -d /tf
```

Notes:
- Some enterprise controls may be **explicitly skipped**
- Skips are documented using `checkov:skip` comments
- This reflects **real-world DevSecOps practice**

---

## 🧩 MODULE 2: OPA – Policy as Code

### Evaluate Kubernetes YAML Against OPA Policy

```bash
cd ../../exercises/opa
```

```bash
docker run --rm \
  -v $(pwd):/data \
  -v $(pwd)/../../solutions/opa:/policy \
  openpolicyagent/opa \
  eval --format pretty \
  --data /policy/policy.rego \
  --input /data/pod.yaml \
  "data.kubernetes.security.deny"
```

Expected output:
```json
[
  "Privileged containers are not allowed"
]
```

---

## 🧩 MODULE 3: Conftest – Policy Testing

### Run Conftest Against Kubernetes Deployment

```bash
cd ../conftest
```

```bash
docker run --rm \
  -v $(pwd):/data \
  -v $(pwd)/../../solutions/conftest:/policy \
  instrumenta/conftest \
  test /data/deployment.yaml \
  --policy /policy
```

Expected output:
```
FAIL - deployment.yaml - Resource limits must be set
```

---

## 🧠 Key DevSecOps Concepts

- Shift-left security
- Policy as Code
- Risk-based decision making
- Documented security exceptions
- Tooling does not replace architecture decisions

---

## ✅ Summary

This repository demonstrates **realistic, enterprise-grade DevSecOps practices** using Docker-based tooling that works consistently across environments.

You are expected to see failures, understand them, fix what makes sense, and document exceptions.
