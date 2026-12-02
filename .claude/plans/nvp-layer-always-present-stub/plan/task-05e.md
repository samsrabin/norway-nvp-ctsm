### Task 5e: Bedrock indexing fix from `adrianna-moss-grass-pft`

**In brief.** Task 5e is a catch-up commit, not development work. It cherry-picks one already-tested fix from the `adrianna-moss-grass-pft` branch — `44a424d03`, "Fix bedrock error (indexing FATES bc \"nlevdecomp\" variables)", resolving ESCOMP/CTSM#4159 — because `use_bedrock = .true.` is required at the ALP2 site and the FATES interface mis-indexes its `nlevdecomp` boundary-condition variables without it. Nothing on this branch depends on the fix until the ALP2 tests arrive at Task 7, which is why it lands here.

**This task is an explicit exception to the Execution Process.** No Step 0, no implementer subagent, no two-stage review. The change is already reviewed and tested on the branch it comes from, and re-reviewing a cherry-pick invites gratuitous divergence from it. The standing build check and unit-test run still apply.

**Files:** `src/utils/clmfates_interfaceMod.F90` (40 insertions, 34 deletions).

- [x] **Step 1: cherry-pick.** `git cherry-pick 44a424d03`. It applies cleanly to this branch with only line-offset shifts (verified 2026-08-27). Preserve the original authorship and the original message, including its `(cherry picked from commit ...)` trailer — do not reword it to this project's conventions.
- [x] **Step 2: build check and unit tests**, per the standing rule.

**Testing changes and expectations.**

- **Suites.** `aux_clm` and `fates` pass, every test bit-for-bit against the previous baseline. The `nvp` suites do not exist yet.
- **Answer changes.** None. The fix corrects indexing of the FATES `nlevdecomp` boundary-condition variables, reachable only with `use_bedrock = .true.` at a site whose bedrock depth truncates the decomposition column. No test in `ctsm5.4.028` exercises that combination, so the b4b result is itself the evidence for that claim — if any test moves, the premise was wrong.
- **Tests added or changed.** None.
- **Expected fails.** None.
- **Baselines.** No new baseline: no test added or changed.

**Two commits deliberately NOT brought in** (decided 2026-08-27). `2d62c1ef0` ("Guard against COMPILER=intel + MPILIB=mpi-serial at namelist-build time") and `90ef1c642` ("ch4nn-exception") stay off this branch. The guard aborts `CLMBuildNamelist` whenever `COMPILER=intel` and `MPILIB=mpi-serial` unless `ch4finundatedmapalgo = 'nn'`; in this checkout that variable has no namelist default and `CLMBuildNamelist.pm` never sets it, so the exception never applies by accident and the guard fires on every intel + mpi-serial case, CH4 on or off. That is 58 testlist rows across 22 distinct tests — 18 in `aux_clm`, all 18 of `aux_clm_mpi_serial`, plus `ctsm_sci`, `prealpha`, `matrixcn`, `fates`, `clm_pymods`, `subset_data`, `decomp_init` and `aux_cime_baselines` — failing at **SETUP**, since `case.setup` generates namelists in test mode (`cime/CIME/case/case_setup.py:501-506`). Seven of the 18 already carry expected-fail entries, but every one is a RUN entry and would not cover a SETUP failure. Nothing this branch tests needs the guard: the ALP2 testmod sets `ch4finundatedmapalgo = 'nn'` directly, which is what makes those tests work on intel with mpi-serial. The guard is a usability improvement for whoever else hits ESCOMP/CTSM#3798 and belongs upstream on its own schedule.
