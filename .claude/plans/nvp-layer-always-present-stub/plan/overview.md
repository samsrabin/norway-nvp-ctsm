# NVP Stub Implementation Plan (executes `spec.md`)

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **Spec:** `.claude/plans/nvp-layer-always-present-stub/spec.md` (the "design plan"; §-references below point there). This file is the task decomposition of that spec — the spec governs on any conflict.

**Goal:** A stub NVP (moss) layer at index 0 on istsoil/istcrop columns, on a new branch from the `ctsm5.4.028` tag, bit-for-bit with stock when `use_nvp=.false.`, conservation-exact when on, engineered to merge into `ctsm5.4.028_nvp`.

**Architecture:** Static per-column `jbot_sno` (0 or −1) + honest `snl`; NVP occupies matrix row −1 in the heat solve; centralized 4-way endmember fractions; constant namelist thickness/coverage/transmissivity; zero-thickness (`dz_nvp=0`) is first-class via the skip invariant. Code is harvested from the `ctsm5.4.028_nvp` worktree where the audit marked it sound, reimplemented where marked [fix].

**Tech Stack:** CTSM Fortran (F2003), CTSM build-namelist (Perl/XML), pFUnit unit tests, git worktrees.
