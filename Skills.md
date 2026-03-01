# Skills

Skills are slash commands that trigger specialized workflows. 21 skills available.

## All Skills

| Skill | What it Does | Example |
|-------|-------------|---------|
| `/brainstorm` | Socratic brainstorming — refine ideas before planning | `/brainstorm user authentication` |
| `/plan` | Plan a feature adaptively | `/plan add shopping cart` |
| `/tdd` | Test-driven development cycle | `/tdd implement calculateDiscount` |
| `/debug` | 4-phase systematic debugging | `/debug login page 500 error` |
| `/codereview` | Multi-reviewer parallel code review (3 perspectives) | `/codereview src/auth/` |
| `/commit` | Smart conventional commits with validation | `/commit` |
| `/lint` | Lint and auto-fix (detects Biome/ESLint/Prettier) | `/lint src/` |
| `/audit` | Multi-domain code audit (security + perf + architecture + deps) | `/audit src/modules/auth` |
| `/onboard` | Codebase onboarding for new developers | `/onboard` |
| `/checkpoint` | Save/restore progress with git | `/checkpoint create before-refactor` |
| `/health` | Project health score (0-100) | `/health` |
| `/verify` | Verification before completion (proof-based) | `/verify` |
| `/remember` | Save decisions to memory | `/remember use Zustand for state` |
| `/recall` | Query saved decisions | `/recall state management` |
| `/estimate` | Estimate token cost before starting | `/estimate add auth module` |
| `/finish` | Finalize branch with metrics | `/finish` |
| `/learn` | Learning mode — explains while building | `/learn create a REST API` |
| `/tutorial` | Interactive tutorial | `/tutorial` |
| `/worktree` | Git worktree isolation for parallel tasks | `/worktree feature-auth` |
| `/write-skill` | Create or improve skills with TDD | `/write-skill my-custom-skill` |
| `/migrate-framework` | Migrate between frameworks | `/migrate-framework react to nextjs` |

---

## Verification Protocol

All skills that produce code follow the verification protocol:

```
CLAIM: "Tests pass"
PROOF: Must show actual test output

CLAIM: "Build succeeds"
PROOF: Must show build command output

CLAIM: "No security issues"
PROOF: Must show npm audit / lint output
```

No "should work" — run the command, show the output.

---

**Next:** [[Agents]] | [[Framework Packs]] | [[Configuration]]
