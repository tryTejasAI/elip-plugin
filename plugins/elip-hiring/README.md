# Elip for hiring teams

Claude Code plugin for the Elip **hiring** connector (`https://hiring.mcp.tryelip.ai/mcp`, server name `elip-hiring`). Sign in with a recruiter Elip account.

```text
/plugin marketplace add tryTejasAI/elip-plugin
/plugin install elip-hiring@elip
```

Skills (invoked as `/elip-hiring:<skill>`):

| Skill | Focus |
| :--- | :--- |
| `roles` | Manage roles, briefs, searches, apply forms, calendar, and digest delivery. |
| `candidates` | Review candidates, move stages, notes, intros. |
| `status` | Live role status (`list_roles`, `get_role_status`). |
| `inbox` | Waiting Elip threads (`whats_waiting`) and replies (`reply_to_elip`). |

Irreversible actions (`hiring_irreversible`, `reply_to_elip`) are always confirmed with you first. A job-seeker account is refused at sign-in with a pointer to the jobs plugin.
