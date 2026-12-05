# Hi, I'm Chiemerie Okeke 👋

### Cloud Security & DevSecOps Engineer

I design and build **secure-by-default cloud platforms on Azure**, where security is a set of automated controls in the pipeline rather than a checklist at the end. My work centres on zero-trust architecture, keyless CI/CD, policy-as-code and continuous vulnerability management.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-chiemerie--okeke-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/chiemerie-okeke)

---

## 🔐 What I focus on

- **Security engineering:** Design, implement, and maintain secure cloud architectures and controls across multi-cloud environments.
- **IAM:** Architect and manage identity and access management (IAM) systems including Entra ID (Azure AD), RBAC, Conditional Access, PIM, MFA, SSPR, Service Principal setups, and Zero Trust security models.
- **Zero-trust cloud architecture:** hub-and-spoke networking, forced inspection through Azure Firewall, private endpoints, default-deny segmentation and WAF protection.
- **Keyless, least-privilege CI/CD:** GitHub Actions with OIDC federation, custom Azure RBAC roles and ABAC-conditioned role delegation instead of long-lived secrets or broad `Contributor` access.
- **Shift-left security:** SAST, SCA, secrets, IaC, container and DAST scanning embedded across the delivery lifecycle.
- **Governance as code:** Azure Policy initiatives, audit-then-enforce rollouts, and drift detection with risk-tiered remediation.
- **Vulnerability management:** findings from multiple scanners consolidated in vulnerability management platform, with SARIF and SBOM standards.

---

## 🚀 Featured projects

### [End-to-End DevSecOps Pipeline on Azure](https://github.com/Be4rCl4w/End-to-End-DevSecOps-Deployment)

A zero-trust reference pipeline for deploying a Node.js workload and Azure infrastructure, with security controls from the local commit through to daily runtime checks.

- **Keyless auth:** GitHub Actions OIDC to Azure using purpose-built custom RBAC roles, a read-only plan identity and a scoped deploy identity.
- **Layered scanning:** Gitleaks pre-commit hook, Semgrep, njsscan, Retire.js, CycloneDX SBOM, Checkov, Trivy image gate and a daily OWASP ZAP baseline scan.
- **Central triage:** every report is imported into DefectDojo, with SARIF feedback in the GitHub Security tab.
- **Safe drift remediation:** daily `terraform plan -detailed-exitcode` checks. Non-destructive drift is applied automatically, while deletes and replacements are held behind Slack alerts and manual approval.

![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?logo=microsoftazure&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Semgrep](https://img.shields.io/badge/Semgrep-1B2A3D)
![Checkov](https://img.shields.io/badge/Checkov-5C2D91)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?logo=trivy&logoColor=white)
![OWASP ZAP](https://img.shields.io/badge/OWASP%20ZAP-00549E?logo=zap&logoColor=white)
![DefectDojo](https://img.shields.io/badge/DefectDojo-DD4B39)

---

### [Enterprise Azure Zero-Trust Architecture & Policy-as-Code Engine](https://github.com/Be4rCl4w/Zero-Trust-Architecture)

A production-style, three-tier Azure environment (web, app and data) built on the three Zero Trust principles, and delivered by a pipeline that follows the same rules.

- **Network:** hub-and-spoke with forced tunnelling through Azure Firewall, default-deny NSGs on every subnet, private endpoints for PaaS services and an Application Gateway WAF in Prevention mode.
- **Identity:** OIDC federation locked to a GitHub environment, managed identities at runtime, Entra ID-only authentication for SQL and Azure RBAC on Key Vault and storage.
- **Pipeline:** an event-driven self-hosted runner inside the VNet (Azure Container Apps Job, scaling from zero), so private resources never need public endpoints.
- **Governance:** a custom Azure Policy initiative managed as code, rolled out audit-first and then enforced.
- **Layered deployment:** a one-time bootstrap from a Privileged Access Workstation, then secretless CI/CD for infrastructure and policy.

![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?logo=microsoftazure&logoColor=white)
![Azure Policy](https://img.shields.io/badge/Azure%20Policy-0078D4)
![Azure Firewall](https://img.shields.io/badge/Azure%20Firewall-0078D4)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Entra ID](https://img.shields.io/badge/Entra%20ID-0078D4)

---

## 🧰 Toolbox

| Area | Tools and technologies |
|---|---|
| **Cloud** | Microsoft Azure, Entra ID, Azure RBAC and ABAC, Azure Policy, Key Vault, Azure Firewall, Application Gateway WAF, Private Link, Container Apps, App Service, Azure SQL |
| **Infrastructure as Code** | Terraform, Azure CLI |
| **CI/CD** | GitHub Actions (OIDC, environments, self-hosted runners), pre-commit |
| **Application security** | Semgrep, njsscan, Retire.js, CycloneDX SBOM, OWASP ZAP |
| **Secrets and IaC security** | Gitleaks, Checkov |
| **Container security** | Docker, Trivy, Azure Container Registry |
| **Vulnerability management** | DefectDojo, SARIF |
| **Monitoring and alerting** | Log Analytics, Slack alerts |

---

## 🌱 Currently

- Building more cloud security and DevSecOps projects. New repositories are added to my pins as they ship.
- Documenting design decisions and trade-offs alongside the code, because the *why* matters as much as the *how*.

## 📫 Let's connect

- LinkedIn: [chiemerie-okeke](https://www.linkedin.com/in/chiemerie-okeke)  Medium: [okekechiemerie8](https://medium.com/@okekechiemerie8)
- Feedback and questions on any of my projects are welcome. Open an issue or reach out.
