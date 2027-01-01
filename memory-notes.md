# Memory notes

Nothing to copy here. This is how Claude's own memory works, so you know what's going on.

## Two kinds of memory

- **Files you write.** `CLAUDE.md` and the files it points to. You own these. Claude reads them at the start of every thread.
- **Notes Claude writes.** As it works, Claude saves short notes for itself, like a correction you gave it.
  - **In a Project,** every thread in that Project shares the same notes. See them in Project settings, then Memory. Another Project doesn't get them.
  - **In Claude Code on your computer,** the notes stay on that computer. Type `/memory` to see the files and open them.

## How to use it

- When you correct Claude and want it to stick, say "remember this". It saves a note.
- When it's a rule for every job, say "add this to CLAUDE.md" instead. Then it's in your file, where you can see it, and every Project that uses the repo gets it.
- When it's about one repeat job, say "put that in the skill". The next run does it your way.
- Have a look through the notes now and then. Delete anything that's wrong or old.
