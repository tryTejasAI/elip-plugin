# Elip plugins

The official [Elip](https://tryelip.ai) plugins for Claude Code and Cursor, plus the connector links for VS Code, Claude.ai, Claude Desktop, ChatGPT and Hermes Agent. This one repo holds both of Elip's connectors. Pick the one that matches your Elip account: an account of the other kind is refused at sign-in, with a link to the right one.

| Connector | For | Connector URL | Plugin |
| :--- | :--- | :--- | :--- |
| **Elip for Jobs** | job seekers | `https://mcp.tryelip.ai/mcp` | [`elip-jobs`](./plugins/elip-jobs/README.md) |
| **Elip for Hiring** | hiring teams | `https://hiring.mcp.tryelip.ai/mcp` | [`elip-hiring`](./plugins/elip-hiring/README.md) |

## What's in this repo

| Path | What it is |
| :--- | :--- |
| `.claude-plugin/marketplace.json` | The Claude Code marketplace `elip`, listing both plugins |
| `.cursor-plugin/marketplace.json` | The Cursor marketplace `elip`, listing both plugins |
| `plugins/elip-jobs/` | The Elip for Jobs plugin: its connector (`.mcp.json`), skills and README |
| `plugins/elip-hiring/` | The Elip for Hiring plugin: its connector (`.mcp.json`), skills and README |
| `registry/` | The two MCP Registry entries, `ai.tryelip/jobs` and `ai.tryelip/hiring` |
| `docs/publishing.md` | How the connectors are listed in directories and marketplaces |
| `assets/logo.png` | The Elip logo used in directory listings |

## What you can do

### Elip for Jobs
- **Job search & discovery:** find roles matching your background, refine criteria conversationally, inspect full job pages, save or pass.
- **Resume review & tailoring:** read your confirmed profile and stored resumes, tailor sections to a role without inventing experience, switch default resumes, export PDFs.
- **Applications & outreach:** track applications across stages (`saved`, `ready`, `applied`, `interview`, `offer`, `closed`), update progress, and continue intro email threads through Elip.

### Elip for Hiring
- **Pipeline & candidate review:** create roles from a JD, refine briefs and filters, review ranked candidates, read call scorecards and resumes, move candidates across stages or roles.
- **Follow-ups, meetings & outreach:** add assignments or reminders on a candidate timeline, reply on your shared recruiter/intro threads, inspect or update calendar availability.
- **Shared state:** every action uses your real Elip account and writes into the same dashboard and email threads.

## Install

### Elip for Jobs

#### Claude Code

```text
/plugin marketplace add tryTejasAI/elip-plugin
/plugin install elip-jobs@elip
```

#### Cursor

Install the plugin so Cursor loads both the connector and the Jobs skills. Copy `plugins/elip-jobs` to `~/.cursor/plugins/local/elip-jobs`, then reload the window. After this repo is imported as a Cursor marketplace, install `elip-jobs` from Customize → Plugins.

The button below adds only the connector. Use it when you want the tools without the plugin skills.

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](cursor://anysphere.cursor-deeplink/mcp/install?name=elip-jobs&config=eyJ1cmwiOiJodHRwczovL21jcC50cnllbGlwLmFpL21jcCJ9)

Or add to `~/.cursor/mcp.json`: `{"mcpServers": {"elip-jobs": {"url": "https://mcp.tryelip.ai/mcp"}}}`

#### VS Code

```bash
code --add-mcp '{"name":"elip-jobs","type":"http","url":"https://mcp.tryelip.ai/mcp"}'
```

#### Hermes Agent

```bash
hermes mcp add elip-jobs --url https://mcp.tryelip.ai/mcp --auth oauth
```

This adds the Jobs connector. Complete the browser sign-in, then start a new session or run `/reload mcp`.

#### Claude.ai, Claude Desktop, ChatGPT

Add a custom connector (Settings → Connectors → Add custom connector) with the URL `https://mcp.tryelip.ai/mcp`.

### Elip for Hiring

#### Claude Code

```text
/plugin marketplace add tryTejasAI/elip-plugin
/plugin install elip-hiring@elip
```

#### Cursor

Install the plugin so Cursor loads both the connector and the Hiring skills. Copy `plugins/elip-hiring` to `~/.cursor/plugins/local/elip-hiring`, then reload the window. After this repo is imported as a Cursor marketplace, install `elip-hiring` from Customize → Plugins.

The button below adds only the connector. Use it when you want the tools without the plugin skills.

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](cursor://anysphere.cursor-deeplink/mcp/install?name=elip-hiring&config=eyJ1cmwiOiJodHRwczovL2hpcmluZy5tY3AudHJ5ZWxpcC5haS9tY3AifQ%3D%3D)

Or add to `~/.cursor/mcp.json`: `{"mcpServers": {"elip-hiring": {"url": "https://hiring.mcp.tryelip.ai/mcp"}}}`

#### VS Code

```bash
code --add-mcp '{"name":"elip-hiring","type":"http","url":"https://hiring.mcp.tryelip.ai/mcp"}'
```

#### Hermes Agent

```bash
hermes mcp add elip-hiring --url https://hiring.mcp.tryelip.ai/mcp --auth oauth
```

This adds the Hiring connector. Complete the browser sign-in, then start a new session or run `/reload mcp`.

#### Claude.ai, Claude Desktop, ChatGPT

Add a custom connector (Settings → Connectors → Add custom connector) with the URL `https://hiring.mcp.tryelip.ai/mcp`.

## Upgrading from the old `elip` plugin

The single `elip` plugin has been split in two. Remove it with `/plugin uninstall elip@elip`, then install `elip-jobs` or `elip-hiring` as above.

## Sign in

The first Elip tool call opens sign-in in your browser. If it does not, run `/mcp` in Claude Code, pick the connector and sign in.

## Slash commands (Claude Code plugins)

- Elip for Jobs: `/elip-jobs:jobs`, `/elip-jobs:applications`, `/elip-jobs:resume`, `/elip-jobs:profile`, `/elip-jobs:status`, `/elip-jobs:inbox`
- Elip for Hiring: `/elip-hiring:roles`, `/elip-hiring:candidates`, `/elip-hiring:status`, `/elip-hiring:inbox`

## Permissions & Safety

- **Acts strictly as you:** OAuth grants only what your signed-in Elip account can already access. Tools are role-gated.
- **Confirmation on irreversible actions:** destructive or external actions (deleting, sharing links, sending intros, withdrawing) run on dedicated tools with required idempotency keys, so Claude asks before running them.
- **Private media stays private:** raw call recordings, transcripts, playback links, and personal contact fields outside authorized views are never exposed.

## Links & License

- Website: https://tryelip.ai · Privacy: https://tryelip.ai/privacy
- Repository: https://github.com/tryTejasAI/elip-plugin
- How we publish (directories, versions): [docs/publishing.md](./docs/publishing.md)
- License: [MIT](./LICENSE)
