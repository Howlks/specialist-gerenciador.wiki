# FAQ

## General

### What is Specialist Agent?

A framework-agnostic platform of 27+ specialized AI agents and 21 skills for Claude Code and other AI-powered editors. It provides agents for building, reviewing, debugging, testing, deploying, and more.

### Which platforms are supported?

Claude Code, Cursor, VS Code, Windsurf, Codex, and OpenCode.

### Is it free?

Yes. Specialist Agent is MIT-licensed and free to use. You only pay for the AI model usage through your editor's subscription.

### Which frameworks are supported?

Next.js, React, Vue 3, SvelteKit, Angular, Astro, and Nuxt — each with dedicated framework packs. The core agents work with any stack.

---

## Installation

### How do I install it?

```bash
npx specialist-agent init
```

### Can I use it without a framework pack?

Yes. Core agents (`@builder`, `@reviewer`, `@doctor`, etc.) are framework-agnostic and work with any stack.

### How do I update?

Run `npx specialist-agent init` again. The CLI detects existing installations and offers to update.

---

## Usage

### How do I know which agent to use?

Use `@scout` — it analyzes your project and recommends the best agents for your task. You can also check the [[Agents]] page.

### What's the difference between Full and Lite mode?

| Mode | Model | Cost | Best For |
|------|-------|------|----------|
| Full | Sonnet/Opus | Higher | Complex architecture, reviews, debugging |
| Lite | Haiku | 60-80% cheaper | Simple builds, quick fixes, routine tasks |

### Can I use multiple agents together?

Yes. Use `@orchestrator` to coordinate agents, or chain them manually:

```
@planner → @builder → @reviewer
```

### What's the Verification Protocol?

All agents must prove their claims with evidence — no "should work" or "it looks right". They run the command and show the output.

---

## Troubleshooting

### Agents aren't being suggested automatically

Make sure the Auto-Dispatch hook is installed in `.claude/settings.json`. Run `npx specialist-agent init` to reinstall hooks.

### Security Guard is blocking my command

The Security Guard blocks potentially dangerous commands. If you need to run a blocked command, review the rules in `.specialist-agent/hooks/native/security-config.json`.

### My framework wasn't detected

The CLI detects frameworks from `package.json` dependencies. If detection fails, you can manually select your framework during `npx specialist-agent init`.

---

**Next:** [[Home]] | [[Contributing]] | [[Agents]]
