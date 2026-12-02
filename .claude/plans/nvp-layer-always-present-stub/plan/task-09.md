### Task 9: Phase change (SoilTemperatureMod part 3)

**In brief.** Task 9 adds melt and freeze in the moss layer and reroutes the snow-versus-soil discriminators in `Phasechange` and `PhaseChangeH2osfc` so they key off the bottom snow index rather than a literal 0. The weighting must match whatever Task 8 settled as its single coupling rule. Two things beyond that:

1. **Moss phase change is accounted separately.** It uses plain `tfrz`, stays out of `qflx_snomelt`/`qflx_snofrz` but inside `xmf`, and moss ice is capped at pore capacity with the excess pushed onward.
2. **`PhaseChangeH2osfc`'s `snl == 0` branches are a trap.** They write slot 0 as a *newly created* snow layer. On an NVP column that must instead create the layer at the bottom snow index, or deposit into the moss where one is present — and must not overwrite moss temperature with the surface-water temperature.

**Files:**
- Modify: `src/biogeophys/SoilTemperatureMod.F90` — `Phasechange` (stock 1133-1540), `PhaseChangeH2osfc` (stock 904-1130)

**Interfaces:**
- Consumes: `fact(c,0)` (Task 7), `NVPEffectiveFractions`, `nvp_is_present`.
- Produces: NVP melt/freeze with plain-`tfrz` criterion, per-moss-area weighting consistent with Task 8; NVP excluded from `qflx_snomelt/snofrz` but in `xmf`; `t_nvp_col` sync; moss ice capped at pore capacity (`watsat_nvp*denice*dz(c,0)`) with excess pushed per spec §4a.

- [ ] **Step 0: Plan review (orchestrator; do not delegate).** Read this task's text against the spec and the code it touches. **STOP** and put to the user: clarifying questions, problems foreseen, cleanup the task text needs, unmet dependencies. Write the resolutions into this plan file before dispatching the implementer. Known going in: Step 1's weighting must be re-derived against whatever Task 8 Step 0 settled as the single weight rule — carry that derivation in verbatim rather than restating it. Step 3 trails off mid-reasoning ("else stock `(c,0)`-as-snow… careful:"); resolve it against the spec §6 orphan table first.
- [ ] **Step 0a — write and commit this task's unit tests, before any of its implementation exists.** Dispatch the test-writing subagent (Execution Process step 3a). It writes the pFUnit coverage for what this task will land, **runs it**, and labels each test red-first or green-throughout: the green ones carry mutation evidence into the hand-off, the red ones carry the fact that they failed here. Standalone commit, never amended afterwards. The implementer that follows may not touch these files, and they must pass **unchanged** by the end of the task. If this task genuinely lands nothing a unit test can reach, say so explicitly and say why; silence is not a considered "none".

- [ ] **Step 1 — `Phasechange` [harvest]** their buried (`snl<0`, :1490-1505) and exposed (`snl==0`, :1526-1550) NVP blocks, their `hm(c,0)`/T-correction weighting (:1658-1677, 1783-1893) re-derived against Task 8's single weight rule, their melt-flux exclusions (:1829-1843) and `t_nvp_col` re-sync (:1907-1913). All guarded `nvp_is_present` (empty moss: no mass, block skipped — [fix] explicit guard rather than relying on zero mass).
- [ ] **Step 2 — snow/soil boundary tests:** every `j < 1`/`j <= 0` snow-vs-soil discriminator in `Phasechange` becomes `j <= col%jbot_sno(c)` EXCEPT the new NVP-specific `j == 0` blocks (spec §2 idiom table). **Include the initialization guard at stock `SoilTemperatureMod.F90:1248`, `if (j >= snl(c)+1)`, which the earlier draft of this step did not name.** It is the write guard for `imelt(c,j)` at `:1251` and for `qflx_snomelt_lyr`/`qflx_snofrz_lyr` at `:1266-1267`, and on an NVP column it stops one slot short of the top snow layer. `imelt_col` has **no restart registration anywhere in the tree** and is read unconditionally by `SnowCompaction` at `SnowHydrologyMod.F90:2026`, inside the guard Task 5c reindexed — so a base run and a restarted run take different compaction branches for the top snow layer, with no crash and no balance failure. **This is the exact-restart gate: it presents only as a `COMPARE_base_rest` FAIL.** The same one-line fix also stops `qflx_snomelt_lyr`/`qflx_snofrz_lyr` reaching history as `spval` on that slot.
- [ ] **Step 3 — `PhaseChangeH2osfc` [harvest+fix]:** their `snl<0` reroutes to `(c,jbot)` = bottom snow ([harvest], re-expressed via `jbot_sno`); the `snl==0` branches ([fix], their gap): frozen-h2osfc ice deposits into moss when `nvp_is_present` (with the pore-capacity cap) else stock `(c,0)`-as-snow… careful: stock `snl==0` writes `h2osoi_ice(c,0)`/`t_soisno(c,0)` as the *newly created* snow slot — on NVP columns that must become `(c,jbot_sno)` creation or moss deposit per the spec §6 orphan table (moss when present). Do not overwrite moss temperature with `t_h2osfc` (spec §3 fix).
- [ ] **Step 4: Run build check.**
- [ ] **Step 5: Commit** `git commit -am "NVP phase change with consistent weighting and h2osfc rerouting"` → review/approval gate.

**Testing changes and expectations.**

- **Suites.** `aux_clm` and `fates` pass, every pre-existing test bit-for-bit against the previous baseline. The NVP-off ALP2 sentinels compare b4b. Every NVP-on entry remains an expected fail — this task makes exact restart *possible* by fixing the `Phasechange` initialization guard, but the NVP-on runs still cannot complete, so the `ERS` entry stays an expected fail until Task 11.
- **Answer changes.** None outside NVP columns.
- **Tests added or changed.** No system tests. Unit tests only, for the phase-change behaviour this task lands.
- **Expected fails.** Unchanged; none retire here.
- **Baselines.** No new baseline: no system test was added or changed.
