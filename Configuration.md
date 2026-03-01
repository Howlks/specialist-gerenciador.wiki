# Configuration

## Team Profiles

Profiles configure the behavior of all agents at once:

| Profile | Model | Validation | Best For |
|---------|-------|-----------|----------|
| `startup-fast` | Haiku | Minimal | Move fast, iterate quickly |
| `enterprise-strict` | Sonnet | Full | Production-grade, strict types |
| `learning-mode` | Sonnet | Full + Explanations | Learning while building |
| `cost-optimized` | Haiku | Minimal | Minimize token usage |

Set a profile:

```bash
npx specialist-agent profiles set startup-fast
```

---

## Hooks

### Lifecycle Hooks (7)

| Hook | When | Use Case |
|------|------|----------|
| `session-start` | Session begins | Load context, memory |
| `before-plan` | Before `@planner` creates a plan | Inject constraints |
| `after-task` | After any task completes | Auto-checkpoint |
| `before-review` | Before `@reviewer` starts | Set review scope |
| `after-review` | After `@reviewer` finishes | Update metrics |
| `on-error` | When an error occurs | Error reporting |
| `session-end` | Session ends | Save memory |

Configure in `hooks/hooks.json`.

### Native Hooks (Claude Code — 4)

| Hook | Event | What it Does |
|------|-------|-------------|
| Security Guard | `PreToolUse` | Blocks dangerous commands (`rm -rf /`, force push, `DROP TABLE`) |
| Auto-Dispatch | `UserPromptSubmit` | Suggests the best agent for your prompt |
| Session Context | `SessionStart` | Injects project state (branch, agents, memory) |
| Auto-Format | `PostToolUse` | Auto-formats files after Write/Edit |

Configure in `.claude/settings.json`.

---

## Security Guard

Blocks dangerous commands **before** they execute:

| Severity | Examples |
|----------|---------|
| **CRITICAL** | `rm -rf /`, fork bombs, disk wipe |
| **HIGH** | Force push to main, `git reset --hard`, `DROP TABLE`, `curl \| bash` |
| **MEDIUM** | Reading `.env` files, inline secrets |

Customize in `.specialist-agent/hooks/native/security-config.json`.

---

## Session Memory

Decisions persist across sessions:

```bash
# Save a decision
/remember use Zustand for state management

# Recall later
/recall state management
```

Memory is stored in `.claude/session-memory.json`.

---

## Industry Templates

| Template | For |
|----------|-----|
| E-commerce | Online stores (cart, checkout, payments) |
| SaaS | Subscription apps (billing, multi-tenant) |
| Fintech | Financial apps (ledger, compliance) |

---

**Next:** [[CLI Reference]] | [[Agents]] | [[FAQ]]
