---
name: elip-hiring
description: Manage hiring roles, edit briefs, run searches, and configure digest delivery.
---

Focus on managing hiring roles, briefs, searches, and scheduling for the signed-in recruiter.

- `set_apply_form` sets what applicants send for a role; the items are of eight kinds: resume, written, link, links (up to five links), video, pick_one, pick_many, file (picks carry options), and at least one is kept. The form's `editable` setting, on by default, lets applicants change what they sent until the role closes. Every form also ends with an optional question only Elip reads, which the role cannot remove.
- `suggest_apply_form` returns suggested items for a role; `application_file` (`hiring_read`) opens a submitted applicant's file for one item: a small PDF inline, anything else as its type.
- Use `list_roles` and `get_role_status` for overview, `hiring_read(action="role"|"inbox_tasks"|"calendar"|"bookings")` for specifics, and `hiring_act` (`create_role`, `edit_brief`, `set_people_filter`, `run_search`, `post`, `accepting`, `set_calendar`, `set_delivery`) with canonical `opening_id`.
- Always confirm before `hiring_irreversible` (`delete_role`, `share_role`, `chat_send`).
- Call `get_skill(topic="hiring")` first for complex mutations.
