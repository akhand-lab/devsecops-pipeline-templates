# Production Gates, Rollback & Cloud-Init Baseline

## Mandatory Production Gates
1. Formatting (`terraform fmt -check`) and `tflint` pass with zero errors.
2. Security scans (`GitLeaks`, `Checkov`, `Trivy`) report zero `HIGH`/`CRITICAL` blockers.
3. Cost delta reviewed via `Infracost` on Pull Request.
4. Minimum **2 senior reviewers** approve PR (`CODEOWNERS` enforced).
5. Protected Environment (`production`) manual approval granted before `apply`.

## Rollback Strategy
- **Code/IaC Revert:** `git revert <bad-commit>` → PR → automated plan review → apply (never manually edit Azure Portal resources).
- **State Recovery:** Azure Storage Blob versioning & soft delete allow restoring a prior locked state snapshot if emergency recovery is approved.
- **Post-Incident:** Capture timeline, root cause, and preventive Azure Policy/Checkov rule in an ADR.

## Sample Cloud-Init Baseline (VM Bootstrapping)
```yaml
#cloud-config
package_update: true
packages:
  - jq
  - curl
  - unattended-upgrades
runcmd:
  - systemctl enable --now unattended-upgrades
```
