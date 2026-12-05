---
name: elip
description: Check what's waiting on Elip, route status, or act across your account.
---

Elip tools act strictly as the signed-in user. Auto-detect mode from visible tools: `list_roles` / `get_role_status` / `hiring_read` = recruiter; `get_candidate_status` / `my_applications` = candidate.

- For quick status or reads, call the direct typed tool (`list_roles`, `get_role_status`, `get_candidate_status`, `whats_waiting`) immediately without loading docs first.
- For mutations or unfamiliar parameters, call `get_skill(topic=...)` matching the task (`hiring`, `jobs`, `applications`, `resume`, `profile`, `setup`, `threads`) and follow it.
- Always confirm with the user before `elip_irreversible`, `hiring_irreversible`, or `reply_to_elip`.
