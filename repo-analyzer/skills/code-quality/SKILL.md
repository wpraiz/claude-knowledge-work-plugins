---
name: code-quality
description: Assess code quality including complexity, code smells, naming conventions, error handling, and best practices. Trigger when user asks about "code quality", "code smells", "complexity", "refactor", "clean code", or requests a quality assessment.
---

# Code Quality Assessment

Evaluate code quality across multiple dimensions — complexity, readability, maintainability, and adherence to best practices.

## Quality Dimensions

### Complexity
- **Cyclomatic complexity**: Count independent paths through functions
  - 1-5: Simple, low risk
  - 6-10: Moderate, acceptable
  - 11-20: Complex, should consider refactoring
  - 21+: Very complex, high risk of bugs
- **Cognitive complexity**: How hard is it for a human to understand?
- **Nesting depth**: Deeply nested code (> 3-4 levels) signals need for extraction
- **Function length**: Functions > 30 lines often do too much
- **File length**: Files > 300 lines may need splitting

### Code Smells
- **God Class/Object**: Class doing too many things, too many methods/properties
- **Long Method**: Function that's grown beyond a single responsibility
- **Feature Envy**: Method that uses another class's data more than its own
- **Data Clumps**: Groups of data that always appear together (should be a struct/class)
- **Primitive Obsession**: Using primitives instead of small objects (email as string vs Email type)
- **Switch Statements**: Long switch/case on types (consider polymorphism)
- **Shotgun Surgery**: One change requires modifications in many places
- **Divergent Change**: One class changed for many different reasons
- **Dead Code**: Unreachable code, unused variables, commented-out blocks
- **Magic Numbers**: Unexplained numeric/string literals

### Naming Quality
- Descriptive and intention-revealing names
- Consistent naming conventions within the project
- No misleading names (e.g., `list` that's actually a map)
- Appropriate name length (not too terse, not too verbose)
- Domain-appropriate terminology

### Error Handling
- Consistent error handling strategy (exceptions vs result types vs error codes)
- No swallowed errors (empty catch blocks)
- Specific exception types (not catch-all Exception/Error)
- Error messages that are actionable
- Proper error propagation through layers
- Resource cleanup in error paths (finally/defer/using)

### Patterns & Practices
- DRY (Don't Repeat Yourself) — minimize duplication
- SOLID principles adherence
- Separation of concerns
- Immutability where appropriate
- Defensive programming at boundaries
- Proper use of language idioms

## Scoring Methodology

Rate each file/module on a scale:

| Grade | Score | Meaning |
|-------|-------|---------|
| A | 90-100 | Excellent — clean, well-structured, idiomatic |
| B | 75-89 | Good — minor issues, generally well-written |
| C | 60-74 | Acceptable — some code smells, could improve |
| D | 40-59 | Poor — significant issues affecting maintainability |
| F | 0-39 | Critical — needs immediate attention |

## Language-Specific Checks

### JavaScript/TypeScript
- `any` type usage, proper TypeScript strictness
- Promise handling (no floating promises, proper async/await)
- Null/undefined handling (optional chaining, nullish coalescing)

### Python
- Type hints usage, PEP 8 compliance
- Context managers for resources
- List comprehension vs loops appropriateness

### Go
- Error handling patterns (not ignoring returned errors)
- Goroutine leak potential
- Interface usage and composition

### Rust
- Ownership and borrowing patterns
- Error handling (Result vs unwrap/expect)
- Unsafe code blocks

### Java
- Null safety, Optional usage
- Resource management (try-with-resources)
- Generics usage

## Output Guidelines

When assessing quality:
1. Lead with the overall assessment and score
2. Highlight the most impactful issues first
3. Provide specific file:line references
4. Include code examples showing the fix
5. Group findings by category
6. Always note what's done well, not just problems
