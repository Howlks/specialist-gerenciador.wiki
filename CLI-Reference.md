# CLI Reference

## Commands

```bash
npx specialist-agent <command> [options]
```

### `init`

Install Specialist Agent in your project.

```bash
npx specialist-agent init
```

Options:
- Auto-detects framework from `package.json`
- Prompts for Full or Lite mode
- Installs agents, skills, hooks, and config

### `list`

List all installed agents and skills.

```bash
npx specialist-agent list
```

### `create-agent`

Create a custom agent.

```bash
npx specialist-agent create-agent @my-agent
```

Generates a template agent file with proper frontmatter and structure.

### `profiles`

Manage team profiles.

```bash
# List available profiles
npx specialist-agent profiles list

# Set active profile
npx specialist-agent profiles set startup-fast
```

### `community`

Manage community-contributed skills.

```bash
# List available community skills
npx specialist-agent community list

# Install a community skill
npx specialist-agent community install <skill-name>
```

---

## Validation

```bash
# Validate all agents and skills
node tests/validate-agents.mjs

# Strict mode (warnings become errors)
node tests/validate-agents.mjs --strict

# Test runtime library
node tests/validate-skills-core.mjs

# Behavioral skill tests
node tests/test-skills.mjs
```

---

**Next:** [[Installation]] | [[Configuration]] | [[FAQ]]
