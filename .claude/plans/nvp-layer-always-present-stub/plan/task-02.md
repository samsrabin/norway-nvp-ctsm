### Task 2: ColumnType members and query functions

**Files:**
- Modify: `src/main/ColumnType.F90` (members ~line 60-80 to match their layout; alloc/dealloc in `Init`/`Clean` ~line 137/…)

**Interfaces:**
- Produces (used by every later task):
  - `col%jbot_sno(begc:endc)` integer, init `0`
  - `col%nvp_layer_active(begc:endc)` logical, init `.false.`
  - `col%dz_nvp(begc:endc)` real(r8), init `0._r8`
  - `col%frac_nvp(begc:endc)` real(r8), init `0._r8`
  - Five `pure` **type-bound** functions on `column_type`, each taking `(this, c)` — called as `col%<name>(c)`, see Global Constraints for why type-bound:
    - `col%get_jtop_snow(c)` — `snl(c) + 1 + jbot_sno(c)`
    - `col%get_jbot_snow(c)` — `jbot_sno(c)`; pairs with the above so snow loops never touch the raw component
    - `col%nvp_layer_exists(c)` — `jbot_sno(c) == -1`
    - `col%nvp_is_present(c)` — slot exists **and** `dz(c,0) > 0._r8`, via a nested `if` so `dz(c,0)` is never read off an NVP column
    - `col%nvp_is_empty(c)` — `nvp_layer_exists(c) .and. .not. nvp_is_present(c)`

- [x] **Step 0: Plan review — DONE.** Resolutions, confirmed by the user, folded into Steps 1-2: (1) `nvp_is_present` is written as a nested `if` on `jbot_sno`, never as `.and.`, so the `col%dz(c,0)` read is structurally unreachable on non-NVP columns — Fortran does not guarantee `.and.` short-circuits and `dz` is NaN-initialized until `ZeroEmptySnowLayers` has run, so the naive form compares against NaN during init and trips Intel floating-invalid in DEBUG builds; (2) the four functions stay `pure`, which rules out `SHR_ASSERT_ALL_FL` inside them — accepted, since DEBUG builds already bounds-check the underlying array accesses. Context: our `ColumnType` is `save`/`private` with `col` a public module target (:108) and `contains` at :111, so the functions are public module procedures reading the global `col` and need explicit `public ::` declarations.

- [x] **Step 1:** Read their `<worktree>/src/main/ColumnType.F90` diff (`git diff ctsm5.4.028..HEAD -- src/main/ColumnType.F90` in the worktree) and add the four members with identical names, at their position (immediately after `snl`, before `dz`), and the matching `allocate`/`deallocate` lines in `Init`/`Clean` at their positions, with the allocation defaults above. Keep concrete defaults — a consistency check catches failure-to-set at init (Task 3). **Write our own declaration comments; do not port theirs.** Theirs carry `[PORTED by Hui Tang: ...]` markers and assert FATES semantics that are false here ("aggregated from FATES bc_out", "Updated each FATES dynamics timestep in ... wrap_update_hlmfates_dyn", "Consumed by NVPLayerDynamicsMod%UpdateNVPLayer") — our stub assigns these statically at init and has no `UpdateNVPLayer`. That guarantees a conflict on those comment lines; add a MERGE_NOTES row. Note `nvp_layer_active` is redundant with `jbot_sno == -1` and is write-only in our stub, carried solely so their code merges (spec §1.1) — do not make anything read it.

- [x] **Step 2:** Add the four functions as `pure` public module procedures (after `contains`, reading the global `col`; the module defaults to `private`, so each needs an explicit `public ::`). `get_jtop_snow`'s comment must state (spec §2): "When snl==0 on an NVP column this returns 0 (the NVP index) — callers wanting a surface layer with actual mass must fall back to soil layer 1 when .not. nvp_is_present(c)."

  **`nvp_is_present` must not read `col%dz(c,0)` on non-NVP columns.** Fortran does not guarantee `.and.` short-circuits, and `col%dz` is NaN-initialized at allocation and only zeroed once `ZeroEmptySnowLayers` runs, so the naive `nvp_layer_exists(c) .and. col%dz(c,0) > 0._r8` can compare against NaN during initialization — the Intel floating-invalid class the spec blames for their expected-fails. Write it so the `dz` read is structurally unreachable unless the slot exists:

```fortran
pure function nvp_is_present(c) result(present)
  ! Moss physically present: the slot exists AND holds a layer of nonzero
  ! thickness. dz(c,0) is only read where the slot exists -- elsewhere it is
  ! snow storage and may be NaN before the first ZeroEmptySnowLayers call.
  integer, intent(in) :: c
  logical :: present
  present = .false.
  if (nvp_layer_exists(c)) then
     present = (col%dz(c,0) > 0._r8)
  end if
end function nvp_is_present
```
  `nvp_is_empty` derives from these two and so inherits the same protection.

- [x] **Step 3: Run build check.** Expected: compiles; nothing consumes the members yet.

- [x] **Step 4: Commit** `git commit -am "Add NVP column members and index/presence query functions"` → review/approval gate.
