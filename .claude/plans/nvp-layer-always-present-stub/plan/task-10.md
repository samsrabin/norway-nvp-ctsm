### Task 10: Ground temperature blends + surface humidity

**In brief.** Task 10 turns the ground temperature into a four-way blend over snow, moss, soil and surface water, using the same fraction call at every site, and does the same for surface specific humidity. Two things beyond that:

1. **Four blend sites plus cold start must agree.** `t_grnd`, `t_grnd0`, the `BiogeophysPreFluxCalcs` surface temperature, and the `HydrologyNoDrainage` blend all have to mean the same thing on an NVP column, and `TemperatureType%InitCold` must produce that same thing at cold start. That routine is shared with Task 7.
2. **Humidity must be gated on the layer existing, not on its fraction.** The moss retention curve supplies `qg`; a column with a nonzero moss fraction but no actual layer would otherwise read bone-dry.

**Files:**
- Modify: `src/biogeophys/SoilTemperatureMod.F90` (t_grnd, stock 548-568), `src/biogeophys/BiogeophysPreFluxCalcsMod.F90` (:334-341 + `tssbef` loop bounds :302-312), `src/biogeophys/SoilFluxesMod.F90` (t_grnd0 :175-181 — blend only; energy check is Task 11), `src/biogeophys/HydrologyNoDrainageMod.F90` (:555-570 blend; SNOWICE/SNOWLIQ loop bounds :442-499), `src/biogeophys/SurfaceHumidityMod.F90` (qg blend, their :~165-290)
- **Folded in from the Task 5c unassigned-sites sweep:**
  - `src/biogeophys/TemperatureType.F90:837` — `t_grnd_col(c) = t_soisno_col(c,snl(c)+1)` in `InitCold`, the cold-start counterpart of this task's `t_grnd` blends. Decide it consistently with them: whatever this task makes `t_grnd` mean on an NVP column, cold start must produce. **The routine is shared with Task 7**, which owns `:736` in it.
  - `src/biogeophys/BiogeophysPreFluxCalcsMod.F90:354` — the `h2osoi_liq(c,snl(c)+1) <= 0 .and. h2osoi_ice(c,snl(c)+1) > 0` test, just below the `:334-341` block this task already cites. Sweep the routine rather than the cited range.
  - **Not yours:** `src/biogeophys/HydrologyNoDrainageMod.F90:704` (`h2osno_top` from `snl(c)+1`) is in a file this task owns but is assigned to **Task 6** by domain — it is SNICAR input, the twin of `AerosolMod:621`. Leave it alone.

**Interfaces:**
- Consumes: `NVPEffectiveFractions`, `t_soisno(c,0)`, `NVPWaterRetentionCurve` (for `hr_nvp`), Task 4 `qg_nvp_col`.
- Produces: all four t_grnd-family blends as `frac_sno_eff*T(get_jtop_snow) + frac_nvp_eff*T(c,0) + frac_soil*T(c,1) + frac_h2osfc*t_h2osfc` — same fraction call, all sites; `qg`/`dqgdT` 4-way blend with `hr_nvp` (frozen guard `hr_nvp=1`).

- [ ] **Step 0: Plan review (orchestrator; do not delegate).** Read this task's text against the spec and the code it touches. **STOP** and put to the user: clarifying questions, problems foreseen, cleanup the task text needs, unmet dependencies. Write the resolutions into this plan file before dispatching the implementer.
- [ ] **Step 0a — write and commit this task's unit tests, before any of its implementation exists.** Dispatch the test-writing subagent (Execution Process step 3a). It writes the pFUnit coverage for what this task will land, **runs it**, and labels each test red-first or green-throughout: the green ones carry mutation evidence into the hand-off, the red ones carry the fact that they failed here. Standalone commit, never amended afterwards. The implementer that follows may not touch these files, and they must pass **unchanged** by the end of the task. If this task genuinely lands nothing a unit test can reach, say so explicitly and say why; silence is not a considered "none".

- [ ] **Step 1:** Update the three t_grnd/t_grnd0 sites + surface-T uses of `t_soisno(c,snl(c)+1)` in these files → `t_soisno(c, get_jtop_snow(c))` with the documented fallback: when `snl==0 .and. .not. nvp_is_present(c)`, the blend's moss term is zero (fractions handle it) and `get_jtop_snow` is never used as a mass-bearing index.
- [ ] **Step 2:** `SurfaceHumidityMod` [harvest] their `qg_nvp` (retention-curve humidity, frozen branch) with the **[fix]**: gate on `nvp_is_present(c)` (their gap: `frac_nvp>0` with no layer → bone-dry fraction).
- [ ] **Step 3:** Loop-bound sweeps in these files per the §2 idiom table (`tssbef`, SNOWICE/SNOWLIQ, `t_sno_mul_mss`).
- [ ] **Step 4: Run build check. Step 5: Commit** `git commit -am "4-way ground temperature and humidity blends"` → review/approval gate.

**Testing changes and expectations.**

- **Suites.** `aux_clm` and `fates` pass, every pre-existing test bit-for-bit against the previous baseline. The NVP-off ALP2 sentinels compare b4b. Every NVP-on entry remains an expected fail.
- **Answer changes.** None outside NVP columns — but this is the task where that claim is easiest to break. `frac_soil = max(0._r8, 1 - frac_sno_eff - frac_h2osfc - frac_nvp_eff)` is **not** algebraically identical to the stock `(1 - frac_sno_eff - frac_h2osfc)` wherever the stock quantity would go negative, because of the clamp. Substitute the centralized fraction only where it is provably identical, or keep the stock expression on `jbot_sno == 0` columns, and say in the hand-off which was done at each of the four call sites.
- **Tests added or changed.** No system tests. Unit tests only, for the blends this task lands.
- **Expected fails.** Unchanged; none retire here.
- **Baselines.** No new baseline: no system test was added or changed.
