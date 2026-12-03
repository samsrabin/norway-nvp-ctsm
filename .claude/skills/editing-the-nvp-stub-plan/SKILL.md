---
name: editing-the-nvp-stub-plan
description: Use when adding, editing, ticking, unticking, renaming, renumbering, splitting, merging, or dropping any file under .claude/plans/nvp-layer-always-present-stub/plan/, when writing a new task or sub-task for that plan, or when the rendered plan.html shows a task in the wrong place, with the wrong status or count, or with a "Task N" link that goes to the wrong section.
---

# Editing the NVP stub plan

The plan lives in `.claude/plans/nvp-layer-always-present-stub/plan/`, one Markdown file per section. `render_plan.py` beside it turns those files into `plan.html`, the page readers use to see which tasks are done. The renderer reads structure from file names and checkbox syntax, not from anything a reader sees on GitHub, so a file that looks right on GitHub can still land in the wrong place or be miscounted on the page. This skill says what the renderer depends on.

## Re-render with every edit

After any change under `plan/`, run from the repo root:

```bash
conda run -n nvp_plan_render python .claude/plans/nvp-layer-always-present-stub/render_plan.py
```

and commit the regenerated `plan.html` in the same commit as the edit. Never edit `plan.html` by hand. The `nvp_plan_render` env is built from `conda_env_render_plan.yml` beside the script; if it does not exist on this machine, ask the user rather than creating it. The renderer refuses to run if the installed packages differ from `requirements.txt`. The PR workflow regenerates `plan.html` if a re-render is missed; a push straight to `main` gets no such repair in the tracked file.

## Files and order

- **Task files are named `task-NN.md` or `task-NNx.md`**: two-digit zero-padded number, optional single lowercase letter (`task-05.md`, `task-05a.md`, `task-18.md`). Sections appear in file-name order, so the padding is what puts `task-05.md` before `task-10.md`. Any other `task-*` name makes the renderer exit.
- **A sub-task nests under its task by file name only.** `task-05h.md` sits inside Task 5 because `task-05.md` exists, whatever either file's heading level. A `task-NNx.md` with no `task-NN.md` sits at the top level. The heading level does not nest anything.
- **The task number in a file's heading must match its file name.** The renderer takes a task's number from the file name, never from the heading: `Task 5g` in body text links to whatever section `task-05g.md` holds, even if that file's heading says Task 5h.
- **Renumbering a task means renaming its file** and changing its heading to match, and then checking every `Task N` mention of the old and new numbers in other files (see below).
- **Non-task files are hardcoded.** The front matter (`overview`, `global-constraints`, `execution-process`) and back matter (`spec-10-coverage`, `self-review`) are listed in `FRONT` and `BACK` in `render_plan.py`. Adding, removing, or renaming one of these means editing those lists too; otherwise the renderer exits naming the file.
- **Each file starts with its heading** on line 1. That heading becomes the section's collapsible summary, its entry in the contents list, and its anchor: the section's URL id is the GitHub-style slug of the heading text, so changing a heading changes every link to that section.
- Don't put a link inside a section's first heading. The heading is placed inside a contents-list link, and a link inside a link is invalid HTML.

## Checkboxes and status

- **Write every step box as `- [ ] ` or `- [x] `, with one ordinary space after the box and the step's text on the same line.** A tab, a no-break space, or any other whitespace after the box makes the renderer exit, as does a box with the text moved to the next line. A bare `- [x]` with no text, or `- [x]text` with no space, is plain text on GitHub and is not counted.
- Boxes inside code spans and code blocks are never counted.
- **A task's count is its own boxes plus all its sub-tasks' boxes.** No ticked boxes means to do, all ticked means done, anything in between means in progress. A task file with no boxes and no sub-tasks counts as to do. In-progress sections start open on the page.
- The header's step total counts each box once, and its done / in progress / to do tally counts each task file once, so a parent and its sub-tasks each appear there.
- Front and back matter get no status, and any boxes in them are left out of the header's step total.
- **To drop a task, make the first paragraph after its heading open with `**Dropped`**, e.g. `**Dropped (user, 2026-12-02).** why`, and leave its steps as they are. The task then shows as dropped, its sub-tasks go with it, and none of their boxes count, either towards a parent task's status or the header's step total; the header tallies dropped tasks separately. A paragraph opening with `**Dropped` anywhere else, or in front or back matter, makes the renderer exit.

## "Task N" mentions become links

- In body text, `Task N` or `Task Na` (e.g. `Task 18`, `Task 5c`) becomes a link to the section of the file `task-NN.md` or `task-NNx.md`, if that file exists. Mentions in the section's own heading, in code spans, in code blocks, and inside existing links are left alone, as are plural ranges such as `Tasks 1–3` and a singular mention followed by a range (`Task 5a–5c`).
- **A mention that does not mean this plan's current Task N must not be linked.** That covers a task's old number ("what was originally Task 5d"), a task in another plan or branch, and any other foreign "Task N". Write the space as `&nbsp;` (`Task&nbsp;5d`): it reads identically on GitHub and on the page, and the linker only matches an ordinary space. `task-05c.md` already does this once.
- After renumbering, check every mention of the old and new numbers: each still-linked mention must now mean the task it points at.

## Links and raw HTML

- **Write links to repo files from the repository root with a leading slash**, e.g. `[WaterType.F90](/src/biogeophys/WaterType.F90#L441)`. GitHub resolves a leading `/` against the repo root, and on the page the renderer turns it into `https://github.com/samsrabin/norway-nvp-ctsm/blob/main/<path>`, so the link works in both places. Without the slash (`src/…`) the page is still right, but GitHub resolves the path against the plan file's directory and the link breaks there. A path relative to the plan file (`../spec.md`) works on GitHub but produces a broken URL on the page.
- Absolute URLs, `#anchor` links, and `mailto:` are left as they are. On the page only each section's first heading has an id (its slug, with a `-1`, `-2`, … suffix if another section's heading gives the same slug), so an `#anchor` link should target a section heading; headings inside a section's body have no id on the page.
- Raw HTML is escaped, so placeholders such as `<checkout>` show literally. HTML entities such as `&nbsp;` are still decoded.
- The page makes no external requests; don't add images or anything else that would load from elsewhere.

## When the renderer exits

It exits with a message naming what is wrong: the plan file and, where it can, the line, or the packages that disagree with `requirements.txt`. The causes a plan editor will meet are: a mis-named `task-*` file; a non-task file in `plan/` that is not in `FRONT`/`BACK`, or a file listed there that is missing from `plan/`; a file that doesn't start with a heading; a box followed by whitespace other than a space; a `**Dropped` paragraph anywhere but first after a task's heading; and installed packages that differ from `requirements.txt`, an imported package left unpinned there, or a `requirements.txt` line that is not an exact `name==version` pin. Fix the source file or the env; don't loosen the renderer to make a file pass.
