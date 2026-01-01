# Installation

## Requirements
- Unity project using **Universal Render Pipeline (URP)**.

## Option A — Use this repository as a demo project
Open the repository folder as a Unity project and run:
- `Assets/Scenes/SampleScene.unity`

## Option B — Copy into an existing URP project
Copy these folders into your URP project:
- `Assets/Scripts/`
- `Assets/Shaders/`
- `Assets/Materials/`
- `Assets/Scenes/` (optional)

## Recommended Layer Setup (Important)
To avoid recursive reflections:
1. Create a layer (e.g. `Mirror`).
2. Put the mirror surface object on that layer.
3. In `PlanarMirrorSurface.reflectionCullingMask`, **exclude** the `Mirror` layer.
