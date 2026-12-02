### Task 1: `use_nvp` namelist + `NVPParamsMod`

**Files:**
- Create: `src/biogeophys/NVPParamsMod.F90`
- Modify: `src/main/clm_varctl.F90` (**place `use_nvp` where the `ctsm5.4.028_nvp` branch has it: immediately after `use_fates_bgc`** — check their diff for the exact spot), `src/main/controlMod.F90` (namelist decl / broadcast / log at their branch's positions)
- Modify: `bld/namelist_files/namelist_definition_ctsm.xml`, `bld/namelist_files/namelist_defaults_ctsm.xml`, `bld/CLMBuildNamelist.pm`
- Modify: `src/biogeophys/WaterType.F90` (water-tracer guard — see Step 3)

**Interfaces:**
- Produces: `use_nvp` (logical, `clm_varctl`); module `NVPParamsMod` holding the parameters listed in Step 1. **No read routine in the module** — `nvp_inparm` is read in `controlMod`, mirroring their structure (Step 0 decision 4).
- Consumes: nothing.

- [x] **Step 0: Plan review — DONE.** Resolutions, all confirmed by the user, are folded into Steps 1–4 below: (1) the four Mualem–van Genuchten parameters are added, since Task 3's harvested retention-curve and conductivity functions need them; (2) `nvp_frac_min` is deliberately omitted — it is an activation threshold and the stub never activates; (3) the water-tracer guard moves to `WaterType%ReadNamelist`, the only scope where the flags exist; (4) `nvp_inparm` is read in `controlMod`, mirroring their structure, so `NVPParamsMod` is declarations only. Their `<their value>` literals were read off the harvest worktree and are now inline below.

- [x] **Step 1: Write `NVPParamsMod`.** Mirror the structure of `<worktree>/src/biogeophys/NVPParamsMod.F90` (blanket `public`, declarations only, no read routine). All values below were read from that file except the stub-only block. Keep their comments' unit annotations; drop their `[PORTED by Hui Tang: ...]` markers.

```fortran
module NVPParamsMod
  ! Parameters for the non-vascular plant (NVP) layer, read via the nvp_inparm
  ! namelist group in controlMod. Stub configuration: thickness/coverage/optics
  ! are namelist constants (FATES-prognostic in the ctsm5.4.028_nvp merge).
  use shr_kind_mod, only : r8 => shr_kind_r8
  implicit none
  public

  ! Evaporation resistance: rnvp = rnvp_min + rnvp_amp*(1 - satfrac)**rnvp_exp
  real(r8) :: rnvp_min      = 10.0_r8     ! resistance when saturated       [s m-1]
  real(r8) :: rnvp_amp      = 1000.0_r8   ! amplitude of increase when dry  [s m-1]
  real(r8) :: rnvp_exp      = 3.0_r8      ! exponent of dryness function    [-]
  real(r8) :: rnvp_ice      = 1500.0_r8   ! resistance when frozen          [s m-1]

  ! Hydraulic properties (Mualem-van Genuchten); consumed by Task 3's
  ! NVPWaterRetentionCurve / NVPHydraulicConductivity
  real(r8) :: ksat_nvp      = 1.0e-4_r8   ! saturated hydraulic conductivity [m s-1]
  real(r8) :: n_van_nvp     = 1.5_r8      ! van Genuchten shape parameter n  [-]
  real(r8) :: alpha_van_nvp = 0.01_r8     ! van Genuchten alpha              [cm-1]
  real(r8) :: watsat_nvp    = 0.85_r8     ! porosity                         [m3 m-3]
  real(r8) :: watres_nvp    = 0.05_r8     ! residual water content           [m3 m-3]

  ! Thermal properties of the dry NVP matrix (Farouki-style mixing)
  real(r8) :: thk_dry_nvp   = 0.05_r8     ! dry NVP thermal conductivity     [W m-1 K-1]
  real(r8) :: csol_nvp      = 0.58e6_r8   ! dry NVP volumetric heat capacity [J m-3 K-1]

  ! Stub-only (intentional merge conflict: theirs are FATES-driven)
  real(r8) :: dz_nvp                    = 0._r8    ! prescribed thickness (m); 0 = moss absent
  real(r8) :: frac_nvp                  = 0._r8    ! prescribed areal coverage        [0-1]
  real(r8) :: nvp_transmissivity        = 1._r8    ! SW fraction transmitted to soil  [0-1]
  real(r8) :: alb_nvp_vis               = 0.10_r8  ! NVP albedo, visible              [-]
  real(r8) :: alb_nvp_nir               = 0.25_r8  ! NVP albedo, near-infrared        [-]
  real(r8) :: nvp_coldstart_saturation  = 0.5_r8   ! cold-start pore saturation       [0-1]
end module
```
Deliberately **not** ported: their `nvp_frac_min` (activation threshold — the stub assigns `jbot_sno` statically and never activates). Add a MERGE_NOTES row. Note their `rnvp_ice` is declared but absent from their `nvp_inparm` group, i.e. unsettable on their branch; ours goes in the group (spec §7 treats registration as a fix).

- [x] **Step 2: Read `nvp_inparm` in `controlMod`**, mirroring their structure (`<worktree>/src/main/controlMod.F90`: `use NVPParamsMod` at :55, `namelist /nvp_inparm/` at :276, `shr_nl_find_group_name`/read/`endrun` at :406-410, broadcasts near :890). Ours declares every parameter from Step 1 in the group — including `rnvp_ice`, which theirs omits — and broadcasts each. Validity checks (spec §7), placed after the broadcasts and **wrapped in `if (use_nvp)`** so a stock run is untouched by parameters it never uses: `endrun` unless `dz_nvp >= 0._r8`; `endrun` if `dz_nvp == 0 .and. frac_nvp > 0`; `endrun` unless `0 <= frac_nvp <= 1`, `0 <= nvp_transmissivity <= 1`, `0 <= nvp_coldstart_saturation <= 1`. Plus a degeneracy check: `dz_nvp` must be **exactly** `0._r8` or `>= dz_nvp_min` (`1.e-6_r8`, a local parameter). Exact zero is the spec's first-class "no moss" value and downstream code reads `dz(c,0) > 0` as "moss present" and divides by it, so a denormal thickness must be rejected outright rather than admitted as a very thin layer.

- [x] **Step 3: `use_nvp` in clm_varctl + controlMod**, mirroring `use_excess_ice` exactly (declaration default `.false.`, namelist entry in `clm_inparm`, mpi_bcast, log print). **Water-tracer guard (spec §5) goes in `WaterType%ReadNamelist`, NOT `controlMod`.** The two flags are local variables of that subroutine ([WaterType.F90:441-442](/src/biogeophys/WaterType.F90#L441)), never module state, so `controlMod` cannot see them; `SetupTracerInfo` gives `num_tracers > 0` iff either is true. Immediately after the existing `shr_mpi_bcast` calls (~:475), add:

```fortran
if (use_nvp .and. (enable_water_isotopes .or. enable_water_tracer_consistency_checks)) then
   call endrun(msg='use_nvp does not support water tracers'//errMsg(sourcefile, __LINE__))
end if
```
`use_nvp` comes from `clm_varctl` (a leaf module — no circular dependency).

- [x] **Step 4: XML registration.** `namelist_definition_ctsm.xml`: an entry for `use_nvp` (group `clm_inparm`, logical) **at their branch's position** (theirs is at `<worktree>/bld/namelist_files/namelist_definition_ctsm.xml:951`; port only `use_nvp`, not their `use_nvp_undersnow` / `nvp_rad_model_ground` / `use_nvp_temp_for_patch_gas_params`), plus an entry for **every** `nvp_inparm` real from Step 1 (group `nvp_inparm`; descriptions from the Step 1 declarations). Note their branch never registered `nvp_inparm` at all — zero occurrences in their definition XML — so for the reals there is no their-branch position to mirror; registering them is our fix (spec §7). `namelist_defaults_ctsm.xml`: `use_nvp = .false.` at their position (theirs :643) and a default for each real, **identical to the Fortran defaults** (spec §7). `CLMBuildNamelist.pm`: `add_default` for `use_nvp` and for each `nvp_inparm` real (follow `setup_logic_water_tracers` at :3394 as the pattern for a small group); do NOT add a FATES restriction (spec §1.10 — intentional conflict; MERGE_NOTES row).

  Also add the **build-namelist-side twin of the Step 3 runtime guard**, so the incompatibility is caught before the run starts rather than at initialization: after the `use_nvp` and water-tracer defaults are set, `fatal_error` if `use_nvp` is true and either `enable_water_isotopes` or `enable_water_tracer_consistency_checks` is. Both are already handled in `setup_logic_water_tracers` (:3394-3402), so their values are available via `$nl->get_value`. The Fortran `endrun` stays as the backstop — a user can set the namelist by hand.

- [x] **Step 5: Verify.** Build check (`cd test-bld && qcmd -- ./case.build`), unit tests (`cd src && qcmd -- ../cime/scripts/fortran_unit_testing/run_tests.py --build-dir unit_tests.temp`; baseline is 59/59 passing), and — because this task touches the namelist — `bld/unit_testers/build-namelist_test.pl`, which is present. Expected: all pass; a run with `use_nvp` unset produces `lnd_in` identical to stock except the new `nvp_inparm` group at its default values.

- [x] **Step 6: Commit** `git add -A && git commit -m "Add use_nvp namelist infrastructure and NVPParamsMod"` — then the review/approval gate (Execution Process).
