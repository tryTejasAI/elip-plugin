---
name: status
description: Get live job application status via the Elip jobs connector.
---

Call `get_candidate_status` directly (pass `include_closed: true` only when closed roles are needed); no `get_skill` call is needed first.

- Present results split clearly into what needs the user's action vs waiting on others.
