---
name: documentation-health
description: Evaluate documentation completeness, quality, and freshness across a repository. Trigger when user asks about "documentation", "docs coverage", "README quality", "is this well documented", "onboarding", or "developer experience".
---

# Documentation Health

Assess the completeness, quality, and freshness of documentation in a repository.

## Documentation Inventory

### Repository-Level Docs
| File | Purpose | Priority |
|------|---------|----------|
| README.md | Project overview, quick start, badges | Essential |
| CONTRIBUTING.md | How to contribute, code style, PR process | Important |
| CHANGELOG.md | Version history and notable changes | Important |
| LICENSE | Legal terms for using the code | Essential |
| CODE_OF_CONDUCT.md | Community behavior expectations | Nice to have |
| SECURITY.md | How to report security vulnerabilities | Important |
| .github/PULL_REQUEST_TEMPLATE.md | PR checklist and format | Nice to have |
| .github/ISSUE_TEMPLATE/ | Issue templates for bugs, features | Nice to have |

### Technical Docs
| Type | Location | Priority |
|------|----------|----------|
| API documentation | docs/api/, swagger/openapi spec | Essential for APIs |
| Architecture docs | docs/architecture/, ADR/ | Important |
| Setup/installation | README or docs/setup.md | Essential |
| Configuration reference | docs/config.md | Important |
| Deployment guide | docs/deploy.md | Important |
| Troubleshooting | docs/troubleshooting.md | Nice to have |

### Code-Level Docs
| Type | Assessment |
|------|-----------|
| Module/package docs | Top-of-file comments explaining purpose |
| Public API docs | Function/method documentation for exported interfaces |
| Complex logic comments | Inline comments explaining non-obvious code |
| Type definitions | Well-named types/interfaces that serve as documentation |

## README Quality Checklist

### Content Sections
- [ ] **Project name and description**: Clear, concise explanation of what this does
- [ ] **Badges**: Build status, coverage, version, license
- [ ] **Quick start**: Minimal steps to get running (< 5 steps)
- [ ] **Installation**: Detailed setup instructions
- [ ] **Usage examples**: Code samples showing common use cases
- [ ] **Configuration**: Available options and their defaults
- [ ] **API reference**: Or link to API docs
- [ ] **Contributing**: Or link to CONTRIBUTING.md
- [ ] **License**: Or link to LICENSE file

### Quality Signals
- **Good**: Step-by-step with expected output, code examples that work, up-to-date screenshots
- **Bad**: Wall of text, outdated instructions, missing prerequisites, "TODO" sections

## Documentation Freshness

### Staleness Indicators
- README references outdated versions or deprecated APIs
- Code examples that don't compile/run with current codebase
- Broken links (internal and external)
- Comments that contradict the code they describe
- Screenshots showing old UI
- References to deleted files or functions

### Freshness Assessment
- Compare documentation references against actual code
- Check last modification date of doc files vs related code files
- Look for "TODO", "FIXME", "UPDATE THIS" in documentation
- Verify code examples are syntactically valid

## Developer Experience (DX) Score

### Onboarding Friction
| Level | Time to First Run | Criteria |
|-------|-------------------|----------|
| Excellent | < 5 minutes | One command setup, clear docs |
| Good | 5-15 minutes | Few steps, well-documented |
| Fair | 15-60 minutes | Multiple steps, some gaps |
| Poor | > 1 hour | Missing docs, trial and error |
| Terrible | Unknown | No setup docs, complex environment |

### Factors
- Number of prerequisites to install
- Number of manual configuration steps
- Availability of Docker/devcontainer for consistent setup
- Quality of error messages when setup fails
- Availability of seed data or example configurations

## Scoring

| Grade | Score | Meaning |
|-------|-------|---------|
| A | 90-100 | Comprehensive docs, well-maintained, great DX |
| B | 75-89 | Good coverage, minor gaps, decent DX |
| C | 60-74 | Basic docs present, some important gaps |
| D | 40-59 | Minimal docs, significant gaps, poor DX |
| F | 0-39 | Essentially undocumented |

## Recommendations

When docs are lacking, prioritize recommendations by impact:
1. **README** — First thing everyone sees
2. **Setup instructions** — Biggest blocker for new contributors
3. **API docs** — Essential for consumers of the code
4. **Architecture overview** — Helps everyone navigate the codebase
5. **Contributing guide** — Removes friction for contributors
