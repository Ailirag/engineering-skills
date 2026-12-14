# Engineering Skills

Compact, universal `SKILL.md` pack for AI coding agents (**Antigravity**, **Codex**, **Claude Code**, **DeepSeek Harness**, **Cursor**).

Combines battle-tested practices from `obra/superpowers`, `mattpocock/skills`, and `garrytan/gstack` with an explicit **Entry-Point Inventory & Untrusted-Boundary QA** protocol designed to eliminate blind spots between UI tests, soft mocks, and real callers (especially LLM/MCP tools, HTTP APIs, CLI, and IPC).

## Skills

| Skill | Phase | What it enforces |
|---|---|---|
| [`eng-grill-spec`](skills/eng-grill-spec/SKILL.md) | Pre-code | Targeted grilling, compact `SPEC.md`, Entry-Point Inventory, engineering plan review |
| [`systematic-debug-tdd`](skills/systematic-debug-tdd/SKILL.md) | Build / Fix | 4-phase root-cause debugging + Red-Green-Refactor TDD + mock anti-patterns |
| [`boundary-qa`](skills/boundary-qa/SKILL.md) | QA / Acceptance | Coverage of every entry point (UI, HTTP API, **LLM/MCP tools**, CLI, IPC) + dirty-input fuzz matrix + contract-fidelity mocks |
| [`adversarial-review`](skills/adversarial-review/SKILL.md) | Review / Gate | Fresh-evidence completion law, clean-context review, anti-sycophancy feedback loop |
| [`release-hygiene`](skills/release-hygiene/SKILL.md) | Ship | Deslop/diff audit, build & mirror parity, public-repo safety check, destructive-command guard |

## Installation

### Via `npx skills`
```bash
npx skills add Ailirag/engineering-skills
```

### Manual (Global)
Copy folders from `skills/` into your agent's global skills directory:
- **Antigravity:** `~/.gemini/config/skills/`
- **Codex:** `~/.codex/skills/`
- **Claude Code:** `~/.claude/skills/`
- **DSH / Shared Agents:** `~/.agents/skills/`

## License
MIT
