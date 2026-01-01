# PlanarMirrorSurface Component

`PlanarMirrorSurface` renders planar reflections in URP using a hidden secondary camera and a RenderTexture.

## Key Features
- Visibility gating (`requireVisibility`)
- Frame skipping (`updateEveryNFrames`)
- Distance culling (`maxRenderDistance`)
- RenderTexture stability:
  - `lockRtSize` (fixed RT)
  - `resizeHysteresis` (reduce realloc churn)
- Optional player-centric radius mask:
  - `player`, `radius`, `radiusFeather`
- Plane orientation modes:
  - Ground / Wall / Custom normal

## Script → Shader Data (MaterialPropertyBlock)
The component sets:
- `_MirrorTex`
- `_PlanePosWS`
- `_PlaneNormalWS`
- `_MirrorVP`
- `_PlayerPosWS`, `_Radius`, `_RadiusFeather` (mask)
