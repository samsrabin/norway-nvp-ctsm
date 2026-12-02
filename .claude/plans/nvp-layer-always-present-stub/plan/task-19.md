### Task 19: Review deferred and future work before the planning files are removed

**In brief.** The spec, this plan and `MERGE_NOTES.md` are removed from the branch before it merges, and with them goes every record of what was deliberately left for later. This task is the user's review of that record while it still exists: each item gets a decision — carried somewhere that survives the merge, or dropped on purpose. It is a review, not implementation; it changes code only where a decision puts a comment at a site.

1. **The ordering is load-bearing.** This task runs after Task 18 and **before** the rebase or cleanup that removes `.claude/plans/` and `MERGE_NOTES.md` from the branch. Run after that, the items survive only in commits nobody will reread, and anything not carried over is lost without anyone noticing.

- [ ] **Step 0: Plan review (orchestrator; do not delegate).** Read this task's text against the current spec, plan and `MERGE_NOTES.md`. **STOP** and put to the user: clarifying questions, problems foreseen, cleanup the task text needs, unmet dependencies.
- [ ] **Step 1: Collect the items (orchestrator).** Every row of spec §8 and of `MERGE_NOTES.md` "Deferred items", plus anything else in the spec, this plan or `MERGE_NOTES.md` recorded as deferred, accepted for now, out of scope, or to revisit. Find them by searching the files, not from memory. Present each with its recorded rationale and where it lives.
- [ ] **Step 2: The user decides each item (not delegated).** For each: a GitHub issue on `samsrabin/norway-nvp-ctsm`, a comment at the code site, or dropped deliberately.
- [ ] **Step 3: Carry out the decisions.** Code comments land as their own commit, under the commit-message rules in `.claude/CLAUDE.md`. Issues are filed by the user. Hand the user the final disposition of every item; it does not go into the planning files, which are about to be removed.

**Testing changes and expectations.**

- **Suites.** None run, none needed.
- **Answer changes.** None possible: at most, code comments.
- **Tests added or changed.** None.
- **Expected fails.** None.
- **Baselines.** None.
