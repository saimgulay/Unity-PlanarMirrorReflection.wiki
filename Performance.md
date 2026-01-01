# Performance Guide

Planar reflections can be expensive because each mirror can trigger an extra camera render.

## Recommended Optimisations
- Enable `requireVisibility`
- Increase `updateEveryNFrames` (2–3 is often acceptable)
- Use `maxRenderDistance`
- Disable reflection shadows via `disableShadowsInReflection`
- Lower `resolutionScale` on constrained platforms

## RenderTexture Stability
If you see frequent reallocations:
- Enable `lockRtSize` (e.g. 1024×1024)
- Or increase `resizeHysteresis`
