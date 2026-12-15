# Reassign

**Reassign: a circular 24-hour day planner. One capability, five package forms, one canonical skill.**

Reassign plans, edits, and reviews your day on a circular 24-hour calendar. It
applies ADHD-friendly time-management methods as concrete edits to the dial, not
advice recited back at you. The same scheduling capability ships in several package
forms, all backed by one canonical skill and the Reassign MCP.

## Install

| Form | How |
|---|---|
| **Claude Code plugin** | `/plugin marketplace add reassignai/plugins` → `/plugin install reassign@reassign` |
| **Agent Plugin** (VS Code, Cursor, Copilot, Codex, Kiro) | Install from source with the repo URL — e.g. VS Code's **Chat: Install Plugin From Source** → `https://github.com/reassignai/plugins` |
| **Standalone skill** | `npx skills add reassignai/plugins` |
| **Claude.ai / ChatGPT connector** | Install the Reassign plugin (it declares the connector), or see [reassign.dev](https://reassign.dev) |
| **npm (any stdio MCP client)** | See [reassign.dev](https://reassign.dev) for the `@reassign/mcp` client shim |

## What's inside

```
plugins/                                  ← repo root = Agent Plugins root; claude/ = Claude plugin
├── plugin.json                           ← Agent Plugins 1.0.0 manifest
├── mcp.json                              ← Agent Plugins MCP config (streamable-http)
├── .claude-plugin/
│   └── marketplace.json                  ← lists the plugin in claude/
├── claude/                               ← the Claude plugin folder (directory plugin path)
│   ├── .claude-plugin/plugin.json        ← Claude Code manifest
│   ├── .mcp.json                         ← Claude Code MCP config (type "http")
│   ├── README.md                         ← Claude plugin README (overrides root README fallback)
│   └── skills/                           ← copy of skills/, made by scripts/build.sh
├── skills/
│   ├── package.json                      ← @reassign/skills, for an install by commit
│   └── reassign-scheduling/              ← canonical skill (claude/skills is its copy)
│       ├── SKILL.md
│       └── references/
│           ├── adhd-methods.md
│           ├── focus.md             ← focus intervals, live sessions, and saved rhythms
│           ├── groups.md            ← groups, tasks, time shields, to-dos, and Day insights checks
│           ├── inbox.md             ← the Inbox: read, write, Source, page captures, and planning
│           ├── microtasks.md        ← steps inside a block: set, tick, and plan
│           ├── context.md           ← event and Inbox search, weather, and energy
│           ├── workflows.md
│           ├── taxonomy.md
│           ├── calendars.md          ← calendar, task-app, and health sync, import policies, event kinds, all-day events, mirroring
│           ├── reflection.md         ← reviewing a past day: marks + adherence
│           ├── moments.md            ← trackers: read entries and log one
│           └── limits.md             ← subscription access, refusal codes, and retries
├── server.json                           ← Official MCP Registry entry
├── package.json                          ← npm client shim
├── npm/reassign-mcp.js                   ← npm shim entry (not bin/: Cowork and apps refuse a top-level bin/)
├── scripts/
│   ├── build.sh                          ← validates manifests + version lockstep
│   └── version.mjs                       ← reads/sets the two version trains
├── .github/workflows/
│   ├── publish-registry.yml
│   └── publish-npm.yml
├── README.md
└── LICENSE
```

The `skills/reassign-scheduling/` directory is the single source of truth. The
Claude plugin reads a copy in `claude/skills/`: `scripts/build.sh` makes it, and
CI fails if the copy is not committed. Never edit `claude/skills/` by hand.

`skills/package.json` makes `skills/` an installable package with no
dependencies, `@reassign/skills`, installed by commit (see `skills/package.json`
for the GitHub path format). The commit is the version, so the package version
stays `0.0.0`. A new skill folder goes into its `files` list; `scripts/build.sh`
checks it. The build does not copy `package.json` into `claude/skills/`.

### Two manifests, on purpose

The root `plugin.json`/`mcp.json` pair is [Agent Plugins
1.0.0](https://agent-plugins.org/); `claude/.claude-plugin/plugin.json` + `claude/.mcp.json`
is the Claude Code format. Clients auto-detect by manifest path and read exactly
one pair, so both ship side by side. They are **not** copies of each other — the
same endpoint is `"type": "streamable-http"` under the spec and `"type": "http"`
for Claude Code, so `scripts/build.sh` checks each file's transport vocabulary
separately — and cross-checks that the two still name the same servers at the
same URLs, since a copy-paste and a one-sided URL move are both silent breaks.

### Versions

Two independent trains, both checked by `scripts/build.sh`:

| Train | Files | What it tracks |
|---|---|---|
| `plugin` | `plugin.json`, `claude/.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `SKILL.md` and its copy in `claude/skills/` | the skill and its manifests |
| `package` | `package.json`, `server.json` | the npm shim + registry entry, released on a `v*` tag |

```bash
node scripts/version.mjs                 # print both
node scripts/version.mjs check           # exit 1 on drift
node scripts/version.mjs set plugin 1.11.0
```

## Feedback tool

The MCP server has a `send_feedback` tool. Claude clients do not get it: send
feedback from the Reassign app menu. Other assistants use it only when you
ask it to send feedback, or after you agree to a bug report. Each report is a
short description of one bug, one idea, or one other comment, in the words of
the assistant. It does not send the conversation or your schedule. The report
goes by email to the Reassign team. You get an acknowledgment email, at most one
each UTC day.

## Links

- Website: [reassign.ai](https://reassign.ai)
- Developer docs (MCP setup, REST API, error codes): [reassign.dev](https://reassign.dev)

## License

[Apache-2.0](LICENSE) © Pogled Naprej d.o.o.
