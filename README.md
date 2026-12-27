# Salut, moi c'est Maxime (`maxez77`) 👋

**AI Cloud SRE & Platform Engineer | Google Cloud · Terraform · Kubernetes · AI Agents · DevSecOps & FinOps**

Administrateur Systèmes & Sécurité (Master 2 Systèmes, Réseaux & Cloud) en spécialisation **Google Cloud Platform, Platform Engineering, Site Reliability Engineering et AI Engineering / AgentOps**.  
Je conçois des infrastructures **100 % Infrastructure as Code**, durcies par défaut (**Zero Trust / 0 CVE / WIF OIDC**) et pilotées par une discipline **FinOps** stricte.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Maxime%20Le%20Baut-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maxime-le-baut/)
[![Aegis-SRE CI](https://img.shields.io/github/actions/workflow/status/maxez77/gcp-cloud-sre-2027/ci-security-iac.yml?branch=main&label=Aegis-SRE%20CI&style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/maxez77/gcp-cloud-sre-2027/actions)

---

## Projets Phares

### 1. [Aegis-SRE — AI Cloud SRE Assistant & Telemetry Platform (`gcp-cloud-sre-2027`)](https://github.com/maxez77/gcp-cloud-sre-2027)
Plateforme cloud-native **100 % Google Cloud (`europe-west9`)** combinant observabilité SRE, agents IA en lecture seule et durcissement supply chain :
- **Cloud Run IAM-only & Chainguard 0-CVE** : `telemetry-api` et `sre-assistant` construits sur Chainguard Wolfi (`UID 65532`, `@sha256`, `0 HIGH / 0 CRITICAL` sous Trivy), scale-to-zero (`min=0`), zéro exposition publique.
- **Agent AI SRE (`sre-assistant`)** : diagnostic d'incidents temps réel en **Vertex AI EU (`gemini-3.8-flash`, `thinkingLevel=LOW`)** avec outils strictement read-only, défense anti-prompt injection (EN/FR), redaction PII/`ya29.` et rate-limiting FinOps.
- **Platform Engineering & Supply Chain** : Terraform modulaire (Remote State GCS + IAM Conditions), Artifact Registry `immutable_tags`, GitHub Actions **100 % SHA-40** avec **WIF OIDC** (0 clé JSON statique), Cloud Build/Deploy (`requireApproval: true`) et module **GKE Autopilot Spot éphémère** avec runbook de teardown zéro ressource résiduelle.
- **Discipline FinOps** : alerte budget dure en brut (`EXCLUDE_ALL_CREDITS`), coût fixe estimé `~0,40 €/mois` hors lab éphémère.

### 2. [Cloud-Native Homelab ARM64 (`macos-k3s-homelab`)](https://github.com/maxez77/macos-k3s-homelab)
Laboratoire Kubernetes sur **Apple Silicon** reproduisant une stack GitOps d'entreprise :
- **IaC & Config** : Provisioning Terraform et automatisation Ansible.
- **GitOps & Résilience** : Déploiement continu ArgoCD, stockage distribué Longhorn, MetalLB, Cert-Manager (TLS) et sauvegardes S3 Velero + MinIO.

---

## Stack Technique

**Google Cloud & Infrastructure as Code**  
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**AI Engineering, DevSecOps & CI/CD**  
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Vertex_AI_%2F_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy_0--CVE-1904DA?style=for-the-badge&logo=aquasecurity&logoColor=white)

**Systèmes, Observabilité & Sécurité**  
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

---

## Principes d'Ingénierie
- **Security by Default** : moindre privilège strict, Workload Identity / OIDC sans clés statiques, images distroless épinglées `@sha256`, Policy-as-Code en CI.
- **SRE & Preuves** : SLI/SLO, runbooks exécutables, revues contradictoires sécurité & FinOps avant déploiement.
- **Architecture Hybride & Sobre** : homelab local pour l'itération rapide (`0 €` Cloud), déploiements GCP propres, reproductibles et maîtrisés au centime près.