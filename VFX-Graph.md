[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/VFX-Graph) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/VFX-Graph-ru)

# VFX Graph

## Modules and GPU rendering

The runtime is split into `Core` and five rendering modules behind `IParticleBackend`:

- `Core`: `ParticleElement`, mode selection, scheduling, completion events, instance lifetime, and shared texture presentation.
- `Modules/Mesh`: compatibility checks, `BakeMesh`, vertex conversion, and Burst jobs.
- `Modules/RenderTexture`: native ParticleSystem rendering and estimated/live bounds.
- `Modules/RenderTextureAtlas`: shared camera/texture pages and automatic grouping.
- `Modules/GPU`: shader-based rendering for compatible ParticleSystem effects.
- `Modules/VFXGraph`: VFX Graph simulation and rendering, with no `BakeMesh` or per-particle CPU geometry conversion.
- `Modules/Shared`: the native ParticleSystem playback implementation shared by Mesh and RenderTexture.

These are code modules in the existing Unity assembly, not separately installable packages. The public namespace remains `ME.UITK.Particles`. `Auto` selects GPU, Mesh, RenderTexture or RenderTextureAtlas; VFX Graph is never selected automatically. VFXGraph is explicit and requires a prefab containing `VisualEffect` components with assigned graph assets, without ParticleSystem components.

Install **Visual Effect Graph 17.6.0** alongside **URP 17.6.0**. VFXGraph mode requires compute shader support and a VFX-compatible render pipeline/device. It renders into a transparent texture and uses the same UI texture presentation as RenderTexture; simulation remains in VFX Graph.

```csharp
var particles = new ParticleElement {
    pixelsPerUnit = 40f,
    gpuBounds = new Bounds(Vector3.zero, new Vector3(10f, 10f, 10f)),
    completionSettings = new ParticleCompletionSettings {
        timeEnabled = true,
        timeGreaterThan = 3f,
        stopOnCompletion = true,
    },
};
container.Add(particles);
particles.SetPrefab(vfxPrefab, ParticleRenderMode.VFXGraph);
particles.Play();
```

`gpuBounds` is the camera volume relative to the effect instance origin, in world units; it defaults to a 10-unit cube. It does not change the graph's own culling bounds. Use local-space graph effects, valid graph bounds, and transparent alpha-blended outputs for predictable UI composition. World positions explicitly authored into a graph must account for the adapter placing instances away from the scene. Additive-only outputs with zero alpha do not compose correctly through the UI texture.

`Play()` resets the graph and sends its configured initial event; `Stop()` disables simulation/rendering and clears the presented texture. `particleCount` uses Unity's delayed GPU readback. Natural completion waits until particles have been observed and all systems report asleep; empty effects or very short bursts missed by readback may never meet that condition. Use a time threshold for deterministic completion timing. `bakedVertexCount` is always zero in VFXGraph mode. This is not a zero-CPU-overhead renderer: cameras, UI composition and event polling still cost CPU/GPU time.

Use **Tools > ME.UITK.Particles > Create VFXGraph Sample** to create `Demo/VFXGraph/VFXGraph Burst.prefab` and its graph from Unity's Simple Burst template.
