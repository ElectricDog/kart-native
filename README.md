# Kart Native

A fork of [Banana Native](https://git.eden-emu.dev/Wick3dPhant0m/BananaNative) that runs only **Mario Kart World 1.8.0**, tuned for the **AYN Thor Max** (Snapdragon 8 Gen 2, Adreno 740, 16 GB).

It installs as its own app beside Banana Native and does not replace it. Like Banana Native, it contains no game files, keys or firmware: you need your own dump of the game, made from your own console.

Work in progress. On a Thor Max with Turnip Gen8 V39 at Phone 720p, cap 60, the default settings (Render straight to memory, Skip water and tyre-trail effects, Faster texture binding) ran races at 59.9 fps median in two runs, dipping to 57-59 in the busiest scenes. 1080p is GPU-bound at about 43-45 fps on this chip.

## What it changes

- **Mario Kart World only**, app ID `dev.nxnative.android.kart`, named "Kart Native": installs beside Banana Native.
- **Thor Max defaults** (a player's own choice in Game settings still wins):
  - Game resolution **Phone 720p** (handheld scale 2): about a third more fps than 1080p in Banana Native's measurements.
  - **Turnip** instead of the Thor's Qualcomm driver, which crashes in this game.
  - **Frame rate cap 60**, Hold 60 fps off (the game keeps full speed; turn Hold 60 on if you prefer steady frames that slow the game a little).
- **Ordered tree culling (experimental, off)**: Game settings > Ordered tree culling. Ported from nx2android's Mario Kart fork: it fixes trees that vanish for one frame now and then on Adreno.
- **Automatic core placement**: the renderer's two busiest threads go to the Thor's fastest cores (no setting needed; up from about 36 to 56 fps in races).
- **Mesh look-ahead past render target changes** (`DM_VK_MESH_EMU_RT=1`, testing only): fewer mesh batches, but measured about 2 fps slower on the Thor, so it is off and not in Game settings.
- **Faster texture binding (experimental, off)**: Game settings > Faster texture binding. Reuses each texture's descriptor from earlier draws, a CPU saving on every frame.
- **Upstream CPU fix (always on):** Banana Native's `class_note` fix, found on a Thor running Mario Kart World: a lookup table filled up and then cost about a quarter of the renderer thread's CPU time.
- **Turnip render mode (experimental, off):** Game settings > Render straight to memory (skips the extra geometry pass tiled rendering needs; back in 0.1.12, not yet measured in a race) and Pick render mode by timing. Turnip only, next start.
- **Lighter GPU barriers (experimental, off):** Game settings > Lighter GPU barriers, ported from Banana Native.
- **Frame generation fixes from Banana Native (0.1.10):** generated frames keep the game's colours (this game's picture is sRGB, so they came out darker), no black bands on Turnip, and steadier pacing. With Frame rate cap 30 the game still runs at full speed, so cap 30 plus Frame generation x2 shows 60 even frames.
- **Skip water and tyre-trail effects (off)**: Game settings. Skips the game's mesh-shader effects (some water surfaces, water effects, tyre trails), an idea from D2N, where it cut GPU time about 14% on a Retroid Pocket 5. Next start.
- **Limit texture memory (on)**: Game settings. Keeps at most about 2.5 GB of textures loaded, so a long session (a Grand Prix ran the Thor out of memory after 10 minutes) stays within the device's memory. Next start.
- **Per-dispatch GPU timing** for testing: `DM_VK_GPUPROF_DISP=1` with `DM_VK_GPUPROF=50` times each compute shader separately (the costliest in races: `884e450372cf9ea3`, 0.58 ms a frame).
- **In-app updates**: Settings > Updates > Check for updates installs new builds from this repository's releases.

Details and sources: the "Kart Native on the AYN Thor Max" section the patch adds to `dm/games/0400C3F00006E000/README.md`.

## Install and update

Download the APK from **Releases** (or the build's artifact under **Actions**) and install it. Each build installs over the last one. From 0.1.5 on, the app checks this repository's releases itself: it offers a new build when it starts, and **Settings › Updates › Check for updates** checks at once (the first update asks you to allow installs from Kart Native). The repository has to stay public for that, since the app checks without signing in. **Never uninstall it to update**: that deletes its saves and prepared game. Export a pack from Banana Native (the game's ⋯ menu › Export pack…) and Import pack… here to skip preparing again, if the shader library versions match.

## Build

The `build-apk` workflow runs on every change to `patches/` (or by hand from the Actions tab). It needs one repository secret, `KN_DEBUG_KEYSTORE` (the base64 of the signing keystore), so every build has the same key.

## Layout

- `upstream` branch: the Banana Native release this fork is built on, copied by the `mirror-upstream` workflow (tag in `upstream.env`).
- `patches/`: this fork's changes, applied on top of that release.
- `.github/workflows/`: the mirror and the APK build.

## Licence

The Android app is GPL-3.0-or-later as a whole, as Banana Native's is; nxnative's own files keep their MIT licence. See the `upstream` branch's `LICENSE` and `android/NOTICE.md`.
