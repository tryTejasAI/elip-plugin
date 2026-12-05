---
name: elip-status
description: Get live hiring role status or job application status in one call.
---

Auto-detect role from available tools; no extra `get_skill` call is needed.

- **Recruiter (`get_role_status` available):** Call `get_role_status` (pass `role_query` or `opening_id` if named; omit for portfolio overview) for active candidates, unreviewed applicants, pending intros, `needs_you` vs `needs_other_owner`, and `held` items.
- **Candidate (`get_candidate_status` available):** Call `get_candidate_status` (pass `role_query` if named).
- Present results split clearly into what needs the user's action vs waiting on others.
