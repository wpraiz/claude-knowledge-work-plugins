---
description: Assess technical debt — hotspots, complexity, code smells, and remediation priorities
argument-hint: "<repo path or URL>"
---

# /tech-debt

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Identify and prioritize technical debt across the codebase with actionable remediation plans.

## Usage

```
/tech-debt <repo path or URL>
```

Assess tech debt for: @$1

If no path is provided, scan the current working directory.

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                    TECH DEBT ASSESSMENT                         │
├─────────────────────────────────────────────────────────────────┤
│  STANDALONE (always works)                                      │
│  ✓ Code complexity hotspot detection                           │
│  ✓ Code smell identification and classification                │
│  ✓ Duplication analysis                                        │
│  ✓ TODO/FIXME/HACK comment inventory                          │
│  ✓ Dead code detection                                         │
│  ✓ Test gap analysis                                           │
│  ✓ Dependency staleness impact                                 │
│  ✓ Remediation effort estimation                               │
├─────────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                     │
│  + Source control: Churn rate analysis (frequently changed files)│
│  + Project tracker: Correlate debt with bug tickets             │
│  + Monitoring: Identify debt causing production issues          │
└─────────────────────────────────────────────────────────────────┘
```

## Debt Categories

### Complexity Debt
- Functions with cyclomatic complexity > 10
- Deeply nested conditionals (> 4 levels)
- Files exceeding 300+ lines
- Classes with too many responsibilities (god objects)
- Functions with too many parameters (> 5)

### Duplication Debt
- Copy-pasted code blocks
- Similar-but-slightly-different implementations
- Repeated patterns that should be abstracted
- Duplicated configuration across environments

### Design Debt
- Circular dependencies between modules
- Layer violations (UI importing DB directly)
- Missing abstractions (switch/case on types instead of polymorphism)
- Tight coupling between modules
- Inconsistent patterns across the codebase

### Test Debt
- Modules with no test coverage
- Tests that test implementation not behavior
- Missing edge case coverage
- Flaky test indicators
- Test code that is harder to read than production code

### Documentation Debt
- Public APIs without documentation
- Outdated comments that don't match code
- Missing architecture decision records
- No onboarding documentation

### Infrastructure Debt
- Outdated CI/CD configurations
- Manual deployment steps
- Missing environment parity (dev vs prod)
- Hardcoded configuration values

## Output

```markdown
# Tech Debt Report: [repo name]

## Debt Score: [X]/100
[Higher = more debt. Score breakdown and methodology]

## Debt Heatmap
```
src/
├── api/           ██░░░░░░░░  Low debt
├── services/      ████████░░  High debt ⚠️
│   ├── billing.ts █████████░  Hotspot 🔥
│   └── orders.ts  ████████░░  Hotspot 🔥
├── models/        ███░░░░░░░  Low debt
├── utils/         █████░░░░░  Medium debt
└── tests/         ██░░░░░░░░  Low debt
```

## Hotspots 🔥
| Rank | File | Complexity | Size | Debt Type | Impact |
|------|------|-----------|------|-----------|--------|
| 1 | services/billing.ts | 45 | 892 LOC | Complexity + Size | High |
| 2 | api/handlers/orders.ts | 32 | 567 LOC | Complexity | High |
| 3 | utils/helpers.ts | 12 | 445 LOC | Duplication | Medium |

## Code Smells
| Smell | Count | Worst Offender | Impact |
|-------|-------|---------------|--------|
| God Class | 2 | services/billing.ts | High |
| Long Method | 8 | api/handlers/* | Medium |
| Deep Nesting | 5 | services/orders.ts | Medium |
| Magic Numbers | 12 | Various | Low |

## TODO/FIXME/HACK Inventory
| Tag | Count | Oldest | Files |
|-----|-------|--------|-------|
| TODO | 23 | 2023-01-15 | 14 files |
| FIXME | 8 | 2022-06-30 | 5 files |
| HACK | 3 | 2023-09-12 | 2 files |

## Dead Code
| Type | Count | Example |
|------|-------|---------|
| Unused exports | 5 | utils/deprecated.ts:exportOldHelper |
| Unreachable code | 2 | services/legacy.ts:142 |
| Commented-out code | 8 | Various files |

## Remediation Roadmap

### Sprint 1 — Quick Wins (Est. 3-5 days)
- [ ] Extract billing calculation methods (reduces billing.ts by 40%)
- [ ] Remove 8 dead code blocks
- [ ] Address 3 HACK comments

### Sprint 2 — Structural (Est. 1-2 weeks)
- [ ] Decompose OrderService into smaller services
- [ ] Extract shared validation logic
- [ ] Add missing tests for billing edge cases

### Sprint 3 — Strategic (Est. 2-4 weeks)
- [ ] Resolve circular dependency between services/ and api/
- [ ] Migrate from manual config to environment-based configuration
- [ ] Implement proper error handling strategy

## Debt Velocity
[Trend analysis if git history is available — is debt growing or shrinking?]
```

## Tips

1. **Prioritize by impact** — "What debt is causing the most bugs?" helps me focus.
2. **Scope it** — "Check only the API layer" or "focus on billing" to narrow analysis.
3. **Track progress** — Run periodically and compare scores over time.
