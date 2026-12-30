# Test driver: Turnip with fewer registers

Mesa 2648b2059f (the commit Turnip Gen8 V39 reports in Kart Native's logs), built for Android and the Adreno 740, with `fewer-registers.patch` from
[Evenwake](https://github.com/Royal-Leiru/evenwake) (Royal-Leiru; its driver changes are MIT, as Mesa): vertex and compute shaders with more than 8 registers live
are ordered to free some first, so more of them run at once. Evenwake measured Ocarina of Time's Hyrule Field at 27.6-27.7 fps before and 29.7-29.8 after on an AYN Thor;
two other places did not change. Nobody has measured Mario Kart World with it.

The workflow `turnip-lowreg.yml` (by hand) builds two zips: `lowreg`, and `plain` from the same commit without the patch, to tell the patch from the build.
Neither has V39's Adreno 8xx patches: these are for the Thor's Adreno 740 only.
