Calls

A minimal static page for Michael Han's recruiting calls, founder intros, coffee chats, interviews, recruiter screens, and club promotion interviews. Live at https://michael-han.com/calls/.

index.html contains the page, styling, and renderer. calls.json contains the entire editable call list. CLAUDE.md explains the editing conventions. There is no framework, build step, or dependency installation.

Edit calls.json to add or change a call, then update updatedAt. Each entry has a unique stable id, organization, person, title, category, start, end, status, format, and prep array. Use jobs, campus, clubs, or networking for category. Use scheduled, completed, or pending for status. The done status is accepted as an alias for completed. Date strings must include an explicit Eastern offset, such as 2026-12-03T16:30:00-05:00. End may be null. An unscheduled invitation must have pending status with both dates null. Never invent a slot.

Upcoming sorts by start time. A start time before now, or an explicit completed or done status, moves an entry to the muted, collapsed Completed section, newest first. At the exact start instant it remains upcoming until the next update after that instant. This is a chronological archive, not proof of attendance. Elapsed scheduled entries say scheduled (date passed) in their details. Unscheduled invitations appear under To schedule. Sorting refreshes every minute, but calendar and email data do not sync automatically. The current list was checked against all calendars on both accounts, excluding Work blocks, and both inboxes for October 3, 2026 through January 31, 2027. Superseded slots are not separate calls.

This repository is public. Do not add meeting URLs, access codes, email addresses, phone numbers, raw calendar or email exports, or private message bodies. Keep preparation notes generic. Competitions, assessments, solo exercises, deadlines, and group talks are not calls. Personal and medical calls are outside this professional page's scope.

To run locally, use python3 -m http.server 8734 from this directory, replacing 8734 with another free port if needed, and open http://localhost:8734/. Opening index.html directly from disk will not allow the JSON fetch. Validate the data with python3 -m json.tool calls.json and check the inline JavaScript with node --check after extracting it to a temporary JavaScript file.

Deploy with GitHub Pages from main and the repository root. The user site's custom domain supplies the project address, so do not add a CNAME file. The relative calls.json fetch supports the /calls/ project path. A visible error appears if data cannot load. Without JavaScript, the page links to the raw JSON.
