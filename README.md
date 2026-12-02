
Hi all, two issues are still affecting RACO recovery:

- **Gateway connectivity:** Integration confirmed the non-prod ingress and egress gateways are down pending ADM/PO confirmation to restore them. We’re getting 502s when Token Manager requests Cognito tokens, causing startup to fail. We’ve asked for an ETA for DEV and TEST.
- **Dependency scanning approval:** Our MRs still require Dependency Scanning Vulnerability Policy approval even though the vulnerabilities have been resolved. Other teams are seeing the same issue. We’ve asked WAS for advice on the fix. The published blueprint update covers Container Scanning but hasn’t been confirmed to resolve this dependency-scanning issue.
