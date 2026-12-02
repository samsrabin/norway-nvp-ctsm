### Task 0: Checkout confirmation, verification harness, MERGE_NOTES

**Files:**
- Create: `MERGE_NOTES.md` (top level of the dedicated checkout)

**Interfaces:**
- Produces: confirmed dedicated-checkout path + working branch (recorded in MERGE_NOTES.md), verified build-check and unit-test commands, harvest-checkout path.

- [x] **Step 0: Plan review (orchestrator; do not delegate).** Read this task's text against the spec and the code it touches. **STOP** and put to the user: clarifying questions, problems foreseen, cleanup the task text needs, unmet dependencies. Write the resolutions into this plan file before dispatching the implementer. Scope is Task 0 only — questions about a later task belong to that task's own Step 0, not here. Already settled before this task began: the checkout path and working branch, and the harvest worktree's commit (Global Constraints).

- [x] **Step 1: Confirm the workspace with the user.** Ask for: the dedicated checkout's path and the working branch name. Verify: `git -C <checkout> status` shows that branch, based on `ctsm5.4.028` (`git merge-base HEAD ctsm5.4.028` = the tag commit).

- [x] **Step 2: Harvest worktree of `ctsm5.4.028_nvp`.** Create it at `.worktrees/ctsm5.4.028_nvp` per the Global Constraints (fetch from `huitang-earth`, `git worktree add`), at the commit settled in Step 0. Add `.worktrees` to `.gitignore`'s "DELETE THESE BEFORE MERGING" block. Verify: `git -C .worktrees/ctsm5.4.028_nvp log -1` shows the expected commit, and `git -C .worktrees/ctsm5.4.028_nvp diff --stat ctsm5.4.028..HEAD` lists the ~40 NVP files (the diff command every later task uses to read their code).

- [x] **Step 3: Verify the build check works before any changes**

```bash
cd <checkout>/test-bld && qcmd -- ./case.build
```
Expected: clean build of unmodified code. If `test-bld/` does not exist, stop and ask the user to set it up.

- [x] **Step 4: Verify the unit-test harness works before any changes**

```bash
cd <checkout>/src && qcmd -- ../cime/scripts/fortran_unit_testing/run_tests.py --build-dir unit_tests.temp
```
Expected: all existing tests pass on the unmodified branch (this is the baseline).

- [x] **Step 5: Write `MERGE_NOTES.md`** with sections: "Workspace" (checkout path, branch, harvest path), "Verification commands" (the two commands above, verbatim), "Verification results" (empty; Task 18 fills it), "Intentional merge conflicts" (empty table: | file | why ours differs | resolution |), "Deferred items" (copy the spec §8 table titles). This file accumulates one row per [fix] as tasks land.

- [x] **Step 6: Commit**

```bash
git add MERGE_NOTES.md && git commit -m "Add MERGE_NOTES scaffold for NVP stub work"
```
