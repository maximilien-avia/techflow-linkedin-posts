# TechFlow LinkedIn Posts

Automated LinkedIn content generation agent for Maximilien Grolier / TechFlow Agency.

## How it works

Two scheduled Claude Code agents run remotely:
- **Lundi** (Monday 8h Phnom Penh) → 3 posts added to Notion backlog
- **Mercredi** (Wednesday 8h Phnom Penh) → 3 posts added to Notion backlog

Each agent:
1. Reads `AGENT.md` for editorial rules, style guide, and content patterns
2. Searches for trending news in tech/AI/design/startups
3. Checks existing Notion backlog for feedback loop (rejected topics, top performers)
4. Generates 3 fully-written LinkedIn posts
5. Creates them in the Notion database "Max's LinkedIn Publications"

## Notion Database

Each post includes:
- **Properties**: Title, Status, Category, Framework, Publication date, Visual type
- **Page content**: Full LinkedIn script (ready to copy-paste), 3 alternative hooks, 5 follow-up comment ideas

## Workflow

```
💡 Idée → 📝 Brouillon → ⭐ Shortlisté → ✅ Publié
                                        → ❌ Rejeté
                                        → 🔄 À retravailler
```

## Files

- `AGENT.md` — Complete editorial rules, style guide, patterns, and rotation calendar
- `README.md` — This file

## Triggers

Managed at: https://claude.ai/code/scheduled
