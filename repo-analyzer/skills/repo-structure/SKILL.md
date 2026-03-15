---
name: repo-structure
description: Analyze and understand repository structure, organization patterns, and project layout. Trigger when user asks about "how is this organized", "what's the structure", "where is X", "explain this codebase", or shares a repo to understand.
---

# Repository Structure Analysis

Understand and evaluate how a codebase is organized — directory layout, module boundaries, naming conventions, and structural patterns.

## Structure Patterns to Detect

### By Architecture
- **Feature-based**: Organized by business feature (`users/`, `orders/`, `payments/`)
- **Layer-based**: Organized by technical layer (`controllers/`, `services/`, `models/`)
- **Hybrid**: Mix of feature and layer organization
- **Domain-driven**: Organized by bounded context

### By Project Type
- **Monorepo**: Multiple packages/apps in one repo (`packages/`, `apps/`, `libs/`)
- **Single app**: One application with internal modules
- **Library**: Source + tests + docs + examples
- **Microservice**: Lightweight with focused responsibility

### By Convention
- **Framework-specific**: Rails convention, Next.js app router, Django apps
- **Custom**: Team-defined organization patterns

## Directory Evaluation Criteria

### Good Signals
- Clear separation of concerns
- Predictable file locations (can guess where new code goes)
- Consistent naming conventions
- Reasonable directory depth (< 5 levels typical)
- Configuration files at root
- Test files colocated or in parallel structure

### Warning Signals
- `utils/` or `helpers/` that are catch-all dumping grounds
- Deeply nested directories with single files
- Inconsistent naming (camelCase mixed with kebab-case mixed with snake_case)
- No clear boundary between public API and internals
- Generated and source code mixed together
- Multiple entry points with unclear purpose

## Key Files to Identify

### Entry Points
- `main.*`, `index.*`, `app.*`, `server.*`
- Framework-specific: `pages/`, `routes/`, `src/App.*`

### Configuration
- Build: `webpack.config.*`, `vite.config.*`, `tsconfig.json`, `Makefile`
- Lint/Format: `.eslintrc*`, `.prettierrc*`, `pyproject.toml`
- CI: `.github/workflows/`, `.gitlab-ci.yml`, `Jenkinsfile`
- Container: `Dockerfile`, `docker-compose.yml`
- Package: `package.json`, `Cargo.toml`, `go.mod`, `pyproject.toml`

### Documentation
- `README.md`, `CONTRIBUTING.md`, `CHANGELOG.md`
- `docs/`, `wiki/`
- `ADR/` or `decisions/`

## Analysis Output Format

When analyzing structure, provide:
1. **Tree view** with annotations explaining each directory's purpose
2. **Pattern identification** — which organizational pattern is used
3. **Consistency score** — how consistently the pattern is applied
4. **Navigation tips** — where to find things
5. **Improvement suggestions** — structural improvements if needed
