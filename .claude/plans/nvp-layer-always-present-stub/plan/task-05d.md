#### Task 5d: pFUnit coverage for the Task 5c reindex

Tests only, plus **one** line of model code the user has explicitly approved (see Step 1) — so
this sub-task cannot change answers and does not need a suite run. It exists because
`DivideSnowLayers` is the second-largest rewrite in the plan and had **zero** coverage, and
because Tasks 6-15 will keep editing every routine 5c touched.

**Files:** `src/biogeophys/SnowHydrologyMod.F90` (one `public ::` line); new
`src/biogeophys/test/SnowHydrology_test/test_SnowHydrology_{divideSnowLayers,zeroEmptySnowLayers,postPercolation}.pf`
plus their three lines in that directory's `CMakeLists.txt`; new
`src/biogeophys/test/WaterState_test/` (test file + `CMakeLists.txt` + one
`add_subdirectory` line in `src/biogeophys/test/CMakeLists.txt`); and additions to the
existing `src/biogeophys/test/TotalWaterAndHeat_test/test_total_water_and_heat.pf`.

**The harness facts this task established** — the water-type factory ordering, hand-allocating `temperature_type`/`aerosol_type`, the `nlevsno` and `dzmin`/`dzmax` setup traps, and the pFUnit authoring limits — **are now carried by the `ctsm-unit-tests` skill**, except the `dzmin`/`dzmax` trap, which stayed in Global Constraints as NVP-specific.

- [x] **Step 0: Plan review — DONE.** Both open items closed, and two setup traps established empirically so the implementer does not lose a cycle to each:
  - **(a) The type reachability holds.** `waterstatebulk_type` extends `waterstate_type` (`WaterStateBulkType.F90:26`) and `waterdiagnosticbulk_type` extends `waterdiagnostic_type` (`WaterDiagnosticBulkType.F90:37`), and both are `public` pointer members of `water_type` (`WaterType.F90:142-143`). So `water_inst%waterstatebulk_inst%CalculateTotalH2osno(...)` binds, and `waterdiagnosticbulk_inst` satisfies the `class(waterdiagnostic_type)` dummy.
  - **(b) `ComputeHeatNonLake` stays out** — the user scoped this task to the five assessed candidates, and it was not among them.
  - **The build-environment facts this review established** — no `NDEBUG`, `-fpe0` trapping zero denominators, `-check bounds` changing what a failed mutation looks like — **and the water-factory call ordering are now carried by the `ctsm-unit-tests` skill.** The consequence that matters here: `CheckSnowConsistency` really does run from inside `CalculateTotalH2osno` under test, so Step 2's third case is genuine coverage of it rather than a hopeful claim.

- [x] **Step 1 — the one model-code line ([user-approved]).** `PostPercolation_AdjustLayerThicknesses` is private and takes nothing but plain arrays, which makes it the cheapest routine in Task 5c to test and the only one blocked from being tested at all. Add it to the existing block in `SnowHydrologyMod.F90` headed `! The following are public just for the sake of unit testing:`, alongside `SnowCappingExcess` and `SnowHydrologySetControlForTesting`. **This is the entire model-code footprint of Task 5d** — the user approved it explicitly; it is not scope creep, and it has no runtime effect.

- [x] **Step 2 — `CalculateTotalH2osno` (new `WaterState_test` directory).** Cases, each with the moss slot and the true top snow layer holding *distinctive* values so an off-by-one cannot pass:
  - `jbot_sno = 0`, `snl = -3`: total is `h2osno_no_layers` plus slots `-2..0`. Locks stock.
  - `jbot_sno = -1`, `snl = -3`: total must **include** slot `-3` and **exclude** slot 0. This is the assertion the whole reindex exists for.
  - `jbot_sno = -1`, `snl = 0` (snow-free NVP column with cold-start moss water): total is `h2osno_no_layers` alone.
  - **The third case doubles as the `CheckSnowConsistency` test.** `CalculateTotalH2osno` calls it under `#ifndef NDEBUG`, and before Task 5c Step 4 it scanned to slot 0 and would `endrun` on exactly this column. Its *passing* is the evidence — but that only holds if the unit-test build is a debug build. **Verify that, do not assume it**; if `NDEBUG` is defined, say so and drop the claim rather than leaving a comment asserting coverage that does not exist.

- [x] **Step 3 — `ZeroEmptySnowLayers` (new `.pf`).** The routine 5c's Step 0 called the geometry destroyer:
  - `snl == 0`, `jbot == -1`, moss geometry and water set: `dz(c,0)`, `z(c,0)`, `zi(c,-1)`, `h2osoi_liq/ice(c,0)` and `t_soisno(c,0)` must all **survive**, while `-nlevsno+1 .. -1` are zeroed.
  - `snl == 0`, `jbot == 0`: everything `-nlevsno+1 .. 0` zeroed. Locks stock.
  - `snl = -2`, `jbot = -1`: slots above the pack zeroed; snow slots and moss untouched.
  - Full pack, `snl = -(nlevsno-1)`, `jbot = -1`: nothing zeroed, and `zi(c,-nlevsno)` specifically untouched.

- [x] **Step 4 — `DivideSnowLayers` (new `.pf`).** Highest-value test in this sub-task:
  - **Round trip, no subdivision:** `snl = -3`, `jbot = -1`, all layers below `dzmax_u`/`dzmax_l`. Every `dz`, `h2osoi_ice/liq`, `t_soisno`, aerosol mass and `snw_rds` must come back **unchanged**, and `snl` must still be `-3`. This is the sharpest test of the staging/un-staging map pair, and it is the cheapest — the plan text for Step 1 of 5c was itself wrong about the un-staging map, so this is the site with a demonstrated authoring hazard.
  - **Subdivision:** `snl = -1`, `jbot = -1`, bottom layer over `dzmax_l(1)`. Assert `snl == -2`, mass conserved (ice and liquid summed over the pack), `dz(c,0)` untouched, `zi(c,-1)` still `-dz_nvp`, and the recursion closing: `zi(c,j) - dz(c,j) == zi(c,j-1)` across the pack.
  - **The cap:** `snl = -(nlevsno-1)`, `jbot = -1`, bottom layer over threshold. `snl` must **not** grow past `-(nlevsno-1)`. This is the bounds-safety invariant — without it the geometry recursion writes below the start of `zi` — so it is the single most important assertion here.
  - A `jbot = 0` mirror of the round-trip and cap cases, locking stock.

- [x] **Step 5 — `PostPercolation_AdjustLayerThicknesses` (new `.pf`).** All-array dummies, so no factory needed at all — build the arrays directly. `snl = -3`, `jbot = -1`: a snow layer whose water exceeds its `dz` grows; **`dz(c,0)` does not change even when the moss slot's water would imply a larger thickness**. Plus a `jbot = 0` mirror.

- [x] **Step 6 — `ComputeLiqIceMassNonLake` (append to `test_total_water_and_heat.pf`).** Orientation, for you and not for the file: that file currently tests only the pure helpers (`LiquidWaterHeat`, `AdjustDeltaHeatForDeltaLiq`), so no `Compute*` routine there has a setup you can copy — expect to write the `water_type` scaffolding from the factory yourself. **Do not put any of that in the test file**; a comment about what the file does not cover is narration, and it goes stale the moment someone adds coverage. `snl = -3`, `jbot = -1`: the total must include **both** the top snow layer at `-3` and the moss slot at 0 (5c deliberately left the upper bound at 0 — see its Step 6). Plus a `jbot = 0` mirror.

- [x] **Step 7 — mutation-test every new assertion.** A test written against code that already works proves nothing until you have seen it fail. For each new test: revert the corresponding Task 5c change in the working tree, confirm **that specific assertion** fails and that the `jbot = 0` cases still pass, then restore. Report which assertion caught which reversion. This is how `test_initSnowLayers_overfillPack_unevenSplit_nvp` was validated in Task 5a, and it is not optional — a test that passes against both the fixed and the broken code is worse than no test, because it reads as coverage.

- [x] **Step 8: Verify.** Build check and unit tests. The `SnowHydrology` binary grows from 17 tests; the new `WaterState` binary appears; total rises above 59. **No suite run is needed** — everything here is test code except one `public ::` declaration, which cannot affect answers. Say so when handing off rather than leaving the user to decide whether to re-run `aux_clm`.
- [x] **Step 9: Commit** `git commit -am "Unit tests for the NVP snow lifecycle reindex"` → review/approval gate. No MERGE_NOTES row is needed for the test files (their branch has no counterpart), but the `public ::` line needs one.

**Findings from the implementation, recorded because they correct earlier text or cost a debugging cycle:**
- **Step 1 was not literally one line.** `PostPercolation_AdjustLayerThicknesses` was already named in the module's `private ::` block, and declaring it `public` while that stood is a duplicate-attribute compile error. Net footprint is +1 `public` / −1 `private`, which is still the whole model-code change.
- **The cap mutation does not abort on bounds**, contrary to this task's Step 0 note and to Task 5c Step 1's earlier wording. Both are corrected in place; see Task 5c Step 1 for where the out-of-bounds access actually lives.
- **`dzmin` / `dzmax_u` / `dzmax_l` are allocated inside `InitSnowLayers`, not by `SnowHydrologySetControlForTesting`**, which only sets the scalar namelist values. Tests needing them call `InitSnowLayers` with zero snow depth as the allocator and free them with `SnowHydrologyClean()` in `tearDown`.
- **Two cap tests could not fail, and Step 7 did not catch it.** `divide_packLimit_stock` (then named `divide_capsAtNlevsno_stock`) started from an already-full stock pack, so the `do while` cap gated nothing and `dzmax_l(nlevsno)` is `huge` — `msno` came out 5 for every cap value from `k<1` to `k<6`. The NVP cap test had the mirror-image hole: starting at capacity, it was identical for caps `k<1`..`k<4`, so an over-strict `merge(2,0,...)` was invisible. Both are now **growth** cases, and each was mutation-tested against the mutation it exists to detect (unconditional cap for the stock mirror, `merge(2,0,...)` for the NVP one). The lesson — mutate what the *mirror* is blind to, and prefer growth cases over saturation cases when the property is a limit — is carried into Task 16 Step 0.
- **`PostPercolation_AdjustLayerThicknesses`'s `snl` dummy is dead** after Task 5c — the body reads `col%get_jtop_snow(c)`/`col%get_jbot_snow(c)` and never touches it. Left in place here (out of scope); worth deleting when a later task next edits that routine, together with the now-unused `associate` entries Task 5c's reviews noted.
