# Agents md refactor

- **Date:** 2026-11-29
- **Agent context:** local, branch `agents-md`
- **Outcome:** done

## Summary

Replaced the Cursor-era entry point (`KNOWLEDGE.md` → `agent/README.md` → `agent/project.md` + `agent/conventions.md`) with a single root `AGENTS.md` that Claude, Codex and Copilot all read. The local clone moved from `D:\My Documents\Projects\CampD\Websites\Current\CampD-Website` to `E:\02_Projects\CampD\CampD-Website`.

## Decisions

- `AGENTS.md` holds the stable facts and rules that used to be in `project.md`, `conventions.md` and `agent/README.md`; those three files and `KNOWLEDGE.md` were removed.
- `agent/design-chrome.md`, `agent/notes/` and `agent/handoffs/` stay as they were.
- Commit identity is the owner's normal git identity (`therider@unmarkedrider.com`), not the `users.noreply.github.com` address the old conventions named; a global hook enforces it.
- `CLAUDE.md` is a local symlink to `AGENTS.md`, excluded via `.git/info/exclude`, not committed.
- The move of this repo and CampD-SPT-Pack into the Camp-Degen org is on hold; the checklist is in `AGENTS.md`.

## Follow-ups

- [ ] When the pack clone moves off D:, update its path in `AGENTS.md` and `README.md`.
- [ ] Org move checklist in `AGENTS.md` once the owner transfers the repos.
