# Hermita Backup — Sanitized Hermes State

This repository contains a sanitized backup of the current Hermes Agent configuration/state.

## Included

- Sanitized text configuration files from `~/.hermes`
- Installed skills and their linked text assets
- Non-secret Hermes metadata such as `SOUL.md` and model cache metadata
- A machine-readable `hermes-backup/BACKUP_MANIFEST.json`

## Excluded on purpose

- `.env`
- `auth.json` / OAuth tokens / credential pools
- Session transcripts and raw SQLite state databases
- Logs, caches, sandboxes, media caches
- Pairing/channel/gateway runtime state
- Lock files, PID files, and binary/unknown files

## Restore note

Do not blindly copy this over a live `~/.hermes`. Review files first, then restore selected config/skills manually. Secrets must be re-added through `hermes auth`, `hermes setup`, or a local `.env`; they are intentionally not backed up here.
