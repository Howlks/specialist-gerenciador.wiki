# Installation

## Claude Code (Primary)

```bash
npx specialist-agent init
```

The CLI will guide you through:
1. **Mode selection** — Full (Sonnet/Opus) or Lite (Haiku, 60-80% cheaper)
2. **Framework detection** — Auto-detects your stack or lets you choose
3. **Hook installation** — Security Guard, Auto-Dispatch, Session Context, Auto-Format

## Cursor

```
/plugin install specialist-agent
```

Or manually copy `.cursor-plugin/` to your project root.

## VS Code

Copy `.vscode/extension.json` to your project root.

## Windsurf

Copy `.windsurf/plugin.json` to your project root.

## Codex

Follow instructions in `.codex/INSTALL.md`.

## OpenCode

Follow instructions in `.opencode/INSTALL.md`.

---

## Post-Installation

After installation, verify with:

```bash
# List installed agents
npx specialist-agent list

# Run project scout
"Use @scout to analyze this project"
```

## Updating

```bash
npx specialist-agent init
```

The CLI detects existing installations and offers to update or overwrite.

---

**Next:** [[Agents]] | [[Skills]] | [[Framework Packs]]
