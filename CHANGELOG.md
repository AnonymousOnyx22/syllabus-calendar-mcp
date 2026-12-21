# Changelog

## 0.1.4

- Expand npm search keywords for Claude, ChatGPT, Cursor, and Windsurf.
- Link canonical homepage and Free Student MCP Suite docs at brightspacemcp.com.

## 0.1.3

- Update dependencies, including the MCP SDK (1.32.3), TypeScript 7.1 and Vitest 5.1.

- build_ics has a new optional timezone input, an IANA name such as America/Toronto. With it, timed events and weekly classes carry a TZID, so they do not shift in Google Calendar, Apple Calendar or Outlook for students in another zone. The file does not include a VTIMEZONE block, and all day events are not affected. Without timezone, the file is the same as before.

- extract_schedule_events has a new optional term_start input. With it, a line such as Week 5: Midterm that names no date becomes an event on the first day of that week, where week 1 starts on term_start. Without it, those lines stay in undated_lines as before.

- extract_schedule_events now reads more date styles: 2026/09/15, 15-Sep-2026, and a day first slash date such as 15/9 when the first number is above 12. Dates like 9/15, 15 Sep and 2026-09-15 keep working.

- extract_schedule_events now drops a weekday name next to a date from the title, so Mon Sep 14: Quiz 1 gives the title Quiz 1. A date range such as Sep 14-18 or Oct 5 to Oct 9 becomes one event on the first day, with the last day in notes.

- build_ics and merge_calendars now name the folder that is missing when output_path points into a folder that does not exist, and remind you that folders are not created and that leaving output_path out returns the calendar text.

- extract_schedule_events now answers with a count of 0, the lines that had no date, and a next_step that says how to fix the pasted text, instead of returning an error when no dated events are found.

## 0.1.2

- extract_schedule_events now lists the lines that had no date and suggests adding a date when no events are found, instead of only saying no dated events were found.

## 0.1.1

- extract_schedule_events now returns lines that have no date in undated_lines and lists them in the text answer, instead of dropping them silently.

## 0.1.0

- First release. Added extract_schedule_events, expand_recurring_classes, build_ics and merge_calendars.
- Build valid .ics calendars with reminders, weekly recurring events, holidays and reading weeks skipped.
- Merge calendars, dedupe by UID and list timed conflicts.
- Works offline, no account.
