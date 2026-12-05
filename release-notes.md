## What's new

- **Big CPU fix from Banana Native (always on):** a lookup table in the renderer filled up during races and then cost about a quarter of the renderer thread's CPU time. Found by a Banana Native contributor on an AYN Thor running Mario Kart World.
- **Render straight to memory (Turnip, experimental):** Game settings. Draws every pass straight to memory instead of in tiles, which skips the extra geometry pass tiles need. Another game on the same Thor got 10-15% faster this way. Takes effect at the next start.
- **Pick render mode by timing (Turnip, experimental):** Game settings. Turnip times each pass both ways and keeps the faster. Next start.
- **Lighter GPU barriers (experimental):** Game settings. Ported from Banana Native.
