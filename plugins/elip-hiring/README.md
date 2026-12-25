# Elip for Hiring

Elip connector for hiring teams: `https://hiring.mcp.tryelip.ai/mcp` (server name `elip-hiring`). Part of [Elip](https://tryelip.ai).

## What you can do

- **Pipeline & candidate review:** create roles from a JD, refine briefs and filters, review ranked candidates, read call scorecards and resumes, move candidates across stages or roles.
- **Follow-ups, meetings & outreach:** add assignments or reminders on a candidate timeline, reply on your shared recruiter/intro threads, inspect or update calendar availability.
- **Shared state:** every action uses your real Elip account and writes into the same dashboard and email threads.

## Install

### Claude Code

```text
/plugin marketplace add tryTejasAI/elip-plugin
/plugin install elip-hiring@elip
```

### Cursor

Install the plugin so Cursor loads both the connector and the skills. Copy this folder to `~/.cursor/plugins/local/elip-hiring`, then reload the window. After the repo is imported as a Cursor marketplace, install `elip-hiring` from Customize → Plugins.

The button below adds only the connector. Use it when you want the tools without the plugin skills.

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](cursor://anysphere.cursor-deeplink/mcp/install?name=elip-hiring&config=eyJ1cmwiOiJodHRwczovL2hpcmluZy5tY3AudHJ5ZWxpcC5haS9tY3AifQ%3D%3D)

Or add to `~/.cursor/mcp.json`: `{"mcpServers": {"elip-hiring": {"url": "https://hiring.mcp.tryelip.ai/mcp"}}}`

### VS Code

```bash
code --add-mcp '{"name":"elip-hiring","type":"http","url":"https://hiring.mcp.tryelip.ai/mcp"}'
```

### Hermes Agent

```bash
hermes mcp add elip-hiring --url https://hiring.mcp.tryelip.ai/mcp --auth oauth
```

This adds the connector. Complete the browser sign-in, then start a new session or run `/reload mcp`.

### Claude.ai, Claude Desktop, ChatGPT

Add a custom connector (Settings → Connectors → Add custom connector) with the URL `https://hiring.mcp.tryelip.ai/mcp`.

## Sign in

The first Elip for Hiring tool call opens sign-in in your browser. If it does not, run `/mcp` in Claude Code, pick `elip-hiring` and sign in. Use a recruiter Elip account: an account of the other kind is refused at sign-in with a link to Elip for Jobs.

## Slash commands (Claude Code plugin)

| Command | Focus |
| :--- | :--- |
| `/elip-hiring:roles` | Manage roles, briefs, searches, and digest delivery. |
| `/elip-hiring:candidates` | Review candidates, move stages, save notes, schedule rounds, send intros. |
| `/elip-hiring:status` | Live hiring role status. |
| `/elip-hiring:inbox` | Waiting Elip threads and replies. |
## Permissions & Safety

- **Acts strictly as you:** OAuth grants only what your signed-in Elip account can already access. Tools are role-gated.
- **Confirmation on irreversible actions:** destructive or external actions (deleting, sharing links, sending intros, withdrawing) run on dedicated tools with required idempotency keys, so Claude asks before running them.
- **Private media stays private:** raw call recordings, transcripts, playback links, and personal contact fields outside authorized views are never exposed.

[Other connector: Elip for Jobs](../elip-jobs/README.md) · [MIT](./LICENSE)
