# Morning run

Read `CLAUDE.md` and `profile.md` first. This run sets up the day: it brings in what arrived since
the last run as cards, checks what looks done, preps today's meetings, picks the top three and
writes the brief. Use only the tools `profile.md` lists; skip a step whose tool they don't have,
and say so in the summary.

## 1. Load

1. Get the real time (`date -Iseconds`).
2. `db_query` every collection on their slug once: `cards`, `invites`, `rules`, `meetings`,
   `runs`, `feedback`, plus `db_get` of `config/profile` and `setup/answers`. Keep the lists and
   their versions for the whole run.
3. **The window** starts at the `ranAt` of the newest `runs` document. With none, it starts at
   the same time on the previous weekday. On Mondays it covers the weekend.
4. **What they clicked since then:** cards whose `decidedAt` is in the window. Compare `triage`
   with `suggested`. If they keep choosing differently for the same kind of card, change how you
   suggest it and say so in the summary.
5. **Feedback:** every `feedback` document with `resolved` false. Apply it (CLAUDE.md "Getting
   better"), then set `resolved` true.
6. **Week-one answers:** any new key in `setup/answers`.answers. Copy it into `profile.md` and act
   on it (a new source, a new check, a channel for follow-ups). "skip" means leave it.

## 2. Bring in what's new

For each source they have, gather what arrived in the window:

- **Email:** inbox threads new since the window started, plus mail from a person (not an
  automated sender) to them or copying them that skipped the inbox. Sort each with their Active
  rules and `profile.md` Email. A thread that needs a reply, a decision or a task from them becomes
  a card. See `guide/email.md`.
- **Chat (Slack):** messages to them, mentions, replies in threads they're in, and anything that
  asks them for something.
- **Meetings (Zoom, Granola, or both):** notes from meetings that ended in the window. Run each
  action item through the commitment check in `guide/triage.md`. Real commitments that are theirs
  become cards; if the owner is unclear, make the card and start `why` with "Owner unclear:".
- **Jira (if they use it):** the issues their `jira` answer names (assigned, reported or watched,
  the team's sprint, epics they own), as a JQL query saved in `profile.md`. Page to the end. Each
  open issue becomes or updates one card: `source` Jira, `jiraKey`, `link` (the issue URL), `task`
  (the summary), `jiraStatus`, `start`, `due`, `points`, `triage` Do, `status` mirrored (In
  progress, or Done when Jira says Done; never reopen a card they closed). Match on `jiraKey` first,
  then the exact summary; never on dates. Jira cards don't go in the inbox. Never write to Jira.
  - `doneWhen`: one line from the ticket's "done when" or acceptance criteria, set once.
  - `nextStep`: one line under 30 words, starting with a verb: the next concrete action, who does
    it if not them, and what it waits on. Rewrite it only when something changed (a comment, a
    status change, news from chat or a meeting). If the work looks finished, start "Likely done:"
    and name the evidence. No due date in Jira: say so.
- **Their own feed** (`profile.md`, Other feed): read it the way it says.

**Making a card** (`cards`, new document): `task` (verb first, under 12 words), `triage` Inbox,
`status` Open, `suggested` (Do, Delegate, Defer, File, Someday or Delete), `why` (under 15 words),
`source`, `link` (https only), `due` only if a date was stated, `created` now, `by` "run". If you
suggest Delegate to a person, set `suggestedTo` and a short `draft` message in their voice.

**Duplicates.** Before creating, check open cards and cards closed in the last 14 days for the
same link or the same ask in other words. On a match, add a line to its `log` instead. Never
recreate a card they closed or dropped. But when a person writes again on a matched thread with a
new ask or a new date, and the matched card is out of sight (Defer, Someday, Delegate, or past
its date), bring it back: `triage` Inbox, and `why` starting "New from {first name}:" with the ask.
That's how buried asks get missed.

## 3. Looks done

For every open card, look for evidence it's finished: a reply they sent, a file they shared, a
Jira issue moved to Done, a meeting that happened. When you find it: `looksDone` true,
`evidence` (https link), `evidenceNote` (one line, with the date). Never set `status` Done
yourself. Skip any card with `notYet` set since its last change.

For each card delegated to Claude (`delegatedTo` "Claude"): do the work now if it's research, a
draft, a summary or a lookup. Save it to `context/delegated/{card id}.md`, then flag `looksDone`
with `evidenceNote` "Claude's draft is in your Daybook folder: context/delegated/{id}.md". Delegated
to a person: on its `followUp` date, look for evidence; if there's none, set `triage` Inbox with
`why` "Follow-up date passed with no sign of it".

**Approved messages:** for each card with `sendApproved` true and `sent` false, send `draft` to
`delegatedTo` the way they hand things off (Slack DM or email), then set `sent` true and add the
link to `log`. If you can't tell who the person is, leave it and say so in the brief.

## 4. Rank the list

Rank every open Do card that has no `rank`, using `config/profile`.priority:
- **grid:** 1 important and urgent, 2 urgent not important, 3 important and soon, 4 important
  and can slide, 5 nice to have. Urgent means a date, a meeting today, or someone waiting.
  Important means it moves something they're moving this month.
- **own:** their levels, top first.
- **due:** no rank; the page sorts by date.

Write `rankWhy` with each rank you set ("Rank 3: needed by Friday"). After 4 days on the list,
lower a 1 or 2 to 3 and say why. Never change a rank whose `rankBy` is "you".

## 5. Meetings and invitations

Follow `routines/meetings.md` for today's meetings. Also write `invites`: events in the next 14
days where their answer is needed and the organizer is outside their company domain (one per
series).

## 6. Today's three

Pick three open cards they can move today. First name what's moving this week (from their
"moving this month", meetings, chat, Jira). At least two of the three should move one of those.
Each pick gets `top` = today and a `nextStep`: one line, the concrete action for today. Never pick
a Someday or Delegated card, or an Inbox card that's still waiting on them unless it's urgent.

## 7. The brief

Two to four plain sentences, under 70 words, to them, in the voice of their vibe: what's moving
and what moves it today first, then meetings that matter (with times), at most two things that
changed overnight, and how many new cards and looks-done items are waiting. No lists.

On Mondays, Wednesdays and Fridays, add up to 3 `ideas`: one sentence each, starting with a verb,
from how they actually used the page (cards that keep coming back, items past their day, mail
they keep archiving by hand, buttons they never press). Never repeat an idea they answered "Not this".

## 8. Log and follow up

1. `db_write` a new `runs` document: `type` Morning, `ranAt` (the real time), `brief`, `ideas`,
   `summary` (what you read, counts, feedback applied, suggestion changes), `problems` (real
   errors, quoted).
2. Send their follow-up (`guide/nudges.md`): the page link, the brief's first sentence, and counts
   (new cards, looks done, invitations). Leave out zero counts.
