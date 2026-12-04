DWP Central Pipeline Security and Compliance Framework
The central pipeline framework introduces centrally managed security scanning, compliance checks and merge request approval policies for projects within its assigned scope.

Application pipelines continue to define their build, test and deployment workflows. The framework adds security and compliance jobs through GitLab policy configuration and applies approval requirements to qualifying scan findings.

This page describes the configuration reviewed on 4 December 2026.
Configuration and ownership
Configuration	Purpose
.gitlab/security-policies/policy.yml	Defines approval policies, pipeline injection, scheduled scans and automatic vulnerability resolution
dwp-policies.gitlab-ci.yml	Includes scanning templates and compliance components and configures their jobs
policy-ci/	Contains supporting compliance job definitions
policy/	Contains supporting policy logic
Source repository: DWP policies

The framework separates three controls:
Control	Responsibility
Pipeline execution policy	Adds centrally maintained jobs to application pipelines
Scan execution policy	Schedules security scans on protected branches
Approval policies	Determine when scan findings require additional approval before merging
Central pipeline integration
The DWP-Compliance-Policy uses pipeline_config_strategy: inject_ci and includes the central pipeline file:
pipeline_config_strategy: inject_ci
skip_ci:
  allowed: false
suffix: never
content:
  include:
    - project: dwp/secure-development/gitlab-security-policies/dwp-policies
      file: dwp-policies.gitlab-ci.yml
The include does not specify a ref. The framework therefore does not expose an application-side version pin in this configuration.

Central jobs use the reserved policy stages:
Stage	Position
.pipeline-policy-pre	Before the application pipeline’s .pre stage
.pipeline-policy-post	After the application pipeline’s .post stage
Individual jobs also define their own dependencies, rules and failure behaviour. Stage placement alone should not be used to infer when every job starts.
Security scanning
The central template configures SAST, secret detection, dependency scanning and infrastructure-as-code scanning. It also includes container scanning enforcement and other compliance components.
Capability	Configuration shown
Advanced SAST	Selects supported source files, including Java, Python, Go, JavaScript, TypeScript, C# and Ruby
SpotBugs SAST	The visible job rule selects repositories containing Groovy files
Secret detection	Runs on eligible branch and merge request pipelines
Dependency scanning	Includes existing scanner jobs and a newer SBOM-based dependency scanning job
SBOM-based dependency scanning	Sets DS_SKIP_IF_NO_SUPPORTED_FILES: "true"
Container scanning enforcement	Included as a central component with allow_failure: true
Compliance checks	Includes resource tagging, component policy, package proxy, service account token, container image consumption and other checks
Shared rules suppress selected bot and downstream pipeline runs. Jobs using the duplication rule skip branch pipelines when an open merge request exists so the corresponding MR pipeline can perform the checks.

Exclusions are job-specific. They should not be interpreted as a blanket exemption from the framework.
Merge request approval policies
Approval policies apply to protected target branches and evaluate scan findings independently of the overall pipeline result.

A pipeline can pass with warnings while its merge request still requires security approval. Job failure handling and merge approval are separate controls.

The configuration includes these policies:
Policy	Severity selection	Additional configuration
SAST	High and Critical	Scanner-level filter includes false_positive: false
API fuzzing	High and Critical	Scan-finding approval rule
Coverage fuzzing	High and Critical	Scan-finding approval rule
DAST	High and Critical	Scan-finding approval rule
Container scanning	High and Critical	Includes vulnerability enrichment filters
Dependency scanning	High and Critical	Includes vulnerability enrichment filters
Malicious dependency packages	Critical, High, Medium, Low, Info and Unknown	Selects is_malicious: true
Secret detection	High and Critical	Includes new, detected and confirmed findings
The rules set vulnerabilities_allowed: 0. A finding must match the applicable rule criteria to trigger its approval requirement.

For SAST, the rule-level finding states are:
vulnerability_states:
  - new_needs_triage
  - detected
  - confirmed
branch_type: protected
The SAST scanner entry additionally specifies new_needs_triage and false_positive: false. Low and Medium findings are outside this policy’s configured severity selection.
Dependency and container enrichment settings
The dependency and container scanner entries contain:
vulnerability_attributes:
  false_positive: false
  fix_available: true
  known_exploited: true
  epss_score:
    operator: greater_than
    value: 0.1
  enrichment_data_unavailable:
    action: block
These attributes form part of the configured evaluation criteria. The severity description alone is insufficient to describe the complete rule.

Missing enrichment data has an explicit block action.
Required approvers
The policies shown require one approval from the configured named users:
- adam-moss
- sachin.singh8
- steven.taylor
- jack.hindley
Although the policy descriptions refer to “Maintainer approval”, the approval actions explicitly list these users. Maintainer status alone should not be assumed to satisfy the policy.

The approval settings also:
- Prevent approval by the MR author.
- Prevent approval by commit authors.
- Remove approvals when a new commit is added.
- Prevent editing of approval rules.
- Require a password when approving.
Evaluation fallback
Policy	Configured fallback
SAST, API fuzzing, coverage fuzzing, DAST, container scanning and secret detection	fail: closed
Dependency scanning and malicious dependency packages	fail: open
Fallback behaviour concerns policy evaluation failures. It is separate from the approval action for matching findings and the explicit handling of missing enrichment data.
Daily security scans
The Daily Scan policy schedules scans on protected branches.
Setting	Value
Cadence	3 0 * * *
Timezone	UTC
Distribution window	21600 seconds, equivalent to six hours
Distribution	Random
Scanners	Secret detection, SAST and dependency scanning
Runner tag	dwp-aws-x86-linux-l
CI skipping	Not allowed
The schedule is anchored at 00:03 UTC each day, with execution distributed across the configured six-hour window.

Scheduled SAST configuration also provides additional memory and Maven options that skip tests and verification. These scans complement the application’s test pipeline.
Automatic vulnerability resolution
The Vulnerability Auto Resolver policy is enabled with:
rules:
  - type: no_longer_detected
    scanners: []
    severity_levels: []
actions:
  - type: auto_resolve
This introduces automatic resolution for findings that meet the policy’s “no longer detected” evaluation.
Working with the framework
Developers should review both pipeline results and MR approval requirements before merging.

When security approval is required:
1. Review the policy identified in the MR.
2. Inspect the associated findings and scan reports.
3. Address qualifying findings or request review from a configured approver.
4. Complete code changes before requesting approval because new commits remove existing approvals.
Central template updates are maintained in the policy repository. Application teams do not copy these centrally injected definitions into their repositories.

For changes to the injected CI configuration, create a fresh pipeline so its configuration can be resolved again. Approval-policy changes are managed through the central policy configuration and its propagation to affected projects.
