# My Claude setup

A blank folder you copy, so Claude Code knows who you are before you type a word.

The folders are plain folders. They work because one file, `CLAUDE.md`, tells Claude what each one is for. Claude Code reads that file at the start of every session.

## Start here

1. Copy the `workspace` folder to wherever you keep your work. Rename it if you like.
2. Open that folder in Claude Code.
3. Paste `setup-prompt.md`. Claude asks you questions, shows you a plan, and fills in the files after your yes.
4. Read `CLAUDE.md` once it's filled in. Cut anything that isn't true.

The `.claude` folder is hidden on a Mac. In Finder, press Cmd + Shift + . (full stop) to show it. Your example skill lives in there.

## What's inside

| Part | What it does |
|---|---|
| `workspace/CLAUDE.md` | The main file. Who you are, how you like to work, your hard rules, one line per folder. |
| `workspace/context/` | Five small files about you and your business. The main file points to them. |
| `workspace/active/` | One dated folder per one off job, each with a short README. |
| `workspace/archive/` | Old versions go here instead of the bin. `moves-log.md` gets a line for every move. |
| `workspace/research/` | Dated research, plus `what-i-learned.md`, which Claude reads and adds to. |
| `workspace/decisions/` | One short dated note per decision, with the why. |
| `workspace/your-area/` | An example area folder with its own small `CLAUDE.md`. Copy it for each ongoing area of your work. |
| `workspace/.claude/skills/example-skill/` | A blank skill: one file saying when to use it and the steps. |
| `setup-prompt.md` | One prompt. Claude interviews you and fills in the files. |
| `memory-notes.md` | How Claude's own memory works and how to ask it to remember. Nothing to copy. |

## Safety

- Every file tells Claude to show a plan first for anything big, and wait for your yes.
- Nothing gets posted, sent, bought or deleted without your yes.
- None of the files ask for a login, a key or a password. Never put one in these files.

## Licence

MIT. See `LICENSE`.
