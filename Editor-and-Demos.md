[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/Editor-and-Demos) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/Editor-and-Demos-ru)

# Editor and demos

## Editor UI Toolkit

`ParticleElement` works in `EditorWindow.rootVisualElement` and UI Toolkit custom Inspectors without entering Play Mode. Keep the library's `Editor` folder, and reference `ME.UITK.Particles` from your editor assembly. Put the consuming window script in an `Editor` folder. No UIDocument or PanelSettings is needed for an editor window.

```csharp
using ME.UITK.Particles;
using UnityEditor;
using UnityEngine;

public sealed class MyParticleWindow : EditorWindow {

    private ParticleElement particles;

    [MenuItem("Window/My Particles")]
    public static void Open() {

        GetWindow<MyParticleWindow>();

    }

    public void CreateGUI() {

        this.particles?.Dispose();
        this.rootVisualElement.Clear();
        this.particles = new ParticleElement();
        this.particles.style.flexGrow = 1;
        this.particles.style.minHeight = 240;
        var prefab = AssetDatabase.LoadAssetAtPath<GameObject>("Assets/MyEffect.prefab");
        this.particles.SetPrefab(prefab);
        this.rootVisualElement.Add(this.particles);
        this.particles.Play();

    }

    private void OnDisable() {

        this.particles?.Dispose();

    }

}
```

Use **Tools > ME.UITK.Particles > Editor Preview** to select a prefab and rendering mode.

Edit Mode uses real editor time for both completion clocks, manual ParticleSystem/VFX simulation, and explicit camera render requests. Auto uses compatibility selection (GPU, otherwise Mesh or texture paths), without the Play Mode FPS benchmark. Texture previews require a pipeline supporting `RenderPipeline.StandardRequest`; verified with this project's URP 17.6.0 on Unity 6000.6.0f1. Runtime UIDocuments still require Play Mode.

Detach, Dispose, assembly reload and Play Mode transitions release preview resources. With domain reload disabled, attached editor elements restart on mode transitions. With domain reload enabled, rebuild the UI in CreateGUI. Ordinary prefab MonoBehaviour Update logic is not simulated by this adapter.

## Playground

Each panel includes a **VFXGraph** card with the VFXGraph Burst sample. Preset buttons change the Auto, RenderTexture and Atlas cards; emit, clear, repeat and layering controls apply to all four cards.

Additional module presets: **Color over Lifetime**, **Size Pulse**, **Rotation over Lifetime**, **Velocity Drift**, **Force over Lifetime**, **Noise Turbulence**, **Limit Velocity**, **Box Rain**, **Emission Waves**, **Texture Sheet Animation** (4-frame grid), and **Texture Sprite Atlas** (4 sprites sharing one texture). Use **Tools → ME.UITK.Particles → Update Demo Presets** to regenerate the preset assets and update their references in the existing playground scene. This overwrites generated preset edits. Unsupported GPU or Mesh combinations display their compatibility reason; VFXGraph continues to use its own VFX Graph.

The demo contains **Sparks**, **Confetti**, **Trails**, and **Sub Emitters** prefabs, presented in screen overlay and a native world-space `UIDocument`. Each panel compares Auto against forced RenderTexture. The world-space panel is tilted 18° around X.

| Control | Action |
| :--- | :--- |
| Preset buttons | Replace the particle prefab. |
| Emit particles / Emit here | Restart all effects / one effect. |
| Repeat | Restart every 2.8 seconds. |
| Clear | Stop repetition and clear particles. |
| Clipping | Apply the viewport mask. |
| Behind UI / Above UI | Change sibling order around an opaque, clickable button. |

Assign your own prefabs through `ParticleDemo.prefabs` in the Inspector.

**Tools → ME.UITK.Particles → Open Demo** opens the existing scene. `Build and Open Demo` regenerates the sample scene and assets in `Demo/Generated`. **It overwrites manual changes to those generated assets.** Opening the existing scene does not require regeneration.

## Stress test

Auto selection runs inside `ParticleElement`. Mesh-compatible effects that cannot use GPU compare Mesh and RenderTexture on the same live simulation (0.5-second warm-up and at least 1 second / 12 frames per path). Sampling starts with Mesh and pauses while playback is paused or the application lacks focus. Selection repeats when the live count changes by more than 2x, or jobs, the job vertex threshold, density or element size change. When RT wins, eligible effects can join Atlas without restarting simulation; Atlas grouping uses the group-size heuristic, not a separate timing comparison. RT must beat Mesh by 5%; frame caps and unrelated frame load affect the result. `isAutoSelecting` reports calibration, `activeMode` reports the current path and `compatibilityInfo` includes frame times. VFXGraph remains explicit.

VFXGraph uses `Demo/Stress/VFXGraph Stress.prefab`, a separate VFX Graph with exposed `ParticleCount`, `SizeMin` and `SizeMax`. Counts are distributed across the selected UI elements; overdraw changes particle size. The graph has a fixed capacity of 50,000 per instance and emits a 30-second burst, so Apply / restart and Measure both restart it. Its static elliptical distribution differs from the native ParticleSystem box with noise: compare renderer workloads with this difference in mind. VFXGraph alive counts arrive with a delay; Mesh jobs does not apply to VFXGraph.


Open [`ParticleStressTest.unity`](https://github.com/chromealex/me-uitk-particles/blob/main/Demo/ParticleStressTest.unity) and enter Play Mode.

- Choose **1,000 / 5,000 / 10,000 / 25,000 / 50,000** particles across **1 / 4 / 16** UI elements.
- Compare **Auto**, **Mesh**, **RenderTexture**, **RenderTextureAtlas**, and **VFXGraph**. **Mesh jobs** toggles worker-thread vertex conversion; press **Apply / restart** after changing the workload.
- Enable **Large particles / overdraw** to increase transparent pixel coverage.
- **Measure 10 seconds** restarts the effect, warms up for 2 seconds, then records average FPS, average/worst frame time, and whole-frame GC bytes with the HUD frozen.

GC here includes the entire Unity frame, Editor overhead, and other systems. It is separate from the scoped zero-allocation adapter benchmark. Compare runs at the same resolution, quality settings, focus and profiler settings; use a Player build for representative results. RT creation includes synchronous bounds pre-simulation and can stall with large workloads.

The dedicated [`StressParticles.prefab`](https://github.com/chromealex/me-uitk-particles/blob/main/Demo/Stress/StressParticles.prefab) uses a seeded burst and a 30-second lifetime. Rebuild only this scene with **Tools > ME.UITK.Particles > Build and Open Stress Test**.

### Mesh jobs

For large Mesh effects, vertex position and color conversion runs through Unity's Job System. This also applies when **Auto** selects Mesh. Small effects retain the synchronous path. Native `BakeMesh`, source-data copying and UI submission still run on the main thread; RenderTexture uses the existing camera path.

```csharp
var effect = new ParticleElement {
    useJobs = true,
    jobVertexThreshold = 4096,
};
effect.SetPrefab(prefab, ParticleRenderMode.Auto);
```

UITK owns the temporary output buffers and waits for the registered jobs before consuming them via [`AddMeshGenerationJob`](https://docs.unity.cn/6000.1/Documentation/ScriptReference/UIElements.MeshGenerationContext.html). Each job works on its own mesh chunk; no Unity objects or managed collections are passed to workers. `ParticleVertexJob` is Burst-compiled from its own runtime file, with an explicit Burst package dependency. Synchronous compilation can add a one-time Editor warm-up cost on first use. Scheduling and data copying have a cost, so compare with `useJobs = false` on your target device. The existing Confetti allocation measurements cover the small synchronous path, not the new jobs path.
