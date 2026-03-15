---
description: Scan repository for security vulnerabilities, hardcoded secrets, and insecure patterns
argument-hint: "<repo path, file, or URL>"
---

# /security-scan

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Comprehensive security analysis covering secrets detection, OWASP patterns, infrastructure misconfigurations, and supply chain risks.

## Usage

```
/security-scan <repo path or URL>
```

Run security scan on: @$1

If no path is provided, scan the current working directory.

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                    SECURITY SCAN                                │
├─────────────────────────────────────────────────────────────────┤
│  STANDALONE (always works)                                      │
│  ✓ Hardcoded secrets and API key detection                     │
│  ✓ OWASP Top 10 vulnerability patterns                        │
│  ✓ Authentication and authorization review                     │
│  ✓ Input validation and sanitization checks                    │
│  ✓ Cryptography usage analysis                                 │
│  ✓ Docker and IaC security assessment                          │
│  ✓ CI/CD pipeline security review                              │
│  ✓ Sensitive data exposure risks                               │
├─────────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                     │
│  + Source control: Check commit history for leaked secrets      │
│  + Monitoring: Correlate with runtime security events           │
│  + Knowledge base: Check against security policies              │
└─────────────────────────────────────────────────────────────────┘
```

## Scan Categories

### 1. Secrets Detection
- API keys, tokens, passwords in source code
- Private keys and certificates
- Connection strings with embedded credentials
- .env files tracked in version control
- Secrets in CI/CD configuration files
- Base64-encoded secrets
- Common patterns: `AKIA*` (AWS), `sk-*` (OpenAI/Stripe), `ghp_*` (GitHub)

### 2. OWASP Top 10
- **A01 Broken Access Control** — Missing auth checks, IDOR, path traversal
- **A02 Cryptographic Failures** — Weak algorithms, plaintext storage, missing TLS
- **A03 Injection** — SQL, NoSQL, OS command, LDAP, XSS
- **A04 Insecure Design** — Missing rate limits, business logic flaws
- **A05 Security Misconfiguration** — Debug mode, default credentials, verbose errors
- **A06 Vulnerable Components** — Outdated deps with known CVEs
- **A07 Auth Failures** — Weak passwords, missing MFA, session fixation
- **A08 Data Integrity Failures** — Insecure deserialization, unsigned updates
- **A09 Logging Failures** — Missing audit logs, sensitive data in logs
- **A10 SSRF** — Unvalidated URLs, internal network access

### 3. Infrastructure Security
- Dockerfile best practices (non-root, minimal base, no secrets in layers)
- Kubernetes manifests (RBAC, network policies, resource limits)
- Terraform/CloudFormation (public S3, open security groups, no encryption)
- CI/CD pipelines (secret handling, artifact signing)

### 4. Data Protection
- PII handling patterns
- Encryption at rest and in transit
- Data retention and deletion
- GDPR/CCPA compliance indicators
- Logging of sensitive data

## Output

```markdown
# Security Scan Report: [repo name]

## Threat Level: 🔴 Critical / 🟠 High / 🟡 Medium / 🟢 Low

## Summary
| Category              | Findings | Severity |
|-----------------------|----------|----------|
| Secrets               | 2        | 🔴 Critical |
| Injection             | 3        | 🟠 High |
| Auth/Authz            | 1        | 🟡 Medium |
| Infrastructure        | 2        | 🟡 Medium |
| Data Protection       | 1        | 🟢 Low |

## Critical Findings 🔴
| # | Category | File:Line | Finding | Remediation |
|---|----------|-----------|---------|-------------|
| 1 | Secrets  | config/db.ts:14 | Hardcoded DB password | Move to env variable |
| 2 | Secrets  | .env.production:3 | Tracked .env with API key | Add to .gitignore, rotate key |

## High Severity 🟠
| # | Category | File:Line | Finding | Remediation |
|---|----------|-----------|---------|-------------|
| 1 | Injection | api/users.ts:45 | Raw SQL query with user input | Use parameterized queries |

## Medium & Low Severity
[Grouped findings with remediation steps]

## Security Posture Summary
- **Authentication**: [assessment]
- **Authorization**: [assessment]
- **Input Validation**: [assessment]
- **Cryptography**: [assessment]
- **Logging & Monitoring**: [assessment]
- **Infrastructure**: [assessment]

## Remediation Priority
1. 🔴 **Immediately**: Rotate leaked secrets, fix injection vulnerabilities
2. 🟠 **This sprint**: Address auth gaps, add input validation
3. 🟡 **Next sprint**: Infrastructure hardening, logging improvements
```

## Tips

1. **Scope it** — "Only check for secrets" or "focus on the API layer" to narrow scope.
2. **False positives** — Tell me about test fixtures or mock data to reduce noise.
3. **Compliance** — Add "check HIPAA compliance" or "SOC 2 readiness" for targeted checks.
