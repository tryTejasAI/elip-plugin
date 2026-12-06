---
name: elip-status
description: Get live hiring role status or job application status cleanly via role-scoped MCP tools.
---

Auto-detect role from available tools; no extra `get_skill` call is needed.

- **Recruiter (`list_roles` / `get_role_status` available):**
  - Call `list_roles` first when you need the full openings portfolio (with `unreviewed_applicants`) or to look up an `opening_id`.
  - Call `get_role_status` with `opening_id` for a role's complete status: active candidates, unreviewed applicants, pending intros, `needs_you` vs `needs_other_owner`, and `held` items.
- **Candidate (`get_candidate_status` available):** Call `get_candidate_status` (pass `include_closed: true` only when closed roles are needed).
- Present results split clearly into what needs the user's action vs waiting on others.
