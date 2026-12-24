# <p align="center">Huy Nguyen | Senior DevSecOps & Cloud Security Engineer</p>

<p align="center">
  <a href="https://linkedin.com/in/huy8114644"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:contact@huynguyen.security"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Location-Vietnam%20%2F%20Remote-blue?style=flat-square&logo=googlemaps&logoColor=white" alt="Location" />
  <img src="https://img.shields.io/badge/Status-Open%20to%20Opportunities-success?style=flat-square" alt="Status" />
</p>

<p align="center">
  <em>Specializing in Zero-Trust Architecture, Shift-Left CI/CD Pipelines, Kubernetes Hardening, Policy-as-Code, Security Observability, Supply-Chain Security and SOAR.</em>
</p>

---

## 🎯 About Me

I am a **Senior DevSecOps & Cloud Security Engineer** with 6+ years of experience bridging the gap between Software Development, Security Engineering, and Cloud Infrastructure. 

My core focus is designing and operating **Automated Security Golden Paths & SOAR Playbooks**—enabling engineering teams to ship high-velocity, production-grade cloud workloads without sacrificing compliance, data privacy, or security posture.

- 🛡️ **Shift-Left Security:** Reusable SAST, SCA, secret-scanning, container and SBOM checks with explicit limitations and review evidence.
- 🔐 **Supply-Chain Security:** Offline SBOM subject binding, provenance policy, detached signature verification and tamper rejection, with a clear Cosign/admission handoff.
- ☸️ **Kubernetes Hardening:** Kyverno, NetworkPolicy and Falco fixture validation with explicit boundaries around cluster, CNI and GitOps dependencies.
- ☁️ **Cloud Infrastructure as Code:** Terraform AWS security modules reviewed with formatting, validation and advisory scanner gates.
- 📡 **Security Observability:** Deterministic detection rules with event IDs, trace IDs, Prometheus alert rules and local Grafana/Loki/Tempo review.
- ⚡ **Security Automation & SOAR:** Fixture-driven Python remediation handlers with mocked tests and documented production integration requirements.
- 🧯 **Resilience & Recovery:** Checksum-backed backup manifests, clean-room restore verification, failure injection and measured local RPO/RTO evidence.

---

## 🏛️ Enterprise DevSecOps & SOAR Architecture (The Golden Path)

```mermaid
flowchart LR
    subgraph Dev ["1. Developer Workstation"]
        A[Code Commit] --> B[Pre-commit Hooks<br/>Gitleaks / TFLint]
    end

    subgraph CI ["2. Shift-Left CI Pipeline (GitHub Actions)"]
        B --> C[SAST: Semgrep]
        C --> D[SCA: Trivy FS]
        D --> E[Hardened Build<br/>Distroless Base]
        E --> F[Container Scan<br/>Trivy Image]
        F --> G[SBOM: Syft]
        G --> H[Sign: Cosign Keyless]
    end

    subgraph Registry ["3. OCI Secure Registry"]
        H --> I[(Container Image +<br/>Signed In-Toto Attestation)]
    end

    subgraph CD ["4. GitOps & Admission Control"]
        I --> J[ArgoCD Sync]
        J --> K[Kyverno / Gatekeeper<br/>Verify Cosign Signature<br/>Enforce Non-Root / ReadOnly]
    end

    subgraph Runtime ["5. Hardened Runtime (Kubernetes)"]
        K --> L[EKS / GKE Pods]
        L --> M[Calico NetworkPolicy<br/>Default Deny + mTLS]
        L --> N[Falco eBPF<br/>Runtime Threat Detection]
    end

    subgraph SOAR ["6. Auto-Remediation & Response (Python SOAR)"]
        N & O[AWS GuardDuty /<br/>Security Hub] --> P[EventBridge /<br/>Webhook Router]
        P --> Q[Python SOAR Dispatcher<br/>Pydantic v2 Validation]
        Q --> R[Auto-Remediate<br/>Deactivate IAM / S3 Block / SG Quarantine]
        R --> S[Slack / Telegram<br/>Real-time Incident Alert]
    end

    classDef stage fill:#0a192f,stroke:#4fd6a8,stroke-width:1.5px,color:#e6f1ff;
    class Dev,CI,Registry,CD,Runtime,SOAR stage;
```

---

## 🛠️ DevSecOps Technical Arsenal

| Domain | Tools & Technologies |
|---|---|
| **Cloud Platforms** | AWS (EKS, VPC, KMS, IAM Least-Privilege, GuardDuty, Security Hub), GCP, Multi-Cloud Hybrid |
| **Security Automation & SOAR** | Python 3.12, AsyncIO, Pydantic v2, Boto3, AWS EventBridge, Slack/Telegram Webhooks |
| **Containers & K8s** | Kubernetes, Docker, Helm 3, ArgoCD (GitOps), Cilium (eBPF CNI), Istio Service Mesh |
| **Infrastructure as Code** | Terraform, OpenTofu, Terragrunt, Ansible, Packer, Infracost |
| **Pipeline Security (Shift-Left)** | Semgrep (Custom rules), Trivy, Gitleaks, TruffleHog, SonarQube, OWASP ZAP |
| **Software Supply Chain** | Cosign (Sigstore OIDC Keyless), Syft, Grype, CycloneDX, SPDX, SLSA Framework |
| **Policy as Code & Admission** | Kyverno, OPA / Gatekeeper, Conftest, Rego |
| **Runtime Security & SIEM** | Falco (eBPF probes), Wazuh, Auditd, AWS CloudTrail, Falcosidekick |
| **Secrets & Identity** | HashiCorp Vault, AWS Secrets Manager, External Secrets Operator, SOPS, SPIFFE/SPIRE |
| **Observability & Telemetry** | Prometheus, Grafana, Loki, OpenTelemetry, Jaeger, Fluent Bit |

---

## 🏆 Featured DevSecOps Repositories

### 1. [enterprise-devsecops-pipeline](https://github.com/huy8114644/enterprise-devsecops-pipeline)
> **Production-grade Reusable DevSecOps Golden Path Pipeline**
- Go service security CI lab with advisory Gitleaks, Semgrep, Trivy, image-build and Syft SBOM stages.
- Source-commit-keyed validation evidence with explicit scanner and deployment limitations.
- Cosign signing, registry publication, GitOps and runtime deployment remain documented handoff boundaries.

### 2. [cloud-security-auto-remediation](https://github.com/huy8114644/cloud-security-auto-remediation)
> **Cloud Security SOAR & Event-Driven Auto-Remediation Engine**
- Synchronous Pydantic finding models and dispatcher handlers for IAM, S3, EC2 and Kubernetes examples.
- Mocked remediation and notification formatting tests with dry-run sample input.
- Authenticated event transport, durable audit storage, approvals and live cloud changes remain future integration work.

### 3. [hardened-k8s-gitops-platform](https://github.com/huy8114644/hardened-k8s-gitops-platform)
> **Zero-Trust Kubernetes Hardening & GitOps Blueprint**
- Kyverno policies, NetworkPolicy manifests and Falco rule examples with positive and negative fixture validation.
- Explicit boundaries around cluster installation, CNI packet enforcement, Falco engine tuning and GitOps reconciliation.
- No Vault Agent Injector, mTLS or production cluster deployment is claimed by this repository.

### 4. [terraform-aws-security-baseline](https://github.com/huy8114644/terraform-aws-security-baseline)
> **Enterprise AWS Infrastructure as Code Compliant with CIS Benchmark 3.0**
- Independent Terraform modules for VPC flow logging, private EKS control-plane inputs, encrypted S3, WAF and GuardDuty.
- Local formatting and module validation with advisory security scanners.
- No deployment root, AWS apply, live drift assertion or CIS certification is claimed.

---

### 5. [linux-hardening-identity-stack](https://github.com/huy8114644/linux-hardening-identity-stack)
> **Linux Hardening & Enterprise Identity Lab**
- CIS-inspired Ansible controls for Ubuntu and RHEL, with explicit host-change opt-in.
- Keycloak and OpenLDAP lab provisioning, read-only federation, OIDC client scopes and SAML configuration.
- Molecule/Docker scenarios and CI checks; full CIS certification is not asserted.

### 6. [finops-resource-auditor](https://github.com/huy8114644/finops-resource-auditor)
> **Read-only AWS FinOps Automation CLI**
- Discover unattached EBS volumes, aged snapshots, idle load balancers and old ECR images.
- Produce review reports and estimated monthly savings with documented assumptions.
- Offline fixtures and mocked AWS tests; findings require owner review before any cleanup.

### 7. [supply-chain-provenance-attestation-lab](https://github.com/huy8114644/supply-chain-provenance-attestation-lab)
> **Offline Software Supply-Chain Provenance and Attestation Lab**
- Bind an artifact digest to an SPDX SBOM, in-toto/SLSA-style provenance and a detached signature.
- Reject unsigned, tampered, wrong-builder and unsupported-predicate evidence with deterministic tests.
- Provide a documented handoff to Cosign, OCI registries and Kubernetes admission without claiming those integrations are present.

### 8. [security-observability-detection-lab](https://github.com/huy8114644/security-observability-detection-lab)
> **Fixture-Driven Security Detection and Observability Lab**
- Normalize synthetic security events and evaluate failed-login, privileged-action, policy-denial and SLO-burn rules.
- Correlate detections with event IDs and trace IDs across OpenTelemetry, Prometheus, Loki, Tempo and Grafana.
- Keep remediation out of scope and label fixture output clearly before any production ingestion is added.

### 9. [resilience-backup-restore-lab](https://github.com/huy8114644/resilience-backup-restore-lab)
> **Backup, Restore and Recovery Objective Verification Lab**
- Generate checksum-backed backup manifests and validate clean-room restores after source failure injection.
- Measure local RPO/RTO evidence and reject tampered backup data.
- Keep cloud durability, encryption, immutable retention and production recovery operations explicitly out of scope.

## 📊 GitHub Security & Activity Analytics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=huy8114644&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="Huy's GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=huy8114644&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Top Languages" />
</p>

---

<p align="center">
  <sub>Built with security, precision, and automation by <strong>Huy Nguyen</strong> • Updated continuously via DevSecOps CI/CD Automation</sub>
</p>

