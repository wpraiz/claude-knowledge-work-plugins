---
name: architecture-mapping
description: Detect and visualize software architecture patterns, module boundaries, dependency graphs, and system design. Trigger when user asks about "architecture", "design patterns", "module structure", "how does this system work", "data flow", or "system diagram".
---

# Architecture Mapping

Reverse-engineer software architecture from source code — identify patterns, map dependencies, and visualize system design.

## Architecture Pattern Detection

### Monolithic Patterns

**Layered Architecture**
- Signals: `controllers/`, `services/`, `repositories/`, `models/` directories
- Validation: imports flow downward (controllers → services → repos)
- Concern: look for layer violations (controller importing repository directly)

**MVC / MVVM**
- Signals: `views/`, `controllers/`, `models/` or `viewmodels/`
- Signals: framework-specific (Rails, Django, Spring MVC, ASP.NET)
- Validation: views don't contain business logic

**Clean Architecture**
- Signals: `domain/`, `usecases/`, `adapters/`, `infrastructure/`
- Validation: inner layers have no dependency on outer layers
- Dependency rule: domain → usecases → adapters → infrastructure

**Hexagonal (Ports & Adapters)**
- Signals: `ports/`, `adapters/`, `core/`, `domain/`
- Validation: core has no external dependencies
- Ports are interfaces, adapters are implementations

### Distributed Patterns

**Microservices**
- Signals: Multiple `Dockerfile`s, `docker-compose.yml` with many services
- Signals: API gateway configuration, service discovery
- Validation: Services are independently deployable

**Event-Driven**
- Signals: Event types/classes, event handlers, message queue configs
- Signals: Kafka/RabbitMQ/SQS configuration
- Patterns: Event sourcing, CQRS, pub/sub

**Serverless**
- Signals: `serverless.yml`, AWS SAM templates, cloud function configs
- Signals: Individual function handlers with event triggers

### Frontend Patterns

**Component-Based**
- Signals: React/Vue/Svelte component files
- Evaluation: Component size, prop drilling vs state management

**Feature-Based**
- Signals: `features/` directories containing all related code
- Each feature has its own components, hooks, services, tests

**Atomic Design**
- Signals: `atoms/`, `molecules/`, `organisms/`, `templates/`, `pages/`

## Module Boundary Detection

### Identifying Modules
1. Look for clear directory boundaries with index/barrel files
2. Check for package-level exports (what's public vs internal)
3. Identify shared/common modules vs feature-specific modules
4. Map the dependency direction between modules

### Coupling Analysis
- **Afferent coupling (Ca)**: How many modules depend on this module
- **Efferent coupling (Ce)**: How many modules this module depends on
- **Instability (I)**: Ce / (Ca + Ce) — 0 = stable, 1 = unstable
- **Abstractness (A)**: Ratio of interfaces to concrete implementations

### Cohesion Assessment
- **High cohesion**: Module's components work together toward a single purpose
- **Low cohesion**: Module mixes unrelated responsibilities
- Signs of low cohesion: large modules, mixed naming themes, many unrelated exports

## Dependency Graph Construction

### Building the Graph
1. Parse all import/require/use statements
2. Resolve relative and absolute paths
3. Map to logical modules (not individual files)
4. Identify edge directions (who depends on whom)

### Patterns to Flag
- **Circular dependencies**: A → B → C → A (break with interfaces or restructuring)
- **Hub modules**: Single module that everything depends on (fragile, high blast radius)
- **Deep chains**: A → B → C → D → E → F (hard to reason about, high coupling)
- **Orphan modules**: No dependents and not an entry point (potentially dead code)

## Data Flow Tracing

### Request Flow
1. Identify entry points (HTTP handlers, CLI commands, event listeners)
2. Trace the call chain through layers
3. Map data transformations at each step
4. Identify side effects (DB writes, external calls, events emitted)

### State Management
- Where is state stored? (Database, cache, in-memory, files)
- How does state flow through the application?
- Are there multiple sources of truth?
- Is state mutable or immutable?

## Diagram Generation

Generate ASCII architecture diagrams that show:
- System boundaries (what's inside vs outside)
- Module relationships with directed arrows
- Data stores and external services
- Communication protocols (HTTP, gRPC, events, etc.)
- Layer boundaries with clear separation

Use box-drawing characters for clean diagrams:
```
┌─────┐    ┌─────┐
│  A  │───▶│  B  │
└──┬──┘    └──┬──┘
   │          │
   ▼          ▼
┌─────┐    ┌─────┐
│  C  │◀───│  D  │
└─────┘    └─────┘
```
