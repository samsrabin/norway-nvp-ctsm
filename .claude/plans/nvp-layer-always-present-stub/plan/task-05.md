### Task 5: Snow layer lifecycle reindex (SnowHydrologyMod part 1)

Split into 5a-5c at Step 0 (originally 5a-5d; that 5d was merged into 5c once 5b's review showed every routine it covered writes a snow slot and so cannot stay stock past the last stopgap). A **new** 5d was added afterwards, at the user's request, for pFUnit coverage of the 5c reindex — it is test code, not a fifth slice of the reindex: the original single task was ~1,392 lines across eight
routines, and unlike every task before it, it **rewrites live arithmetic** rather than
adding guarded code. `CombineSnowLayers` (424 lines) and `DivideSnowLayers` (385) are
each larger than all of Task 4. Each sub-task below builds, tests, and commits on its
own, and gets its own two-stage review.

**Shared interfaces (all sub-tasks):**
- Consumes: `col%get_jtop_snow(c)`, `col%get_jbot_snow(c)`, `col%nvp_is_present(c)`, `col%nvp_is_empty(c)` (Task 2). `snl` keeps stock semantics — −(number of snow layers) — on every column.
- Produces: snow occupies `col%get_jtop_snow(c) : col%get_jbot_snow(c)` on all columns; geometry recursions anchored at `zi(c, col%get_jbot_snow(c))`; max snow layers `nlevsno-1` where the NVP slot exists.
- Apply the spec §2 idiom table. Every transformation must reduce to the stock expression when `jbot_sno == 0`, which is the whole bit-for-bit argument.

**Verification for sub-tasks 5a-5c**, in addition to the standard build check and unit tests: the **`clm_short`** suite against the `ctsm5.4.028` baseline, and for 5c the full **aux_clm** suite. Task 5d is test code and needs neither. This is the first task that can break bit-for-bit, and neither the build nor the unit tests can detect an answer change — aux_clm at Task 4 was the first thing that ever tested it.

> **The user runs the test suites. Never run `run_sys_tests`, `clm_short`, or `aux_clm` yourself, and never launch a suite in the background.** Finish the build check and unit tests, then **STOP** and hand the sub-task to the user for the suite run. Report the results only after the user provides them; do not predict, assume, or characterize a suite outcome that has not been reported.
