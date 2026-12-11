# mobile-game — Claude Code skill

A Claude Code skill for running an indie mobile game studio's development process end to end. The skill content is in Turkish.

It covers:
- **New games:** structured concept Q&A rounds → GDD, stack decision, a production-quality skeleton, and go/no-go gates.
- **Live games:** branch and PR flow, player-impact warnings (favorable vs. unfavorable changes), and a balance between player satisfaction and monetization.
- **Operations:** a live-ops and featuring calendar, rules for scheduled tasks (level generation, deadline checks), and a standard doc set: GDD, ECONOMY, LIVEOPS, RELEASES, COMPLIANCE, DECISIONS, LESSONS.
- **Compliance checklist:** GDPR/KVKK, COPPA and children, Apple and Google store rules, loot boxes, ads (UMP, ATT, SKAdNetwork, Consent Mode), licenses, accessibility and security.

## Install

```bash
git clone https://github.com/cemalguvenn/mobile-game-skill ~/.claude/skills/mobile-game
```

Built for OXVENU's own workflow; it refers to the author's global `CLAUDE.md`, a shared notes repo ("brain") for cross-project lessons, and local paths, so adapt those parts to your setup. Not legal advice: items marked ⏱ must be verified against current official sources.
