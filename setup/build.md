# Building someone's Daybook

Follow these steps in order. Talk plainly, one step at a time, and say what you're about to do
before you do it. Explain any technical step in one plain line.

## 0. Check the tools

You need the artifacts tools (`publish_files`, `declare_capabilities`, `read_declaration`,
`db_get`, `db_query`, `db_write`) and, for step 5, the desktop app's scheduled tasks. Search your
tools if you don't see them. If the artifacts tools are missing, stop and say so: the Daybook can't
work without them.

Then list which of their connectors you can see (Gmail, Google Calendar, Slack, Zoom, Granola,
Atlassian/Jira, Google Drive). You'll compare this with what they tell you.

## 1. The questions page

Say, in your own words, the intro in `setup/questions.json` (`intro`): this is what has worked for
Zach, it may not fit them, and the questions dial it in.

Create the questions page in their account:

1. `publish_files` with no slug, title `Set up your Daybook`, icon `list`, and two files:
   - `index.html` from `page/questions.html`
   - `questions.json` from `setup/questions.json`
2. `declare_capabilities` on the new slug, with the version the publish returned:
   ```json
   {"db": {"rules": [{"path": "", "read": "owner", "write": "owner"}]}, "sample": {}, "dictation": {}}
   ```
   The rule makes everything on the page readable and writable by its owner only. `sample` lets the
   page ask Claude to design the preview from their vibe. `dictation` puts a Speak button next to
   each answer, so they can talk instead of type (Chrome and the Claude desktop app).
3. Create `profile.md` from `profile.example.md` and fill in the page's slug and link.
4. Give them the link and say: answer the questions (about 10 minutes), press **Submit my
   answers**, then come back here and paste the prompt the page gives you.

The page is private to them. Tell them so: nobody else, including Zach, can see their answers.

## 2. Read the answers and offer v1

When they come back ("I'm done with my Daybook questions..."):

1. `db_get` the document `setup/answers` on their slug. If `done` isn't true, ask them to press
   Submit on the page.
2. Write what you learned into `profile.md` (role, moving, tools, day, priorities, friction, email,
   vibe, name). Fill gaps from what you can see: connectors you found in step 0, their time zone
   from `date`.
3. Tell them, in five or six short lines, what v1 will be:
   - the sections it will have, from their tools (no Calendar, no meetings or invitations; no
     Gmail, no email section; no Jira, no Jira cards)
   - how Do Now is ranked (the 1 to 5 grid, their own levels, or by due date)
   - the look and section names
   - when the two runs happen, from their workday
   - how email will be handled, and where follow-ups will reach them
   - how their friction answer changed the design
4. Ask: **"Would you like to run v1 of your Daybook?"**

## 3. Turn the page into their Daybook

On yes:

1. **The look.** Use `theme` from `setup/answers` if it's there. If not, design one from their
   vibe, with the same keys the questions page asks Claude for (`SPEC` in `page/questions.html`):
   - seven `#rrggbb` colors (`bg`, `ink`, `support`, `accent`, `rule`, `field`, `muted`; ink on bg
     at least 7:1 contrast, the others at least 4.5:1), an evening version under `night`, and an
     optional `groundTo` for a background that fades
   - two Google Fonts that carry the vibe (`fontHead`, a display or character face; `fontBody`, easy
     to read), plus `headWeight`, `headCase` (none, uppercase, small-caps) and `headTrack`
   - shapes: `radius` (0 to 24), `buttons` (outline, soft, pill), `density` (roomy, compact),
     `ruleStyle` (solid, double, dotted, dashed, none)
   - a `tagline` under 12 words, and `labels` for `brief`, `top`, `inbox`, `donow`, `watching`,
     `deferred`, `email`, `coming`, `better`, `review` (the morning screen), `start` (its button),
     `calendar`
2. **The settings document.** `db_write` a `set` of `config/profile`:
   ```json
   {
     "name": "their page name",
     "tagline": "from the theme",
     "theme": { "...": "as above" },
     "labels": {},
     "priority": {"method": "grid"},
     "sections": {"invites": true, "email": true, "meetings": true, "jira": false},
     "nightAt": "17:00",
     "canSend": true
   }
   ```
   - `priority.method`: `grid` for the 1 to 5 grid, `own` with `levels` such as
     `[["A","Must do"],["B","Should do"],["C","Could do"]]`, or `due`.
   - `sections`: false for any section their tools can't fill. `jira` true only if they have Jira
     (the week-one Jira question then asks which tickets to bring in).
   - `nightAt`: when their afternoon run happens or their evening starts, as `HH:MM`.
   - `canSend`: true only if they have Slack or Gmail and said how they hand things off.
3. **Republish the same page** with `publish_files`, slug and base version: `index.html` from
   `page/daybook.html`, plus `questions.json` again. Use the default patch mode. Title: their page
   name. The database and its documents stay, and so does the declaration (checked). Still run
   `read_declaration`, and if `db`, `sample` or `dictation` is missing, declare them as in step 1.
4. **First cards.** Run the morning run now, by hand, with them watching
   (`routines/morning.md`). If it's late in the day, run the afternoon one instead. Tell them to
   open the page and try the buttons.

## 4. Fill in the rest of profile.md

Everything the runs need: Slack user ID (`slack_search_users` on their name, or ask), the channel
for their notes, company email domain, never-archive list, Jira query if they use Jira, meeting
notes source.

## 5. Schedule the runs

Create two scheduled tasks in the Claude desktop app (weekdays), working in this folder:

| Task | When | Prompt |
|---|---|---|
| Daybook morning | their morning time | `Read CLAUDE.md and profile.md in this folder, then follow routines/morning.md. This is the morning run.` |
| Daybook afternoon | their afternoon time | `Read CLAUDE.md and profile.md in this folder, then follow routines/afternoon.md. This is the afternoon run.` |

Tell them plainly: these run only while the computer is awake and the Claude app is open. A run
that was missed catches up when the app next opens, if the app offers that; otherwise the next run
covers the gap.

Ask them to run each one by hand for two or three days and tell you what's off, before trusting the
schedule.

## 6. Follow-ups and home

- Set up their follow-ups as `guide/nudges.md` says, and send one test note now.
- If they live in the browser, offer the new-tab page in `guide/home.md`.

## 7. Wrap up

Tell them:
- Each morning the page opens on their morning review: the brief and what needs them first. They
  press Start my day (or their own button name) to go to the rest of the day.
- The Calendar tab shows deferred work by day. They can drag a card to a new day, or tap it and
  then tap the day.
- Their page link. Pin it, or bookmark it.
- The page asks one more question at a time over the first week, in its last section. Each answer
  changes how it works.
- "This one's off" on a card, and the note box at the bottom, are how they teach it.
- In two weeks, you'll look back with them (`setup/interview.md`, "After two weeks").

## Changing the page later

When they ask for a change to the page, copy `page/daybook.html` to `context/page.html` the first
time (the kit's template stays as it is), edit that copy, and publish it as `index.html` to the
same slug, keeping `questions.json`. Keep every field name
in `guide/data.md` as it is, so their saved cards still show.
