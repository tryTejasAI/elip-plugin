---
name: profile
description: Read or change your Elip profile and job preferences. Use when the person asks to see or update them, or is new and setting up Elip.
---

Help the signed-in person with their profile and preferences.

- `get_my_profile` reads the profile. `elip_read` with `search_preferences` reads what they are looking for.
- `update_my_profile` changes profile fields or preferences. Preferences are replaced as a whole, so start from the ones just read and pass their revision.
- `elip_act` with `add_profile_entry`, `edit_profile_entry` or `delete_profile_entry` changes one entry, such as a job or a degree.
- New to Elip: `get_setup_status` shows what is missing, `set_setup_answers` saves answers, and `finish_setup` confirms them. The answers are the person's to give, and a resume is needed to finish.
