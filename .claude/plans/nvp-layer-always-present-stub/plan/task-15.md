### Task 15: History snow-field fill + SNO_* slices

**In brief.** Task 15 keeps the moss slot out of the ~~eight~~ 19 `levsno` history fields — `SNO_ABS`, `SNO_ABS_ICE`, `SNO_T`, `SNO_T_ICE`, `SNO_TK`, `SNO_TK_ICE`, `SNO_Z` and `SNO_Z_ICE`, *plus the eleven that list missed, all filled by `hist_set_snow_field_2d` too: `SNO_LIQH2O`, `SNO_ICE`, `SNO_EXISTENCE`, `SNO_BW`, `SNO_BW_ICE`, `SNO_GS`, `SNO_GS_ICE`, `SNO_MELT`, `SNO_MELT_ICE`, `SNO_FRZ`, and `SNO_FRZ_ICE`*. The bottom-justification in `hist_set_snow_field_2d` ends at `jbot_sno` instead of 0, and `num_snow_layers` is already honest. The one open question is whether excluding it in the fill is sufficient or the field slices need their bounds changed too — decide by reading the fill rather than by inspecting the registrations.

**Files:**
- Modify: `src/main/histFileMod.F90` (`hist_set_snow_field_2d` :2209-2300) **and nothing else.**

**Do not touch the ~~eight~~ 19 `SNO_` field registrations.** An earlier draft of this line left that open ("plus the registrations if their slices need bound changes"); the answer is settled and it is no. Their slices are `(:, -nlevsno+1:0)` literals, and narrowing them to `(:, -nlevsno+1:-1)` would shrink the `levsno` dimension **for every column in every configuration, `use_nvp = .false.` included**, so every existing baseline would fail on shape. The fix belongs entirely in the fill, because the bottom-justification is per-column and keys on `col%jbot_sno(c)`.

- [ ] **Step 0: Plan review (orchestrator; do not delegate).** Read this task's text against the spec and the code it touches. **STOP** and put to the user: clarifying questions, problems foreseen, cleanup the task text needs, unmet dependencies. Write the resolutions into this plan file before dispatching the implementer.
- [ ] **Step 0a — write and commit this task's unit tests, before any of its implementation exists.** Dispatch the test-writing subagent (Execution Process step 3a). It writes the pFUnit coverage for what this task will land, **runs it**, and labels each test red-first or green-throughout: the green ones carry mutation evidence into the hand-off, the red ones carry the fact that they failed here. Standalone commit, never amended afterwards. The implementer that follows may not touch these files, and they must pass **unchanged** by the end of the task. If this task genuinely lands nothing a unit test can reach, say so explicitly and say why; silence is not a considered "none".

- [ ] **Step 1:** `hist_set_snow_field_2d`: the change is one term at `:2288` — `field_out(point, level) = field_in(point, level + num_nonexistent_layers + col%jbot_sno(c))`, leaving `num_snow_layers = abs(snl(c))` and `num_nonexistent_layers` alone. That reduces to the stock expression term for term at `jbot_sno == 0`. Do not restructure `num_nonexistent_layers` itself; it is on the stock path. Verify no `SNO_*` field can expose slot 0 on an NVP column.
- [ ] **Step 2: Run build check. Step 3: Commit** `git commit -am "Exclude NVP slot from snow history fields"` → review/approval gate.

**Testing changes and expectations.**

- **Suites.** `aux_clm` and `fates` pass, every pre-existing test bit-for-bit against the previous baseline. All NVP entries pass and compare against the most recent baseline containing them.
- **Answer changes.** **History output changes on NVP columns**, deliberately: the ~~eight~~ 19 `levsno` fields stop reporting the moss slot as the bottom snow layer and start reporting the true snow pack. Pre-existing tests are untouched — the fill keys on `col%jbot_sno(c)`, which is 0 everywhere with NVP off, and **no field's dimension changes**, since the registrations are not touched. That last point is what protects every existing baseline; if a `levsno` dimension moves, Step 1 was done wrong.
- **Tests added or changed.** No system tests. Unit tests only, for the bottom-justification change.
- **Expected fails.** None outstanding.
- **Baselines.** **A complete new baseline is required** — NVP-on history content changes. This holds only because the `clm/Nvp` testmod requests these fields (Task 7 Step 5b); all ~~eight~~ 19 are `default='inactive'`, so without that line this task would change nothing observable in any test and there would be nothing to baseline.
