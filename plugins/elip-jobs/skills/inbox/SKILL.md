---
name: inbox
description: Read what Elip is waiting on and reply. Use when the person asks what needs them in Elip or wants to answer it.
---

Help the signed-in person answer Elip.

- `whats_waiting` lists what is open. `thread_ref` narrows it to one thread, and `include_replies` as true adds the full messages.
- Show what the person has to decide apart from what is waiting on someone else.
- Before `reply_to_elip`, show the exact text and send only on their yes. Give each reply a new `request_id`, and reuse it only to retry the same reply.
- When there is more than one thread, pass the `thread_ref` of the one being answered.
