# Meetings: prep, reminders and invitations

The morning run follows steps 1 to 3 and 5 for today's meetings. The afternoon run follows steps
4 and 5. Only with a calendar connector.

## 1. Today's meetings

List today's events. Skip: ones they declined, all-day events, out of office, focus or personal
blocks, and events with no other attendees (unless the title says practice or rehearsal). Skip
candidate interviews entirely: they never go on the page.

For each, find or create a `meetings` document by the event ID (use the instance ID for a
repeating event): `title`, `start`, `end`, `link` (the video link, https only), `eventId`.

## 2. Prep

Depth follows their part in it:
- **Leading, presenting or deciding:** everything below.
- **Taking part:** past meetings, open cards and docs.
- **Listening only** (big all-hands, webinars): one line on why it matters to them.

Look at: the last 2 or 3 meetings with the same people or series (from Zoom or Granola notes),
open cards tied to these people or this topic, recent mail and chat with the attendees (sender,
subject, first lines only), and docs linked in the invite.

Write `prep`: one or two lines, what they need to walk in knowing or asking. If it's longer, put
the full prep in `context/prep/{date}-{title}.md` and say so in the line. Never copy contact
details, pay, health, HR or performance details: link to the source instead.

## 3. Reminders

If they chose reminders before meetings (`profile.md`, Follow-ups): schedule one message to
themselves 15 minutes before each prepped meeting, `Up next: {title} · {prep line}`, with the page
link. Set `reminded` true on the meeting so later runs don't schedule it twice.

## 4. Afternoon: what changed

- A meeting added since the morning: prep it.
- A meeting that moved: update `start` and `end`, and schedule a new reminder (say an old one may
  still fire).
- A meeting canceled or declined: delete nothing; set `canceled` true and `prep` "Canceled".
- Something decided in an ended meeting that affects a later one today: add it to that meeting's
  `prep`.

## 5. Invitations they answered

For each `invites` document with `answer` set and `sent` not true: send that answer with the
calendar's respond tool, then set `sent` true. If it fails, leave `sent` false and quote the error
in problems.
