# Security and privacy — requirements

- Threat model before development: tenant isolation, broken access controls, credential theft, injection, unsafe files, duplicate posting, privilege escalation and data leakage.
- Secure identity/session design; server-side company, branch and action authorization; least privilege and relevant approval segregation.
- Clinical records: purpose-based access, consent when applicable, versioning, audit of viewing/modification, controlled emergency access design and protected links to financial services.
- Regulated pharma records: role-based release/disposition, traceability, approvals, versioned documents and tamper-evident audit design.
- Encrypted transport, protected storage and key management; secrets outside version control; sanitize logs, exports and analytics.
- Separate development, test, staging and production. Synthetic demonstration/test records only; do not publish personal or proprietary data.
- Dependency/license scanning, vulnerability review, backup and restore rehearsal, migration testing, operational monitoring and incident response.
- Privacy impact assessment, hosting/retention requirements and current legal/regulatory review for each target jurisdiction before production.
- AI: least-privilege tools, prompt-injection defenses, human approval of sensitive actions, no autonomous clinical prescribing or diagnosis, no clinical data in public AI prompts.

No claims of certification, compliance or production readiness. Establish measurable security acceptance criteria and independent review.
