## New
- **Direct MSAA Mosaic reader:** When MosaicTools isn't connected, RADCounter now reads the active Mosaic panel directly via MSAA (`oleacc.dll` / `IAccessible`) on a dedicated background thread instead of jumping straight to deep UIA tree walks. Exact priority order: **MT Pipe → MSAA → UIA** (UIA is used only if MSAA fails or times out).

## Fixes
- **Much lower idle CPU usage:** Eliminated a recurring multi-second UI-thread stall every 5 seconds by updating the **Recent Studies** list in place instead of clearing and rebuilding every row, skipping unchanged **This Shift** bar and **Stat** row rebuilds, moving the window drop shadow onto a static background layer so content updates don't re-blur the whole window, and throttling the 500 ms active-study timer to update only when the displayed text or study actually changes.
