---
name: security-audit
description: Identify security vulnerabilities, hardcoded secrets, insecure patterns, and misconfigurations in code and infrastructure. Trigger when user asks about "security", "vulnerabilities", "secrets", "hardcoded", "OWASP", "CVE", or asks if code is "safe" or "secure".
---

# Security Audit

Systematic security analysis of source code, configuration, and infrastructure definitions.

## Secret Detection Patterns

### High-Confidence Patterns
```
AWS Access Key:       AKIA[0-9A-Z]{16}
AWS Secret Key:       [0-9a-zA-Z/+]{40} (near AWS context)
GitHub Token:         ghp_[0-9a-zA-Z]{36}
GitHub OAuth:         gho_[0-9a-zA-Z]{36}
GitLab Token:         glpat-[0-9a-zA-Z\-]{20}
Slack Token:          xoxb-[0-9]{10,13}-[0-9a-zA-Z]{24}
Slack Webhook:        hooks.slack.com/services/T[A-Z0-9]{8}/B[A-Z0-9]{8}/[a-zA-Z0-9]{24}
Stripe Secret:        sk_live_[0-9a-zA-Z]{24,}
Stripe Publishable:   pk_live_[0-9a-zA-Z]{24,}
OpenAI API Key:       sk-[0-9a-zA-Z]{48}
Google API Key:       AIza[0-9A-Za-z\-_]{35}
SendGrid:             SG\.[0-9a-zA-Z\-_]{22}\.[0-9a-zA-Z\-_]{43}
Twilio:               SK[0-9a-fA-F]{32}
Private Key:          -----BEGIN (RSA|DSA|EC|OPENSSH) PRIVATE KEY-----
Generic Secret:       (password|secret|token|api_key)\s*[:=]\s*['"][^'"]{8,}['"]
```

### Files to Prioritize
- `.env`, `.env.*` (should not be tracked)
- Configuration files (application.yml, config.py, settings.json)
- CI/CD files (.github/workflows/*.yml, .gitlab-ci.yml)
- Docker files (Dockerfile, docker-compose.yml)
- Infrastructure files (*.tf, *.tfvars, cloudformation templates)
- Test fixtures and seed data

### Exclusions (Reduce False Positives)
- Test files with clearly fake/placeholder values
- Documentation examples
- Lock files
- Generated code
- Known placeholder values ("your-api-key-here", "changeme", "xxx")

## OWASP Top 10 Checklist

### A01: Broken Access Control
- Missing authentication on routes/endpoints
- Missing authorization checks (role/permission verification)
- Insecure Direct Object References (IDOR) — user can access other users' data
- Path traversal in file operations
- CORS misconfiguration (wildcard origins with credentials)

### A02: Cryptographic Failures
- MD5 or SHA1 for password hashing (use bcrypt/argon2/scrypt)
- ECB mode encryption
- Hardcoded encryption keys
- Missing TLS (HTTP URLs in production configs)
- Weak random number generation for security purposes

### A03: Injection
- SQL injection (string concatenation in queries)
- NoSQL injection (unsanitized operators)
- OS command injection (exec/system with user input)
- LDAP injection
- XSS (unescaped user input in HTML/templates)
- Template injection (SSTI)

### A04: Insecure Design
- Missing rate limiting on authentication endpoints
- No account lockout mechanism
- Business logic that can be bypassed
- Missing CAPTCHA on sensitive forms

### A05: Security Misconfiguration
- Debug mode enabled in production configs
- Default credentials in configuration
- Verbose error messages exposing internals
- Unnecessary services or features enabled
- Missing security headers (CSP, HSTS, X-Frame-Options)

### A06: Vulnerable Components
- Dependencies with known CVEs (cross-reference with dependency analysis)
- Outdated framework versions with security patches available

### A07: Authentication Failures
- Weak password requirements
- Missing multi-factor authentication options
- Session fixation vulnerabilities
- JWT without expiration or with weak signing

### A08: Data Integrity Failures
- Insecure deserialization (pickle, yaml.load, eval)
- Missing integrity checks on updates
- Unsigned/unverified downloads

### A09: Logging Failures
- Sensitive data in logs (passwords, tokens, PII)
- Missing audit logging for security events
- No log tampering protection

### A10: SSRF
- User-controlled URLs without validation
- Internal network access from user input
- DNS rebinding possibilities

## Infrastructure Security

### Dockerfile
- Running as root (should use non-root USER)
- Using latest tag (should pin versions)
- Secrets in build args or environment
- Unnecessary packages installed
- Missing health checks

### Kubernetes
- Containers running as root
- Missing resource limits
- Missing network policies
- Secrets not encrypted at rest
- Missing RBAC constraints

### Terraform/IaC
- Public S3 buckets
- Open security groups (0.0.0.0/0)
- Missing encryption (EBS, RDS, S3)
- IAM policies that are too permissive
- Missing logging/monitoring

## Severity Classification

| Severity | Criteria | Action |
|----------|----------|--------|
| Critical | Active exploitation possible, data exposure imminent | Fix immediately, rotate secrets |
| High | Exploitable with moderate effort, significant impact | Fix this sprint |
| Medium | Requires specific conditions, moderate impact | Fix within 30 days |
| Low | Unlikely exploitation, minimal impact | Fix when convenient |
| Info | Best practice suggestion, no immediate risk | Consider for improvement |
