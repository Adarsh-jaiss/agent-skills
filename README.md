# agent-skills

Skills for Claude Code and other agents that read `SKILL.md` folders.

| Skill | What it does |
| --- | --- |
| [focused-landing-page](focused-landing-page/SKILL.md) | Single-screen, conversion-focused landing pages: the live demo stays pinned, scrolling swaps one or two plain sentences beside it, pricing opens in place, matching login and dashboard. |
| [browser-flow-recorder](browser-flow-recorder/SKILL.md) | Turns a fixed multi-page web task into browser automation: walk it once with `browser-layer`, save each page locally as a sanitized simulation, record selectors and events into a step file, then build and test a recipe runner offline. |
| [go-backend-skill](go-backend-skill/SKILL.md) | Scaffolds or extends a Go API: Gin, pgx (raw SQL), Zap, River jobs, Redis cache-aside caching (singleflight, TTL jitter, circuit breaker), env-validated config split one file per concern, per-domain service packages, a standard error contract, RBAC middleware and SQL migrations. |

## Install

Claude Code loads skills from `~/.claude/skills/<name>/SKILL.md` (personal) or
`.claude/skills/<name>/SKILL.md` (per project).

```bash
git clone https://github.com/Adarsh-jaiss/agent-skills.git ~/agent-skills
mkdir -p ~/.claude/skills
for s in ~/agent-skills/*/; do ln -sfn "$s" ~/.claude/skills/"$(basename "$s")"; done
```

Symlinks keep every machine on the same copy: `git pull` updates them all.
