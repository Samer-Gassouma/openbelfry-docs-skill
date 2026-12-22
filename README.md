# OpenBelfry Contributor Docs & AI Agent Skill Kit

Verified against the real `open-belfry/server` and `open-belfry/chat` sources, documenting core upstream architecture and contributor workflow.

## Files

| File | Purpose | Size |
|---|---|---|
| `ARCHITECTURE.md` | System map, hosts/ports, stores, auth, E2EE format 3 | ~900 words, <2k est. tokens |
| `CONTRIBUTING.md` | Prereqs, local setup, endpoint/UI recipes, verification, PR rules | ~1,040 words |
| `SKILL.md` | Portable agent skill: map, commands, invariants, 3 recipes | ~870 words |
| `AGENTS.md` | Drop-in repo-root instructions for coding agents | ~445 words |
| `VIDEO_CONTRIBUTOR_SCRIPT.md` | 6-minute Fedora screen-recording walkthrough | ~730 words |
| `README.md` | This index and drop-in instructions | ~300 words |

`ORCH_LOG.md` is the internal build log; do not copy it into a repo.

## Drop-in into `open-belfry/server` or `open-belfry/chat`

```bash
KIT=/path/to/openbelfry-docs-skill
REPO=/path/to/open-belfry/server   # or /path/to/open-belfry/chat

mkdir -p "$REPO/.openbelfry" "$REPO/.claude/skills/openbelfry-contributor"
cp "$KIT/ARCHITECTURE.md" "$KIT/CONTRIBUTING.md" "$KIT/SKILL.md" "$REPO/.openbelfry/"
cp "$KIT/AGENTS.md" "$REPO/AGENTS.md"
cp "$KIT/SKILL.md" "$REPO/.claude/skills/openbelfry-contributor/SKILL.md"

# Claude Code reads CLAUDE.md. Never overwrite the server's existing file.
if [ -f "$REPO/CLAUDE.md" ]; then
  grep -qxF '@AGENTS.md' "$REPO/CLAUDE.md" || echo '@AGENTS.md' >> "$REPO/CLAUDE.md"
else
  printf '@AGENTS.md\n' > "$REPO/CLAUDE.md"
fi
```

This places the kit at `.openbelfry/` so it does not overwrite `server/CONTRIBUTING.md` or `server/CLAUDE.md`.

## Agent setup

- **Claude Code:** root `AGENTS.md` + `@AGENTS.md` line in `CLAUDE.md`; skill at `.claude/skills/openbelfry-contributor/SKILL.md`.
- **Cursor:** root `AGENTS.md`. Optional rule file:
  ```bash
  mkdir -p "$REPO/.cursor/rules"
  { printf '%s\n' '---' 'description: OpenBelfry contributor rules' 'alwaysApply: true' '---'; cat "$KIT/AGENTS.md"; } > "$REPO/.cursor/rules/openbelfry.mdc"
  ```
- **Codex:** root `AGENTS.md` (copied above).
- **OpenCode:** root `AGENTS.md`; point it at `.openbelfry/SKILL.md` for recipes (the copy above already does).

`SKILL.md` is plain Markdown with valid YAML frontmatter (`name: openbelfry-contributor`), so it can be read as project rules by any of these tools and used as a Claude Code project skill.
