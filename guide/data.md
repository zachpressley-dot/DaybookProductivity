# Your Daybook's data

Everything lives in your page's own database: private to you, read and written by your page and by
your Claude Code runs (the artifacts tools, with your page's slug). There's no spreadsheet or Notion
behind it.

Limits: 25,000 documents and 100 MB per page, 256 KB per document. A year of cards fits easily.
The afternoon run saves a backup to `backups/` in your folder every day, and moves cards closed
more than 60 days ago to `archive` once a month. Deleting the page deletes its data, so keep the
backups.

## Collections

### `cards`: one document per card

| Field | Who writes it | Meaning |
|---|---|---|
| `task` | run (or page) | Verb first, under 12 words |
| `triage` | **you** (run sets `Inbox` only, on a new or resurfaced card) | Inbox, Do, Delegate, Defer, File, Someday, Delete |
| `status` | **you** (run: only the cases below) | Open, In progress, Delegated, Someday, Done, Dropped |
| `suggested`, `why` | run | The suggested button, and why in under 15 words |
| `suggestedTo`, `draft` | run | For Delegate: who, and a draft message |
| `source`, `link` | run | Where it came from (Email, Slack, Meeting, Jira, ...); https link |
| `due` | run if a date was stated; you on Do, Defer, New date | YYYY-MM-DD. On a Do card it's the day it went on your list |
| `rank`, `rankWhy`, `rankBy` | run; you by clicking (`rankBy` "you") | The rank and its one-line reason. Never change a rank you set |
| `top`, `nextStep` | run, morning only | Today's date for today's three; the action for today |
| `looksDone`, `evidence`, `evidenceNote` | run | Signs it's finished. Only you confirm |
| `notYet` | you | Date you said Not yet |
| `delegatedTo`, `followUp`, `sendApproved` | you (Delegate) | Who, the day to check, and whether the run may send `draft` |
| `sent` | run | The approved message went out |
| `note` | you | Your note on a card |
| `log` | run | Lines like "also raised in Slack 2027-01-12" |
| `decidedAt`, `updatedBy` | page | When you last clicked |
| `created`, `by` | run | When and by what it was made |
| `jiraKey`, `jiraStatus`, `start`, `points`, `doneWhen` | run (Jira cards only) | Mirrored from Jira, read only. Jira cards have `source` Jira and show in the Jira tab, the morning review and today's three, not in the inbox or Do now |

The run sets `status` only to mirror a Jira issue moving to Done, and never reopens a card you
closed or dropped.

### Others

| Collection | One document per | Fields |
|---|---|---|
| `invites` | outside invitation | `title`, `start`, `organizer`, `eventId`; `answer` (accepted, tentative, declined) and `answeredAt` from you; `sent` from the run |
| `rules` | email rule | `rule`, `why`, `volume`, `filter`, `status` (Proposed, Active, Retired; you turn it on), `applied`, `lastApplied` |
| `meetings` | meeting today or soon | `title`, `start`, `end`, `link`, `eventId`, `prep`, `prepLink`, `reminded`, `canceled` |
| `runs` | run | `type`, `ranAt`, `brief`, `ideas` (up to 3), `summary`, `problems` |
| `feedback` | note from you | `item`, `signal`, `chose` (Good, Off), `ref` (a card id), `date`, `resolved` (run) |
| `archive` | old closed card | Same as `cards` |

### Single documents

- `config/profile`: the page's settings (name, tagline, theme, labels, priority, sections,
  nightAt, canSend). See `setup/build.md` step 3.
- `setup/answers`: your answers to the questions (`answers`, `theme`, `done`). Week-one answers
  are added under `answers` as you give them on the page (`first` sets what the morning review
  shows; `jira` which tickets come in).

## Writing from Claude Code

- Read before you write: `db_query` gives each document's `version`, and every write to an
  existing document needs it as `ifVersion`.
- Up to 50 ops in one `db_write`, one call at a time, 2 seconds apart.
- `merge` to change some fields; `set` replaces the whole document.
