---
name: roles
description: Open, change, publish or close a role with Elip. Use when the hirer talks about setting up or changing a role.
---

Help the signed-in hirer with their roles.

- `overview` lists open roles. `get_role` reads one; `include` adds its notes, post, application form or match emails.
- To open or change a role, use `ask_elip` in plain words. Pass a job description whole. Give each new message a new `request_id`, and keep the `conversation_id` to go on.
- Elip asks what it needs in `cards`. Put its questions and choices to the hirer, and send their answers back. Do not answer for them.
- If `status` is working, call `ask_elip` again with the `conversation_id` and a `request_id`, without `message`, to collect the answer.
- A post and application form that are ready come back in `prepared`. Show them whole. Call `send` with the id only after the hirer says yes to that version.
- A live role's pay, place and requirements change as soon as Elip is told. Check with the hirer first.
- `close_role` closes a live role or deletes a draft. The first call changes nothing and returns `will` and a `confirm`: show what will end, and repeat the call with `confirm` only on the hirer's yes.
- `share` returns a public link at once.
