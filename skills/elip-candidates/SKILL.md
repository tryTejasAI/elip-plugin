---
name: elip-candidates
description: Review candidates, move pipeline stages, save notes, schedule rounds, and send intros.
---

Focus on reviewing candidates and advancing hiring pipelines for the signed-in recruiter.

- Use `get_role_pipeline` (active candidates by default; pass `include_notes=true` or `hiring_read(action="call_notes"|"timeline"|"resume")` on demand) and `get_person` to inspect candidates.
- Use `hiring_act` (`move_stage`, `move_role`, `save_notes`, `add_timeline_item`, `intro_decision`, `review`) with matching revision/epoch.
- Always confirm before `hiring_irreversible` (`intro_send`, `intro_reset`, `share_person`).
- Call `get_skill(topic="hiring")` if needed.
