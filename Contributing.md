# Contributing

Contributions are welcome! Here's how to get started.

## Development Setup

```bash
git clone https://github.com/HerbertJulio/specialist-agent.git
cd specialist-agent
npm install
```

## Project Structure

```
specialist-agent/
├── agents/           # Core agents (framework-agnostic)
├── agents-lite/      # Lite variants of core agents
├── packs/            # Framework-specific packs
│   ├── nextjs/
│   ├── react/
│   ├── vue/
│   ├── svelte/
│   ├── angular/
│   ├── astro/
│   └── nuxt/
├── skills/           # Core skills
├── hooks/            # Lifecycle and native hooks
├── cli/              # CLI tool (npx specialist-agent)
├── docs/             # VitePress documentation
└── tests/            # Validation and behavioral tests
```

## Creating a New Agent

```bash
npx specialist-agent create-agent @my-agent
```

Every agent must have:
- Frontmatter with `name`, `description`, `model`, `tools`
- `## Mission` section
- `## Rules` section
- `## Handoff Protocol` section
- `## Execution Summary` section

Key agents also need:
- `## Verification Protocol`
- `## Anti-Rationalization`

## Creating a New Skill

Use the `/write-skill` skill to create skills with TDD.

Every skill must have:
- Frontmatter with `name`, `description`
- `## Workflow` section
- `## Output` section

## Validation

Run before submitting:

```bash
# Validate all agents and skills (must pass with 0 errors, 0 warnings)
node tests/validate-agents.mjs --strict

# Test runtime library
node tests/validate-skills-core.mjs

# Behavioral tests
node tests/test-skills.mjs
```

## Pull Request Process

1. Create a feature branch from `main`
2. Make your changes
3. Run validation (`node tests/validate-agents.mjs --strict`)
4. Submit a PR with a clear description

```bash
git checkout -b feature/my-feature
git commit -m 'feat: add my feature'
git push origin feature/my-feature
```

## Conventions

- **Commit messages**: Follow [Conventional Commits](https://www.conventionalcommits.org/)
- **Agent descriptions**: Start with "Use when..." (CSO-optimized)
- **Code language**: English for code, variables, functions, comments
- **Framework-agnostic**: Core agents must not assume any specific framework

---

**Next:** [[Home]] | [[Agents]] | [[Skills]]
