---
description: Map the architecture of a repository — modules, layers, data flow, and design patterns
argument-hint: "<repo path or URL>"
---

# /architecture

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Reverse-engineer and visualize the architecture of a codebase. Identify patterns, layers, module boundaries, and data flow.

## Usage

```
/architecture <repo path or URL>
```

Map the architecture of: @$1

If no path is provided, analyze the current working directory.

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                   ARCHITECTURE MAP                              │
├─────────────────────────────────────────────────────────────────┤
│  STANDALONE (always works)                                      │
│  ✓ Module and package boundary detection                       │
│  ✓ Layering pattern identification                             │
│  ✓ Internal dependency graph                                   │
│  ✓ Entry point and flow tracing                                │
│  ✓ Design pattern recognition                                  │
│  ✓ API surface mapping                                         │
│  ✓ Data model relationships                                    │
│  ✓ ASCII architecture diagrams                                 │
├─────────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                     │
│  + Source control: Analyze evolution of architecture over time  │
│  + Knowledge base: Cross-reference with ADRs and design docs   │
│  + Monitoring: Overlay runtime call patterns and hot paths      │
└─────────────────────────────────────────────────────────────────┘
```

## Analysis Dimensions

### Pattern Detection
- **Layered Architecture** — Presentation → Business Logic → Data Access
- **Clean Architecture** — Entities → Use Cases → Interface Adapters → Frameworks
- **Hexagonal (Ports & Adapters)** — Core domain with pluggable ports
- **Microservices** — Independent services with defined boundaries
- **Event-Driven** — Pub/sub, event sourcing, CQRS
- **Monolith** — Single deployable with internal modularity (or lack thereof)
- **MVC/MVVM** — Model-View-Controller/ViewModel patterns
- **Serverless** — Function-based with infrastructure-as-code

### Module Analysis
- Identify logical modules/packages and their responsibilities
- Map import/dependency relationships between modules
- Detect circular dependencies
- Calculate coupling and cohesion metrics
- Identify module boundaries and public APIs

### Data Flow
- Trace request/response paths from entry points
- Map data transformations through layers
- Identify state management patterns
- Database access patterns and query paths
- External service integration points

### API Surface
- REST endpoints (routes, controllers, handlers)
- GraphQL schemas and resolvers
- gRPC service definitions
- WebSocket handlers
- CLI commands and arguments
- Message queue consumers/producers

## Output

```markdown
# Architecture Report: [repo name]

## Architecture Style
**Primary**: [detected pattern] with [secondary influences]

## System Diagram

```
┌─────────────────────────────────────────────────┐
│                    Clients                       │
│            (Web, Mobile, CLI)                    │
└──────────────────┬──────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────┐
│              API Gateway / Router                │
│         (routes/, middleware/)                    │
├─────────────┬──────────────┬────────────────────┤
│  Auth       │  Validation  │  Rate Limiting     │
└─────────────┴──────┬───────┴────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│              Business Logic                      │
│         (services/, domain/)                     │
├────────┬────────┬────────┬──────────────────────┤
│ Users  │ Orders │ Billing│  Notifications       │
└────┬───┴───┬────┴───┬────┴──────────────────────┘
     │       │        │
┌────▼───────▼────────▼───────────────────────────┐
│              Data Layer                          │
│     (repositories/, models/, db/)                │
├──────────────┬──────────────────────────────────┤
│  PostgreSQL  │  Redis  │  S3  │  External APIs  │
└──────────────┴─────────┴──────┴─────────────────┘
```

## Module Map
| Module | Responsibility | Dependencies | Dependents | Cohesion |
|--------|---------------|-------------|------------|----------|
| auth/  | Authentication & authorization | db, crypto | api, services | High |
| api/   | HTTP handlers and routing | auth, services | — | Medium |

## Dependency Graph
[ASCII visualization of module dependencies with direction arrows]

## Circular Dependencies ⚠️
[List of circular dependency chains if any]

## Design Patterns Found
| Pattern | Location | Usage |
|---------|----------|-------|
| Repository | data/repos/ | Database abstraction |
| Factory | services/factory.ts | Object creation |
| Observer | events/ | Event handling |
| Middleware | middleware/ | Request pipeline |

## API Surface
| Method | Path | Handler | Auth | Description |
|--------|------|---------|------|-------------|
| GET | /api/users | users.list | JWT | List users |

## Data Models
[Entity relationship diagram in ASCII]

## Architecture Health
- **Coupling**: [Low/Medium/High] — [explanation]
- **Cohesion**: [Low/Medium/High] — [explanation]
- **Circular Deps**: [count] detected
- **Layer Violations**: [count] cross-layer imports
- **Dead Code**: [estimate] potentially unused modules
```

## Tips

1. **Focus area** — "Map only the API layer" or "show me the data flow for orders".
2. **Diagrams** — "Generate a Mermaid diagram" for tool-compatible output.
3. **Compare** — "How does this compare to clean architecture?" for gap analysis.
