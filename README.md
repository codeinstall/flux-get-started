# DWP Central Pipeline Security and Compliance Framework

The framework adds centrally managed security scans, compliance checks and merge approval requirements to application pipelines. Teams continue to own their build, test and deployment jobs.

Following the recent security incident, the new pipeline policy introduces centrally managed security scans, compliance checks and approval requirements across our repositories. The summary below explains how it works and what it means for our development workflow.

**Configuration baseline:** 4 December 2026  
**Source:** [DWP policies repository](https://dwp.gitlab-dedicated.com/dwp/secure-development/gitlab-security-policies/dwp-policies)

## Framework overview

| Control | Function |
|---|---|
| Pipeline execution policy | Injects central security and compliance jobs into application pipelines |
| Scan execution policy | Runs daily security scans on protected branches |
| Approval policies | Require security approval for qualifying findings before merging into protected branches |
| Vulnerability management policy | Automatically resolves findings that are no longer detected |

## Configuration

| File or directory | Purpose |
|---|---|
| `.gitlab/security-policies/policy.yml` | Approval rules, pipeline injection, daily scans and automatic vulnerability resolution |
| `dwp-policies.gitlab-ci.yml` | Scanning templates, compliance components and job configuration |
| `policy-ci/` | Compliance job definitions |
| `policy/` | Supporting policy logic |

## Pipeline integration

| Setting | Value | Behaviour |
|---|---|---|
| Policy | `DWP-Compliance-Policy` | Applies central security and compliance jobs |
| Strategy | `inject_ci` | Adds jobs to the application pipeline |
| Source project | `dwp/secure-development/gitlab-security-policies/dwp-policies` | Holds the central configuration |
| Included file | `dwp-policies.gitlab-ci.yml` | Defines the injected jobs |
| Include reference | No explicit `ref` | Uses the source project’s default branch |
| CI skipping | `allowed: false` | Policy execution cannot be skipped through CI skip instructions |
| Job suffix | `never` | Keeps policy job names without an added suffix |
| Early policy stage | `.pipeline-policy-pre` | Runs before `.pre` |
| Late policy stage | `.pipeline-policy-post` | Runs after `.post` |

Job rules and dependencies determine execution within the pipeline.

## Security scans and compliance checks

| Capability | Function | Selection |
|---|---|---|
| Advanced SAST | Scans application source code for security vulnerabilities | Supported source files including Java, Python, Go, JavaScript, TypeScript, C# and Ruby |
| SpotBugs SAST | Provides additional static analysis | Repositories containing Groovy files |
| Secret detection | Detects exposed credentials and secrets | Eligible branch and MR pipelines |
| Dependency scanning | Identifies vulnerabilities in application dependencies | Dependency files supported by the configured scanners |
| SBOM-based dependency scanning | Provides dependency scanning through the newer SBOM-based job | Skips repositories without supported files |
| Infrastructure-as-code scanning | Identifies security issues in infrastructure definitions | Supported IaC files |
| Container scanning enforcement | Applies the central container scanning check | Configured with `allow_failure: true` |
| Compliance checks | Applies resource tagging, component, package proxy, service account token and container image consumption checks | Job-specific rules |

## Pipeline execution rules

| Condition | Behaviour |
|---|---|
| A branch has an open MR | Jobs using the shared duplication rule run through the MR pipeline instead of the branch pipeline |
| A bot or downstream pipeline matches an exclusion | The affected job is skipped |
| Required files are absent | The scanner follows its file-selection rules |
| A job uses `allow_failure: true` | Its failure produces a warning without failing the overall pipeline |
| Security approval is outstanding | The MR remains blocked from merging |

**A successful pipeline does not remove a security approval requirement.** Pipeline status and merge approval are separate controls.

## Merge approval policies

The approval policies target protected branches. Each rule sets `vulnerabilities_allowed: 0`, so a qualifying finding triggers the approval requirement.

| Policy | Severity | Additional criteria | Evaluation fallback |
|---|---|---|---|
| SAST | High and Critical | False-positive filter | Closed |
| API fuzzing | High and Critical | Scan findings | Closed |
| Coverage fuzzing | High and Critical | Scan findings | Closed |
| DAST | High and Critical | Scan findings | Closed |
| Container scanning | High and Critical | Vulnerability enrichment criteria | Closed |
| Dependency scanning | High and Critical | Vulnerability enrichment criteria | Open |
| Malicious dependency packages | All listed severities, including Low, Info and Unknown | `is_malicious: true` | Open |
| Secret detection | High and Critical | Secret detection findings | Closed |

### Finding selection

| Setting | Value |
|---|---|
| Rule-level finding states | `new_needs_triage`, `detected`, `confirmed` |
| Scanner-level states for SAST, dependency and container scanning | `new_needs_triage` |
| SAST false-positive filter | `false_positive: false` |
| Dismissed and resolved states | Excluded from the configured state selections |
| Low and Medium SAST findings | Excluded from the SAST severity selection |

### Dependency and container enrichment

| Attribute | Required value |
|---|---|
| False positive | `false` |
| Fix available | `true` |
| Known exploitation | `true` |
| EPSS score | Greater than `0.1` |
| Missing enrichment data | Block |

These settings form part of the dependency and container approval criteria alongside severity and finding state.

### Approval requirements

| Requirement | Behaviour |
|---|---|
| Approval count | One |
| Named approvers | `adam-moss`, `sachin.singh8`, `steven.taylor`, `jack.hindley` |
| Approval by the MR author | Not permitted |
| Approval by commit authors | Not permitted |
| New commits | Remove existing approvals |
| Changes to approval rules | Not permitted through the MR |
| Password confirmation | Required when approving |
| Policy bot messages | Enabled |

Approval comes from one of the named users. Maintainer status alone does not satisfy the configured requirement.

### Evaluation fallback

| Setting | Behaviour |
|---|---|
| `fail: closed` | Keeps the approval requirement restrictive when policy evaluation fails |
| `fail: open` | Applies permissive fallback when policy evaluation fails |
| Missing enrichment data: `block` | Applies the explicit block action for unavailable enrichment data |

Fallback behaviour is separate from approval requirements triggered by qualifying findings.

## Approvals and exceptions

| Route | Scope |
|---|---|
| Named security approval | Satisfies the relevant MR approval requirement |
| Project exclusion | Excludes an explicitly listed project from an individual policy |
| Finding-state exclusion | Removes dismissed and resolved findings from the configured state selections |
| Compliance job exclusion | Excludes a named project from a specific compliance check |
| Resource tagging sign-off | Supports documented project exceptions for the tagging check |

The approval-policy exclusions in this baseline cover the central policy repositories. RACO has no listed exclusion.

The framework has no environment-specific approval exception for Dev, Test, Stage or Prod. Approval scope is based on protected branches.

## Daily security scans

| Setting | Value |
|---|---|
| Policy | `Daily Scan` |
| Status | Enabled |
| Branch scope | Protected branches |
| Schedule | `3 0 * * *` |
| Schedule anchor | 00:03 UTC daily |
| Distribution | Random across a six-hour window |
| Scanners | Secret detection, SAST and dependency scanning |
| Runner tag | `dwp-aws-x86-linux-l` |
| CI skipping | Not permitted |
| SAST memory | Additional scanner and Java memory allocation |
| Maven options | Skip tests and verification |

Daily scans provide security coverage independently of code changes. Application tests remain part of the application pipeline.

## Automatic vulnerability resolution

| Setting | Value |
|---|---|
| Policy | `Vulnerability Auto Resolver` |
| Status | Enabled |
| Rule | `no_longer_detected` |
| Action | `auto_resolve` |

The policy automatically resolves findings that meet the “no longer detected” criteria.

## Developer workflow

| Situation | Required action |
|---|---|
| A qualifying vulnerability is found | Remediate the finding or obtain approval from a named security approver |
| Security approval is required | Submit the MR and associated findings to a named approver |
| Further code changes are required | Complete the changes before approval because new commits remove approvals |
| The pipeline passes with warnings | Satisfy any outstanding MR approval requirement before merging |
| The central CI template changes | Start a fresh pipeline to load the updated configuration |
| A central approval policy changes | The updated policy applies through GitLab policy propagation |
| A project exception is required | Submit the request to the central policy owners |

Central configuration is maintained in the policy repository. Application teams do not copy or maintain the injected job definitions.
