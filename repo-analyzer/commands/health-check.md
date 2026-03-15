---
description: Quick health check of a repository with pass/fail indicators
argument-hint: "<repo path or URL>"
---

# /health-check

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Fast, opinionated health check that gives you a pass/fail view of repository fundamentals.

## Usage

```
/health-check <repo path or URL>
```

Run a health check on: @$1

If no path or URL is provided, check the current working directory.

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                    QUICK HEALTH CHECK                           │
├─────────────────────────────────────────────────────────────────┤
│  STANDALONE (always works)                                      │
│  ✓ 30-second pass/fail assessment                              │
│  ✓ Checks 20+ health indicators                                │
│  ✓ No deep analysis — just surface-level signals               │
│  ✓ Ideal for first impressions or CI gates                     │
├─────────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                     │
│  + Source control: Check branch hygiene, stale branches         │
│  + Monitoring: Include uptime and error rate signals            │
└─────────────────────────────────────────────────────────────────┘
```

## Health Indicators

### Essentials
- [ ] Has README.md
- [ ] Has LICENSE file
- [ ] Has .gitignore
- [ ] Has lock file matching package manager
- [ ] No secrets or API keys in tracked files

### Code Hygiene
- [ ] Linter configured (ESLint, Pylint, Rubocop, etc.)
- [ ] Formatter configured (Prettier, Black, gofmt, etc.)
- [ ] Pre-commit hooks or equivalent
- [ ] Consistent file naming convention
- [ ] No files > 500 lines (warning at 300)

### Testing
- [ ] Test directory or test files exist
- [ ] Test runner configured
- [ ] Tests pass (if runnable)
- [ ] At least 1 test per main module

### CI/CD
- [ ] CI configuration present (.github/workflows, .gitlab-ci.yml, etc.)
- [ ] Build step defined
- [ ] Test step in CI
- [ ] Deployment pipeline exists

### Dependencies
- [ ] No known critical vulnerabilities
- [ ] Dependencies not severely outdated (> 2 major versions behind)
- [ ] No unused dependencies detected

### Security
- [ ] No .env files tracked in git
- [ ] No hardcoded credentials
- [ ] HTTPS endpoints (no plain HTTP in production code)
- [ ] Input validation present at boundaries

## Output

```markdown
# Health Check: [repo name]

## Status: 🟢 Healthy / 🟡 Needs Attention / 🔴 Unhealthy

| Category     | Status | Passed | Details                     |
|-------------|--------|--------|-----------------------------|
| Essentials   | 🟢     | 5/5    | All good                    |
| Code Hygiene | 🟡     | 3/5    | No formatter, large files   |
| Testing      | 🔴     | 1/4    | No CI tests, low coverage   |
| CI/CD        | 🟢     | 4/4    | GitHub Actions configured   |
| Dependencies | 🟡     | 2/3    | 3 outdated packages         |
| Security     | 🟢     | 4/4    | Clean                       |

## Failed Checks
1. 🔴 **No formatter configured** — Add Prettier/Black for consistent style
2. 🔴 **Files over 500 lines** — `src/api/handler.ts` (847 lines)
3. 🔴 **Tests not in CI** — Add test step to GitHub Actions workflow

## Recommended Next Steps
1. [Most impactful fix]
2. [Second priority]
3. [Third priority]
```

## Tips

1. **CI integration** — Run this in PRs to catch regressions.
2. **Custom thresholds** — Tell me "max file size is 200 lines" to customize checks.
3. **Deep dive** — Use `/analyze` for full analysis after seeing health check results.
