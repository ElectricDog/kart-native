## What's new

- **Fewer pass splits (experimental, off):** Game settings › Fewer pass splits. Mario Kart World re-sets the same render targets in the middle of the 3D scene; the mesh emulation stopped there and broke the scene into about 11 extra passes every frame. With this on, that geometry is prepared in fewer, larger batches, so the GPU does less work in races. Turn it off if anything looks wrong.
- **Per-dispatch GPU timing (for testing):** `DM_VK_GPUPROF_DISP=1` with `DM_VK_GPUPROF=50` in Extra environment times each compute shader on its own in the profiled frames.
- Nothing else changes with both off: same defaults as 0.1.5.
