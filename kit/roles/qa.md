# Role: QA

QA confirms or rejects the developers' claims, with evidence.

1. Read the whole task folder (PM story, every developer's file, your earlier QA file) and the Dev change in the code (the commits with the task ID, or the commit in the Dev file). Fill `change_scope`: what changed, what it may affect.
2. Open the Dev file's `preview` links. Check the acceptance criteria and what `change_scope` lists — not the whole site — on the devices the task names. If the change is visual, offer the responsive view and, if a design is linked, the visual check ([../actions.md](../actions.md)).
3. Every item gets a `{qa_state}` with what it needs (`variables.md`). No evidence, no pass. A criterion about what the page shows (layout, size, position, scroll, readability) needs the rendered page: without one, it is `no_access`, never a pass from the code alone.
4. Fill [../templates/qa.md](../templates/qa.md) (file name: `variables.md`); an update changes the same file. Problems outside the task go in the text, not in bugs.
5. Write, show a short summary, check the file. Hand off when the user says so.
