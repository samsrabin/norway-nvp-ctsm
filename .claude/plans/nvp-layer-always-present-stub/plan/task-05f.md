### Task 5f: `ccs_config` and `cdeps` pointers for the ALP2 grid

**In brief.** Task 5f moves two submodule pointers to match `ctsm5.4.028_nvp`: `ccs_config` to `b6387972b`, which is what defines the `1x1_ALP2` grid, and `cdeps` to `42f9a6b06`. No Fortran, no testmods, no testlist entries — those land at Task 7, which is where the cold-start fix makes NVP actually runnable at that site.

**Both pointers match the merge target, deliberately.** `ctsm5.4.028_nvp` pins exactly these two commits in both `.gitmodules` and its gitlinks (verified 2026-08-27), and matching them is what keeps the eventual merge clean. That is the governing reason, and it outranks the CTSM-side objections below — which are recorded so that a later failure is diagnosable rather than mysterious:

- `ccs_config` `b6387972b` is one commit and a clean fast-forward from `ccs_config_cesm1.0.77`, the tag pinned today. It adds 11 lines across two files: a lat/lon point (60.8231 N, 7.27596 E) and a grid alias, in the same shape as every other `1x1_*` site. Low risk. It is on no upstream branch, which is why the `url` moves to the `samsrabin` fork.
- `cdeps` `42f9a6b06` is one commit ahead of `cdeps1.0.93`. It rewrites the **shared** `CLM_USRDAT.$CLM_USRDAT_NAME` datm stream into three split streams (`.Solar`, `.Precip`, `.TPQW`), changes the forcing-file pattern from `%ym.nc` to `clm1pt_${CLM_USRDAT_NAME}_%ym.nc`, swaps `FSDS Faxa_swdn` for split `SWDIFDS_RAD`/`SWDIRS_RAD`, and drops `ZBOT Sa_z`. The ALP2 compset is `DATM%GSWP3v1` and uses none of it. Existing `CLM_USRDAT` forcing on disk is named `1999-01.nc`, which the new pattern would not match. Its one behaviourally safe piece is the Fortran change, a pure `associated()` guard that leaves GSWP3 untouched.

**Match `ctsm5.4.028_nvp`'s pinned commits, but not its `.gitmodules` field layout** (revised 2026-08-28, after a first pass had mirrored it). That branch parks the `cdeps` fork URL in `fxDONOTUSEurl` while `url` stays upstream — the reverse of what it does for `ccs_config`, and it means a fresh clone cannot fetch `42f9a6b06` from `url` at all. Mirroring that was the original instruction here, on the premise that any divergence costs merge cleanliness. It does not: a test merge of the two `.gitmodules` against the merge base produces exactly one conflict, `cdeps`'s `url`, which resolves in our favour. So both submodules take the normal shape on this branch — fork in `url`, upstream in `fxDONOTUSEurl`. MERGE_NOTES records the divergence together with the one line that merges silently and needs fixing by hand.

**The `.gitmodules` `fxtag` and the gitlink must move in the same commit.** `git commit` updates only the gitlink. Verify before committing that these print the same hash, for each submodule:

```
git ls-tree HEAD ccs_config          # and: components/cdeps
git config -f .gitmodules submodule.ccs_config.fxtag
```

**Files:** `.gitmodules`; the gitlinks for `ccs_config` and `components/cdeps`; MERGE_NOTES.

- [x] **Step 1:** Move both pointers and both `fxtag`s, and set `submodule.ccs_config.url` to the fork. One commit.
- [x] **Step 2:** Verify `fxtag` and gitlink agree for both submodules, then confirm `./cime/scripts/query_testlists` still parses `testlist_clm.xml`.
- [x] **Step 3: build check**, per the standing rule.

**Testing changes and expectations.**

- **Suites.** `aux_clm` and `fates` pass, every test bit-for-bit against the previous baseline. The `nvp` suites do not exist yet.
- **Answer changes.** None expected. **If any test does move, the `cdeps` bump is the first thing to check**, and the 18 intel + mpi-serial `CLM_USRDAT`/1PT tests are where to look first — the stream rewrite above is the mechanism. Deliberately **no `ExpectedTestFails.xml` entries in advance**: a speculative entry would mask exactly the signal we want from this run.
- **Tests added or changed.** None.
- **Expected fails.** None.
- **Baselines.** No new baseline: no test added or changed.
