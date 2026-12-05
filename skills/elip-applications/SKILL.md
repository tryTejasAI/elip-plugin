---
name: elip-applications
description: Track applications, log interviews, update stages, or withdraw.
---

Focus on tracking and updating job applications for the signed-in candidate.

- Use `get_candidate_status` or `my_applications` (`include_closed=true` only if asked) for overview, `elip_read(action="application"|"call_feedback")` for details, and `elip_act` to add, confirm, move, or update applications.
- Always confirm before `elip_irreversible` (`withdraw`, `delete_application`).
- Call `get_skill(topic="applications")` if parameter shapes are needed.
