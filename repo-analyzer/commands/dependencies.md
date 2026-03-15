---
description: Audit dependencies for vulnerabilities, outdated packages, unused deps, and license issues
argument-hint: "<repo path, manifest file, or URL>"
---

# /dependencies

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Deep dependency analysis covering security vulnerabilities, freshness, usage, and licensing.

## Usage

```
/dependencies <repo path or manifest file>
```

Audit dependencies for: @$1

If no path is provided, scan the current working directory for dependency manifests.

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                   DEPENDENCY AUDIT                              │
├─────────────────────────────────────────────────────────────────┤
│  STANDALONE (always works)                                      │
│  ✓ Parse all dependency manifests in the repo                  │
│  ✓ Identify outdated packages with update paths                │
│  ✓ Detect known vulnerabilities (CVE references)               │
│  ✓ Find unused or phantom dependencies                         │
│  ✓ License compatibility analysis                              │
│  ✓ Dependency tree visualization                               │
│  ✓ Bundle size impact estimation (JS/TS)                       │
├─────────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                     │
│  + Source control: Check dependency update PR history           │
│  + Knowledge base: Cross-reference with approved package list  │
└─────────────────────────────────────────────────────────────────┘
```

## Supported Manifests

| Ecosystem | Files |
|-----------|-------|
| Node.js   | package.json, package-lock.json, yarn.lock, pnpm-lock.yaml |
| Python    | requirements.txt, Pipfile, pyproject.toml, setup.py, setup.cfg |
| Rust      | Cargo.toml, Cargo.lock |
| Go        | go.mod, go.sum |
| Ruby      | Gemfile, Gemfile.lock |
| Java      | pom.xml, build.gradle, build.gradle.kts |
| .NET      | *.csproj, packages.config, Directory.Packages.props |
| PHP       | composer.json, composer.lock |
| Swift     | Package.swift, Podfile |
| Elixir    | mix.exs |

## Analysis Dimensions

### Vulnerability Scan
- Check dependency names and versions against known CVE databases
- Flag transitive dependencies with known issues
- Severity classification (Critical / High / Medium / Low)
- Remediation paths (upgrade version, alternative package, patch)

### Freshness Check
- Compare current vs latest versions
- Flag packages > 1 major version behind
- Identify abandoned packages (no updates in 2+ years)
- Show upgrade path complexity (breaking changes)

### Usage Analysis
- Scan import/require statements across codebase
- Identify dependencies declared but never imported
- Find dependencies used but not declared (phantom deps)
- Detect duplicate functionality (e.g., lodash + underscore, moment + dayjs)

### License Audit
- Extract license from each dependency
- Flag copyleft licenses in proprietary projects (GPL, AGPL)
- Identify missing or unknown licenses
- Check license compatibility matrix

### Supply Chain Risk
- Flag packages with very few maintainers
- Identify packages with suspicious publish patterns
- Check for typosquatting risks
- Evaluate package popularity and community health

## Output

```markdown
# Dependency Audit: [repo name]

## Summary
- **Total dependencies**: 145 (87 direct, 58 transitive)
- **Vulnerabilities**: 🔴 2 critical, 🟠 5 high, 🟡 8 medium
- **Outdated**: 23 packages behind latest
- **Unused**: 4 dependencies never imported
- **License issues**: 1 GPL dependency in MIT project

## Critical Vulnerabilities
| Package | Version | CVE | Severity | Fix |
|---------|---------|-----|----------|-----|
| lodash  | 4.17.15 | CVE-2021-23337 | 🔴 Critical | Upgrade to 4.17.21 |

## Outdated Packages
| Package | Current | Latest | Behind | Breaking Changes |
|---------|---------|--------|--------|-----------------|
| react   | 17.0.2  | 19.1.0 | 2 major | Yes — concurrent mode |

## Unused Dependencies
| Package | Declared In | Last Imported |
|---------|------------|---------------|
| moment  | package.json | Never |

## License Matrix
| License | Count | Risk | Packages |
|---------|-------|------|----------|
| MIT     | 120   | ✅ None | ... |
| Apache-2.0 | 15 | ✅ None | ... |
| GPL-3.0 | 1    | ⚠️ Copyleft | some-pkg |

## Recommended Actions
1. [Prioritized remediation steps]
```

## Tips

1. **Focus area** — "Just check vulnerabilities" or "only license audit" to narrow scope.
2. **Specific package** — "Is lodash safe to use?" for single-package analysis.
3. **Migration help** — "Help me replace moment with dayjs" for guided migration.
