# Xano Armenter artist site (xanoarmenter.com)

INTERNAL. Written 2026-12-16 from this project's entry in `~/.claude/os/projects.json` (id `xano-armenter`). The registry is the source of truth for paths, context files and routing; if this file and the registry disagree, the registry wins and this file should be fixed.

## What this is
- Type: external (personal). Pipeline: lightweight. Data source: none.
- Status: active

## Where its state lives
- PM file: none named in the registry (which projects get one is Mike's call).

## Routing note
Read it from the registry, not from here: `python3 -c "import json;print([p for p in json.load(open('/Users/michaelvenman/.claude/os/projects.json'))['projects'] if p['id']=='xano-armenter'][0]['routing_note'])"`

## Standing gates (website)
- No page is styled before the project has a design system (run the `design-system` skill first).
- A page ships with the four layers in `~/.claude/os/rules/websites-ship-with-the-standard-layers.md`.
- Designed surfaces (hero, canvas, animation) are mocked first with the `making-layer` skill.

## House rules
- American English, no em dashes. Commit only your own files by path, then push.
- Session handoffs go in this folder's `.context/sessions/`.
