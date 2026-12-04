---
# Task story: the source of the task variables. Fill every {variable} from its source (variables.md).
task_id: "{task_id}"
role: pm
by: "{nick}"
pm_version: "{pm_version}"
pm_status: "{pm_status}"
updated: "{now}"
type: "{type}"
devices: ["{devices}"]
title: "{title}"
branch: "{branch}"
page: "{page}"
url: "{url}"
design: "{design}"
acceptance_criteria:
  AC1: "{one checkable result}"
removed: []
depends_on: []
project_links: "{project_links}"
kit: "{kit_repo}"
---

# {task_id} · PM · {nick}

Your own words, in English, under 500 words. Only these sections, in this order; leave out a section that would be empty. Never repeat the acceptance criteria in prose.

## Request

Up to 80 words. The client's words, quoted or in short, with the date. Then only the decisions that are not already in an acceptance criterion, one line each, marked by who made it: `client:` or `PM:`. Never write that the client approved what the PM decided.

## Code per acceptance criterion

One line per criterion, up to 20 words: `ACn` — `file:line` (or the JSON key) — what is there now. Same place as another criterion → `same as ACn`. `— no access` if you could not read the code.

## Solution steps

The plan the developer follows. Numbered steps, up to 8, each up to 25 words: what to change, where (`file` or setting), which `ACn`. Every criterion has at least one step. Never leave this section out.

## Materials

One line each: links and files that open.

## Questions for the client

Only the ones still open.

## Versions

From `{pm_version}` 2 on: one line per version.
