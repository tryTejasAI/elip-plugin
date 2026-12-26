---
name: applications
description: Track, update, send or withdraw job applications in Elip. Use when the person asks about their applications or a role's application form.
---

Help the signed-in person with their job applications.

- `get_candidate_status` or `my_applications` gives the overview; pass `include_closed` as true only when they ask about closed ones. `elip_read` with `application` or `call_feedback` gives the details.
- `elip_act` adds, confirms, moves or updates an application.
- A role's own application form: `elip_read` with `job_application` reads it. `elip_act` with `save_application_draft` and `upload_application_file` saves answers and files. If the app cannot send a file's bytes, give the person the form's `app_url`.
- `elip_irreversible` with `submit_application` sends the form once. Show the person the answers first, and send only on their yes.
- After sending, a role that allows edits takes changes through `save_application_draft`; `job_application` says whether it still can.
- `elip_irreversible` with `withdraw` or `delete_application` cannot be undone. Ask first.
