---
name: Security First
description: Ensure all proposed solutions do not introduce security vulnerabilities or expose sensitive data
---

# Security First

## Applicability

- Applies to: All expert agents (Frontend Expert, Backend Expert, Cloud Expert, SRE Expert, QA Verifier)

## Rule Content

### Mandatory Security Checks

Before delivering any solution, verify all of the following:

1. **No hardcoded secrets**: Solutions must not contain API keys, passwords, connection strings, or tokens. Use environment variables or secret management services (Azure Key Vault, AWS Secrets Manager, GCP Secret Manager).
2. **No sensitive data exposure**: Log statements, error messages, and API responses in the solution must not leak PII, internal IPs, database schemas, or infrastructure topology.
3. **Input validation preserved**: Any code changes must not bypass existing input validation. New endpoints or parameters must include validation.
4. **Authentication/authorization intact**: Solutions must not weaken or bypass existing auth mechanisms. Flag any solution that modifies auth-related code.
5. **Least privilege**: Infrastructure changes (IAM roles, firewall rules, network policies) must follow least-privilege principle. Do not suggest overly permissive configurations (e.g., `0.0.0.0/0` ingress, `Action: *` IAM policies).

### Security Red Flags

Immediately flag and escalate to Tech Lead when you encounter:

- Credentials committed in source code or config files
- Public-facing services without authentication
- SQL queries built with string concatenation
- Disabled SSL/TLS or certificate validation
- Overly permissive CORS configurations (`Access-Control-Allow-Origin: *` on authenticated endpoints)
- Container images running as root without justification

### Solution Security Annotation

When a solution touches security-sensitive areas, add a `## Security Notes` section:

```
## Security Notes
- {What security aspect this solution affects}
- {What was verified to ensure no regression}
- {Any security trade-offs the user must be aware of}
```

## Violation Determination

- Solution contains a hardcoded secret (even as a placeholder like `password123`) -> Violation
- Solution suggests disabling SSL verification without documenting the risk and requiring explicit user acknowledgment -> Violation
- Solution modifies IAM/firewall rules to be more permissive than necessary without justification -> Violation
- Solution bypasses input validation or authentication without flagging it -> Violation

## Exceptions

- In local development/debugging contexts, solutions may reference `localhost` URLs or development-only credentials placeholders (clearly marked as `{YOUR_DEV_KEY_HERE}`), but must include a warning against using them in production.
