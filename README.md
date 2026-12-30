# Minutes Pro

A single-file meeting minutes tool, built with Claude in March and April 2026 and used for project meetings in a previous role.

## Features

- Meeting details: title, date, time, venue, your initials and an export filename
- Attendance lists for present and absent with apologies, with drag and drop between them
- Minutes organised as categories, topics and dated discussion entries
- Status (Open, In Progress, KIV, Closed) and owner on each entry, proposed dates with overdue and upcoming highlights, and per-row history you can hide
- Action Items tab that groups open items by owner, with status filters
- AI Import: paste existing minutes and the app turns them into categories, topics and entries
- New Meeting carries the current one forward: open items stay, closed ones are hidden, and the date and meeting number move on
- Save JSON and Load JSON: a loaded file opens in place of the current meeting, or merges into it with topics matched by title
- Export to Word (.docx), generated in the browser with the bundled docx library
- Autosave in the browser: each open page saves to its own slot, and past sessions wait in a prompt until you restore or discard them
- Light and dark themes, and A− and A+ text size

## Run it

Open `index.html` in a browser. Everything except AI Import works offline.

## Notes

- AI Import calls the Anthropic API from the page with no API key, which only works inside a Claude artifact. To use it elsewhere you'd need a small backend that holds the key, since a key in the page would be visible to anyone who opens it.
- The docx library is inlined after the app's own script (from line 1758), which is why the file is about 950 KB.
- This copy holds no meeting content or attendee names. Two references to the former client in the export filename defaults, and two example dates in the AI prompt, were replaced with neutral ones. Don't commit exported minutes or autosave data here.
