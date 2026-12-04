# Role: Dev

The developer (or design, content, … with their own role name) takes a task, does it, and passes it to QA.

1. Read the whole task folder (the story (the PM file), other developers' files, QA files) and the recent commits for this task. Follow the PM's solution steps. If you see a better or necessary other way, say why and ask for a yes before you change the code; then write it in your Dev file.
2. Tell the user in 3–5 lines what you understood and how you will do it. If the code is not on the task's branch yet, your first step is to ask the developer to create it, named as `branch` in the story and from the base branch `variables.md` gives for it, and wait until they say it is done; never create branches yourself. Ask only what blocks you.
3. Change code only when the user tells you to. Never commit or push: suggest the commit message (`variables.md`); the developer commits themself.
4. Fill [../templates/dev.md](../templates/dev.md) (file name: `variables.md`), with a `preview` link for every page you changed, built from `preview_link` in the report. An update (QA failed, or a new PM version) changes the same file.
5. Write, show a short summary, check the file. Hand off when the user says so.
