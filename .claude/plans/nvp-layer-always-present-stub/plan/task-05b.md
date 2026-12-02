#### Task 5b: `CombineSnowLayers`

**Files:** `src/biogeophys/SnowHydrologyMod.F90` — `CombineSnowLayers` (stock :2083-2507; theirs :2171-2634, [harvest+fix])

- [x] **Step 0: Plan review — DONE.** Established against the code; no blocking questions. (a) **There are TWO `j`-outer, column-inner loops in this routine**, not one: the whole-pack accumulation at `:2326` (`do j = -nlevsno+1,0` / `do fc` / `if (j >= snl(c)+1)`) as well as the geometry recursion in Step 5. Neither can take a per-column bound — change the **guard** in both, to `j >= col%get_jtop_snow(c) .and. j <= col%get_jbot_snow(c)`. Step 4 below is worded as a bound change; it is a guard change. (b) **`[fix] (c)` requires no new code**: the aerosol merge already sits inside `if (j < 0)` alongside the `dz` merge, so changing that one guard to `j < jbot` excludes slot 0 structurally — there is no separate disposal path to write. (c) **`[fix] (b)` is provably correct, not a judgement call**: `qflx_sl_top_soil_col` has exactly one consumer in the whole tree, `snow_sinks` in `BalanceCheckMod:770,779,792`. It is bookkeeping for *snow lost this water at the bottom*, not a routing statement, so it must be booked whether the receiver is moss or soil — `h2osno_total` excludes the moss slot either way. (d) the receiver index is `j+1` in every case except `nvp_is_empty(c) .and. j == jbot`, where it must be soil layer 1: `j+1` would be the zero-thickness slot 0. Original notes: this is the `[fix]`-heaviest routine in the plan — four separate corrections to their branch — and the one where their single-layer combination bug lived; (b) **this sub-task removes the entry `endrun` that 5a placed here** (`col%nvp_layer_exists(c) .and. col%snl(c) < 0`). It exists only while this routine still assumes snow ends at slot 0.

- [x] **Step 1 — loop bounds and the landunit guard.** The vanishing-thin-layer loop becomes `do j = msn_old(c)+1+jbot, jbot` (equivalently `col%get_jtop_snow(c), col%get_jbot_snow(c)`, since `msn_old(c) = snl(c)`). The landunit guard `if (j < 0 .or. (ltype(l) == istsoil .or. urbpoi(l) .or. ltype(l) == istcrop))` becomes `j < jbot`: it means "not the bottom layer, or the landunit has something beneath to receive the water".

- [x] **Step 2 — the hand-off receiver, and the two `[fix]`es.** The stock receiver is `j+1`, which at `j == jbot` lands on soil layer 1 when `jbot == 0` and on the **moss slot** when `jbot == -1`. That is correct where `col%nvp_is_present(c)`. **[fix] (a):** where `col%nvp_is_empty(c)`, the water must pass through to soil layer 1 rather than into a zero-thickness layer — the spec §2 skip invariant. **[fix] (b):** `qflx_sl_top_soil_col` must be booked for the `j == jbot` dissolution in **all** cases; their branch never sets it under NVP, leaving a systematic `errh2osno` residual (audit §1b). It is zeroed at the top of the routine, so the booking is a pure addition.

- [x] **Step 3 — aerosols and the dz-merge guard. [fix] (c):** do not merge aerosol masses into slot 0; drop them, matching the disposal the whole-pack path already uses (spec §4d — their guard covers `dz` only, so aerosol mass strands in the moss slot). The dz-merge guard becomes `if (j < jbot)` and the bottom-neighbour test `else if (i == jbot)`.

- [x] **Step 4 — whole-pack disappearance.** The accumulation at `:2326` is `j`-outer and column-inner, so **change its guard**, not its bounds: `if (j >= col%get_jtop_snow(c) .and. j <= col%get_jbot_snow(c))`. That covers `zwice`/`zwliq`, `snow_depth`, and the inline `h2osno_total` sum together. Liquid goes to moss where `col%nvp_is_present(c)`, else to the stock target `h2osoi_liq(c,1)` for soil/crop/urban.

- [x] **Step 5 — geometry recursion.** **The loop bounds do not change.** The recursion is `j`-outer and column-inner:
```fortran
do j = 0, -nlevsno+1, -1
   do fc = 1, num_snowc
      c = filter_snowc(fc)
      if (j >= snl(c) + 1) then
```
so it cannot take a per-column bound, and with the `nlevsno-1` cap an NVP column's snow occupies `-nlevsno+1 .. -1`, already inside the existing range. Change only the **guard**, to `j >= col%get_jtop_snow(c) .and. j <= col%get_jbot_snow(c)`. The `zi(c,jbot)` anchor is already correct from `NVPLayerInit`. (An earlier draft of this plan proposed `do j = jbot, -nlevsno+1+jbot, -1`; that is unimplementable here.)

- [x] **Step 6 — do NOT port their `snl` fixups.** The stock entry guard `snl(c) < -1` and the `EXIT` at `snl(c) >= -1` are **already correct** under honest `snl`: `snl == -1` is a legal one-layer state. Their `snl == -1 → 0` fixups exist only to patch their `snl = −(N_snow+1)` convention and would be a bug here (spec §1.2).

- [x] **Step 7: Verify.** Build check and unit tests. Then **STOP**: the user runs `clm_short` and reports the result. Do not run it.
- [x] **Step 8: Commit** `git commit -am "Reindex CombineSnowLayers for the NVP slot"` → review/approval gate.
