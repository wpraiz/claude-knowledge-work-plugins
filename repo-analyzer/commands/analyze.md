---
description: Run a comprehensive analysis of a repository covering structure, quality, security, dependencies, and architecture
argument-hint: "<repo path, URL, or current directory>"
---

# /analyze

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Run a full-spectrum repository analysis. This is the master command that covers all dimensions.

## Usage

```
/analyze <repo path or URL>
```

Analyze the provided repository: @$1

If no path or URL is provided, analyze the current working directory.

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                    FULL REPO ANALYSIS                           │
├─────────────────────────────────────────────────────────────────┤
│  STANDALONE (always works)                                      │
│  ✓ Directory structure and organization mapping                 │
│  ✓ Language and framework detection                             │
│  ✓ Code quality metrics (complexity, duplication, patterns)     │
│  ✓ Dependency health and vulnerability scan                     │
│  ✓ Security posture assessment                                  │
│  ✓ Architecture pattern identification                          │
│  ✓ Documentation coverage analysis                              │
│  ✓ Tech debt estimation and hotspot detection                   │
│  ✓ Test coverage and strategy assessment                        │
│  ✓ CI/CD and DevOps maturity evaluation                         │
├─────────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                     │
│  + Source control: Pull repo data, PR history, contributor stats│
│  + Project tracker: Correlate code with open issues/tickets     │
│  + Monitoring: Include runtime performance and error data       │
│  + Knowledge base: Check against team standards and ADRs        │
└─────────────────────────────────────────────────────────────────┘
```

## Analysis Process

### Phase 1 — Reconnaissance
1. Map the full directory tree (ignore node_modules, .git, vendor, dist, build)
2. Identify languages, frameworks, and build systems
3. Detect monorepo vs single-repo structure
4. Find configuration files (CI, linters, formatters, Docker, etc.)

### Phase 2 — Structure Analysis
1. Map module/package boundaries
2. Identify entry points and main flows
3. Detect layering patterns (MVC, Clean Architecture, Hexagonal, etc.)
4. Map dependency graph between internal modules

### Phase 3 — Code Quality
1. Scan for code smells (god classes, long methods, deep nesting)
2. Identify duplication patterns
3. Assess naming conventions and consistency
4. Check error handling patterns
5. Evaluate test quality and coverage indicators

### Phase 4 — Dependency Audit
1. Parse dependency manifests (package.json, requirements.txt, Cargo.toml, go.mod, etc.)
2. Flag outdated or deprecated dependencies
3. Identify known vulnerabilities (CVE references)
4. Detect unused or phantom dependencies
5. Check for license compatibility issues

### Phase 5 — Security Scan
1. Search for hardcoded secrets, API keys, tokens
2. Check for OWASP Top 10 patterns
3. Evaluate authentication and authorization patterns
4. Check for insecure configurations
5. Scan Dockerfiles and IaC for misconfigurations

### Phase 6 — Documentation & DX
1. Assess README completeness
2. Check for API documentation
3. Evaluate inline documentation quality
4. Check for contributing guidelines, changelog, license
5. Assess onboarding friction

## Output

```markdown
# Repository Analysis Report: [repo name]

## Executive Summary
[2-3 sentence overview with overall health score]

## Health Score Dashboard
| Dimension          | Score | Grade | Key Finding                    |
|--------------------|-------|-------|--------------------------------|
| Structure          | 85/100| A     | Clean modular organization     |
| Code Quality       | 72/100| B     | Some complexity hotspots       |
| Dependencies       | 60/100| C     | 12 outdated, 2 vulnerable      |
| Security           | 90/100| A     | No secrets found, good auth    |
| Documentation      | 45/100| D     | Missing API docs, sparse README|
| Test Coverage      | 68/100| B-    | Unit tests good, no e2e        |
| DevOps Maturity    | 78/100| B+    | CI present, no staging env     |
| **Overall**        | **71**| **B** |                                |

## Repo Identity
- **Languages**: [breakdown with percentages]
- **Framework(s)**: [detected frameworks]
- **Build System**: [build tools]
- **Package Manager**: [package manager]
- **Repo Type**: [monorepo / single-app / library / microservice]
- **Size**: [files, LOC, contributors]

## Architecture Map
[ASCII diagram of module relationships and data flow]

## Critical Issues 🔴
| # | Category | File | Description | Severity |
|---|----------|------|-------------|----------|
| 1 | Security | ... | ... | Critical |

## Warnings ⚠️
| # | Category | File | Description | Impact |
|---|----------|------|-------------|--------|
| 1 | Deps     | ... | ... | Medium |

## Recommendations
### Quick Wins (< 1 day)
- [immediate improvements]

### Medium Term (1-2 weeks)
- [structural improvements]

### Strategic (1+ month)
- [architectural improvements]

## Detailed Findings
[Expandable sections for each dimension]
```

## If Connectors Available

If **~~source control** is connected:
- Pull repo metadata, branch structure, PR history
- Analyze contributor patterns and bus factor
- Check branch protection and merge policies

If **~~project tracker** is connected:
- Correlate code complexity with open issues
- Identify areas with most bug tickets
- Check for stale issues referencing deleted code

If **~~monitoring** is connected:
- Include runtime error rates and performance metrics
- Identify code paths with highest error frequency
- Correlate code quality with production incidents

## Tips

1. **Start broad** — Run `/analyze` first, then drill into specific areas with other commands.
2. **Focus areas** — Add context like "focus on security" or "I'm worried about dependencies".
3. **Compare over time** — Run periodically to track improvement trends.
