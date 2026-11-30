<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=24&pause=1000&color=58A6FF&center=true&vCenter=true&width=650&lines=Hi%2C+I'm+Chen+Xi+%F0%9F%91%8B;Software+Engineer+%40+Baseten;Platform+%26+Cloud+Security+Leadership;SPIFFE+%C2%B7+Vault+%C2%B7+Kubernetes+%C2%B7+Zero+Trust" alt="Typing SVG" />

[![Website](https://img.shields.io/badge/bitfiel.com-000000?style=for-the-badge&logo=googlechrome&logoColor=white)](https://bitfiel.com)
[![Blog](https://img.shields.io/badge/Blog-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://hixichen.github.io/about/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/hixichen)

</div>

---

### 🎯 About Me

- 🔐 I lead **security & identity infrastructure** for multi-tenant, multi-cloud platforms — secrets management, KMS, workload identity federation, and zero-trust architectures
- 🛠️ Currently: **Software Engineer @ [Baseten](https://baseten.co)**, where I own OIDC workload authentication and SSH access for training workloads; spent 6 years at Uber owning secrets infrastructure, secrets management, KMS, and workload identity, and before that VMware Tanzu
- 🕸️ At Uber, I led the **OneLogin → Okta** identity provider migration, introducing passwordless authentication and **JIT/PAM** access patterns that cut standing privilege — and go deep on **SPIFFE/SPIRE, Vault, and JWT/PKI** daily
- ☁️ Cloud-native engineering across **GCP & AWS**, Kubernetes, Docker, Terraform, and GitOps (ArgoCD)
- 🧭 Building resilient, distributed systems — cross-region replication, Raft consensus, high-availability design
- 📦 Long-time interest in **runtime & workload isolation** — from CRIU-based container live migration and ARM TrustZone early in my career, to container/sandbox isolation today
- 🦀 For fun: currently poking at a **Rust-based eBPF/LSM** project
- 🧠 Speaking and writing on **identity observability with knowledge graphs for AI agents**, policy-as-code (OPA), and eBPF — see my [BSides Seattle 2026 talk](https://www.youtube.com/watch?v=JBdDvQ1QnzA) below
- ⛓️ Also into **blockchain & cryptography** — co-authored the [Kite whitepaper](https://gokite.ai/kite-whitepaper) on trustless payment infrastructure for agentic AI
- ✍️ Co-author of the [Kubernetes Secrets Handbook](https://www.amazon.com/Kubernetes-Secrets-Handbook-production-grade-management/dp/180512322X) (Packt, 2024) and a regular writer on security & distributed systems at [my blog](https://hixichen.github.io/about/)
- 💬 Open to chatting about open source, security architecture, or infra design — feel free to reach out

---

### 🧭 Domain Focus

- **Platform & Infrastructure Security** — the identity and trust foundations every workload depends on: SPIFFE/SPIRE workload identity, Vault-backed secrets and key management, and zero-trust service-to-service authentication on Kubernetes
- **Cloud Security** — short-lived, secretless access to cloud APIs: OIDC workload identity federation, least-privilege IAM, policy-as-code (OPA), and multi-tenant isolation across GCP and AWS
- **SSF / CAEP** — the [Shared Signals Framework](https://openid.net/specs/openid-sharedsignals-framework-1_0.html) and [Continuous Access Evaluation Protocol](https://openid.net/specs/openid-caep-1_0.html) from the OpenID Foundation: event-driven access revocation and risk signaling between identity providers and relying parties, so trust is re-evaluated on signals rather than fixed token lifetimes — I built an [SSF Hub implementation](https://github.com/hixichen/caep.dev/tree/main/ssf-hub)

---

### 🧰 Tech Stack

**Languages**

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**Cloud & Infra**

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white)

**Identity & Security**

![Vault](https://img.shields.io/badge/Vault-FFEC6E?style=flat-square&logo=vault&logoColor=black)
![SPIFFE/SPIRE](https://img.shields.io/badge/SPIFFE%2FSPIRE-000000?style=flat-square&logo=spiffe&logoColor=white)
![OPA](https://img.shields.io/badge/OPA-7B16FF?style=flat-square&logo=openpolicyagent&logoColor=white)
![Okta](https://img.shields.io/badge/Okta-007DC1?style=flat-square&logo=okta&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![OpenFGA](https://img.shields.io/badge/OpenFGA-2C4BFF?style=flat-square)
![PAM/JIT](https://img.shields.io/badge/PAM%2FJIT-4B0082?style=flat-square)

**Emerging Interests**

![eBPF](https://img.shields.io/badge/eBPF-000000?style=flat-square&logo=linux&logoColor=white)
![Kernel LSM](https://img.shields.io/badge/Kernel_LSM-000000?style=flat-square&logo=linux&logoColor=white)
![GraphDB](https://img.shields.io/badge/Knowledge_Graphs-4B8BBE?style=flat-square&logo=neo4j&logoColor=white)
![Blockchain](https://img.shields.io/badge/Blockchain-3C3C3D?style=flat-square&logo=ethereum&logoColor=white)

---

### 🏗️ Selected Work

**🔑 Secrets & Key Management**
Building and hardening secrets infrastructure — encryption, key derivation, and policy-driven access.
- [`hcl-to-spicedb`](https://github.com/hixichen/hcl-to-spicedb) — converts Vault HCL policy into SpiceDB (Zanzibar-style) fine-grained authorization
- [`kdf-golang`](https://github.com/hixichen/kdf-golang) — key derivation function reference implementation in Go
- [`golang_openssl_private_encrypt_rsa`](https://github.com/hixichen/golang_openssl_private_encrypt_rsa) ⭐3 — RSA PKCS1.5 private encryption in Go
- [`medicated-rsa`](https://github.com/hixichen/medicated-rsa) — Mediated RSA (mRSA) SDKs in Go, Python, and Rust: an additive split of the RSA private exponent between a member and a mediator, with a shared error contract and cross-language test vectors
- [`secrets-sharing-poc`](https://github.com/hixichen/secrets-sharing-poc) — a design for sharing secrets safely in/outside a company

**🌐 Multi-Cloud & Workload Identity Federation**
- [`kube-oidc-fed`](https://github.com/hixichen/kube-oidc-fed) — lets pods on *any number* of Kubernetes clusters get AWS/GCP credentials from a single OIDC identity provider, without per-cluster OIDC registration
- [`kube-iam-assume`](https://github.com/hixichen/kube-iam-assume) ⭐5 — secretless cloud access for any Kubernetes cluster; brings EKS-style IRSA to self-hosted clusters
- [`svidlet`](https://github.com/hixichen/svidlet) ⭐3 — side project toward a unified workload identity solution across multiple clouds: a SPIFFE X.509 issuer for Kubernetes, in Rust, one static binary, one DaemonSet, no control plane
- [`kubeAssume-quick-poc`](https://github.com/hixichen/kubeAssume-quick-poc) — companion proof-of-concept for the above

**🪪 Identity, Okta Migration & JIT/PAM**
- Led Uber's migration from OneLogin → Okta, rolling out passwordless authentication and just-in-time (JIT) privileged access management (PAM) patterns to cut down standing access
- [`okta-jwt-cli`](https://github.com/hixichen/okta-jwt-cli) — CLI for Okta JWT operations using the Private Key JWT auth method
- [`sshgateway`](https://github.com/hixichen/sshgateway) / [`sshproxy`](https://github.com/hixichen/sshproxy) — SSH CA-based authentication termination proxy with Kubernetes service-account validation

**📦 Runtime Isolation: CRIU & ARM TrustZone**
Early in my career, before it was called "sandboxing" — checkpoint/restore container live migration and hardware-backed isolation.
- [`docker_based_cloudlet`](https://github.com/hixichen/docker_based_cloudlet) ⭐19 — container-based cloudlet with live migration using CRIU
- [`CRIU_docker`](https://github.com/hixichen/CRIU_docker) ⭐4 — Docker live-migration testing with CRIU
- Hands-on work with **ARM TrustZone** for hardware-backed trusted execution and isolation

---

### 🎤 Talks

**BSides Seattle 2026** — *"Identity Observability with Knowledge Graph: Beyond Monitoring to Enforcement"*
[▶️ Watch on YouTube](https://www.youtube.com/watch?v=JBdDvQ1QnzA) · [📄 Write-up on Security Boulevard](https://securityboulevard.com/2026/06/bsides-seattle-2026-identity-observability-with-knowledge-graph-beyond-monitoring-to-enforcement/)

---

### 📚 Publications

**[Kubernetes Secrets Handbook](https://www.amazon.com/Kubernetes-Secrets-Handbook-production-grade-management/dp/180512322X)** — Packt Publishing, 2024, co-author (with Emmanouil Gkatziouras and Rom Adams)
Design, implement, and maintain production-grade Kubernetes Secrets management solutions.

**[Trustless Payment Infrastructure for Agentic AI](https://gokite.ai/kite-whitepaper)** — Kite whitepaper, co-author
An identity and payment solution for AI agents — my entry point into blockchain and applied cryptography.

**["Building Uber's Multi-Cloud Secrets Management Platform to Enhance Security"](https://www.uber.com/us/en/blog/building-ubers-multi-cloud-secrets-management-platform/)** — Uber Engineering Blog, co-author (with Matt Mathew, Ludi Li, and Yiting Fan)
How Uber built a centralized secrets management system across multiple cloud environments to prevent credential exposure and automate secret rotation at scale across thousands of microservices.

---

### 💼 Angel Investing

Investor and advisor to early-stage teams building security and AI infrastructure.

- **[OpenSecura](https://www.opensecura.ai/)** — Angel Investor & Advisor. OpenAIDR is an AI detection and response platform that provides visibility into AI agents running on company computers and automatically enforces security policies to block unsafe actions before execution.
- **[Super Durable](https://superdurable.io/)** — Angel Investor & Advisor. Dex is a durable execution platform that lets AI agents and workflows resume — not restart — after interruptions, handling failure recovery, durability, and observability automatically.

---

### ⚙️ At Baseten

- 🔑 **[OIDC authentication](https://docs.baseten.co/organization/oidc)** — lets Baseten deployments authenticate to cloud resources (S3, container registries) with short-lived OIDC tokens instead of long-lived credentials
- 🖥️ **[SSH access to training jobs](https://docs.baseten.co/training/ssh)** — full terminal access into running training containers on Baseten-managed GPU hardware for debugging and inspection
- 📦 **Container security** — hardening the model-serving container path
- 🏗️ **Platform security** — securing the infrastructure Baseten's inference and training workloads run on
- ☁️ **Cloud security** — multi-cloud access control and workload identity for Baseten's infrastructure
- ⏱️ **JIT/PAM** — just-in-time, privileged access patterns to cut down standing access internally

---

### 📌 Pinned Work

| Repo | Stars | What it does |
|---|:---:|---|
| [`docker_based_cloudlet`](https://github.com/hixichen/docker_based_cloudlet) | ⭐19 | Container-based cloudlet with live migration using CRIU |
| [`kube-oidc-fed`](https://github.com/hixichen/kube-oidc-fed) | | Pods on any number of Kubernetes clusters get AWS/GCP credentials via a single OIDC identity provider |
| [`kube-iam-assume`](https://github.com/hixichen/kube-iam-assume) | ⭐5 | Secretless cloud access for any Kubernetes cluster — EKS-style IRSA for self-hosted clusters |
| [`sshgateway`](https://github.com/hixichen/sshgateway) | | SSH CA-based authentication termination proxy with Kubernetes service-account validation |

---

<div align="center">

![Profile Views](https://komarev.com/ghpvc/?username=hixichen&color=58A6FF&style=flat-square&label=Profile+Views)

</div>
