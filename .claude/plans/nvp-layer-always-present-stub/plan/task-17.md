### Task 17: Remove the NVP debug traces

**In brief.** Task 17 deletes every `NVP_TRACE:` debug line, along with any wrapper, import or local that existed only to support one, before the final verification gates run. The acceptance test is not that the traces are gone but that `git diff ctsm5.4.028` contains zero `write(iulog` additions outside `use_nvp` guards: the reference branch's roughly 128 debug writes, many unguarded, are exactly what makes its `use_nvp=.false.` fail to reproduce the baseline. One judgement call up front — whether any trace has earned promotion to a permanent guarded diagnostic, which the spec allows.

Runs **before** Task 18 so the final verification gates and the merge rehearsal see the code that actually ships. Every trace added under the Global Constraints debug-trace rule is removed here.

**Files:** whichever carry `NVP_TRACE:` when this task starts — do not work from a list written earlier, it will be stale.

- [ ] **Step 0: Plan review (orchestrator; do not delegate).** Read this task's text against the spec and the code it touches. **STOP** and put to the user: clarifying questions, problems foreseen, cleanup the task text needs, unmet dependencies. Write the resolutions into this plan file before dispatching the implementer. Known going in: decide whether any trace has proven useful enough to keep as a permanent `if (use_nvp)`-guarded diagnostic, which spec §1.11 does allow — if so it stops being a trace, loses the marker, and gets a comment saying what invariant it reports.
- [ ] **Step 0a — write and commit this task's unit tests, before any of its implementation exists.** Dispatch the test-writing subagent (Execution Process step 3a). It writes the pFUnit coverage for what this task will land, **runs it**, and labels each test red-first or green-throughout: the green ones carry mutation evidence into the hand-off, the red ones carry the fact that they failed here. Standalone commit, never amended afterwards. The implementer that follows may not touch these files, and they must pass **unchanged** by the end of the task. If this task genuinely lands nothing a unit test can reach, say so explicitly and say why; silence is not a considered "none". This task removes traces and lands no new behaviour, so the expected answer is no new tests — say that in the hand-off rather than leaving it implicit.

- [ ] **Step 1: Remove them.** `grep -rn 'NVP_TRACE:' src/ bld/` is the complete work list. Delete each line, and any `if (masterproc)` wrapper, `use` statement, or local variable that existed only to support it. Removing a trace must not change indentation or spacing of surviving lines.

- [ ] **Step 2: Prove none survive.** `grep -rn 'NVP_TRACE:' src/ bld/` returns nothing. Also confirm no orphaned `use shr_sys_mod, only : ...`/`masterproc` imports remain that nothing else uses — a dangling import compiles fine and ships as noise.

- [ ] **Step 3: Verify.** Build check and unit tests (baseline 59/59). Then the check that matters: `git diff ctsm5.4.028 -- src/ bld/` must contain **zero** `write(iulog` additions outside `if (use_nvp)` guards. Spec §9c.2 lists their branch's ~128 debug writes, many unguarded, as the blocking defect that makes `use_nvp=.false.` non-bit-for-bit. This step is what keeps us from shipping the same defect.

- [ ] **Step 4: Commit** `git commit -am "Remove NVP development debug traces"` → review/approval gate.

**Testing changes and expectations.**

- **Suites.** `aux_clm` and `fates` pass, every pre-existing test bit-for-bit against the previous baseline. All NVP entries pass and compare b4b against the most recent baseline containing them.
- **Answer changes.** None. Every trace removed is a `write(iulog,...)`, which cannot reach history, restart or the coupler. If any test moves, something other than a trace was deleted.
- **Tests added or changed.** None expected — say so in the hand-off rather than leaving it implicit.
- **Expected fails.** None.
- **Baselines.** No new baseline: no test added or changed.
