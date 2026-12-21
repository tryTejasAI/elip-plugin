# Elip

Your AI career and hiring operating layer — across **Antigravity**, **Claude Code**, **Claude Desktop**, and **Cursor**.

[Elip](https://tryelip.ai) connects job seekers, hiring teams, and AI workspaces over two hosted MCP connectors, Elip for Jobs and Elip for Hiring, backed by shared memory and live email/web execution. Track applications, tailor resumes, manage hiring pipelines, and continue live Elip threads without leaving your editor.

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

## Two connectors: Elip for Jobs and Elip for Hiring

Install the one that matches your Elip account. An account of the other kind is refused at sign-in with a link to the right connector.

- **Job seekers — Elip for Jobs:** `/plugin install elip-jobs@elip`, or add the remote MCP connector `https://mcp.tryelip.ai/mcp`. Details: [`plugins/elip-jobs`](./plugins/elip-jobs/README.md).
- **Hiring teams — Elip for Hiring:** `/plugin install elip-hiring@elip`, or add the remote MCP connector `https://hiring.mcp.tryelip.ai/mcp`. Details: [`plugins/elip-hiring`](./plugins/elip-hiring/README.md).

In Claude Code, add the marketplace first: `/plugin marketplace add tryTejasAI/elip-plugin`. The first Elip tool call opens sign-in in your browser; if it does not, run `/mcp`, pick the connector and sign in.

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
