## What's new

- **Faster shadow clears (on by default, can be switched during play):** each frame draws three large shadow maps, and on a Thor each one spent about 0.27 ms being wiped before anything was drawn into it. They are now wiped with a plain draw, which should be much cheaper. From Asterwake, where the title picture stayed identical. Not yet measured in Kart Native. If shadows ever look wrong, turn it off in the game's settings.
- **From 0.1.19: Hold 60 fps no longer slows the game down** (off by default): it keeps the game at normal speed down to 30 fps.
- **A test GPU driver** is attached below (`turnip-thor-lowreg.zip`; `turnip-thor-plain.zip` is the same build without the change, to compare), for the Thor's Adreno 740 only. Not needed to play.
