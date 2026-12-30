# Minutes Pro

A single-file meeting minutes tool, built with Claude in March and April 2026 and used for project meetings in a previous role.

## Features

- Meeting details: title, date, time, venue, your initials and an export filename
- Attendance lists for present and absent with apologies, with drag and drop between them
- Minutes organised as categories, topics and dated discussion entries
- Status (Open, In Progress, KIV, Closed) and owner on each entry, proposed dates with overdue and upcoming highlights, and per-row history you can hide
- Action Items tab that groups open items by owner, with status filters
- AI Import: paste existing minutes and Claude sorts them into categories, topics and entries for you to check before anything is added. It needs your own Claude API key
- New Meeting carries the current one forward: open items stay, closed ones are hidden, and the date and meeting number move on
- Save JSON and Load JSON: a loaded file opens in place of the current meeting, or merges into it with topics matched by title
- Export to Word (.docx), generated in the browser with the bundled docx library
- Autosave in the browser: each open page saves to its own slot, and past sessions wait in a prompt until you restore or discard them
- Light and dark themes, and A− and A+ text size

## Run it

Open `index.html` in a browser. Everything except AI Import works offline.

## Notes

- AI Import sends the pasted minutes straight from your browser to the Claude API, using a key you type in. The key is never part of the page's code, Save JSON, autosave or exports. It is forgotten when the page closes, unless you tick "Remember the key in this browser", which keeps it unencrypted in that browser's storage. Don't tick it on a shared computer.
- Each import is charged to the key's own account. Some organisations' keys are blocked from browser use and won't work here. For a shared or public version where users don't bring a key, use a small backend that holds it.
- The model is set by `IMPORT_MODEL` in `index.html`. Change it there when that model is retired.
- The docx library is inlined after the app's own script, which is why the file is about 950 KB.
- This copy holds no meeting content or attendee names. Two references to the former client in the export filename defaults, and two example dates in the AI prompt, were replaced with neutral ones. Don't commit exported minutes or autosave data here.
