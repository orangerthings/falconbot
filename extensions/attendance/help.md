**Attendance bot commands**
*Avaliable to all members*
- `/attendance get_attendance` — view attendance for a meeting.
- `/attendance link_discord_self` and `/attendance unlink_discord_self` — link attendee names to self.
*Avaliable to administrators*
- `/attendance setup` — choose the reminder channel, message template, timezone, and reminder times (default reminder: 3 hours before).
- `/attendance setup_sheets` — connect an attendance spreadsheet.
- `/attendance edit` — change one bot or spreadsheet setting.
- `/attendance link_discord` and `/attendance unlink_discord` — link attendee names to Discord members.

Message template fields: `{meeting}`, `{date}`, `{time}`, `{end_time}`, `{users}`, `{attendees}`, `{maybe}`, `{potential}`, `{not_attending}`, `{unknown}`, `{spreadsheet}`.