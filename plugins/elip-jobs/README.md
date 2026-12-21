# Elip for Jobs

Elip connector for job seekers: `https://mcp.tryelip.ai/mcp` (server name `elip-jobs`). Part of [Elip](https://tryelip.ai).

## What you can do

- **Job search & discovery:** find roles matching your background, refine criteria conversationally, inspect full job pages, save or pass.
- **Resume review & tailoring:** read your confirmed profile and stored resumes, tailor sections to a role without inventing experience, switch default resumes, export PDFs.
- **Applications & outreach:** track applications across stages (`saved`, `ready`, `applied`, `interview`, `offer`, `closed`), update progress, and continue intro email threads through Elip.

## Install

### Claude Code (plugin)

```text
/plugin marketplace add tryTejasAI/elip-plugin
/plugin install elip-jobs@elip
```

### Claude Code (connector only, no plugin)

```bash
claude mcp add --transport http elip-jobs https://mcp.tryelip.ai/mcp
```

### Cursor

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](cursor://anysphere.cursor-deeplink/mcp/install?name=elip-jobs&config=eyJ1cmwiOiJodHRwczovL21jcC50cnllbGlwLmFpL21jcCJ9)

Or add to `~/.cursor/mcp.json`: `{"mcpServers": {"elip-jobs": {"url": "https://mcp.tryelip.ai/mcp"}}}`

### VS Code

```bash
code --add-mcp '{"name":"elip-jobs","type":"http","url":"https://mcp.tryelip.ai/mcp"}'
```

### Claude.ai, Claude Desktop, ChatGPT

Add a custom connector (Settings → Connectors → Add custom connector) with the URL `https://mcp.tryelip.ai/mcp`.

## Sign in

The first Elip for Jobs tool call opens sign-in in your browser. If it does not, run `/mcp` in Claude Code, pick `elip-jobs` and sign in. Use a job-seeker Elip account: an account of the other kind is refused at sign-in with a link to Elip for Hiring.

## Slash commands (Claude Code plugin)

| Command | Focus |
| :--- | :--- |
| `/elip-jobs:jobs` | Search matched jobs and internships, inspect roles, save or pass. |
| `/elip-jobs:applications` | Track applications, log interviews, update stages, withdraw. |
| `/elip-jobs:resume` | Review, tailor, edit, upload, and export resumes as PDF. |
| `/elip-jobs:profile` | View or update your profile, search preferences, and account setup. |
| `/elip-jobs:status` | Live application status. |
| `/elip-jobs:inbox` | Waiting Elip threads and replies. |
## Permissions & Safety

- **Acts strictly as you:** OAuth grants only what your signed-in Elip account can already access. Tools are role-gated.
- **Confirmation on irreversible actions:** destructive or external actions (deleting, sharing links, sending intros, withdrawing) run on dedicated tools with required idempotency keys, so Claude asks before running them.
- **Private media stays private:** raw call recordings, transcripts, playback links, and personal contact fields outside authorized views are never exposed.

[Other connector: Elip for Hiring](../elip-hiring/README.md) · [MIT](./LICENSE)
