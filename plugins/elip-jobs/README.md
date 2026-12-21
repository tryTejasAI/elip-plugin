# Elip for job seekers

Claude Code plugin for the Elip **jobs** connector (`https://jobs.mcp.tryelip.ai/mcp`, server name `elip-jobs`). Sign in with a job-seeker Elip account.

```text
/plugin marketplace add tryTejasAI/elip-plugin
/plugin install elip-jobs@elip
```

Skills (invoked as `/elip-jobs:<skill>`):

| Skill | Focus |
| :--- | :--- |
| `jobs` | Search matched jobs and internships, inspect roles, save or pass. |
| `applications` | Track applications, apply forms, stages, withdraw. |
| `resume` | Review, tailor, upload, and export resumes as PDF. |
| `profile` | Profile, search preferences, and account setup. |
| `status` | Live application status (`get_candidate_status`). |
| `inbox` | Waiting Elip threads (`whats_waiting`) and replies (`reply_to_elip`). |

Irreversible actions (`elip_irreversible`, `reply_to_elip`) are always confirmed with you first. A hiring account is refused at sign-in with a pointer to the hiring plugin.
