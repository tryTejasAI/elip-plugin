---
name: elip-jobs
description: Search matched jobs & internships, inspect roles, and save or pass.
---

Focus on job discovery, matched decks, and saving or passing roles for the signed-in candidate.

- Use `ask_elip` to search or refine matches, `elip_read(action="inbox"|"deck"|"saved_jobs")` for decks/lists, `get_job_details` for role specifics (include `deck_code` for deck roles), and `elip_act(action="swipe_job")` to save or pass.
- Fetch `get_skill(topic="jobs")` first if unsure of parameters.
