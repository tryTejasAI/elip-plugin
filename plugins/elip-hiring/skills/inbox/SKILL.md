---
name: inbox
description: See what needs you in Elip for Hiring and answer it. Use when the hirer wants to answer what is waiting.
---

Call `overview` to see what is waiting on the hirer.

- Each item has an id for `send`, the tool that answers it, or a link to the app page where the hirer does it.
- Show the hirer exactly what would be sent, and call `send` only on their yes. To answer a candidate's question, pass the hirer's answer as `text`; it is mailed as written.
- For anything else, use `ask_elip` in plain words.
