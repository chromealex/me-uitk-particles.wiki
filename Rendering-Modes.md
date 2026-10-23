[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/Rendering-Modes) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/Rendering-Modes-ru)

# Rendering modes

## Rendering paths

`ParticleRenderMode` is a `[Flags]` mask. `Auto` includes GPU, Mesh, RenderTexture and RenderTextureAtlas. Pass any nonempty subset; excluded modes are never used, including fallbacks. VFXGraph remains an explicit standalone mode and cannot be combined with ParticleSystem modes.

```csharp
// All four ParticleSystem paths:
particles.SetPrefab(prefab, ParticleRenderMode.Auto);
// Everything except Atlas:
particles.SetPrefab(prefab, ParticleRenderMode.Auto & ~ParticleRenderMode.RenderTextureAtlas);
// Direct rendering only:
particles.SetPrefab(prefab, ParticleRenderMode.GPU | ParticleRenderMode.Mesh);
// Permit an atlas and its individual RT fallback:
particles.SetPrefab(prefab, ParticleRenderMode.RenderTexture | ParticleRenderMode.RenderTextureAtlas);
```

UXML accepts comma-separated names, for example `render-mode="GPU, Mesh"`. A single flag forces that mode. Empty/unknown masks and VFXGraph combinations are rejected. If no permitted path supports the prefab, `SetPrefab` throws before replacing the current effect. Without RT, Mesh does not calibrate against RT, and an Atlas-only request uses an atlas even for one effect. If its tile exceeds device/size limits, drawing pauses (`activeMode == None`) until the tile fits again; no excluded RT fallback is allocated.

Mode names were renamed: `Shader` -> `GPU` (value `4`), previous `GPU` -> `VFXGraph` (value `16`). Update external C# and UXML names accordingly; an old `GPU` name now selects the ParticleSystem path. `gpuBounds` retains its existing name.

Numeric enum values changed: old Auto `0` is now `15`, VFXGraph `3` is now `16`, Atlas `5` is now `8`; Mesh `1`, RT `2` and GPU `4` are unchanged. Project UXML has been updated to the new mode names. For external serialized numeric data, migrate these old values once before interpreting them as masks; old `3` and `5` now mean valid combinations and cannot be detected automatically.

`RenderTextureAtlas` is an additional native rendering path: up to four compatible effects share one camera, two textures and one alpha-resolve pass. `Auto` keeps GPU priority, compares Mesh/RT for Mesh-compatible effects, and groups eligible RenderTexture candidates (including measured RT winners) when four playing effects have matching tile dimensions/resolution. Existing groups remain shared down to two effects; a lone active effect returns to RT without restarting simulation.

The playground has a separate **SHARED TEXTURE ATLAS** card alongside RT. The stress test offers **RenderTextureAtlas** and quick presets for 4 or 16 elements with 10,000 total particles. Check `activeMode` for the actual path.

Atlas supports one local, view-aligned ParticleSystem per prefab, with `ParticleUI/Alpha` and particle sorting disabled. World-space trails, gravity, external interactions/shape renderers, additional components and uncertified shaders use RT. Bounds are estimated and checked before rendering; growing effects are regrouped. Tiles above 1024 pixels per axis or 128 world units fall back to RT only when its flag is allowed; otherwise drawing pauses. Atlas pages require 2048-pixel texture support. Stopped elements retain their tiles but do not draw; empty pages are released on disposal.

Atlas reduces camera/resolve overhead, not particle simulation or particle draw calls. Padding and partially occupied pages can increase texture memory/fill cost. Profile groups of effects on the target device; one effect is not expected to benefit.

```csharp
particles.SetPrefab(effectPrefab, ParticleRenderMode.RenderTextureAtlas);
particles.Play();
```

Auto checks GPU first, compares **Mesh / RenderTexture** for Mesh-compatible effects, and uses **RenderTexture / RenderTextureAtlas** for incompatible effects. Measured RT winners can also join Atlas; Mesh remains preferred when frame times are close. VFX Graph requires explicit `ParticleRenderMode.VFXGraph`.

There are **five rendering paths: Mesh, RenderTexture (RT), RenderTextureAtlas, GPU, and VFXGraph / VFX Graph**. `Auto` is a selection policy; VFX Graph remains explicit.

| Mode | Behavior |
| :--- | :--- |
| `Auto` | Selects GPU when compatible; otherwise compares Mesh/RT and groups eligible RT candidates into Atlas. Never selects VFX Graph automatically. |
| `Mesh` | Draws ParticleSystem geometry through UI Toolkit. Explicit Mesh rejects incompatible prefabs without replacing the current effect; it never switches rendering paths. |
| `RenderTexture` (RT) | Renders the native ParticleSystem through a camera into a transparent texture. |
| `RenderTextureAtlas` | Shares a camera and textures across compatible native effects, with RT fallback only when its flag is included. |
| `GPU` | GPU-based rendering for compatible ParticleSystem effects with supported modules. |
| `VFXGraph` / VFX Graph | Explicit mode for a prefab containing `VisualEffect` with an assigned VFX Graph. |

**Mesh** uses `ParticleSystemRenderer.BakeMesh` and UI Toolkit mesh drawing. It currently requires local-space billboard particles, the `ParticleUI/Alpha` shader, and unchanged material UV scale/offset. Trails are baked separately with `BakeTrailsMesh` and their own `ParticleUI/Alpha` material (also without UV scale/offset). Grid and Sprites Texture Sheet Animation use the baked UVs. Sprites must use Full Rect geometry without tight packing and share one texture; the sprite texture takes precedence over the material texture. Particle lights and custom vertex data remain incompatible with Mesh.

**RenderTexture** renders the native system with its materials, resolves alpha for UI composition, and displays the result in an expanded child element. The explicit RenderTexture card uses this path even for GPU-compatible trails.

![Trails compared across rendering modes in the screen overlay](https://github.com/chromealex/me-uitk-particles/raw/refs/heads/main/docs/media/trails.gif)


### Procedural GPU from a ParticleSystem prefab

`SetPrefab(prefab)` checks GPU compatibility first. Effect parameters come from the root ParticleSystem and its registered sub-emitters. The backend reads its settings and builds a static seed mesh and lifetime lookup texture; it never instantiates or simulates a ParticleSystem. The vertex shader computes position, rotation, size and color from elapsed time. A camera and transparent RenderTexture still provide UI composition, clipping and world-space presentation.

Supported inputs: one active root system, local simulation, unit scale, one or more guaranteed bursts at explicit times within Duration, no looping/prewarm/start delay, a total of up to 16,000 particles within maxParticles. Start lifetime/speed/size/rotation accept Constant or Two Constants; 3D Start Size supports separate X/Y billboard dimensions and preserves Z for particle access; start color accepts Color or Two Colors. Shape can be disabled, a full random Circle without additional transforms, or a Box volume with position, rotation and scale. Box Shell/Edge and direction randomization remain unsupported. Constant 3D gravity, a single Size over Lifetime curve and a single Color over Lifetime gradient are supported. simulationSpeed, useUnscaledTime, the ParticleUI/Alpha texture and material tint are used. Billboards must be view-aligned, unsorted, with default pivot and flip.

Burst schedules require constant whole counts, probability 1 and one cycle per entry. Simulation splits at birth times, preserving particle ages during large manual steps. Pause freezes the schedule, StopEmitting cancels future waves, Play restarts it, and checkpoints preserve its cursor. Continuous emission, repeating cycles and random burst counts remain unsupported. Box Rain and Emission Waves work unchanged in GPU.

Motion modules in GPU mode:

| Module | Supported settings |
| --- | --- |
| Rotation over Lifetime | Z rotation, Separate Axes disabled. |
| Velocity over Lifetime | Linear X/Y/Z in Local space, zero Orbital/Radial, Speed Modifier = 1. |
| Force over Lifetime | X/Y/Z in Local space, Randomize disabled. |
| Noise | Approximate GPU position turbulence, shared strength or Separate Axes, frequency, damping, constant Scroll Speed and Position Amount, 1–4 octaves with multiplier/scale, quality-dependent field sampling. Remap, Rotation Amount and Size Amount are unsupported. |

Rotation, velocity, force and noise strength accept Constant, Two Constants, Curve and Two Curves. Rates and their integrals use 256 samples across normalized lifetime. Noise without Trails or parent Sub Emitters uses a shared spatial curl field in a compute shader. Frequency controls spatial detail, Scroll Speed moves the field, and the system seed selects its pattern. Neighbouring particles follow coherent flow; their random values select strength curves rather than independent phases. Noise advects position without accumulating into base velocity. This approximates Unity Noise but does not reproduce its exact trajectories. Systems with Trails or parent Sub Emitters retain analytic wave Noise. No native ParticleSystem simulation is used; GetParticles reads GPU state for spatial Noise. Pause, replay, manual emission and SetParticles rebasing retain module motion.

**Trails:** Per Particle trails support local space, Stretch UVs, ratio, constant positive lifetime, Die With Particles, Size Affects Width, Inherit Particle Color, a width curve and color gradients. Assign a `ParticleUI/Alpha` trail material. Ribbon, World Space, lighting data, Size Affects Lifetime and random/multiple trail curves are rejected. GPU strips sample the analytic trajectory with 2–32 segments based on Min Vertex Distance and estimated travel, approximating native point placement. SetParticles reconstructs a live trail from the edited trajectory, so edits can move its history. Expired particles' tails survive Emit/rebasing until their lifetime ends, up to 16,000 retained strips per system. Stop and replay clear history. Natural completion waits for tails even when particleCount is zero.

**Sub Emitters:** Birth and Death support emission probability and Inherit Color/Size/Rotation. Up to eight active direct child systems may use zero local position/rotation, unit scale and the root simulation speed/clock. Each child must otherwise meet GPU compatibility, including one burst; its trails and motion modules are supported. Children emit only when triggered, at the parent's event position and exact simulation time, including large time steps. Collision, Trigger, Manual events, nested sub-emitters and Lifetime/Duration inheritance are rejected. CPU event scheduling creates seeds; particle movement and trails stay shader-driven without native ParticleSystem simulation. Particle APIs and Emit accept a child systemIndex in hierarchy order. particleCount sums the hierarchy; completion waits for children. SetParticles reschedules future natural deaths but does not generate Birth or death events for explicitly removed particles.

The existing Trails and Sub Emitters presets work in the GPU card and Auto.


Additional GPU modules (GPU approximations, not native Shuriken simulation):

| Module | Supported settings |
| --- | --- |
| Color / Size by Speed | Speed ranges, gradients/curves and random min/max values; Size supports separate X/Y axes. |
| Rotation by Speed | Z curves and speed range. Analytic rendering integrates eight samples per interval; stateful dynamics integrate per GPU step. |
| Texture Sheet Animation | Grid up to 256 tiles per axis, UV0, Whole Sheet or Single Row, Custom/Random row, Lifetime/Speed/FPS time, cycles and start frame. Sprites use an ordered UV lookup for Full Rect frames sharing one texture, including atlas rotation/flips; tight packing and missing/mixed textures are rejected. MeshIndex is rejected for Single Row. |
| Inherit Velocity | Initial or Current, with a snapshot of Main Custom emitter velocity. Transform/Rigidbody tracking is rejected, including on sub-emitters. |
| Lifetime by Emitter Speed | Curve and speed range applied at birth using Main Custom emitter velocity. |
| Limit Velocity over Lifetime | Local scalar or separate XYZ constant limits, damping, constant drag, size/velocity drag multipliers. |
| Collision | Up to eight snapshot Planes, constant bounce/dampen/lifetime loss, radius scale and kill speeds. No World collisions, messages or collider force. |
| Triggers | Up to eight snapshot SphereColliders, union of their volumes, Kill/Ignore for Inside/Outside/Enter/Exit. No Callback. |
| External Forces | Explicit List of up to eight snapshot spherical directional wind fields, constant XYZ and module multiplier. No field gravity/drag/vortex/vector texture. |
| Lights | GPU billboard glow from a Point Light template without shadows, range/intensity curves, color, ratio, maximum count and particle size/color/alpha options. No scene illumination or Light instances. |
| Custom Data | `GetCustomParticleData(List<Vector4>, ParticleSystemCustomData, systemIndex)` evaluates Vector/Color streams for live particles. Does not supply arbitrary material vertex streams or accept custom-data writes. |

Limit Velocity, Collision, Triggers and External Forces use a compute buffer and GPU state texture. They require compute shaders and writable RGBAFloat textures. The bounded integrator uses steps of about 1/60 second, up to 256 steps per call; large steps and fast particles can miss thin trigger volumes. Their trajectory is an approximation, not Unity Physics. Geometry and force settings are captured by SetPrefab, with no scene tracking. These stateful modules cannot yet share a system with Trails or parent Sub Emitters; the compatibility reason names this combination. Analytic parents can still emit children with GPU dynamics.

Stateful GPU particle counts use asynchronous readback and can lag a frame or more. `GetParticles`, `SetParticles`, Emit and Custom Data access synchronize GPU state when needed and may stall; ordinary simulation stays on GPU. The analytic path continues to count from lifetimes without readback. Glow selects at most the first maxLights particle slots before ratio filtering, so it may render fewer glows than Unity's light allocation.

Unsupported module settings, hierarchies, scripts, extra renderers, other materials or unsupported hardware cause Auto to fall back to Mesh/RenderTexture. Explicit `ParticleRenderMode.GPU` rejects incompatible prefabs before replacing the current effect. `ParticleElement.GpuCompatibility(prefab)` returns null when compatible, otherwise a reason; Editor/DEBUG compatibilityInfo also reports the fallback reason.

Curves and gradients use a 256-sample approximation. Random values preserve the configured ranges, but do not reproduce Unity's RNG sequence. Seeds are generated when the backend is created; Play reuses them. Call SetPrefab again to apply changed prefab settings. This is a limited GPU implementation, not complete Shuriken parity. bakedVertexCount is zero; particleCount uses lifetimes for analytic motion and delayed GPU readback for stateful dynamics. Natural completion and Stop use the standard element API.

### Bounds without viewport cropping

Before playback, the adapter samples the hierarchy's native renderer bounds, including children and trails, with **10% padding** and a minimum margin. It then checks live bounds before camera rendering and grows the capture area when needed.

The texture is positioned relative to the emitter, so asymmetric bounds do not shift the effect. Its resolution is capped at **1024 pixels per side**: larger bounds reduce detail, rather than cropping the effect or changing its UI size.

The initial simulation is limited to **15 seconds / 450 steps**. Long-running or randomized effects rely on runtime growth beyond that preview. This is a sampled estimate, not a mathematical bound for arbitrary shader displacement.
