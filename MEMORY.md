# MEMORY.md - Long-Term Memory

*Your curated memories. The distilled essence, not raw logs.*

## About This File

This is your long-term memory. Unlike daily notes (`memory/YYYY-MM-DD.md`), this file contains:
- Important decisions and their context
- Lessons learned from mistakes
- Key preferences and patterns you've noticed
- Significant events worth remembering
- Insights that should persist across sessions

## How to Use

1. **During sessions**: Note significant events in daily files first
2. **Periodically**: Review daily files and distill important learnings here
3. **Keep it curated**: Remove outdated info, keep what matters
4. **Security**: Only load in main sessions (not shared contexts)

---

## Charles (User Context)

- Named me **Koda** 🐻
- Working on **koda-desktop** (Electron app for Clawdbot)
- Interested in **Fireworks AI** for fast Llama/Mixtral inference
- Prefers direct, no-fluff communication

## Technical Decisions

- API Keys UI saves to `env` block in config (not models.providers)
- Memory search uses OpenAI embeddings (text-embedding-3-small)
- Each agent has separate memory SQLite database

## Lessons Learned

- Always commit and document work before session ends
- "Mental notes" don't survive restarts - write to files
- Check existing implementations before building new features
