<div align="center">

# Maxime Le Baut (`maxez77`)

**AI Cloud SRE · DevSecOps & Platform Engineer**  
*Google Cloud · Terraform · Kubernetes · Vertex AI / AgentOps · SecOps Remediation*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Maxime_Le_Baut-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maxime-le-baut/)
[![Aegis-SRE CI](https://img.shields.io/github/actions/workflow/status/maxez77/gcp-cloud-sre-2027/ci-security-iac.yml?branch=main&label=Aegis--SRE%20CI&style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/maxez77/gcp-cloud-sre-2027/actions)
[![Google Cloud](https://img.shields.io/badge/Cloud-Google_Cloud_Platform-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)](https://github.com/maxez77/gcp-cloud-sre-2027)
[![Zero Static Keys](https://img.shields.io/badge/Auth-WIF_OIDC_%7C_0_JSON_Keys-10B981?style=for-the-badge)](#principes-ding%C3%A9nierie)

</div>

---

### Profil

Ingénieur **SecOps & Systèmes** (Master 2 Systèmes, Réseaux & Cloud) spécialisé dans la **remédiation de vulnérabilités (CVE/KEV/EPSS), l'EDR, le Zero-Trust SSE et l'automatisation**, en montée ciblée sur **Google Cloud Platform, le Platform Engineering, le Site Reliability Engineering et l'AI Engineering (AgentOps & AI Security)**.

Je conçois des plateformes **100 % Infrastructure as Code**, durcies par défaut (**distroless `0-CVE`**, **WIF OIDC**, **moindre privilège**) et vérifiées par des preuves automatisées — avec une discipline **FinOps** stricte.

---

### Preuves Vérifiées en un Coup d'Œil

| Domaine | Ce qui est prouvé en code & en CI | Preuve |
| :--- | :--- | :--- |
| **Cloud & IaC (GCP)** | Cloud Run IAM-only (`europe-west9`), Terraform Remote State GCS, IAM Conditions, GKE Autopilot Spot éphémère | [`gcp-cloud-sre-2027`](https://github.com/maxez77/gcp-cloud-sre-2027) (`v1.1.0`) |
| **AI Engineering & Security** | Agent SRE **Vertex AI EU (`gemini-3.8-flash`)**, serveur **MCP** read-only, défense **Prompt Injection** & redaction PII/`ya29.` | `10/10` AgentOps Evals + `4/4` Red-Team |
| **Supply Chain & CI/CD** | Images **Chainguard Wolfi** (`UID 65532`, `@sha256`), GitHub Actions épinglées **SHA-40**, **WIF OIDC** (`0` clé JSON) | `Trivy 0 HIGH / 0 CRITICAL` · `59/59` CI |
| **SRE & Observabilité** | Golden Signals Cloud Monitoring + Prometheus/Grafana-as-Code, alerting burn-rate MWMBR, Runbooks & Postmortem blameless | `RB-001` · `RB-002` · `RB-003` · `PM-001` |
| **FinOps** | Alerte budget brut (`EXCLUDE_ALL_CREDITS`), scale-to-zero (`min=0`), teardown vérifié zéro ressource résiduelle | `~0,40 €/mois` hors lab éphémère |

---

### Projets Phares

#### 1. [Aegis-SRE — Plateforme AI Cloud SRE & Télémétrie sur GCP (`gcp-cloud-sre-2027`)](https://github.com/maxez77/gcp-cloud-sre-2027)
> Plateforme cloud-native **100 % Google Cloud (`europe-west9`)** combinant observabilité SRE, diagnostic IA borné et supply chain durcie.

- **Architecture IAM-Only & Distroless `0-CVE`** : services `telemetry-api` et `sre-assistant` sur Cloud Run (scale-to-zero, aucune exposition publique, `traceparent` W3C, headers défensifs).
- **AgentOps & MCP Read-Only** : diagnostic d'incidents en temps réel sur **Vertex AI EU** avec outils strictement read-only, garde-fous anti-prompt injection (EN/FR), rate-limiting FinOps et serveur **Model Context Protocol (MCP)** dédié.
- **Plateforme & CI/CD Zero-Secret** : modules Terraform testés (`10/10`), Artifact Registry `immutable_tags`, Cloud Build / Cloud Deploy (`requireApproval: true`), GitHub Actions via **Workload Identity Federation (OIDC)** et lab **GKE Autopilot Spot** avec runbook de destruction complète (`RB-002`).
- **Qualité & SRE** : `39` tests `pytest` + GameDay `GD-001` + `10` évaluations AgentOps + `10` tests Terraform = **`59/59` contrôles automatisés**.

#### 2. [Cloud-Native Homelab ARM64 (`macos-k3s-homelab`)](https://github.com/maxez77/macos-k3s-homelab)
> Laboratoire Kubernetes GitOps sur **Apple Silicon** reproduisant les patterns de production.

- **IaC & GitOps** : Provisioning Terraform, automatisation Ansible, déploiement continu **ArgoCD**.
- **Résilience & Observabilité** : Stockage distribué Longhorn, MetalLB, Cert-Manager (TLS), sauvegardes S3 Velero + MinIO, stack Prometheus.

#### 3. Laboratoire Hybride Bi-Zone Local (SRE, Observabilité & DevSecOps — `0 €` Cloud)
> Environnement d'itération rapide sur workstation Windows 11 / Ubuntu WSL 2 totalement cloisonné (`CapDrop=ALL`, `read_only`, loopback uniquement) :
- **Observabilité & Chaos local** : Prometheus + Grafana provisionnés **as-code** (Golden Signals), sondes black-box, GameDays locaux.
- **Prototypage DevSecOps** : moteur de priorisation de remédiation combinant **CVSS + CISA KEV + EPSS + signaux EDR/SSE**, filtrage d'injections indirectes et validation humaine obligatoire (`20/20` tests automatisés).

---

### Stack Technique

| Axe | Technologies & Pratiques |
| :--- | :--- |
| **Google Cloud & IaC** | ![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=google-cloud&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![Cloud Run](https://img.shields.io/badge/Cloud_Run-4285F4?style=flat-square&logo=google-cloud&logoColor=white) ![GKE](https://img.shields.io/badge/GKE_Autopilot-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) |
| **AI Engineering & AgentOps** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Vertex AI](https://img.shields.io/badge/Vertex_AI_%2F_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![MCP](https://img.shields.io/badge/MCP_Servers-111827?style=flat-square) ![AI Security](https://img.shields.io/badge/Prompt_Injection_Red--Team-DC2626?style=flat-square) |
| **SecOps, CI/CD & Supply Chain** | ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white) ![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white) ![Trivy](https://img.shields.io/badge/Trivy_0--CVE-1904DA?style=flat-square&logo=aquasecurity&logoColor=white) ![Zero Trust](https://img.shields.io/badge/EDR_%2F_SSE_%2F_KEV--EPSS-0F766E?style=flat-square) |
| **SRE, Observabilité & Systèmes** | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white) ![Identity](https://img.shields.io/badge/AD_%2F_Entra_ID_%2F_ADCS-0078D4?style=flat-square) |

---

### Principes d'Ingénierie

- **Security by Default** : moindre privilège strict, Workload Identity Federation sans clés statiques, images distroless épinglées `@sha256`, défense contre les prompt injections sur les agents.
- **SRE & Preuves** : SLI/SLO, Error Budgets, runbooks exécutables, postmortems blameless et revues contradictoires sécurité/FinOps avant mise en production.
- **Architecture Hybride & Sobre** : itération locale à `0 €` sur homelab cloisonné, déploiements Google Cloud propres, reproductibles et maîtrisés au centime près.
