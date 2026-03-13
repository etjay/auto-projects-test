# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## Web Search

### ⚠️ IMPORTANT: Do NOT use `web_search` (Brave provider)

- OpenClaw's default `web_search` tool requires **Brave API key** (not configured)
- **Use Tavily Research skill instead**: `~/.agents/skills/research/SKILL.md`

### ✅ Default Search Method: Tavily Research Skill

```bash
# Quick research (mini model, ~30s)
source ~/.openclaw/tavily-env.sh && \
cd /home/magic/.agents/skills/research && \
bash scripts/research.sh '{"input": "your query here", "model": "mini"}'

# Comprehensive research (pro model, 60-120s)
source ~/.openclaw/tavily-env.sh && \
cd /home/magic/.agents/skills/research && \
bash scripts/research.sh '{"input": "your query here", "model": "pro"}' output.md
```

**Config location**: `~/.openclaw/tavily-env.sh`
- API Key: Pre-configured (tvly-dev-*)
- Model: pro (default)
- Search Depth: advanced

---

## What Goes Here

Things like:

- Camera names and locations
- SSH hosts and aliases
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Anything environment-specific

## Examples

```markdown
### Cameras

- living-room → Main area, 180° wide angle
- front-door → Entrance, motion-triggered

### SSH

- home-server → 192.168.1.100, user: admin

### TTS

- Preferred voice: "Nova" (warm, slightly British)
- Default speaker: Kitchen HomePod
```

## Why Separate?

Skills are shared. Your setup is yours. Keeping them apart means you can update skills without losing your notes, and share skills without leaking your infrastructure.

---

Add whatever helps you do your job. This is your cheat sheet.

## Web Search

### ⚠️ IMPORTANT: Do NOT use `web_search` (Brave provider)

- OpenClaw's default `web_search` tool requires **Brave API key** (not configured)
- **Use Tavily Research skill instead**: `~/.agents/skills/research/SKILL.md`

### ✅ Default Search Method: Tavily Research Skill

```bash
# Quick research (mini model, ~30s)
source ~/.openclaw/tavily-env.sh && \
cd /home/magic/.agents/skills/research && \
bash scripts/research.sh '{"input": "your query here", "model": "mini"}'

# Comprehensive research (pro model, 60-120s)
source ~/.openclaw/tavily-env.sh && \
cd /home/magic/.agents/skills/research && \
bash scripts/research.sh '{"input": "your query here", "model": "pro"}' output.md
```

**Config location**: `~/.openclaw/tavily-env.sh`
- API Key: Pre-configured (tvly-dev-*)
- Model: pro (default)
- Search Depth: advanced

---
