---
name: elip-applications
description: Track applications, log interviews, update stages, or withdraw.
---

Focus on tracking and updating job applications for the signed-in candidate.

- Use `get_candidate_status` or `my_applications` (`include_closed=true` only if asked) for overview, `elip_read(action="application"|"call_feedback")` for details, and `elip_act` to add, confirm, move, or update applications.
- A role's own apply form: `elip_read(action="job_application")` reads it; `elip_act` `save_application_draft` and `upload_application_file` save answers and files; `submit_application` (`elip_irreversible`) sends it once and is the candidate's consent. A client that cannot send a file's bytes gives the person the form's `app_url`. Once sent, an application whose role allows edits is changed with the same `save_application_draft`, and `job_application` says whether it can still change. Each sent application has an application id.
- Always confirm before `elip_irreversible` (`withdraw`, `delete_application`, `submit_application`).
- Call `get_skill(topic="applications")` if parameter shapes are needed.
