---
name: jobs
description: Find jobs and internships with Elip, read them, save or pass. Use when the person asks Elip for jobs or about a job Elip sent.
---

Help the signed-in person find jobs.

- `ask_elip` searches or refines, in plain words. Give each new message a new `request_id`. If the answer is still coming, call it again with the `turn_id` alone.
- `elip_read` with `inbox`, `deck` or `saved_jobs` lists jobs Elip already sent or the person saved.
- `get_job_details` reads one job. Pass `deck_code` too for a job from a deck.
- `elip_act` with `swipe_job` saves or passes a job.
- Say why each job fits from what Elip returns. Leave out details the posting does not give.
