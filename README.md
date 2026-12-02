# CTSM version for Hui's NVP work

This repository started life as a copy of the [ESCOMP/CTSM repo](https://github.com/ESCOMP/CTSM) with some changes intended to facilitate co-development of Hui Tang's non-vascular plant (NVP) model. `main` here branched from ctsm5.4.028. The `escomp-ctsm-master` branch is still there.

We are currently working on an initial implementation (track progress [here](https://samsrabin.github.io/norway-nvp-ctsm/nvp-layer-always-present-stub/)) where `use_nvp` turns on an NVP layer between snow and the soil surface. This NVP layer takes up one of the snow layers, although we may revisit that decision later. The NVP biology is stubbed out in this version, with the namelist prescribing constant NVP thickness, coverage, and transmissivity. 

We may end up merging this initial implementation into Hui's original [`ctsm5.4.028_nvp`](https://github.com/huitang-earth/ctsm/tree/ctsm5.4.028_nvp) branch, which would get us the biology. However, it's increasingly seeming a better idea to bring in the biology from there to here.
