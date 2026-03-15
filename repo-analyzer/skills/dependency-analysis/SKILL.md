---
name: dependency-analysis
description: Analyze project dependencies for vulnerabilities, outdated packages, license issues, and supply chain risks. Trigger when user mentions "dependencies", "packages", "npm audit", "vulnerabilities", "outdated", "upgrade", or shares a package manifest.
---

# Dependency Analysis

Deep analysis of project dependencies covering security, freshness, licensing, and supply chain health.

## Manifest Detection

Automatically detect and parse dependency manifests:

| File | Ecosystem | Sections |
|------|-----------|----------|
| package.json | Node.js | dependencies, devDependencies, peerDependencies |
| requirements.txt | Python | pinned and unpinned deps |
| pyproject.toml | Python | project.dependencies, optional-dependencies |
| Pipfile | Python | packages, dev-packages |
| Cargo.toml | Rust | dependencies, dev-dependencies, build-dependencies |
| go.mod | Go | require blocks |
| Gemfile | Ruby | gem declarations with groups |
| pom.xml | Java | dependency elements |
| build.gradle(.kts) | Java/Kotlin | implementation, testImplementation |
| composer.json | PHP | require, require-dev |
| Package.swift | Swift | dependencies |
| mix.exs | Elixir | deps function |
| *.csproj | .NET | PackageReference elements |

## Analysis Dimensions

### Security
- Match package names + versions against known CVE patterns
- Flag packages with known vulnerability history
- Check for typosquatting (similar names to popular packages)
- Evaluate maintainer count and activity

### Freshness
- Compare declared version ranges against latest available
- Classify: current, slightly behind, significantly behind, abandoned
- Identify breaking change boundaries (major version gaps)
- Note packages with recent security-motivated releases

### Usage Verification
- Scan import/require/use statements across the codebase
- Cross-reference with declared dependencies
- Identify:
  - **Unused**: Declared but never imported
  - **Phantom**: Imported but not declared (relying on transitive)
  - **Duplicated**: Multiple packages serving same purpose

### License Compatibility
- Extract license information from declarations
- Common license categories:
  - **Permissive**: MIT, BSD, Apache-2.0, ISC — generally safe
  - **Copyleft**: GPL, LGPL, AGPL — requires careful evaluation
  - **Proprietary**: Requires license agreement
  - **Unknown**: No license declared — risky
- Flag copyleft dependencies in permissive/proprietary projects

### Bundle Impact (JavaScript/TypeScript)
- Estimate bundle size contribution of each dependency
- Identify heavy dependencies with lighter alternatives
- Flag packages that don't support tree-shaking

## Remediation Guidance

When issues are found, provide:
1. Exact version to upgrade to
2. Whether the upgrade contains breaking changes
3. Alternative packages if the current one is problematic
4. Migration steps for major upgrades
