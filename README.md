# My Claude setup

A blank folder you copy, so Claude knows who you are before you type a word.

Updated 1 Jan 2027 (v1.1): I work in Claude Projects now. The folder sits in a private GitHub repo, a Project reads it, and the work keeps going with the laptop shut. Two new files cover that part, `project-setup.md` and `project-instructions.md`.

- **The folder:** who you are, your business, your rules and your repeat jobs, in plain files.
- **GitHub:** keeps the folder in one place, so any device gets the same copy. Yours has to be private.
- **The Project:** reads the folder and does the work. You talk in one main chat and it starts a thread for each job.

They're plain folders. They work because one file, `CLAUDE.md`, tells Claude what each one is for. Claude reads that file at the start of every thread.

## Start here

1. Copy the `workspace` folder to wherever you keep your work. Rename it if you like.
2. Put your copy in a **private** GitHub repo and make a Claude Project that uses it. The clicks are in `project-setup.md`.
3. Paste `setup-prompt.md` into the Project. Claude asks you questions, shows you a plan, and fills in the files after your yes.
4. Paste `project-instructions.md` into the Project's settings and fill in the gaps.
5. Read `CLAUDE.md` once it's filled in. Cut anything that isn't true.

Claude Projects are in beta and need a paid Claude plan, so buttons can move.

**No Project yet?** Open the folder in Claude Code on your computer and paste the same setup prompt. The files work the same way. Your computer has to stay on while it works.

The `.claude` folder is hidden on a Mac. In Finder, press Cmd + Shift + . (full stop) to show it. Your example skill lives in there.

## What's inside

| Part | What it does |
|---|---|
| `workspace/CLAUDE.md` | The main file. Who you are, how you like to work, your hard rules, where work gets saved, one line per folder. |
| `workspace/context/` | Five small files about you and your business. The main file points to them. |
| `workspace/active/` | One dated folder per one off job, each with a short README. |
| `workspace/archive/` | Old versions go here instead of the bin. `moves-log.md` gets a line for every move. |
| `workspace/research/` | Dated research, plus `what-i-learned.md`, which Claude reads and adds to. |
| `workspace/decisions/` | One short dated note per decision, with the why. |
| `workspace/your-area/` | An example area folder with its own small `CLAUDE.md`. Copy it for each ongoing area of your work. |
| `workspace/.claude/skills/example-skill/` | A blank skill: one file saying when to use it and the steps. |
| `project-setup.md` | How to put the folder in a private repo and make the Project. |
| `project-instructions.md` | A blank set of instructions to paste into the Project's settings. |
| `setup-prompt.md` | One prompt. Claude interviews you and fills in the files. |
| `memory-notes.md` | How Claude's own memory works and how to ask it to remember. Nothing to copy. |

## Go deeper

- My current AI setup: how Claude, Grok Bot, Notion and GitHub fit together. github.com/thomaswightt/my-ai-setup
- My Grok Bot setup: blank templates for your worker Bots. github.com/thomaswightt/my-grok-bot-setup

## Safety

- Keep your own repo private. Once it's filled in, it's about your business.
- Every file tells Claude to show a plan first for anything big, and wait for your yes.
- Nothing gets posted, sent, bought or deleted without your yes.
- None of the files ask for a login, a key or a password. Never put one in these files. Leave your customers' private details out too.

## Licence

MIT. See `LICENSE`.
