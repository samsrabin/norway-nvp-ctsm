### Task 5h: Lay down the moss slot through `NVPLayerInit` in the snow-geometry tests

**Dropped (user, 2026-12-02).** It complicated the snow-geometry tests for little gain. Its main benefit, unit coverage of `NVPLayerInit`, belongs in tests of that routine, which Task 16's audit calls for. The text below is kept as written and is not to be carried out.

**In brief.** The eight NVP tests in `test_SnowHydrology_initSnowLayers.pf` (four) and `test_SnowHydrology_divideSnowLayers.pf` (four) claim the moss slot by hand, copying the `jbot_sno`, `dz(c,0)`, `z(c,0)` and `zi(c,-1)` assignments `NVPLayerInit` makes. They then assert that the routine under test leaves that geometry as it went in, so if `NVPLayerInit`'s convention changed they would keep passing against a layout the model no longer produces. This task has them call `NVPLayerInit` and then apply only their deliberate departures from it, such as the off-midpoint moss node. Test-side only — no model code changes — so it cannot move answers and needs no suite run. Same shape as Task 5g: every test is green throughout, and both the writer and the reviewer mutate.

1. **`NVPLayerInit` reads global state.** It returns at once unless `use_nvp` (`clm_varctl`) is on, and takes the thickness and cover from `dz_nvp` and `frac_nvp` (`NVPParamsMod`). Each test that sets them must have `tearDown` reset them, or they leak into later tests in the same executable — including the stock tests, which must run with `use_nvp` off.
2. **This couples the tests to a routine the merge will change.** `ctsm5.4.028_nvp` at `103082a17` has no `NVPLayerInit` (its slot is driven by FATES through `UpdateNVPLayer`), so after the merge these tests depend on whatever the init becomes. Accepted (user, 2026-12-02).

**Files:** `src/biogeophys/test/SnowHydrology_test/test_SnowHydrology_{initSnowLayers,divideSnowLayers}.pf`; `src/biogeophys/CMakeLists.txt` (unit-test source list); the Global Constraints bullet on assigning `col%jbot_sno` directly.

**Out of scope (user, 2026-12-02):** the NVP tests in `zeroEmptySnowLayers`, `postPercolation`, `WaterState_test` and `TotalWaterAndHeat_test`. They set only `jbot_sno` from what `NVPLayerInit` does and overwrite slot 0 with their own values, so they would gain little.

- [ ] **Step 0: Plan review (orchestrator; do not delegate).** Read this task's text against the spec and the code it touches. **STOP** and put to the user: clarifying questions, problems foreseen, cleanup the task text needs, unmet dependencies. Known going in:
  - Whether `NVPLayerDynamicsMod` builds in the unit-test build. Its `NVPLayerRestart` uses `ncdio_pio` and `restUtilMod`, which have stubs there (`src/unit_test_stubs/main/ncdio_pio_fake.F90.in`, `src/unit_test_stubs/utils/restUtilMod_stub.F90.in`), but it has never been compiled in that build.
  - `test_SnowHydrology_initSnowLayers.pf` has a module-level `dz_nvp` parameter, which clashes with `NVPParamsMod`'s `dz_nvp` if the latter is use-associated by that name.
  - `NVPLayerInit` only claims istsoil/istcrop columns; confirm `setup_single_veg_patch` builds one.
  - Whether the stock twins also call `NVPLayerInit`, with `use_nvp` off, so each pair differs in `use_nvp` alone.
- [ ] **Step 1: Build list.** Add `NVPLayerDynamicsMod.F90` and `NVPParamsMod.F90` to the unit-test sources in `src/biogeophys/CMakeLists.txt`.
- [ ] **Step 2: `initSnowLayers`.** In the four `_nvp` tests, replace the hand-written slot claim and moss geometry with: `use_nvp` on, `dz_nvp` and `frac_nvp` set, `call NVPLayerInit(bounds)`, then the test's own departures (the off-midpoint `z(c,0)` where `moss_node_fraction` applies). `frac_nvp` is copied into `col%frac_nvp` and nothing under test reads it, but it is still set to a value other than 1 (spec §1.4). Keep the call after each depth helper's throwaway `InitSnowLayers` and before the fixture captures the moss geometry it asserts against.
- [ ] **Step 3: `divideSnowLayers`.** The same, inside `setupColumn`'s NVP path.
- [ ] **Step 4: `tearDown`** in both files resets `use_nvp`, `dz_nvp` and `frac_nvp` to their defaults.
- [ ] **Step 5: Mutation.** Existing mutations still redden the tests they did (re-run at least one `jbot`-site reversion per file). Then mutate `NVPLayerInit`'s geometry — e.g. `zi(c,-1) = 0._r8` — and show the NVP tests that depend on it now go red. That is the coupling this task exists for; before it, no such mutation could reach them. The reviewer chooses its own as well, per Task 5g.
- [ ] **Step 6: Global Constraints.** Rewrite the bullet that says to assign `col%jbot_sno` directly in the `.pf`: geometry tests claim the slot through `NVPLayerInit`; tests that only need the slot claimed may still set `jbot_sno` directly.
- [ ] **Step 7: Verify.** Build check and unit tests; the SnowHydrology executable's test count is unchanged (37). **No suite run** — say so in the hand-off.
- [ ] **Step 8: Commit.** One test-only commit for Steps 1–4 (the tests cannot build without Step 1), standalone and never amended; Step 6 is its own plan commit.

**Testing changes and expectations.**

- **Suites.** Not run, and none needed.
- **Answer changes.** None possible: no executable model code changes.
- **Tests added or changed.** Eight existing NVP unit tests change their setup; no test is added or removed.
- **Expected fails.** None.
- **Baselines.** No new baseline: no system test added or changed.
