# Elip

Your AI career and hiring operating layer — across **Antigravity**, **Claude Code**, **Claude Desktop**, and **Cursor**.

[Elip](https://tryelip.ai) connects job seekers, hiring teams, and AI workspaces over a single hosted MCP connector (`https://mcp.tryelip.ai/mcp`) backed by shared memory and live email/web execution. Track applications, tailor resumes, manage hiring pipelines, and continue live Elip threads without leaving your editor.

---

## What You Can Do

### For Job Seekers
- **Job Search & Discovery:** Ask Elip to find roles matching your background, refine criteria conversationally, inspect full job pages, and save or pass opportunities.
- **Resume Review & Tailoring:** Read your confirmed profile and stored resumes, tailor specific resume sections to a role without inventing experience, switch default resumes, and export PDFs.
- **Applications & Outreach:** Track applications across stages (`saved`, `ready`, `applied`, `interview`, `offer`, `closed`), update progress, and continue intro email threads directly through Elip.

### For Hirers & Recruiters
- **Pipeline & Candidate Review:** Create roles from a JD, refine hiring briefs and filters, review ranked candidates, read call scorecards and resumes, and move candidates across stages or between roles.
- **Follow-ups, Meetings & Outreach:** Add assignments or follow-up reminders on a candidate timeline, reply on your shared recruiter/intro threads (`whats_waiting` + `reply_to_elip`), and inspect or update your calendar availability.
- **Shared State:** Every action uses your real Elip account and writes into the same dashboard and email threads — never an isolated silo.

---

## Two plugins: jobs and hiring

Elip ships separate Claude Code plugins, each connected to its own MCP connector. Install the one that matches your Elip account:

| You are | Install | Connector |
| :--- | :--- | :--- |
| A job seeker | `/plugin install elip-jobs@elip` | `https://jobs.mcp.tryelip.ai/mcp` |
| On a hiring team | `/plugin install elip-hiring@elip` | `https://hiring.mcp.tryelip.ai/mcp` |

An account of the other kind is refused at sign-in with a link to the right connector. Plugin details: [`plugins/elip-jobs`](./plugins/elip-jobs/README.md), [`plugins/elip-hiring`](./plugins/elip-hiring/README.md). The combined `elip` plugin below stays listed until the original connector is retired; new installs should use the two plugins above.

---

## Installation (legacy combined plugin)

### Claude Code / Claude Cowork (Plugin)

```text
/plugin marketplace add tryTejasAI/elip-plugin
/plugin install elip@elip
```

### Claude Desktop / Custom MCP Clients

Add **Elip** as a remote HTTP MCP connector pointing to:

```text
https://mcp.tryelip.ai/mcp
```

---

## Quick Start

1. **Sign in via OAuth:** The first time Claude uses an Elip tool, it will prompt you to authorize access in your browser. If it does not start automatically in Claude Code, run `/mcp`, select `elip`, and sign in.
2. **Ask naturally:**
   - *"Check my Elip profile and default resume, then find backend engineering roles matching my experience."*
   - *"Pull the full details for that role and tailor a new version of my resume for it, then export a PDF."*
   - *"Show open candidates on my Senior Backend Engineer role, move the top match to saved, and add my interview notes."*
   - *"Check what's waiting on my Elip threads and ask Elip to follow up with Bob on his notice period."*
3. **Refresh after server updates:** If your client still shows older tools or schemas after an Elip deployment, reconnect or reload the `elip` MCP connector (for example `/mcp` reconnect in Claude Code, or reload MCP servers in Cursor/Antigravity).

---

## Commands

| Group | Command | Focus |
| :--- | :--- | :--- |
| **Core** | `/elip` | Auto-detect role and route status, inbox threads, or account actions. |
| | `/elip-status` | Live status split into `needs_you` vs waiting on others (`list_roles` -> `get_role_status` or `get_candidate_status`). |
| | `/elip-inbox` | Scoped waiting threads (`opening_id`, `thread_ref`, `limit`), held decisions, and thread replies. |
| **Job Seekers** | `/elip-jobs` | Search matched jobs & internships, inspect roles, and save or pass. |
| | `/elip-applications` | Track applications, log interviews, update stages, or withdraw. |
| | `/elip-resume` | Review, tailor, edit, upload, or export your Elip resumes as PDF. |
| | `/elip-profile` | View or update your Elip profile, search preferences, and account setup. |
| **Hirers & Recruiters** | `/elip-hiring` | Manage hiring roles, edit briefs, run searches, and configure digest delivery. |
| | `/elip-candidates` | Review candidates, move pipeline stages, save notes, schedule rounds, and send intros. |

---

## How It Works

This plugin ships two minimal pieces:

1. **`.mcp.json`** — connects directly to Elip's remote HTTP + OAuth MCP server at `https://mcp.tryelip.ai/mcp`.
2. **`skills/`** — lean, role-aware slash commands built for full agent agency and low token overhead: OAuth scopes `tools/list` and tool calls to recruiter vs. candidate access, high-frequency reads use typed tools (`list_roles`, `get_role_status`, `get_role_pipeline`, `get_person`, `get_candidate_status`) with compact non-null projections, and complex mutations load topic-scoped docs (`get_skill(topic=...)`) on demand.

---

## Permissions & Safety

- **Acts strictly as you:** OAuth grants only what your signed-in Elip account can already access on the web and email surfaces. Candidate tools and hiring dashboard tools are role-gated, and off-role candidate reads are rejected.
- **Confirmation on irreversible actions:** Destructive or external actions (deleting roles or applications, sharing links, sending intros, withdrawing, posting role chats) live on dedicated destructive tools with required idempotency keys so Claude asks before running them.
- **Private media stays private:** Raw call recordings, transcripts, playback links, and personal contact fields outside authorized views are never exposed.

---

## Links & License

- Website: https://tryelip.ai
- Privacy Policy: https://tryelip.ai/privacy
- Repository: https://github.com/tryTejasAI/elip-plugin
- License: [MIT](./LICENSE)
