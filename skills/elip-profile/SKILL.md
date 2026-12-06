---
name: elip-profile
description: View or update your Elip profile, search preferences, and account setup.
---

Focus on profile details, search preferences, and onboarding setup for the signed-in user.

- Use `get_my_profile`, `elip_read(action="search_preferences")`, and `update_my_profile` / `elip_act` (`profile_fields`, `add_profile_entry`, `edit_profile_entry`) for confirmed profile and preference updates, or `get_setup_status` / `set_setup_answers` / `finish_setup` to complete onboarding.
- Call `get_skill(topic="profile")` or `get_skill(topic="setup")` if needed.
