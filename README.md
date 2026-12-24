# devsecops-pipeline-templates

Reusable **DevSecOps CI/CD pipeline templates** for **GitHub Actions** and **Azure DevOps YAML**, embedding shift-left security, FinOps checks, OIDC authentication, protected approval gates, SBOM generation, and nightly Terraform drift detection.

## Pipeline Flow

```mermaid
flowchart LR
    PR["PR / Push"] --> Val["fmt · validate · tflint"]
    Val --> Sec["GitLeaks · Checkov · Trivy"]
    Sec --> Cost["Infracost"]
    Cost --> Plan["Plan Artifact"]
    Plan --> Gate["Manual Approval"]
    Gate --> Apply["Apply (OIDC)"]
```

## Repository Contents

| Path | Purpose |
| :--- | :--- |
| `.github/workflows/terraform-devsecops.yml` | Full PR-to-Prod Terraform workflow with OIDC, `tflint`, `GitLeaks`, `Checkov`, `Trivy`, `Infracost`, plan artifacts, and protected environment apply. |
| `.github/workflows/drift-detection.yml` | Scheduled daily drift detection using `terraform plan -detailed-exitcode` that auto-opens a GitHub Issue on drift (`exit 2`). |
| `.github/workflows/container-security.yml` | Container build, `Trivy` CVE gate, CycloneDX SBOM via `Syft`, and `Cosign` keyless signing setup. |
| `azure-pipelines/azure-pipelines-terraform.yml` | Multi-stage Azure DevOps YAML pipeline with reusable template calls and manual deployment gates. |
| `azure-pipelines/templates/security-scan.yml` | Reusable security-scanning template (`GitLeaks`, `Checkov`, `Trivy`). |
| `docs/rollback-and-gates.md` | Production release gates, rollback procedure, and Cloud-Init VM baseline. |

## Required Secrets (Zero Static Keys Preferred)
Configure **federated OIDC credentials** (`AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`) and optional `INFRACOST_API_KEY` in GitHub Actions / Azure DevOps Variable Groups. Never hardcode secrets in YAML.
