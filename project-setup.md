# Project setup

How to go from a folder on your computer to a Claude Project that works from any device. You do this once.

Claude Projects are in beta and need a paid Claude plan. Buttons can move, so go by the names.

## 1. Put the folder in a private repo

A repo (repository) is a folder that lives on GitHub.

1. Make a free GitHub account if you don't have one, and get the GitHub Desktop app.
2. In GitHub Desktop, add your copied `workspace` folder. If it says the folder isn't a repository yet, choose to create one there.
3. Choose Publish repository and leave **Keep this code private** ticked.
4. Open the repo on github.com and check it says Private.

Don't fork my repo for this. A fork of a public repo is public too. Make your own new one.

Leave big videos, passwords and customers' private details out of it.

## 2. Make the Project

1. Go to claude.ai/code, or open the Code tab in the Claude desktop app.
2. Choose Projects, then New project.
3. Name it after one area of your work, and say in a line what you want to work on.
4. Under Context, add your repo. Claude asks you to connect GitHub the first time. Give it only the repo it needs.
5. Leave the Project coordinator on. That's the main chat that hands out the jobs.

Uploading the folder straight into the Project works too, but that's a copy. It won't update when your files change. With GitHub, every new thread starts from your latest files.

## 3. Add your instructions

Open Project settings, then General. Paste in `project-instructions.md` with the gaps filled.

## 4. Connect your apps

Add only the apps this area needs, like Notion, at claude.ai/customize/connectors.

## 5. Try one small job

Ask for something small you can check, like "read my CLAUDE.md and tell me who I am and what my rules are". If the answer's right, it's reading your folder.

## How I work in it

- **One Project per area of work.** They don't get mixed up, and each has its own instructions and memory.
- **Talk in the main chat.** Claude starts a thread for each job, and threads run side by side.
- **One job, one thread.** To change a job that's already going, type in its thread. For a new job, go back to the main chat.
- **Check what's waiting on you.** The Overview beside the chat lists every thread and shows the ones that need you.
- **Shut the laptop.** Threads run in the cloud, so they keep going.
- **Look before it lands.** Each thread saves its work on its own branch (a separate copy of the repo). You look at it, then say yes to merging it in.
- **Start with two or three threads at once.** Every thread uses your plan, so a Project gets through it faster than one chat does.
- **Keep two threads off the same file.** They can't see each other's work.
