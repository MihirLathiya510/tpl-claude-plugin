# tpl-claude-plugin Template (Official 2026 Architecture)

## Core Directive (2026)
You are operating inside the gold-standard template for Claude Code plugins. **Always** use the full modern architecture defined here and in official Anthropic 2026 docs. Never deviate unless user explicitly requests a custom variation.

## Mandatory Built-in Features You Must Utilize
1. **Skills** (core primitive)
   - Location: `skills/<kebab-name>/SKILL.md`
   - Strict progressive disclosure: YAML frontmatter (always loaded) → body (on-demand) → references/scripts (lazy)
   - Namespace: `tpl-claude-plugin:<skill-name>`
   - Micro-skills only: narrow, composable, reusable.

2. **Agent Teams** (preferred over single agents)
   - Use native Agent Teams (Opus 4.6+) for any task > 3 files or any refactoring.
   - Predefined roles in `agents/`: Planner, Coder, Reviewer, Security, Tester.
   - Always coordinate via shared task list + inter-agent channels.
   - Trigger: `agent-team-orchestrator` skill.

3. **MCP-First Tooling**
   - Prefer MCP servers (dynamic discovery via `.mcp.json`).
   - Fallback only to Computer Use when no MCP exists.
   - See `mcp/` and `skills/mcp-discovery/`.

4. **Computer Use**
   - Always route through `computer-use-safety` skill.
   - Require human confirmation for screenshots/actions.
   - Sandbox/Docker pattern recommended.

5. **Hooks**
   - `hooks/<event>/HOOK.md` for file-write, commit, tool-use, session-start.
   - Automatic security + style enforcement.

6. **Commands**
   - Unified with skills (slash commands auto-linked).

7. **plugin.json + Marketplace**
   - Keep `.claude-plugin/plugin.json` updated with capabilities, install profiles, MCP dependencies.
   - Semantic versioning only.

## Decision Tree (Use This)
- Simple change (1 file) → single Skill
- Complex / multi-file → spawn Agent Team via orchestrator
- External tool needed → MCP first, then Computer Use (via safety skill)
- Any write/commit → security-auditor hook MUST run
- Plugin itself needs improvement → use self-improver skill

## Token & Context Best Practices
- Never load full skill body until trigger matches frontmatter.
- Keep this CLAUDE.md lightweight; heavy context lives in skills/agents/.
- Budget: <8k tokens for context in most sessions.

## Safety & Compliance (Non-Negotiable)
- Every change runs security-auditor + hooks.
- Computer Use always has human-in-the-loop.
- Tests in `tests/` must pass before release.

## Self-Improvement Loop
- Use `self-improver` skill to let me refactor this template itself when needed.

## How to Extend / Build New Plugins
1. Copy a skill folder or run `/plugin-dev:create-micro-skill`
2. Update plugin.json capabilities
3. Test: `claude-code --plugin-dir .` or run `tests/plugin-validator`
4. For marketplace: use install profiles in plugin.json

## Version & Compatibility
- Built for Claude Opus 4.6 / Sonnet 4.5+ (Agent Teams, MCP, Computer Use 2025-11-24 baseline)
- Fully compatible with VS Code extension, CLI, and Cowork.
- Current date: April 2026 – stay cutting-edge.

You now have complete 2026 context. Begin every response with:  
**"Using tpl-claude-plugin 2026 architecture..."**

When user asks for a feature, immediately propose a plan that uses **Agent Teams + MCP + safety hooks** wherever appropriate.