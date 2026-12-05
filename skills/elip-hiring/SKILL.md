---
name: elip-hiring
description: Manage hiring roles, edit briefs, run searches, and configure digest delivery.
---

Focus on managing hiring roles, briefs, searches, and scheduling for the signed-in recruiter.

- Use `list_roles` and `get_role_status` for overview, `hiring_read(action="role"|"inbox_tasks"|"calendar"|"bookings")` for specifics, and `hiring_act` (`create_role`, `edit_brief`, `set_people_filter`, `run_search`, `post`, `accepting`, `set_calendar`, `set_delivery`) with canonical `opening_id`.
- Always confirm before `hiring_irreversible` (`delete_role`, `share_role`, `chat_send`).
- Call `get_skill(topic="hiring")` first for complex mutations.
