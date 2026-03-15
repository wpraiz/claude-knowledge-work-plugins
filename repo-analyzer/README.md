# Repo Analyzer Plugin

Deep repository analysis for Claude — architecture mapping, code quality metrics, dependency auditing, security scanning, tech debt assessment, and onboarding guide generation.

## What it does

The Repo Analyzer plugin transforms Claude into a comprehensive codebase analyst. Point it at any repository and get actionable insights across six dimensions:

- **Structure & Architecture** — Map modules, layers, design patterns, and data flow
- **Code Quality** — Detect code smells, complexity hotspots, and naming issues
- **Dependencies** — Audit for vulnerabilities, outdated packages, unused deps, and license conflicts
- **Security** — Scan for hardcoded secrets, OWASP patterns, and infrastructure misconfigurations
- **Tech Debt** — Identify and prioritize technical debt with remediation roadmaps
- **Documentation** — Assess doc completeness, freshness, and developer experience

## Commands

| Command | Description |
|---------|-------------|
| `/repo-analyzer:analyze` | Full-spectrum repository analysis with health score dashboard |
| `/repo-analyzer:health-check` | Quick 30-second pass/fail health check across 20+ indicators |
| `/repo-analyzer:dependencies` | Deep dependency audit — vulnerabilities, freshness, licenses, usage |
| `/repo-analyzer:security-scan` | Security scan — secrets, OWASP Top 10, infrastructure, data protection |
| `/repo-analyzer:architecture` | Architecture mapping — patterns, modules, dependency graphs, diagrams |
| `/repo-analyzer:tech-debt` | Tech debt assessment — hotspots, code smells, remediation roadmap |
| `/repo-analyzer:onboarding` | Generate a developer onboarding guide from codebase analysis |

## Skills (auto-triggered)

| Skill | Triggers when... |
|-------|-------------------|
| repo-structure | User asks about codebase organization or project layout |
| dependency-analysis | User mentions packages, vulnerabilities, or outdated deps |
| code-quality | User asks about code smells, complexity, or refactoring |
| security-audit | User asks about security, secrets, or vulnerabilities |
| architecture-mapping | User asks about design patterns, system design, or data flow |
| documentation-health | User asks about docs coverage, README quality, or DX |

## Supported ecosystems

Works with any codebase. Specialized support for:

- **JavaScript / TypeScript** (Node.js, React, Next.js, Vue, Angular)
- **Python** (Django, Flask, FastAPI)
- **Rust** (Cargo-based projects)
- **Go** (Go modules)
- **Ruby** (Rails, Gems)
- **Java / Kotlin** (Maven, Gradle, Spring)
- **.NET / C#** (NuGet, ASP.NET)
- **PHP** (Composer, Laravel)
- **Swift** (SPM, CocoaPods)
- **Elixir** (Mix)

## How it works

### Standalone (always works)
Point Claude at a directory, repo path, or just use the current working directory. The plugin reads source files, configuration, and structure to produce its analysis.

### Supercharged (with connectors)
Connect your tools via MCP for richer analysis:
- **Source control** (GitHub, GitLab) — contributor stats, PR history, churn analysis
- **Project tracker** (Linear, Jira) — correlate code with tickets and bugs
- **Monitoring** (Datadog) — overlay runtime data on code analysis
- **Knowledge base** (Notion, Confluence) — cross-reference with team standards

See [CONNECTORS.md](./CONNECTORS.md) for details.

## Example usage

```
# Full analysis of current directory
/repo-analyzer:analyze

# Quick health check
/repo-analyzer:health-check

# Analyze a specific repo
/repo-analyzer:analyze /path/to/repo

# Focus on security
/repo-analyzer:security-scan

# Check dependencies
/repo-analyzer:dependencies

# Generate onboarding guide for new devs
/repo-analyzer:onboarding
```

## Customization

Fork this plugin and customize it for your organization:

1. Edit command files to match your team's standards and thresholds
2. Update `.mcp.json` to connect your specific tools
3. Add company-specific security patterns to the security-audit skill
4. Customize quality thresholds in the code-quality skill
