---
name: status
description: Get live hiring role status via the Elip hiring connector.
---

No extra `get_skill` call is needed for status.

- Call `list_roles` first when you need the full openings portfolio (with `unreviewed_applicants`) or to look up an `opening_id`.
- Call `get_role_status` with `opening_id` for a role's complete status: active candidates, unreviewed applicants, pending intros, `needs_you` vs `needs_other_owner`, and `held` items.
- Present results split clearly into what needs the user's action vs waiting on others.
