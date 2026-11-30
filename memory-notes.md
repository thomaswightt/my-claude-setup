# Memory notes

Nothing to copy here. This is how Claude's own memory works, so you know what's going on.

## Two kinds of memory

- **Files you write.** `CLAUDE.md` and the files it points to. You own these. Claude reads them at the start of every session.
- **Notes Claude writes.** As it works, Claude Code saves short notes for itself, like a correction you gave it. It keeps an index file called `MEMORY.md` and reads it at the start of each session. These notes live with Claude Code on your computer, not in your workspace folder.

## How to use it

- When you correct Claude and want it to stick, say "remember this". It saves a note.
- When it's a rule for every session, say "add this to CLAUDE.md" instead. Then it's in your file, where you can see it.
- Type `/memory` in Claude Code to see the files and open them. Edit or delete anything that's wrong.
