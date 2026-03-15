---
description: Generate a developer onboarding guide for a repository
argument-hint: "<repo path or URL>"
---

# /onboarding

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Generate a comprehensive onboarding guide that helps new developers understand and contribute to the codebase quickly.

## Usage

```
/onboarding <repo path or URL>
```

Generate onboarding guide for: @$1

If no path is provided, analyze the current working directory.

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                  ONBOARDING GUIDE GENERATOR                     │
├─────────────────────────────────────────────────────────────────┤
│  STANDALONE (always works)                                      │
│  ✓ Project overview and purpose                                │
│  ✓ Setup instructions (inferred from configs)                  │
│  ✓ Architecture walkthrough                                    │
│  ✓ Key concepts and domain glossary                            │
│  ✓ Code navigation guide                                       │
│  ✓ Development workflow                                        │
│  ✓ Common tasks and how-tos                                    │
│  ✓ Gotchas and tribal knowledge                                │
├─────────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                     │
│  + Source control: Include contribution guidelines, PR workflow │
│  + Knowledge base: Pull existing onboarding docs and ADRs      │
│  + Project tracker: Link to key project boards and backlogs    │
│  + Chat: Reference important channels and contacts             │
└─────────────────────────────────────────────────────────────────┘
```

## Guide Sections

### 1. Project Identity
- What this project does (extracted from README, package description)
- Who uses it and why
- Key business context
- Technology stack summary

### 2. Getting Started
- Prerequisites (language runtimes, tools, accounts)
- Clone and setup steps (inferred from package manager, Dockerfiles, Makefiles)
- Environment variables needed (from .env.example, docker-compose, docs)
- How to run the project locally
- How to run tests
- How to build for production

### 3. Architecture Overview
- High-level architecture diagram (ASCII)
- Module/directory purpose map
- Key design decisions and patterns used
- Data flow for main use cases

### 4. Codebase Navigator
- "Start here" files for understanding the codebase
- Entry points and main flows
- Where to find things (by feature, by layer)
- Key abstractions and their locations

### 5. Domain Glossary
- Business terms used in the code
- Technical terms specific to this project
- Acronyms and abbreviations

### 6. Development Workflow
- Branch naming conventions (inferred from git history)
- Commit message conventions (inferred from git log)
- PR process and review expectations
- CI/CD pipeline explanation
- Deployment process

### 7. Common Tasks
- "How do I add a new API endpoint?"
- "How do I add a new database migration?"
- "How do I add a new test?"
- "How do I debug locally?"
- (Customized based on the actual tech stack)

### 8. Gotchas & Tribal Knowledge
- Non-obvious configurations
- Known quirks and workarounds
- Performance-sensitive areas
- Areas with high complexity that need extra care

## Output

```markdown
# Developer Onboarding: [project name]

> Generated from codebase analysis. Review and customize for your team.

## Welcome!
[Project description and context]

## Tech Stack
| Component | Technology | Version |
|-----------|-----------|---------|
| Language  | TypeScript | 5.x |
| Framework | Next.js | 14.x |
| Database  | PostgreSQL | 15 |
| Cache     | Redis | 7.x |
| CI/CD     | GitHub Actions | — |

## Quick Start
[Step-by-step setup instructions]

## Project Structure
[Directory tree with annotations]

## Architecture
[Diagram and explanation]

## Your First Week
### Day 1: Setup & Orientation
- [ ] Clone repo and get it running
- [ ] Read this guide
- [ ] Explore the codebase with the navigator below

### Day 2-3: Deep Dive
- [ ] Follow the main request flow end-to-end
- [ ] Read the key abstractions
- [ ] Run and understand the test suite

### Day 4-5: First Contribution
- [ ] Pick a "good first issue"
- [ ] Follow the contribution workflow
- [ ] Submit your first PR

## Codebase Navigator
[Guided tour of key files and their purposes]

## Common Tasks
[How-tos customized to the tech stack]

## Glossary
[Domain and technical terms]

## Gotchas
[Things that will trip you up]

## Resources
[Links to documentation, design docs, team channels]
```

## Tips

1. **Audience** — "Onboarding for a senior backend dev" vs "for a junior frontend dev" changes the depth.
2. **Focus** — "Onboarding for the payments module only" for scoped guides.
3. **Output format** — "Generate as a Notion page" or "as a Confluence page" for specific formats.
