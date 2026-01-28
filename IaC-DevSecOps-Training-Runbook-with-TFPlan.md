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
│   ├── checkov/
│   ├── opa/
│   └── conftest/
│
├── solutions/
│   ├── checkov/
│   ├── opa/
│   └── conftest/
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

# 🧪 MODULE 1: Checkov – Terraform IaC Scanning

Checkov can scan:
1. **Terraform source code**
2. **Terraform plan JSON (recommended for CI/CD)**

Both approaches are demonstrated below.

---

## 🔴 Option A: Scan Terraform Source Code (Fast Feedback)

### Run Insecure Terraform (Expected to FAIL)

```bash
cd exercises/checkov
```

```bash
docker run --rm   -v $(pwd):/tf   bridgecrew/checkov   -d /tf
```

Failures are **intentional** and used for learning.

---

### ✅ Run Secure Terraform (Expected to PASS)

```bash
cd ../../solutions/checkov
```

```bash
docker run --rm   -v $(pwd):/tf   bridgecrew/checkov   -d /tf
```

Notes:
- Some enterprise controls may be **explicitly skipped**
- Skips are documented using `checkov:skip` comments
- This reflects **real-world DevSecOps practice**

---

## 🟡 Option B: Scan Terraform Plan JSON (CI/CD Best Practice)

Scanning the **Terraform plan JSON** ensures:
- Variable resolution
- Module expansion
- Provider defaults included

This is the **recommended approach for pipelines**.

---

### Step 1: Initialize Terraform

```bash
cd solutions/checkov
```

```bash
docker run --rm   -v $(pwd):/workspace   -w /workspace   hashicorp/terraform:1.6   init
```

---

### Step 2: Create Terraform Plan

```bash
docker run --rm   -v $(pwd):/workspace   -w /workspace   hashicorp/terraform:1.6   plan -out=tfplan.binary
```

---

### Step 3: Convert Plan to JSON

```bash
docker run --rm   -v $(pwd):/workspace   -w /workspace   hashicorp/terraform:1.6   show -json tfplan.binary > tfplan.json
```

You should now see:
```
tfplan.binary
tfplan.json
```

---

### Step 4: Run Checkov Against Terraform Plan JSON

```bash
docker run --rm   -v $(pwd):/tf   bridgecrew/checkov   -f /tf/tfplan.json
```

### Expected Result
- Same (or stricter) findings compared to source scan
- More accurate security posture
- Ideal for CI/CD gating

---

## 🧩 MODULE 2: OPA – Policy as Code

```bash
cd ../../exercises/opa
```

```bash
docker run --rm   -v $(pwd):/data   -v $(pwd)/../../solutions/opa:/policy   openpolicyagent/opa   eval --format pretty   --data /policy/policy.rego   --input /data/pod.yaml   "data.kubernetes.security.deny"
```

Expected output:
```json
[
  "Privileged containers are not allowed"
]
```

---

## 🧩 MODULE 3: Conftest – Policy Testing

```bash
cd ../conftest
```

```bash
docker run --rm   -v $(pwd):/data   -v $(pwd)/../../solutions/conftest:/policy   instrumenta/conftest   test /data/deployment.yaml   --policy /policy
```

Expected output:
```
FAIL - deployment.yaml - Resource limits must be set
```

---

## 🧠 Key DevSecOps Concepts

- Shift-left security
- Source vs Plan-based scanning
- Policy as Code
- Risk-based exceptions
- CI/CD security gating

---

## ✅ Summary

This repository demonstrates **realistic, enterprise-grade DevSecOps practices** using Docker-based tooling.

For production pipelines:
- Prefer **Terraform plan JSON scanning**
- Enforce policies gradually
- Document all exceptions
