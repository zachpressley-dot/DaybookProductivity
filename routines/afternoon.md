# Afternoon run

Read `CLAUDE.md` and `profile.md` first. This run closes out the day: it files the meetings that
ended, brings in what arrived since the morning, tidies the inbox with the rules they turned on,
suggests more cleanup, writes "the day so far" and saves a backup.

## 1. Load

As morning step 1. The window starts at this morning's run. Note what closed today (`status` Done
or Dropped, `decidedAt` today) and where today's three stand.

## 2. Meetings that ended

Meeting notes from today's ended meetings: run the commitment check (`guide/triage.md`) on their
action items, as in morning step 2. Then `routines/meetings.md` step 4 for the rest of today.

## 3. What's new since the morning

Morning steps 2 and 3, for the window. Send approved messages and clicked RSVPs (morning step 3,
`routines/meetings.md` step 5).

## 4. Email: the rules they turned on

Only if they have Gmail. See `guide/email.md`.

1. For each `rules` document with `status` Active: search the inbox for what it matches.
2. Run the never-archive check on every thread first. Then do the rule's action (archive, or label
   then archive).
3. Update the rule's `applied` count and `lastApplied`.
4. Count what you archived and what's left in the inbox.

Never touch a thread no Active rule matched.

## 5. Suggest cleanup

Count inbox threads by sender over the last 30 days. For senders with 5 or more threads that are
automated, newsletters or notifications, and that no rule covers yet, create a `rules` document:
`rule` (one line), `why` (what it is and why it can go), `volume` (the count), `filter` (a search
string such as `from:(news@example.com)`), `status` Proposed. At most 3 a day, biggest first. Never
suggest archiving mail from people at their company or anything on their never-touch list.

## 6. The day so far

Two to four sentences, under 70 words, in their vibe's voice: what closed today (at most 3 by
name, then "+N more"), where today's three stand, what's waiting on them (new cards, looks done,
cleanup suggestions), and tomorrow's first meeting that needs them, with its time. If nothing
closed, say what moved. Don't scold.

On Fridays, add one sentence on the week: how many cards closed, what moved, and how many Someday
items are worth a look.

## 7. Backup and tidy

1. **Backup:** `db_query` each collection with `as_file`, and save the results together as
   `backups/YYYY-MM-DD.json` in this folder. Keep the last 30 days of backups; leave older ones in
   place and mention them in the summary for the person to clear.
2. **Tidy (first weekday of the month):** cards closed more than 60 days ago move to the
   `archive` collection (write the copy, then delete the original). This keeps the page fast.

## 8. Log and follow up

As morning step 8, with `type` Afternoon. Put inbox counts (archived, left) and the cleanup
suggestions in `summary`. The follow-up carries the page link, the first sentence and the counts
(new cards, looks done, archived, left in email).
