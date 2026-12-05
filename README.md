# Kart Native

A fork of [Banana Native](https://git.eden-emu.dev/Wick3dPhant0m/BananaNative) that runs only **Mario Kart World 1.8.0**, tuned for the **AYN Thor Max** (Snapdragon 8 Gen 2, Adreno 740, 16 GB).

It installs as its own app beside Banana Native and does not replace it. Like Banana Native, it contains no game files, keys or firmware: you need your own dump of the game, made from your own console.

Work in progress.

## Layout

- `upstream` branch: the Banana Native release this fork is built on, copied by the `mirror-upstream` workflow (tag in `upstream.env`).
- `patches/`: this fork's changes, applied on top of that release.
- `.github/workflows/`: the mirror and the APK build.

## Licence

The Android app is GPL-3.0-or-later as a whole, as Banana Native's is; nxnative's own files keep their MIT licence. See the `upstream` branch's `LICENSE` and `android/NOTICE.md`.
