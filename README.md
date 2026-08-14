# Unity Shader Pack

A collection of ready-to-use HLSL shaders for Unity's Universal Render Pipeline (URP). The shaders use URP Lit as their base, preserving standard URP lighting while adding 16 visual effects. Example materials and a demo scene are included so you can quickly preview and adapt each shader for your project.

![Unity Shader Pack preview](ScreenShot/ShaderPack_Preview.png)

## Included effects

| Category | Shaders |
| --- | --- |
| Outlines | `OutlineScreenSpace`, `OutlineScreenSpaceBox`, `OutlineWorldSpace`, `OutlineWorldSpaceBox` |
| Surface animation | `PlaneWave`, `SurfaceWave`, `SurfaceSpike`, `RandomSpike`, `Pulse` |
| Transparency & lighting | `Transparent`, `Glass`, `Hologram`, `XRay`, `OccludedOnly` |
| Stencil effects | `StencilMask`, `StencilCutout` |

Each shader is accompanied by an example material. A demo scene is also included at `Assets/Scenes/ShaderPack.unity`.

## Requirements

- A Unity project configured to use the Universal Render Pipeline (URP)
- The Universal RP package installed in the project

## Installation

1. Download [`GameShaderPack.unitypackage`](GameShaderPack.unitypackage).
2. Open your Unity project.
3. Go to **Assets > Import Package > Custom Package...**.
4. Select the downloaded package and click **Import**.
5. Open the included demo scene or assign one of the imported materials to a compatible mesh.

Imported assets are placed under `Assets/ShaderPack`.

## Package structure

```text
Assets/
├── Scenes/
│   └── ShaderPack.unity
└── ShaderPack/
    ├── Material/
    └── Shader/
```

## Usage

Use the included materials as a starting point, or create a new material and select the shader you want to use. Because the shaders are based on URP Lit, standard Lit material settings and scene lighting affect their appearance. Adjust the exposed material properties in the Inspector to match your scene, then assign the material to a GameObject's Renderer.

> Shader appearance can vary depending on your Unity version, render pipeline, scene lighting, camera settings, and post-processing configuration. Test the effects in your target project before production use.

## Contents

- `GameShaderPack.unitypackage` — importable Unity package
- `ScreenShot/ShaderPack_Preview.png` — combined effect preview
- 16 HLSL shader files
- 16 example materials
- 1 demo scene
