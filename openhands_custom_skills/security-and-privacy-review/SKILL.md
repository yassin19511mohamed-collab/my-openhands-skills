---
name: security-and-privacy-review
description: Review application changes for common security, data-protection, and privacy risks.
---

# Security and Privacy Review

Use this skill when implementing authentication, accounts, APIs, storage, uploads, network access, logs, or handling personal information.

## Review checklist
- Authentication and authorization are enforced on the server, not only in the UI.
- Users can access only data they are permitted to access.
- Inputs are validated and outputs are safely encoded.
- Secrets and credentials are not committed, hardcoded, or exposed in client bundles.
- Sensitive data is not unnecessarily written to logs, analytics, crash reports, or debug output.
- Database queries use safe parameterization or ORM protections.
- File uploads and downloads have appropriate validation and access controls.
- Sessions, tokens, and PINs are handled safely for the chosen threat model.
- Dependencies and configuration are not changed without understanding security impact.
- Errors do not reveal secrets or private records.

## Harmony-specific privacy rule
Treat each partner's private onboarding answers and sharing choices as access-controlled data. Enforce sharing permissions in backend logic. Do not reveal private answers indirectly through generated questions, summaries, reports, logs, or error messages. Test both allowed and denied access paths.

## Rules
- Do not claim an application is secure based on a superficial review.
- Do not perform destructive security testing against systems without authorization.
- Explain severity, evidence, impact, and a practical remediation for each finding.
- Preserve privacy by using synthetic test data whenever possible.

## Output
Report findings by severity, evidence, affected component, recommended fix, and verification status. Clearly state review limitations.
