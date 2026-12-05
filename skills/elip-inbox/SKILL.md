---
name: elip-inbox
description: Check waiting Elip email threads, pending decisions, and reply to Elip.
---

Call `whats_waiting` directly (compact by default, optionally scoped by `opening_id` or `thread_ref`; pass `include_replies=true` only when full message bodies are needed).

- Surface `held` decisions (`decide` vs `wait`) and unread replies clearly.
- Always show the exact draft text and get explicit user confirmation before calling `reply_to_elip`.
- Fetch `get_skill(topic="threads")` if thread or reply parameters are unclear.
