# Reassign

Plan, edit, and review your day on a circular 24-hour calendar.
Reassign applies ADHD-friendly methods directly to the dial.
All five packages use one scheduling skill and the Reassign MCP.

## Install

| Form | How |
|---|---|
| **Claude Code plugin** | `/plugin marketplace add reassignai/plugins` → `/plugin install reassign@reassign` |
| **Agent Plugin** (VS Code, Cursor, Copilot, Codex, Kiro) | Install from source with the repo URL — e.g. VS Code's **Chat: Install Plugin From Source** → `https://github.com/reassignai/plugins` |
| **Standalone skill** | `npx skills add reassignai/plugins` |
| **Claude.ai / ChatGPT connector** | Install the Reassign plugin (it declares the connector), or see [reassign.dev](https://reassign.dev) |
| **npm (any stdio MCP client)** | See [reassign.dev](https://reassign.dev) for the `@reassign/mcp` client shim |

## Contents

```
plugins/                                  ← Agent Plugins root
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
├── npm/reassign-mcp.js                   ← npm shim entry (Cowork and apps refuse a top-level bin/)
├── scripts/
│   ├── build.sh                          ← validates manifests + version lockstep
│   └── version.mjs                       ← reads/sets the two version trains
├── .github/workflows/
│   ├── publish-registry.yml
│   └── publish-npm.yml
├── README.md
└── LICENSE
```

For skill changes, edit the source in `skills/reassign-scheduling/`.
Run `scripts/build.sh` to copy it to `claude/skills/`. Never edit that copy by hand.
CI requires the copy in the commit.

`skills/package.json` defines `@reassign/skills` without dependencies.
Use its GitHub path format to install by commit. The commit identifies the version.
Keep the package version at `0.0.0`. Add new skill folders to `files`.
The build checks that list and excludes `package.json` from the Claude copy.

### Manifests

Clients detect one manifest pair by path. Both pairs ship together.
The root pair uses [Agent Plugins 1.0.0](https://agent-plugins.org/) and `"type": "streamable-http"`.
Claude Code uses the pair under `claude/` and `"type": "http"` for the same endpoint.
Never copy one format over the other or change a URL on only one side.
The build checks each transport and compares server names and URLs to detect silent failures.

### Versions

The build checks two independent versions. All files of one version must match.

| Version | Files | Scope |
|---|---|---|
| `plugin` | `plugin.json`, `claude/.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `SKILL.md` and its Claude copy | Skill and manifests |
| `package` | `package.json`, `server.json` | npm shim and registry entry, released on a `v*` tag |

```bash
node scripts/version.mjs                 # print both
node scripts/version.mjs check           # exit 1 on drift
node scripts/version.mjs set plugin 1.11.0
```

## Feedback tool

The assistant calls `send_feedback` only on request or with your consent to a bug report.
It briefly describes one bug, idea, or comment per report in its own words.
It excludes your conversation and schedule. Reassign sends reports to the team by email.
You get at most one acknowledgment email per UTC day.

## Links

- Website: [reassign.ai](https://reassign.ai)
- Developer docs (MCP setup, REST API, error codes): [reassign.dev](https://reassign.dev)

## License

[Apache-2.0](LICENSE) © Pogled Naprej d.o.o.
