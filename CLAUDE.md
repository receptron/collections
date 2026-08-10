# collections

Skill-driven data collections, backed by the `manageCollection` MCP tool
(`mulmoterminal-data`, wired up in `.agents/mcp_config.json`).

## This repository must be fully self-contained

**Nothing may be written outside this folder** — not records, not downloaded
or generated images, not caches or scratch files. Every path a skill writes to
must be repo-relative and stay under the repo root. No absolute paths
(`/Users/...`, `~/...`), no parent escapes (`../`), and no reference to a
shared workspace directory outside this one.

This matters because skills here are copied from workspaces where a top-level
directory such as `downloads/` was shared across many skills. When adapting
such a skill, repoint those paths inside the collection it belongs to before
using it — see `data/watchlist/images/` for how that was resolved for the
watchlist skill.

The rule applies to what records *reference* as well as what they contain: an
image field holds a repo-relative path to a file committed here, never a
remote URL.

## Layout

- `.claude/skills/<name>/` — the skill: `SKILL.md`, `schema.json`, and any
  custom views under `views/`
- `data/<name>/items/` — one JSON record per entry, filename = `id`
- `data/<name>/images/` — images belonging to that collection

**`.claude/skills/<name>/` is the one and only copy of a skill.** That is the
directory the host reads, and the directory it writes back to — `putSchema`
updates the `schema.json` there. Do not keep a second copy of a skill anywhere
else in this repo.

A source workspace this skill came from may have kept a duplicate under
`data/skills/<name>/`. Do not reproduce that here. Only one of the two is ever
authoritative, nothing warns you when they diverge, and a stale duplicate has
already caused one bug in this repo: `views/` was placed in the duplicate and
not in `.claude/skills/`, so the views the schema declared did not exist where
the host looked for them.

## Working with a collection

Read and write records and schemas through `manageCollection`, not raw file
I/O. `putSchema` validates before writing and edits the file itself — do not
copy a `schema.json` over the top of it afterwards, or the write is lost.
