Calls editing guide

This is a static professional calls tracker. index.html owns the layout, styles, data loading, and sorting. calls.json owns all content. README.md explains operation. There is no build step or third party dependency.

For ordinary updates, edit calls.json only and bump updatedAt. Change index.html only when the requested behavior or design requires it. Preserve the cream, monospace, Georgia, and orange design. Keep scope narrow and do not add a framework, CNAME, credentials, or unrelated files.

The top level JSON object has updatedAt, timeZone, and calls. timeZone must be America/New_York. Each call requires id, organization, person, title, category, start, end, status, format, and prep. Use a stable unique string ID. organization, person, title, category, status, and format are strings. prep is an array of strings. category accepts jobs, campus, clubs, or networking. status accepts scheduled, completed, pending, or the completed alias done.

Use ISO 8601 date strings with explicit Eastern offsets, -05:00 in standard time and -04:00 in daylight time. An end must not precede its start and may be null. Pending invitations must have start and end null. Never fabricate a time or turn a superseded invitation into another call. Deduplicate mirrored calendar entries and keep only the latest agreed slot. Do not claim a passed date proves attendance. Set completed only when attendance is established; otherwise leave scheduled so the archive says date passed.

The renderer sorts upcoming calls by start. A start before now or completed status puts a call in the collapsed Completed section, newest first. Pending invitations appear under To schedule. Sorting updates every minute; data is manually maintained, not automatically synced with calendars or mail. Preserve expanded cards and the Completed section during refresh. Render data with textContent, never innerHTML.

Include recruiting, founder intros, coffee chats, interviews, recruiter screens, and promotion interviews. Exclude competitions, assessments, solo exercises, deadlines, group events, and personal or medical calls. This repository is public. Never commit email addresses, phone numbers, meeting links or codes, private message bodies, or raw account exports. Keep prep notes generic.

Before committing, parse calls.json with python3 -m json.tool, check unique IDs and dates, extract the inline script and run node --check, then test through a local HTTP server on a free port. Verify ascending upcoming dates, pending null dates, descending completed dates, category filters, mobile rendering, error handling, and minute rollover with explicit completed overrides. Confirm there are no private credentials or meeting URLs. GitHub Pages uses main and the repository root, inheriting the account custom domain. Do not add CNAME.
