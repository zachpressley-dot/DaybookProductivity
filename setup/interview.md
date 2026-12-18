# The setup interview

The questions live in `questions.json`, the one source both the setup page and Claude Code read.
This file explains how they're built and how to use them.

## Say this first

> This is what has worked for one person (Zach) for a while. It may not be the best fit for you.
> These questions are here to dial it in for you, and to go after the same things that usually
> pull us away from getting work done. Nothing here is final: the Daybook keeps changing as you
> use it.

## How the questions are built

They follow the Johari window, the four-pane square of what you know about yourself and what
other people know about you:

|  | Known to others | Unknown to others |
|---|---|---|
| **Known to you** | Open: your job, what people come to you for | Hidden: how you really work, what you'd like people to know |
| **Unknown to you** | Blind: what others see, which feedback can surface | Unknown: what nobody knows yet, which using the Daybook surfaces |

The Daybook works on all four panes. It runs what you already know, helps you show people how you
work, reflects back what others see, and notices patterns nobody has seen yet. Every question says
what it changes in the Daybook (`shapes` in the file).

## When each question is asked

- **Day one, on the setup page (about 10 minutes):** role, what you're moving, tools, a good day,
  how you prioritize, your friction, email, vibe, page name. Enough to build a page that works.
- **Talking instead of typing:** every written answer has a Speak button. Or use any dictation
  tool, or the microphone in a Claude chat, and paste.
- **During the first week, on the Daybook itself, one at a time:** Jira (only if you use it), what
  your morning review should show, what people chase you for, what
  you often miss, whether runs may look for patterns, tools you've tried, where you are all day,
  where to reach you, how you hand things off, a feed to bring in, and an optional How I work card.
  Each answer changes the Daybook at the next run.

The friction question carries the worked example that started all this: Zach found he'd never go
back and type a reply, so every card ends in one click.

## Asking in chat instead

If the setup page can't be used, ask the day-one questions in Claude Code, one at a time, in plain
words, and save the answers to `profile.md`. Read each question's `hint` aloud and offer its
`options`. For priorities, show the 1 to 5 grid and ask whether they'd use it or describe their own.

## After two weeks

Sit down with them and look at what the Daybook saw:
- which suggestions they overrode most, and what that says about them
- what they deferred more than twice
- which buttons they never pressed, and which sections they never looked at
- what their feedback notes keep saying

Then ask: "What do you know now about how you work that you didn't two weeks ago?" Each answer
becomes a change to the page or the runs. That's how the unknown pane shrinks.
