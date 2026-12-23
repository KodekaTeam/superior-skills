---
name: superior-security
description: Plan or review defensive application security across trust boundaries, including threat modeling, security requirements, file processing, browser rendering and sensitive data lifecycles. Use for security architecture or risks spanning components. Route isolated REST hardening, database policies and CI/CD controls to their domain skills. Skip ordinary feature work without a material security decision.
---

# Superior Security

Identify what must remain protected, from whom and at what cost of failure. Follow the requested scope. Keep planning and reviews read-only unless implementation is requested. Work from authorized artifacts and isolated fixtures. Never expose real secrets or customer records in examples, tests or reports.

## Choose the relevant boundary

- For a new system or changed trust relationship, use [threat modeling](references/threat-modeling.md).
- For a PRD or acceptance criteria, use [security requirements](references/security-requirements.md).
- For browser rendering and transitions into interpreters, use [application security](references/application-security.md).
- For uploads, conversions, previews or downloads, use [file processing](references/file-upload-and-processing.md).
- For collection, sharing, retention or deletion, use [sensitive data](references/sensitive-data-protection.md).

Load only relevant references. Trace the actual actor, authority and data path. Distinguish a proposed risk from a verified defect and a configured control from observed enforcement.

## Assign and verify controls

Use `superior-api-security` for endpoint, session, webhook and abuse controls, `superior-database` for persistence and isolation, and `superior-delivery` for build trust and production configuration. If a specialist is unavailable, identify unresolved checks explicitly. Keep one owner per decision.

For each material risk, connect the business consequence to a control owner, a permitted outcome, a prohibited outcome and the evidence needed. Prioritize reach and harm, including irreversible disclosure. Prefer established platform protections. Explain residual risk and unresolved policy decisions. Never claim certification from a checklist.

For changes, verify the affected boundary with safe synthetic data and report the environment and gaps. For plans, present checks as future work. Use `superior-docs` when available for requested requirements or verified material changes unless documentation is declined.
