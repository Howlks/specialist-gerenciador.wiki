# Agents

Specialist Agent includes 27+ specialized agents organized in 4 categories.

## Core Agents

| Agent | What it Does | When to Use |
|-------|-------------|-------------|
| `@starter` | Create projects from scratch | New project with any stack |
| `@builder` | Build modules, components, services | Adding new features |
| `@reviewer` | Unified 3-in-1 review (spec + quality + architecture) | Before merging code |
| `@doctor` | Debug issues systematically | Investigating bugs |
| `@migrator` | Modernize legacy code | Upgrading old patterns |

## Workflow Agents

| Agent | What it Does | When to Use |
|-------|-------------|-------------|
| `@planner` | Plan features adaptively by complexity | Before starting complex features |
| `@executor` | Execute with checkpoints, gates, and cost tracking | Running multi-step tasks |
| `@tdd` | Test-Driven Development (RED-GREEN-REFACTOR) | Writing tests first |
| `@debugger` | 4-phase systematic debugging | Deep debugging sessions |
| `@pair` | Real-time pair programming | Collaborative coding |
| `@analyst` | Requirements to technical specs | Converting requirements |
| `@orchestrator` | Coordinate multiple agents | Complex multi-agent tasks |

## Specialist Agents

| Agent | What it Does | When to Use |
|-------|-------------|-------------|
| `@api` | REST/GraphQL API design | Designing APIs |
| `@perf` | Performance optimization | Fixing slow code |
| `@security` | Auth, OWASP, encryption | Security audits |
| `@finance` | Payments, billing, subscriptions | Payment integrations |
| `@cloud` | AWS, GCP, Terraform, serverless | Cloud infrastructure |
| `@data` | Database design, migrations, caching | Database work |
| `@devops` | Docker, K8s, CI/CD | DevOps pipelines |
| `@i18n` | Internationalization | Multi-language support |
| `@docs` | Documentation generation | Writing docs |
| `@refactor` | Code refactoring | Improving code structure |
| `@deps` | Dependency management | Updating/auditing deps |
| `@legal` | GDPR, LGPD, CCPA compliance | Privacy compliance |
| `@designer` | Design systems, accessibility | UI/UX patterns |
| `@tester` | Test strategies | Test planning |
| `@architect` | Full system architecture migration | DDD, CQRS, Hexagonal |
| `@ripple` | Cascading effect analysis | Impact analysis |

## Support Agents

| Agent | What it Does | When to Use |
|-------|-------------|-------------|
| `@scout` | Quick project analysis (~500 tokens) | First time with a project |
| `@explorer` | Deep codebase exploration | Understanding large codebases |
| `@memory` | Session memory management | Persisting decisions |

---

## Full vs Lite Mode

Every agent has a Lite variant that uses Haiku (60-80% cheaper):

| Mode | Model | Best For |
|------|-------|----------|
| Full | Sonnet/Opus | Complex tasks, architecture decisions |
| Lite | Haiku | Quick tasks, simple builds, reviews |

---

## Agent Composition

Agents can be chained for complex workflows:

```
# Feature development
@planner → @builder → @reviewer

# Bug investigation
@scout → @debugger (or @doctor)

# Legacy modernization
@explorer → @migrator → @reviewer

# Complex feature
@analyst → @planner → @orchestrator → @reviewer
```

---

**Next:** [[Skills]] | [[Framework Packs]] | [[Configuration]]
