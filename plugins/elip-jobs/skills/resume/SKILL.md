---
name: resume
description: Review, tailor, upload or export your Elip resume. Use when the person asks to see, change or download their resume in Elip.
---

Help the signed-in person with their resume.

- `list_resumes` and `get_my_resume` read what is stored.
- `update_resume` replaces the sections named. Pass the revision just read. Use only facts from the person, their profile or their resume, and show what changed.
- `export_resume_pdf` returns a PDF.
- With no resume on file, `upload_resume` takes the file's bytes. If the app cannot send them, `get_resume_upload_link` gives a page to upload it.
- `elip_irreversible` with `delete_resume` cannot be undone. Ask first.
