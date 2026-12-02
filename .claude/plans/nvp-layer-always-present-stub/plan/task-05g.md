### Task 5g: pFUnit coverage for the Task 5a reindex

**In brief.** Task 5g closes coverage holes that an audit of `InitSnowLayers` turned up on 2026-08-27. Task 5a substituted `jbot` at seven sites in that routine; three of them are reached by no test, and one carries a comment that misstates why its line exists. Tests plus one comment — no executable model code, so this task cannot move answers and needs no suite run. Same shape as Task 5d, against a different routine.

**This task runs the test-first process in reverse, deliberately.** The code under test landed in Task 5a and is believed correct, so there is no red-first track here at all: every test is green-throughout by construction and the writer is expected to see green. That drops the writer-before-implementer sequencing of Execution Process step 3a — there is no implementer — and with it the "committed red is the evidence" half of the Global Constraints bullet. What replaces it:

- **The writer still mutates.** Every assertion it lands comes with a mutation it has watched fail, reported in the hand-off. That is the standing green-throughout requirement and it is not relaxed here.
- **The reviewer mutates too, independently, and may not reuse the writer's mutations.** Task 5d shipped two cap tests that could not fail, and its own Step 7 mutation pass missed them, because the writer mutated the thing its tests were built around. A test that detects only the mutation its author had in mind reads as coverage without being coverage. The spec-compliance reviewer (Execution Process step 6) owns this: for each new test it chooses its own mutation, runs it, and reports what happened. A test that no reviewer-chosen mutation can redden is a finding.
- **A mutation counts only if it is two-sided: red on the NVP case, green on its stock complement.** One that reddens both is pinning shared arithmetic rather than the moss slot. This is Task 5d Step 7's rule, restated because it is what makes the complementary-pair discipline in these files worth anything.
- **Prefer reversion to `ctsm5.4.028` over invention.** Every site here is a `jbot` substitution, so `git show ctsm5.4.028:src/biogeophys/SnowHydrologyMod.F90` hands over the exact pre-change line. Reverting one is stronger than a synthetic mutation because it is the code that actually shipped, and on a stock column it is a no-op by construction — the green half of the bar, for free.

**Files:** `src/biogeophys/test/SnowHydrology_test/test_SnowHydrology_initSnowLayers.pf`; one comment in `src/biogeophys/SnowHydrologyMod.F90`. No new files, no `CMakeLists.txt` change.

**Names follow the two tests already in that file**, which were renamed on 2026-08-27 from `overfillPack_{stock,nvp}` to `overfillPack_unevenSplit_{stock,nvp}` precisely so this task's additions would have something to be parallel to — see `designing-unit-test-cases` for the rule and Global Constraints for the name set. Each new case is a `_stock` / `_nvp` pair named for the branch it takes. **Leave `test_initSnowLayers_depth0_snl` and `test_initSnowLayers_depth1_snl` alone**: both are stock `ctsm5.4.028` tests, so renaming them to match would be divergence from the merge target for no gain, and `depth0_snl`'s single weak assertion is a reason to add `emptyPack_stock` beside it rather than to edit it.

- [x] **Step 0: Plan review.** Re-run the audit against HEAD before anything is written. The line numbers below are from 2026-08-27, and the holes were established against `test_SnowHydrology_initSnowLayers.pf`, the only test file that checks what `InitSnowLayers` writes (`test_SnowHydrology_divideSnowLayers.pf` also calls it, but only to allocate `dzmin`/`dzmax_u`/`dzmax_l`) — confirm that is still so, that no later task has added coverage, and that the branch windows below still follow from `SnowHydrologySetControlForTesting`'s values.

- [x] **Step 1 — the comment fix (`SnowHydrologyMod.F90:3155-3157`).** It says the explicit `zi(c,0) = 0._r8` is there because "the slice above stops short of it when `jbot` is -1." The slice stops short of it on **every** column: on a stock column `jbot` is 0, so `zi(c,-nlevsno+0:jbot-1)` is `-nlevsno:-1`, where `ctsm5.4.028:3067` wrote `-nlevsno:0`. That line is what keeps the stock path b4b; the NVP slot is why the slice had to shrink, not why the line exists. Its own commit, separate from the test commit.

- [x] **Step 2 — the empty-pack branch on an NVP column (`:3150-3159`).** `test_initSnowLayers_emptyPack_{nvp,stock}`. The highest-value hole. This branch writes its own blanket slices, and none of them has ever run with `jbot == -1`, because every NVP column in the file overfills. Wanted: `jbot_sno = -1`, moss geometry laid down, `snow_depth < dzmin(1)`.
  - `snl` comes back 0, and `dz(c,-nlevsno+1:-1)`, `z` likewise, `zi(c,-nlevsno:-2)` are zeroed.
  - `dz(c,0)`, `z(c,0)` and `zi(c,-1)` **survive**. This is what the shrunk slices exist for, and reverting any one of them to its stock bound clobbers the moss.
  - **`zi(c,0)` has teeth only if setup gives it a non-zero value first.** Leave it at zero and the assertion compares zero to zero, no mutation can redden it, and the result reads as coverage — the Task 5d failure mode exactly. The branch `cycle`s before the geometry recursion, so `zi(c,0)` is written here and never read; the precedent for an unphysical fixture value is `moss_node_fraction` in this same file, and the justification is the same one — a physically consistent fixture is a fixed point of the code under test.
  - A stock complement, which is what makes the `zi(c,0)` assertion mean anything: the stock column is the one that line is b4b for.

- [x] **Step 3 — the even-split branch (`:3196-3197`).** `test_initSnowLayers_partialPack_evenSplit_{stock,nvp}`. Two `jbot`-indexed assignments with zero coverage on any column, so a substitution botched only in this branch is invisible today. Both overfill fixtures land in the `else` at `:3199-3200`, and must — see `overfill_factor`'s comment. Wanted: a depth that takes the even split **and** leaves the NVP layer count below the cap, which also gives the file its first NVP case where depth rather than the moss slot sets the count. At `nlevsno = 5` the window for `-snl = 3` with an even split is `sum(dzmax_u(1:2)) < snow_depth <= dzmax_u(1) + 2*dzmax_u(2)`, i.e. `(0.07, 0.12]`; its midpoint lays down `0.02 / 0.0375 / 0.0375` at slots `-2..0` stock and `-3..-1` with moss at 0. Derive the depth from `dzmax_u` the way `overfill_depth` does — do not name a literal.

- [x] **Step 4 — the single-layer assignment (`:3169`).** `test_initSnowLayers_singleLayer_{stock,nvp}`. One line, `dz(c,jbot) = snow_depth(c)`, executed by no test at all. On an NVP column a slip to `dz(c,0)` writes the snow depth straight into the moss thickness. Any depth in `[dzmin(1), dzmax_l(1)]`; cheapest of the three, and the pair is small.

- [x] **Step 4a — `overfillPack_unevenSplit_nvp`'s moss thickness.** The one edit to a test from before this task. Its `dz_nvp` of 0.02 equals `dzmax_u(1)`, the top snow layer it lays down, so `InitSnowLayers` writing that layer into the moss slot as well would leave the moss thickness unchanged and pass. Give it a `dz_nvp` that matches no thickness or depth the test lays down — the 0.045 the new NVP tests use.

- [x] **Step 5: Verify.** Build check and unit tests; the `SnowHydrology` binary grows. **No suite run** — everything here is test code except one comment, which cannot affect answers. Say so in the hand-off rather than leaving the user to work out whether `aux_clm` needs re-running.

- [x] **Step 6: Commit.** The comment fix in its own commit, then `git commit -am "Unit tests for the NVP snow pack creation reindex"`. The test commit is standalone and is never amended — a finding against it becomes a new commit, run before it is made, per `writing-tests-before-the-implementer`. No MERGE_NOTES row: their branch left `InitSnowLayers` unmodified, so the test file has no counterpart there and the comment is ours.

**Testing changes and expectations.**

- **Suites.** Not run, and none needed.
- **Answer changes.** None possible: no executable model code changes.
- **Tests added or changed.** Unit tests only, added to an existing `.pf`.
- **Expected fails.** None.
- **Baselines.** No new baseline: no system test added or changed.
