# Elip for Hiring

For hiring teams. Talk to [Elip](https://tryelip.ai), your AI recruiter, in plain words: open a role, review candidates, ask for intros and manage your calls.

Connector address: `https://hiring.mcp.tryelip.ai/mcp`

In Claude Code:

```text
/plugin marketplace add tryTejasAI/elip-plugin
/plugin install elip-hiring@elip
```

For other apps and sign-in, see the [main README](../../README.md#add-it). For how Elip works with an assistant, read the [guide](https://hiring.mcp.tryelip.ai/mcp/guide).

## Commands in Claude Code

| Command | What it does |
| :--- | :--- |
| `/elip-hiring:roles` | Open, change, publish or close a role. |
| `/elip-hiring:candidates` | Review candidates, move them, add notes and ask for intros. |
| `/elip-hiring:status` | See where your roles stand. |
| `/elip-hiring:inbox` | See what needs you and answer it. |

Looking for a job? See [Elip for Jobs](../elip-jobs/README.md). [MIT license](./LICENSE).
