## **SRE-397 – Pin and Lock Terraform Provider Dependencies**

**Scope:** `laa-oem` within `modernisation-platform-environments`, covering development, test, preproduction and production.

### **1. Review existing configuration**

- Identify all Terraform root configurations and provider version constraints.
- Identify providers inherited through reusable modules.
- Review Terraform versions used by the deployment workflows.
- Check existing lockfiles and `.gitignore` rules.

### **2. Pin dependencies**

Use the versions specified in SRE-397 for applicable dependencies.

| Dependency           | Required version |
| -------------------- | ---------------- |
| Terraform            | `1.17.3`         |
| AWS                  | `6.75.0`         |
| AzureRM              | `5.16.0`         |
| Google / Google Beta | `8.12.0`         |
| HCP                  | `0.115.0`        |
| Vault                | `2.2.2`          |
| Consul               | `2.1.1`          |

Only pin providers actually used by `laa-oem`. Retain reusable module version ranges unless they conflict with the required versions.

### **3. Generate and commit lockfiles**

Generate `.terraform.lock.hcl` for each root configuration, covering:

- `linux_amd64`
- `darwin_arm64`
- `darwin_amd64`

Confirm versions against the approved list and ensure checksums come from trusted provider sources.

### **4. Validate and deploy**

- Validate Terraform configuration and dependency compatibility.
- Review Terraform plans across all four environments.
- Investigate any unexpected infrastructure changes before approval.
- Raise a PR and link it to SRE-397.

## **Initial discovery**

Let's start with read-only discovery from the repository root:

```
find terraform/environments/laa-oem -name '*.tf'
```

```
grep -RnE 'required_providers|required_version|version[[:space:]]*=' \
  terraform/environments/laa-oem
```

```
find terraform/environments/laa-oem -name '.terraform.lock.hcl'
```

```
grep -RnE 'setup-terraform|terraform_version' .github/workflows
```

The path is assumed until we inspect the repository.

**We should establish the current dependency versions before making changes**, particularly whether pinning AWS to `6.75.0` introduces a provider upgrade or downgrade that could affect existing infrastructure. The target versions above are taken from the ticket and have not been independently verified.Hi N, apologies for missing the call. All good on my end, thanks. Happy to catch up as scheduled next week. I'll give you a shout if anything comes up in the meantime.
