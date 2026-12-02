### Task 18: Verification & merge rehearsal (spec §10)

**In brief.** Task 18 runs the four verification gates — `use_nvp=.false.` bit-for-bit against `ctsm5.4.028`, the zero-thickness case against `use_nvp=.false.`, partial moss cover across a winter with every balance check armed, and exact restart — then rehearses the merge against `ctsm5.4.028_nvp` and checks the real conflict list against the one MERGE_NOTES predicts. Two things beyond that:

1. **The cases are not specified anywhere.** Compsets, resolutions, run lengths and baselines all have to be settled before this task can start.
2. **The rehearsal target may have moved.** It must be whichever `ctsm5.4.028_nvp` commit is the actual merge destination, which is not necessarily the one the code was harvested from.

No new source files. Run and record results in MERGE_NOTES.md § "Verification results":

- [ ] **Step 0: Plan review (orchestrator; do not delegate).** Read this task's text against the spec and the code it touches. **STOP** and put to the user: clarifying questions, problems foreseen, cleanup the task text needs, unmet dependencies. Write the resolutions into this plan file before dispatching the implementer. Known going in: Steps 1–4 need real cases on Derecho (compsets, resolutions, run lengths, baselines) that this plan never names — settle them here. Step 5's merge rehearsal must target whichever `ctsm5.4.028_nvp` commit is the actual merge destination, which may not be the commit harvested from.

- [ ] **Step 1:** `use_nvp=.false.` bit-for-bit vs `ctsm5.4.028` — strongest available: full case SMS comparison on the user's machine; locally: assert `git diff ctsm5.4.028 -- src/ | grep -v <new files>` touches only guarded lines, and unit suites pass with `jbot_sno=0`.
- [ ] **Step 2:** Zero-thickness, `use_nvp=T, dz_nvp=0, frac_nvp=0`. **What this asserts is that the run completes with every balance check armed and closed** — not that it reproduces `use_nvp=F` bit-for-bit, which is impossible: spec §3 keeps the moss row in the matrix, so the band solve carries one more row than the stock run, `dgbsv` takes a different pivot sequence, and the two diverge from the first solve. Run a `cprnc` against the `use_nvp=F` history as a **diagnostic** — agreement should degrade from roundoff, and gross divergence means something is wrong — but it is not a PASS/FAIL gate and must not be reported as one. The correctness claims for the skip paths are carried by the unit tests in Tasks 6, 7 and 8; see §10 coverage row 10.5.
- [ ] **Step 3:** Partial-cover closure: `frac_nvp=0.3` and `0.7`, winter-crossing run, all balance checks armed — zero balance failures.
- [ ] **Step 4:** ERS exact-restart with `use_nvp=T, dz_nvp>0`.
- [ ] **Step 5:** Merge rehearsal: `git worktree add /tmp/nvp_merge_rehearsal ctsm5.4.028_nvp && cd /tmp/nvp_merge_rehearsal && git merge --no-commit --no-ff <norway-nvp-ctsm remote>/main`; diff the conflict list against MERGE_NOTES "Intentional merge conflicts"; record; `git merge --abort`, remove the rehearsal worktree.
- [ ] **Step 5a — audit the "Spec §10 coverage" table.** Walk every row and confirm it is satisfied by what its evidence column names, rather than by what the row intends. **The branch is not done while any row is unsatisfied, and the audit does not pass while any row's Kind reads `(unassigned)`.** Row by kind: for each **Unit** row, the named test exists and its mutation evidence was recorded when it landed; for each **Suite entry** row, the named test is in `testlist_clm.xml`, has no leftover `ExpectedTestFails.xml` entry, and reported PASS; for each **Manual** row, the procedure was run and its result written down; for each **Standing** row, the condition held after *every* task, not merely the last. §10.2 is audited by diffing the branch against `ctsm5.4.028` for changes to `BalanceCheckMod`, the `sabg_lyr` `endrun` at `SurfaceRadiationMod.F90:846`, the `errsoi` thresholds and `BandDiagonalMod.F90:212` — no check may have been disabled or loosened anywhere along the way. Record the audit result in MERGE_NOTES beside the verification results.
- [ ] **Step 6: Commit MERGE_NOTES updates** → final review/approval gate.

**Testing changes and expectations.**

- **Suites.** This is the task that runs the full set rather than one that changes it. `aux_clm` and `fates` pass, every pre-existing test bit-for-bit against the previous baseline. Every NVP entry passes and compares b4b against the most recent baseline containing it, across `nvp`, `bigleaf_nvp` and `fates_nvp`.
- **Answer changes.** None. This task lands no source changes.
- **Tests added or changed.** None. Step 5a audits the §10 coverage table instead, and the branch is not done while any row is unsatisfied.
- **Expected fails.** None may remain. An `ExpectedTestFails.xml` entry surviving to this task is an unfinished task, not an accepted limitation — find which task owed its removal.
- **Baselines.** None generated here; this task consumes the baselines earlier tasks produced.
