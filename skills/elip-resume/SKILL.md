---
name: elip-resume
description: Review, tailor, edit, upload, or export your Elip resumes as PDF.
---

Focus on managing, tailoring, and exporting resumes on Elip for the signed-in candidate.

- Use `list_resumes` and `get_my_resume` to inspect stored resumes and revisions, `update_resume` to tailor named sections without fabricating facts, `export_resume_pdf` to compile a PDF, and, when no resume is on file, `upload_resume` with the file's bytes, or `get_resume_upload_link` for a client that cannot send them.
- Always confirm before `elip_irreversible(action="delete_resume")`.
- Call `get_skill(topic="resume")` if needed.
