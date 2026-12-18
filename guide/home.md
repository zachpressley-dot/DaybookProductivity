# A browser home (optional)

If you live in your browser, Claude can build you a new-tab page: a small Chrome extension that
opens every time you open a tab. It's modeled on Zach's Project Landing, and does three things:

1. **Your Daybook, one click away,** with the brief's first line and what's waiting.
2. **Top links for each project** you're moving: the docs, boards and tools you open every day.
3. **Tidy your tabs by project:** one click packs a project's tabs away, and one click brings
   them back when you return to it. You step off a project and pick it up where you left it.

## How Claude builds it

- A Manifest V3 extension in `context/home/` in this folder: a new-tab page, a popup, and a
  background script using the `tabs`, `tabGroups` and `storage` permissions only.
- Projects and links come from your "moving this month" answer, and you can edit them on the page.
- The morning and afternoon runs write a small `today.json` into that folder (the brief's first
  line, counts, the page link). The new tab reads it, so no server needs to run.
- Removing a project, renaming it and reordering links are all on the page.

## Installing it

1. In Chrome, open `chrome://extensions`.
2. Turn on **Developer mode** (top right).
3. Click **Load unpacked** and choose the `context/home` folder.

## Lessons from the first one

- The new tab only helps if you use the project switching. Try packing up a project at the end of
  each block of work for a week before deciding.
- Every project needs a way to be removed, or the page fills up with old work.
