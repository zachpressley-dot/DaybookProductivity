# Daybook starter kit

A Daybook is a personal page that runs your day with you. Twice a day Claude reads your email,
calendar, chat and meeting notes, and puts what needs you on the page as cards. You answer each card
with one click:

- **Yes, it's mine:** Do (today), Delegate (someone else does it, you keep an eye on it), Defer (later, on a date)
- **No:** File (reference only), Someday (an idea worth keeping), Delete (not worth your time)
- **Done:** already handled

Claude suggests a button for each card, and you make the call. Each morning it opens on a short
review of what needs you, then you press Start my day. Your clicks save at once and teach
the next run. There's a short brief, today's top three, prep for your meetings, suggestions for cleaning up
your inbox, things you handed off with a date to check, a calendar of deferred work you can drag
around, and (if you use Jira) your tickets with a next step for each.

It started as one person's system (Zach's). This kit is how to build your own, fitted to how you
work, with what he learned along the way.

## What you need

- Claude Code in the Claude desktop app. Your runs are scheduled tasks there, so they run while
  your computer is on and the app is open.
- The tools you want it to read, connected to Claude: any of Gmail, Google Calendar, Slack, Zoom,
  Granola, Jira, Google Drive. You don't need them all.
- About 15 minutes to start, and a few days of light tuning.

You don't need a GitHub account, Notion, or a spreadsheet. Your Daybook keeps its own data, private
to you.

## Start

1. Download this kit: on its GitHub page, **Code**, then **Download ZIP**, and unzip it somewhere
   you'll keep it (for example `Documents/daybook`). Or, if you use git: `git clone` it.
2. Open that folder in Claude Code.
3. Say: **Set up my Daybook.**

Claude walks you through the rest: a short page of questions, a preview in the look you describe,
then your Daybook and its two daily runs.

## What's in here

| Path | What it is |
|---|---|
| `CLAUDE.md` | Standing instructions Claude Code reads in this folder |
| `setup/` | The questions (`questions.json`, `interview.md`) and the build steps (`build.md`) |
| `page/` | The two page templates: the questions page and the Daybook |
| `routines/` | What the morning and afternoon runs do |
| `guide/` | What the buttons mean, priorities, email, follow-ups, your data, a browser home, and lessons learned |
| `profile.example.md` | The shape of your settings. Your real `profile.md` stays on your computer |

Your answers, settings and backups stay in this folder on your computer and are never part of the
kit (see `.gitignore`).
