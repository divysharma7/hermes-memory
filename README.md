# Hermes Agent Memory

Versioned backup of Hermes Agent's persistent memory for Divy's `default` profile.

## Structure

- `MEMORY.md` — Agent notes (environment, tool quirks, conventions, lessons)
- `USER.md` — User profile (who Divy is, preferences, workflow details)

These files mirror `~/.hermes/memories/` and are committed here for version control and backup.

## Sync

To sync latest memory to this repo:
```bash
cp ~/.hermes/memories/MEMORY.md .
cp ~/.hermes/memories/USER.md .
git add -A && git commit -m "sync: update memory"
git push
```