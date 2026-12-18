UPDATE EXISTING

| Date | What happened? | Impact to RACO | What actions did RACO take? |
|---|---|---|---|
| 30 Nov – 1 Dec 2026 | GitLab personal access tokens revoked and prohibited. | Existing authentication methods were affected, requiring changes to local development environments. | Coordinated removal of personal access tokens and SSH keys and migrated repository authentication to OAuth. |
| 30 Nov – 16 Dec 2026 | GitLab maintainer access restricted. | Reduced permissions restricted the team's ability to manage repositories, configuration and access independently. | Reviewed and reworked GitLab configuration and permissions. Investigated access issues and coordinated account recovery requests. |
| 30 Nov – 1 Dec 2026 | Cognito credentials rotated. | Authentication failures required investigation to establish whether they were related to credential rotation or gateway availability. | Requested inclusion of RACO in the centrally managed credential rotation and worked with HCS and Citizen Information Platform Support to investigate continued authentication failures. |
| 30 Nov – 9 Dec 2026 | Non-production ingress and egress gateways taken down. | Microservices failed to start due to downstream connectivity issues. Token Manager received repeated HTTP 502 errors when requesting Cognito tokens. Deployments and integration testing were disrupted. | Investigated service failures and engaged HCS and Integration teams. Implemented temporary pipeline changes to allow remediation to progress. Confirmed TEST gateway recovery on 3 December, DEV egress on 4 December and DEV gateway connectivity on 9 December. |
| 30 Nov – 18 Dec 2026 | New pipeline security rules enforced. | Previously compliant pipelines failed additional security checks. Remediated and peer-approved merge requests continued to require secondary approval, delaying delivery. | Reviewed central security policies, engaged Secure Development and WAS, documented approval requirements in Confluence and coordinated remediation across affected repositories. |
| 4 Dec 2026 | Redis credentials rotated. | Three microservices experienced temporary authentication failures. | Rotated credentials across DEV and TEST and confirmed successful connectivity from the affected microservices. |






ADDITIONAL

| Date | What happened? | Impact to RACO | What actions did RACO take? |
|---|---|---|---|
| 26–27 Nov 2026 | Cyber security incident identified. | Engineering resources were required to assess potential exposure across RACO services and infrastructure. | Reviewed application credentials, infrastructure access, IAM policies and deployment pipeline dependencies. |
| 27 Nov – 10 Dec 2026 | Intermittent GitLab Dedicated outages, API failures and rate limiting. | Repository access, pipeline execution and merge requests were repeatedly disrupted. | Investigated failures, reported platform issues and reran affected pipelines following recovery. |
| 30 Nov 2026 | Development restricted to security remediation. | Planned feature development and existing engineering commitments were deprioritised. | Reallocated engineering resources to vulnerability remediation, credential rotation and service recovery across RACO repositories. |
| 30 Nov – 4 Dec 2026 | Application secrets, encryption and hashing keys reviewed. | Credential rotation raised potential implications for existing hashed identifiers and encrypted data stored in DocumentDB, Redis and S3. | Rotated RACO-managed credentials, assessed the impact of key rotation and identified the need for a documented production rotation and data recovery process. |
| 30 Nov – 18 Dec 2026 | Container and dependency vulnerabilities identified. | Existing application dependencies and container base images required updates across multiple microservices. | Updated affected packages, reviewed transitive dependencies and coordinated updated Node and LibreOffice base images through Nexus. |
| 30 Nov – 18 Dec 2026 | Pipeline security configuration vulnerabilities identified. | Existing CI/CD configurations were flagged under newly enforced security controls, requiring changes across repositories. | Updated container image references and progressed remediation of deployment resource groups and artefact retention settings. |
| 1–16 Dec 2026 | Security approval and reporting issues. | Merge requests remained blocked despite remediation due to historical findings, expired security reports and additional approval requirements. | Investigated security reports, reran pipelines and engaged Secure Development through the additional approval process. |
| 15–18 Dec 2026 | Microservice Assessment (MSA) activities delayed. | Planned remediation, validation and rollout of MSA-related changes were interrupted. | Resumed outstanding MSA pipeline and Helm configuration changes alongside security remediation activities. |
| 16 Dec 2026 | Secret detection false positives. | Dummy credentials used in unit tests and generated reports triggered security findings, delaying merge requests. | Updated test values, regenerated affected reports and investigated Git history redaction requirements with Secure Development. |




HASHICORP INCIDENT

| Date | What happened? | Impact to RACO | What actions did RACO take? |
|---|---|---|---|
| 11 Dec 2026 | Upstream Terraform and OpenTofu registries blocked through Nexus following a separate HashiCorp security incident. | Infrastructure changes requiring new or uncached providers and modules were blocked, affecting delivery of new infrastructure and enhancements to existing services. | Assessed the impact on planned infrastructure delivery and identified dependencies requiring restoration of upstream registry access. |
