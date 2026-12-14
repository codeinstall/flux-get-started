
### **Title**

Pin and Lock Terraform Provider Dependencies for LAA OEM

### **Description**

Pin Terraform provider dependencies to known-good versions and commit the Terraform lockfile to prevent unintended provider upgrades and mitigate supply chain security risks.

### **Scope**

- `laa-oem` within `modernisation-platform-environments`
- Development, test, preproduction and production

### **Implementation**

- Pin applicable provider versions in the Terraform root configuration.
- Generate and commit `.terraform.lock.hcl` with Linux and macOS platform checksums.
- Review Terraform version constraints against SRE-397 requirements.

### **Acceptance Criteria**

- Provider versions match the approved versions.
- Terraform lockfile is committed.
- Terraform plans complete successfully across all four environments.
- No unintended infrastructure changes.
- PR reviewed and merged.

**Related ticket:** SRE-397
