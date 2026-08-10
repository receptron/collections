# collections

A sample repository for **MulmoTerminal's per-folder collections**.

A *collection* is a small structured dataset that an agent reads and writes
through a tool, and that MulmoTerminal renders as a real UI — a table, a detail
form, and any custom views the collection ships. This repo exists to show that
the whole thing can live in **one ordinary git repository**: clone it, open a
cell in it, and the collection is there.

It holds one collection, `watchlist` — films and TV shows, whether you have
seen them, and what you thought.

## Try it

```sh
git clone https://github.com/receptron/collections.git
```

Open a MulmoTerminal cell in the clone and press **Collections** (the database
icon) in the cell header or the toolbar. `Movies & TV` is there, with one
record. Then ask the agent for something the skill covers:

> add Oppenheimer to my watchlist

It derives an id, writes the record, fetches a poster into
`data/watchlist/images/`, and the table updates live.

**No setup step.** That is the part worth noticing — see below.

## What it demonstrates

**A collection is just files in a repo.** The schema, the agent's instructions
and the custom views are `.claude/skills/watchlist/`; the records are one JSON
file each under `data/watchlist/items/`. Nothing lives in a database, an app
directory, or a machine-global config. `git log` is the history of your data,
and a pull request is how a change to it gets reviewed.

**The tools travel with the repository.** `.mcp.json` registers the two
MulmoTerminal tool groups this collection needs (`data` for reading and writing
records, `render` for the views). Its urls carry no machine-specific value —
Claude Code expands `${VAR}` in an MCP url when it connects, and MulmoTerminal
sets `MULMOTERMINAL_PORT` and `MULMOTERMINAL_SESSION_ID` on every spawn — so the
same file resolves on any machine, any port, any session. That is why the clone
above needs nothing switched on by hand. It covers antigravity and grok cells
too, indirectly: they resolve their tool groups by reading this file, then write
their own local config with the right absolute paths for the machine they are on.

Two consequences of committing it, so they are not a surprise:

- the launcher's tool-group switch for this folder is **one-way**. Turning a
  group off runs `claude mcp remove -s local`, which cannot remove a
  project-scope entry, so the switch reports an error and returns to on. Edit
  `.mcp.json` instead.
- a fresh clone gets Claude Code's one-time approval prompt for project-scope
  MCP servers, and running `claude` here from **outside** MulmoTerminal leaves
  those two variables unset, so the servers fail to connect there.

**A folder sees its own collections.** Discovery is rooted at the cell's
directory: a cell opened here finds `watchlist` and nothing else. (Through
MulmoTerminal 4.8.1 a collection under `~/.claude/skills` was merged in as well;
from the next release a project directory has no user scope at all, so a
machine-global collection is neither listed nor reachable by name from here.
Either way, nothing this repository contains depends on it.)

**It has to survive a clone.** [`CLAUDE.md`](CLAUDE.md) is the rule the agent
works under: nothing may be written outside this folder, every path is
repo-relative, and an image field holds a committed file rather than a remote
url. A collection that referenced `~/Downloads` or a shared workspace directory
would render on the machine that made it and nowhere else.

## Layout

```
.mcp.json                              the tool groups a cell here gets
.claude/skills/watchlist/
  SKILL.md                             when to use it, and how to write a record
  schema.json                          fields, types, conditional display, views
  views/gallery.html                   poster wall (desktop)
  views/gallery-mobile.html            poster wall (phone), tap to mark watched
data/watchlist/items/<id>.json         one record per file, filename = id
data/watchlist/images/<id>.jpg         posters, referenced repo-relative
CLAUDE.md                              the self-containment rules
```

`schema.json` is worth reading if you are writing your own: it shows a
conditional field (`rating` and `impression` appear only once `watched` is
true), an `image` field, an enum, markdown and long text, and two custom views —
one desktop, one `target: "mobile"` with a restricted editable-field list.

## Making your own

Start a cell in an empty repository, switch on the **data** tool group, and ask
the agent to create a collection. It writes the schema through `putSchema`,
which validates before it saves. Then copy this repo's `.mcp.json` and
`CLAUDE.md` across — the first makes the result clonable, the second keeps it
that way.

The agent's data plane is the `manageCollection` tool: `getItems`, `putItems`,
`deleteItems`, `queryItems`, `getOntology`, `getSchema`, `putSchema`, and
`schemaDocs`, which returns the authoring reference for schemas and views.
