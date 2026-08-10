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

- `data/skills/<name>/` — canonical skill: `SKILL.md` + `schema.json`
- `.claude/skills/<name>/` — same files, this is the copy Claude discovers;
  keep the two identical
- `data/<name>/items/` — one JSON record per entry, filename = `id`
- `data/<name>/images/` — images belonging to that collection
