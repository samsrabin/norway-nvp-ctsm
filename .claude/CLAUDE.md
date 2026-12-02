# Working conventions for this branch

These are project conventions, not stylistic preferences. Each exists because
violating it has cost time, destroyed a measurement, or manufactured merge
conflicts here.

## The merge target governs

The `main` branch of `norway-nvp-ctsm` exists to be merged into `ctsm5.4.028_nvp`.
Minimizing the conflict set with that branch is the governing constraint, so
where a choice is neutral-to-bad for stock CTSM but matches the merge target,
**match the merge target** — for design conventions and for submodule pointers
alike. `ctsm5.4.028_nvp` pins `ccs_config` at `b6387972b` (fork
`samsrabin/ccs_config_cesm`) and `cdeps` at `42f9a6b06`, in both `.gitmodules`
and the gitlinks; this branch matches those deliberately, even though the
`cdeps` bump rewrites the shared `CLM_USRDAT` 1PT stream into three split
streams whose forcing-file pattern does not match the files on disk. The ALP2
compset is `DATM%GSWP3v1` and is unaffected by that.

Before proposing that we diverge from `ctsm5.4.028_nvp` on anything, check the
worktree at `.worktrees/ctsm5.4.028_nvp` for what it does, and state the merge
cost of diverging. "This would break a stock CTSM test" is a fact worth
reporting, not a reason to diverge on its own.

Add no `ExpectedTestFails.xml` entries in advance for a submodule bump. If an
`aux_clm` or `fates` run produces unexpected failures, the submodule updates are
the first thing to check; speculative expected-fail entries would only mask that
signal.

## This phase is about running, not science

The goal of this phase is ONLY to get CTSM running with all the relevant "moss as soil layer" processes, with no conservation errors. The moss biology is stubbed and will not be ready to do science with when this phase is complete. Do not look for, raise, or suggest issues about parameterization: parameter values, functional forms, or how physically realistic the stubbed moss behaves. Where a task needs a value chosen (a testmod's `dz_nvp`, say), choose it to be valid and to exercise the code paths under test.

## Check the tracker before raising a problem

Before raising anything that looks like an issue, check whether it is already tracked at `samsrabin/norway-nvp-ctsm`: open **and closed** issues, and open PRs. If it is, cite the number rather than re-raising it. If it is not, report it to the user; never open an issue yourself.

The repo is public, so the unauthenticated API works for reading even where `gh` is unavailable or not logged in: `curl -s 'https://api.github.com/repos/samsrabin/norway-nvp-ctsm/issues?state=all&per_page=100'` returns issues and PRs together. On Derecho, `gh` needs `module load gh` first, in the same shell command.

## No whitespace-only changes

Do not modify a line when the only change is whitespace: no re-aligning an
existing declaration or `use` block so a longer new name fits, no stripping
trailing whitespace from lines you had no other reason to touch, no reindenting
untouched code. Let a new line be wider than its neighbours instead.

Whitespace-only edits inflate the diff, land in `git blame` against whoever made
them, and manufacture merge conflicts with `ctsm5.4.028_nvp` for no benefit.
Before finishing any change, check that `git diff --numstat` and
`git diff -w --numstat` report identical counts for every file; if they differ,
find the whitespace-only lines and restore them.

## Line length

- **Don't churn lines to satisfy line length.** Line length is enforced almost nowhere in this codebase — the exception is `python/`, where black and pylint hold it to 100 — so a long new line is fine where nothing nearby is wrapped. Where a line you add or edit sits among lines that are already wrapped, such as a comment block wrapped at a consistent width, follow that wrapping: break your new or edited text at about the width of its neighbours. Never reflow or re-wrap existing lines to make room for an edit or to tidy up. Where a limit is genuinely enforced, break only the offending line, even if that leaves some very short lines, rather than touching neighboring lines to make it look even.
- **Never hard-wrap prose in Markdown files.** Hard wraps often break syntax highlighting. Write each paragraph or list item as one line. Wrap only where a line break is meaningful, e.g. inside a code block. Existing hard-wrapped Markdown stays as it is — re-wrapping it is the churn the previous rule forbids — so new paragraphs beside it will look longer than their neighbours.

## Commit messages

Commit messages are summaries, not documentation. **Cap the body at 200 words** (headline and trailers don't count). If it takes more, the extra belongs somewhere else. These rules bind every commit on this branch, whoever or whatever makes it.

- **Never restate what a code comment already says.** Before writing a paragraph explaining a mechanism, check whether the explanation lives at the site. If it does, the message says only that the change happened. If it doesn't, write the comment — don't compensate in the log.
- **No derivations, algebra, or worked arithmetic.** A message that shows its work is a comment in the wrong file.
- **No unsourced numbers.** Figures in a message are permanent and read as established. If a number rests on an assumption with no citation, leave it out or say plainly that it is provisional and where it's tracked.
- **No development history.** A commit message describes the commit, not how it came to be. Not "second review round", not what an earlier version of the change did, not which commits got squashed into this one. Not where the change came from (a review, a finding, a round), not a comparison with another commit, and no hash of a commit on the same unmerged branch. Test: would the sentence still be true and useful to someone reading this commit alone, a year from now? Provenance belongs in the hand-off, not the log.
  - The log outlives every artifact that would explain such a sentence: the plan file and `MERGE_NOTES.md` are deleted at the merge, review threads are not in `git log`, and commits on an unmerged branch can be amended or rebased, leaving a hash of a sibling commit pointing at nothing. A sentence about a process step that has not happened yet ("the run is pending") is false from the moment it happens.

Cover: what changed and why; deliberate divergences from a reference implementation or an upstream convention; anything a future bisect would need. State verification status honestly — including "not compiled, built or run" when that's the case. Verification status is not development history.

Wrap the body at 72 columns.

## Tasks run strictly in order

Every task in a plan is order-critical: Task N+1 does not begin until Task N is
finished, even when the two touch different files. Finishing a task can change
what a later task is measuring — running a baseline after the fix it is meant to
baseline destroys the measurement with no way to recover it — and overlapping
tasks make a review gate meaningless, because the reviewer can no longer tell
which task produced what.

**Finished means merged:** Task N is finished when its PR is merged into `norway-nvp-ctsm` main. The one exception is in "Task branches" below.

Write plans so each task ends with an independently reviewable deliverable, and
do not batch or interleave, even to save a dispatch. Where an ordering is
load-bearing rather than merely conventional, say so *in the plan* and say what
breaks if it is violated; a plan that only implies its ordering will get
reordered by someone optimizing for parallelism.

## Task branches

`norway-nvp-ctsm` means `github.com/samsrabin/norway-nvp-ctsm` (the upstream) or the user's own fork of it. Remote names differ between clones, so find the right remote by its URL in `git remote -v`, not by its name.

- **The plan is authoritative for a task's text.** Some tasks also have a GitHub issue carrying a copy of their plan text; where the two differ, the task's file under `.claude/plans/nvp-layer-always-present-stub/plan/` wins.
- **One new branch per task, from the latest upstream `main`.** Fetch the upstream remote first so the base is current, then branch from its `main`, not from a local `main` that may be stale.
- **The exception:** the upstream owner, `samsrabin`, may comment on the previous task's PR that the next task can start before that PR merges, naming the commit to start from (as on PR #11: "feel free to start a new branch from 0ad472d"). Then branch from the commit that comment names. A comment from anyone else does not count.
- **Catching up after that predecessor merges.** If the branch has no PR yet, rebase it onto upstream `main`; if it was already pushed, push with `git push --force-with-lease`, which is the only force-push allowed. Once the branch has a PR, merge upstream `main` into it instead, and never rebase or force-push it.
- **Branch names** are the task number zero-padded to two digits, plus any letter suffix the plan gives it, then a very brief summary: `05g-more-unit-tests-for-initsnowlayers`, `07-nvp-thermal-properties`.
- **Push only to `norway-nvp-ctsm`**, upstream or the user's fork, and never to `main`. Never push to any other remote (ESCOMP, `huitang-earth`, `samsrabin/CTSM`, or anything else).

## Starting a task means reading more than its file

The plan is one file per section under `.claude/plans/nvp-layer-always-present-stub/plan/`, and a request to start or resume a task usually names only that task: its number, its file, its issue, or its branch. The task's file does not repeat what binds every task, so the orchestrating session, before the task's Step 0, also reads the files below. This list is the orchestrator's only: a subagent gets what "Subagent dispatch mechanics" gives it and reads nothing else from the plan, since `overview.md` and most of `execution-process.md` would tell it to do the orchestrator's work.

- `overview.md`, `global-constraints.md`, and `execution-process.md`.
- For a sub-task, its parent task's file (`task-05.md` for `task-05h.md`), which carries the interfaces, verification, and context its sub-tasks share.
- `spec-10-coverage.md`, for the rows the task owns.
- The sections of `spec.md` the task cites. The spec governs on any conflict.

## Each plan section covers its own task

In a plan with per-task review gates, each task's section covers that task and
nothing else. Do not front-load later tasks' open questions, known issues, or
cleanup notes into an earlier section. A per-task gate exists so a question gets
answered when the relevant code is in front of you and the tasks it depends on
have landed; hoisting the question into Task 0 asks for a decision without the
context that would make it a good one.

When a mistake like this is corrected, fix that instance only. Do not also add a
defensive rule, scoping note, or meta-commentary to the document to keep it from
recurring — that over-reach is the same error one level up.

## A failed verification is a stop

Distinguish two kinds of negative result.

A **claim that turns out false** — a trap that no longer reproduces, a
documented behaviour that is not real — has one action: cut it, record it,
report it, keep going. A false claim is never retained as merely unproven.

A **capability that does not work** is a stop. When a step that exists to
confirm something comes back negative, and the consequence is that the
deliverable can no longer do what it was scoped to do, stop and report it. Do
not pick a fallback: documenting the failure as a known limitation, dropping the
affected section, and working around it are the same move — shrinking the
deliverable without the user ever choosing that. Whether to fix the
infrastructure, proceed with a caveat, or wait depends on things only they know,
and a negative result is often a finding about the codebase rather than about
the task.

Write this distinction into plans explicitly, at the step, since the default
pull is to route around and keep momentum.

## Do not dispatch while a question is open

When you put a question to the user, that turn ends. Do not dispatch a subagent,
start a build, or begin edits alongside it, and do not answer your own question
and carry on — even when the pending question looks carved out of the work you
want to start. "The rest is independent" is not a reason: an agent editing the
same files while the user is reasoning about the question makes the thing they
are reasoning about a moving target.

Before any dispatch, check whether an unanswered question is outstanding —
including one where the user asked for more explanation rather than deciding,
which is not an answer. If so, send the explanation alone and stop. Batch
questions so the wait happens once.

## Subagent dispatch mechanics

Dispatching subagents at all requires the user's authorization; it is not a
project default. Where a plan's execution process does call for them (a fresh
implementer per task, then reviewers):

- An implementer receives only its own task's text as amended by that task's
  review gate (for a sub-task, with its parent task's text), the spec path, the
  harvest-worktree path, the checkout path, the plan's Global Constraints, and
  the Execution Process's step-5 commit rules and "Verification before every
  commit" block — never the whole plan, never the Self-Review
  section. If the tree already carries orchestrator edits (the plan itself,
  `MERGE_NOTES.md`), tell the agent explicitly to leave those files alone.
- **Name the skills the agent must invoke, in the dispatch itself.** A subagent
  sees this project's skill listing and can invoke one from its name alone, but
  nothing makes it do so — and the general rules that a plan's Global
  Constraints used to spell out now live in those skills, so an agent that does
  not invoke them is working without them. A dispatch whose work involves `.pf`
  files at all — writing them, making them pass without editing them, or
  reviewing them — names `writing-tests-before-the-implementer`,
  `ctsm-unit-tests` and `designing-unit-test-cases`; one that touches
  `testlist_clm.xml`, a testmod or `ExpectedTestFails.xml` names
  `ctsm-system-tests`. Write it as "invoke these
  before you start", not "see also".
- A task's review gate is never delegated: subagents cannot ask the user
  anything.
- When a subagent is lost, stopped, or returns nothing, re-dispatch the same
  prompt. The orchestrator dispatches and adjudicates; it does not take over the
  implementation work. Reading files to verify a claim or to write a dispatch
  prompt is fine; editing the target files is not.
- Long, deep, read-heavy investigation goes to a subagent as well, on Opus,
  passed as `model: "opus"` explicitly rather than by inheritance, since an
  agent definition can carry its own model. Split it so each agent owns a
  bounded, checkable piece and returns findings the orchestrator adjudicates.

## Summaries written for another engineer

A summary of a task or design for another engineer — someone fluent in the
domain who has read neither the spec nor the plan — is one reasonably-sized
paragraph, optionally followed by a short numbered list. Plain language, assume
domain fluency, assume zero project context. The paragraph says what the task is
for and what kind of work it is, e.g. "mostly mechanical reindexing that must
reduce exactly to current behaviour in the off case". The list holds only what a
reader could not deduce and would be hurt by not knowing: the behaviour that
actually changes, a constraint that fixes the order of work, a trap. Two or
three items at most.

Leave out inventories of routines, files, or call sites; a component highlighted
merely because it sees a large diff; process; anything already implied by the
paragraph. The reader is deciding whether they can pick the work up, and an
enumeration of touched code buries the two or three facts that would change how
they proceed. Draft, then strike every sentence that only reports scope or size;
what survives is the summary.

## Do not assume pronouns

Never infer anyone's pronouns — the user's, the branch namesakes', upstream CTSM
and FATES developers', issue reporters'. A name is not evidence of pronouns, and
neither is a branch name. Guessing wrong misgenders a real person; the neutral
default never does.

Address the user in the second person ("your branch", "the names you gave me"),
which is both correct and better writing; use they/them for third parties. This
covers commit messages, plan and spec prose, code comments, and dispatch prompts
to subagents, not just chat.
