# team-flow variables

One system. Every `{name}` in this kit is a variable from this list. Each value lives in **one** place (its source). Everywhere else it is only used: when you write a file, fill each `{name}` from its source — never type a copied value by hand, never leave `{…}` in a written file. If a source changes, the copies follow the next time a file is written.

## Kit

Values are here, nowhere else.

| Variable | Value |
| --- | --- |
| `{kit_repo}` | `https://github.com/kyrylo-wearepeachy/team-flow` |
| `{mcp_url}` | `https://team-flow-mcp.teamflowkit.workers.dev/mcp` |

## Person — source: `AGENTS.md` (template [templates/agents-block.md](templates/agents-block.md))

| Variable | Meaning |
| --- | --- |
| `{role}` | `pm`, `dev`, `qa`, or another role (design, content, …) |
| `{nick}` | the person's short name for file names |
| `{rules}` | where the rules are read from: `team-flow MCP` or `{kit_repo}` |
| `{report}` | path of the project report, default `project.md` |
| `{tasks}` | local folder of this project's task files, where you write your own file before it is attached to the tracker; default `tasks/`. Never the tracker itself: that is `{task_storage}` |
| `{code}` | local path where you read or change the site code (e.g. your clone, or a local copy of the repository); `—` only if you read it through the code host |

## Project — source: the YAML block of `{report}` (template [templates/project.md](templates/project.md))

| Variable | Meaning |
| --- | --- |
| `{project}` | project name |
| `{task_prefix}` | letters of task IDs, e.g. `CS` |
| `{repository}` | the shared code repository everyone reads (its URL, or the place the user names for it), or `—`. Never your local clone: that is `{code}` |
| `{site}` | live site URL, or `—` |
| `{preview}` | preview URL, or `—` |
| `{preview_link}` | how to build the preview link of one page of a task: a pattern with `{path}` (the page path, e.g. `/pages/about-us`) and any part the project needs (e.g. `{branch}`, a theme ID); default `{preview}{path}`; `—` if there is no preview |
| `{admin}` | admin URL (link only), or `—` |
| `{task_storage}` | task tracker list URL (e.g. ClickUp), or `—` |
| `{task_space}` | the tracker's space (or project) that holds that list, or `—` |
| `{statuses}` | which of the list's own statuses each step uses: `new: to do · dev: in progress · qa: in review · done: complete` (the tracker's names, as written there). One status may serve two steps; a step with none is `—`. `—` if there is no tracker |
| `{project_links}` | where the team keeps this block for everyone, once: a link to a pinned tracker task or the list description; or `—` (then the card is passed by hand once) |

These links live in one shared place, `{project_links}`. Nothing copies them: the story only links `{project_links}`, so a newcomer with one task file opens it and has every current link. If it is `—`, the agent does not ask about it.

## Task — source: the YAML block of the story (the PM file) (template [templates/pm.md](templates/pm.md))

| Variable | Meaning |
| --- | --- |
| `{task_id}` | `{task_prefix}-` + the next free three-digit number (or the tracker's own ID) |
| `{pm_version}` | 1, +1 on every change |
| `{pm_status}` | `ready_for_dev` · `needs_client_answer` · `cancelled` |
| `{type}` | `bug` · `change` · `content` · `new_feature` |
| `{devices}` | list of `all` · `desktop` · `tablet` · `mobile` |
| `{title}` | `[Page] what to do`, up to 8 words |
| `{due}` | the deadline, `YYYY-MM-DD`, from the client or the PM, or `—` |
| `{branch}` | the branch name the PM proposes for the task, by Git Flow: `dev/fix/{task_id}-short-name` for a `bug`, `dev/feature/{task_id}-short-name` for any other type, `hotfix/{task_id}-short-name` only for an urgent fix of the live site. The developer creates it: `dev/*` from the active `release/*` branch (from `main/live` if there is none), `hotfix/*` from `main/live` |
| `{page}` · `{url}` · `{design}` | page name, page URL, design link (or `—`) |
| `AC1`, `AC2`, … | acceptance criteria: each one checkable result; numbers never change or get reused |
| `{depends_on}` | task IDs this one waits for, e.g. `[CS-003]`, or `[]` |

Lists (`devices`, `depends_on`, `removed`) are YAML lists — `[mobile, tablet]` — never quoted strings.

Every other file of the task copies `{task_id}` and `{pm_version}` from the PM file.

## Person in a task — source: your own task file (templates [dev.md](templates/dev.md), [qa.md](templates/qa.md))

| Variable | Meaning |
| --- | --- |
| `{dev_status}` | `ready_for_qa` · `blocked` |
| `{qa_result}` | `passed` · `failed` · `blocked` |
| `{now}` | the time you write, `YYYY-MM-DD HH:MM`, US Eastern time (America/New_York), no zone label; client message times too. Read it from the computer's clock: `TZ=America/New_York date "+%Y-%m-%d %H:%M"`. If you cannot run that, ask the developer for the time; never guess it. |
| `{preview link}` | dev file only: one link per page the task changed, built from `preview_link` in `{report}`, so anyone opens the result without asking; `—` if there is no preview (then the text says where to look) |
| `{run}` | developers only, in the dev file: how to run the site for development — a local command or short steps, no secrets. Take it from an earlier dev file of the project if there is one. |
| `{dev_state}` | a developer's acceptance criterion: `done` (needs `{ref}`) · `not_done` · `blocked` (both need `{why}`). |
| `{qa_state}` | a QA acceptance criterion: `pass` (needs `{where}` and `{evidence}`) · `fail` (needs a bug number) · `no_access` (needs `{why}`) |
| `{ref}` | `file:line` or a commit hash |
| `{why}` | what is missing, a few words |
| `{where}` | page and width or device, e.g. `product · 390` |
| `{evidence}` | a screenshot file name, or a few words of what you saw |
| `{commit}` | `branch · hash` once the developer committed, or `—` |

Rules for `{qa_result}`: `passed` only if every item is `pass`; any `fail` → `failed`; any `no_access` → `blocked`.

Values: one line each. A acceptance criterion is a checkable result in up to 10 words. Explanations go below the YAML block, never into it.

## Built from variables

| What | Pattern |
| --- | --- |
| task folder | `{tasks}/{task_id}/` |
| PM file | `{tasks}/{task_id}/{task_id}-pm.md` |
| your file (main) | `{tasks}/{task_id}/{task_id}-{role}.md` |
| your file (joined later) | `{tasks}/{task_id}/{task_id}-{role}-{nick}.md` |
| media | `{tasks}/{task_id}/media/{task_id}-short-name.png` (a file the user adds keeps its name) |
| branch name (suggested) | `{branch}` from the story, e.g. `dev/fix/{task_id}-short-name` |
| commit message (suggested) | `{task_id}: what changed` — the developer commits; agents never commit or push |

### Optional, later

Some trackers link code to a task by its ID: with ClickUp's GitHub integration, a ClickUp task ID in a branch name, commit message or pull request title links it to the task. If the team sets `{task_prefix}` to the tracker's custom task ID prefix, the suggested branch and commit names above link by themselves. team-flow does not set this up.
