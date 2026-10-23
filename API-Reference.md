[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/API-Reference) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/API-Reference-ru)

# API reference

## API reference

Particle and vertex counts and thresholds (`particleCount`, `bakedVertexCount`, `jobVertexThreshold`, `countLessThan`) use `uint`. Stress-test `Configure` also takes `uint` counts. When passing signed variables, validate their range before conversion. Unity buffer sizes and collection indices retain `int`.

Namespace: **`ME.UITK.Particles`**

| Member | Purpose |
| :--- | :--- |
| `ParticleElement()` | Create an element; attach it to a panel before using simulation APIs. |
| `SetPrefab(GameObject value, ParticleRenderMode mode = ParticleRenderMode.Auto)` | Replace the prefab, release the backend and reset playback intent. Explicit Mesh/GPU validate compatibility; VFXGraph requires a VFX prefab. |
| `Play() / Stop()` | Restart from the beginning / immediately stop and clear. |
| `Pause() / Resume() / StopEmitting()` | Freeze simulation and completion time / continue / drain existing particles without new emission. |
| `Emit(uint count, int systemIndex = 0)` | Add a burst using configured start parameters. |
| `EmitIn(VisualElement target, uint count, int systemIndex = 0)` | Add a burst across another element’s current rectangular bounds. |
| `SetPosition(Vector2 offset) / positionOffset` | Set/read the UI offset from contentRect.center; default zero. |
| `SetTint(Color color) / tint` | Set/read the final color multiplier; default white, finite channels in [0, 1]. |
| `SetVisualScale(float value) / visualScale` | Set/read the visual multiplier of pixelsPerUnit; default 1, finite and positive. |
| `SetSystemScale(Vector3 value) / systemScale` | Set/read the multiplier of the prefab root scale; default Vector3.one, finite positive axes. |
| `simulationSpeed` | Read/write speed multiplier, default 1, finite and nonnegative. Zero does not pause completion time. |
| `pixelsPerUnit` | Read/write UI units per simulation unit, default 65f; use a finite positive value. |
| `GetParticles(ParticleSystem.Particle[] particles, int size = -1, int offset = 0, int systemIndex = 0)` | Return the number copied to a reusable buffer. |
| `SetParticles(ParticleSystem.Particle[] particles, int size = -1, int offset = 0, int systemIndex = 0)` | Write particles from a buffer without restarting playback. |
| `GetParticleCount(int systemIndex = 0)` | Return uint live count for one system. |
| `SimulationToLocal(Vector3 position, int systemIndex = 0) / LocalToSimulation(Vector3 position, int systemIndex = 0)` | Convert between simulation coordinates and element-local UI coordinates; return Vector3. |
| `supportsParticleAccess / particleSystemCount` | Read-only access support and system count: native hierarchy / GPU root plus registered sub-emitters / VFXGraph 0. |
| `capabilities` | Read-only ParticleCapabilities flags; None until initialized. |
| `isAlive / isPlaying / isPaused` | Read-only live-or-pending-emission / active unpaused run / explicit pause state. |
| `completionSettings / hasCompletedPlayback` | Read/write completion settings / read-only result of the current run. |
| `RegisterCallback<ParticleCompletedEvent>() / UnregisterCallback<ParticleCompletedEvent>()` | Inherited UITK subscription API for the completion event. |
| `activeMode / isAutoSelecting` | Read-only selected rendering mode / whether Auto is still choosing. |
| `compatibilityInfo` | Read-only diagnostic explanation in Editor or DEBUG; placeholder otherwise. |
| `hasInstance` | Read-only backend initialization state, including GPU and VFXGraph. |
| `particleCount / bakedVertexCount / renderBounds` | Read-only total live count / latest baked vertex count / backend render bounds. VFXGraph counts are asynchronous. |
| `useJobs / jobVertexThreshold` | Read/write Mesh job settings; defaults true / 4096u. |
| `gpuBounds` | Read/write VFXGraph capture Bounds, default center zero and size (10,10,10); finite values and positive size. |
| `ParticleElement.MeshCompatibility(GameObject source)` | Return the first MeshCompatibilityResult. |
| `ParticleElement.GpuCompatibility(GameObject source)` | Return null if compatible, otherwise an explanatory string. |
| `ApplyUxmlSettings()` | Immediately apply pending uxml* settings with current USS overrides. |
| `Dispose()` | Release resources and clear the prefab/playback intent; remove from hierarchy separately. |

```csharp
// Replace the current effect and explicitly choose the texture path.
particles.SetPrefab(trailsPrefab, ParticleRenderMode.RenderTexture);
particles.Play();

Debug.Log($"{particles.activeMode}: {particles.compatibilityInfo}");
Debug.Log($"Live particles: {particles.particleCount}");

particles.Stop();
particles.Dispose();
particles.RemoveFromHierarchy();
```

### Lifecycle, presentation and diagnostics

The snippets below are independent usage examples. `root` is an attached VisualElement, `effectPrefab` is a ParticleSystem prefab, and `vfxPrefab` is a VFX Graph prefab. Import the three namespaces shown below. Read diagnostics after initialization; counts and bounds update during rendering.

```csharp
using ME.UITK.Particles;
using UnityEngine;
using UnityEngine.UIElements;

var particles = new ParticleElement {
    pixelsPerUnit = 65f,
    useJobs = true,
    jobVertexThreshold = 4096u,
    simulationSpeed = 1f,
};
particles.style.width = 400f;
particles.style.height = 240f;
particles.SetPrefab(effectPrefab, ParticleRenderMode.Auto);
root.Add(particles);
particles.Play();

particles.Pause();
Debug.Log($"Paused: {particles.isPaused}, alive: {particles.isAlive}");
particles.Resume();
particles.StopEmitting();
Debug.Log($"Playing: {particles.isPlaying}, completed: {particles.hasCompletedPlayback}");

particles.SetPosition(new Vector2(10f, -5f));
particles.SetTint(new Color(1f, .8f, .5f, .75f));
particles.SetVisualScale(1.5f);
particles.SetSystemScale(new Vector3(2f, 1f, 1f));
Debug.Log($"Offset: {particles.positionOffset}, tint: {particles.tint}");
Debug.Log($"Scales: {particles.visualScale}, {particles.systemScale}");

Debug.Log($"Backend: {particles.hasInstance}, mode: {particles.activeMode}");
Debug.Log($"Selecting: {particles.isAutoSelecting}, {particles.compatibilityInfo}");
Debug.Log($"Particles: {particles.particleCount}, vertices: {particles.bakedVertexCount}");
Debug.Log($"Bounds: {particles.renderBounds}, systems: {particles.particleSystemCount}");

particles.Stop();
particles.Dispose();
particles.RemoveFromHierarchy();
```

Check capabilities on an initialized, attached element before optional operations. Run the following after layout, for example inside a button click handler, not after Dispose:

```csharp
if ((particles.capabilities & ParticleCapabilities.EmitIn) != ParticleCapabilities.None) {
    particles.EmitIn(button, 32u);
}
if ((particles.capabilities & ParticleCapabilities.Emit) != ParticleCapabilities.None) {
    particles.Emit(8u, systemIndex: 0);
}
```

`ParticleCapabilities` is a flags enum: `None`, `Pause`, `StopEmitting`, `SimulationSpeed`, `Position`, `Tint`, `Scale`, `ParticleAccess`, `Emit`, `EmitIn`, `CoordinateConversion`. All backends support the first six features; only native and GPU support the last four. `ParticleRenderMode` values are `Auto`, `Mesh`, `RenderTexture`, `RenderTextureAtlas`, `GPU`, `VFXGraph`. Auto checks GPU first, then selects a native rendering path when GPU is incompatible. VFXGraph requires explicit selection.

### Reusable buffer and coordinate conversion

Allocate the buffer once and call `MoveParticles` from your update after attachment, Play and resolved layout. This example moves particles 20 UI units per second, preserving depth and accounting for the selected simulation space and effect scales. Grow the buffer only when needed. Use a valid child index to edit another native system.

```csharp
var buffer = System.Array.Empty<ParticleSystem.Particle>();

void MoveParticles(int systemIndex) {

    if (particles.supportsParticleAccess == false) {
        return;
    }

    var required = checked((int)particles.GetParticleCount(systemIndex));
    if (buffer.Length < required) {
        System.Array.Resize(ref buffer, required);
    }

    var count = particles.GetParticles(buffer, systemIndex: systemIndex);
    for (var i = 0; i < count; i++) {
        var local = particles.SimulationToLocal(buffer[i].position, systemIndex);
        local.x += 20f * Time.deltaTime;
        buffer[i].position = particles.LocalToSimulation(local, systemIndex);
    }

    particles.SetParticles(buffer, size: count, offset: 0, systemIndex: systemIndex);

}

MoveParticles(systemIndex: 0);
```

For a partial read, use `GetParticles(buffer, size: 8, offset: 4, systemIndex: 0)` with a buffer of at least eight entries, and pass the returned count to `SetParticles(buffer, size: count, offset: 4, systemIndex: 0)`. Offset is the starting particle in the system, not an array index. GPU requires offset <= live count and replaces the tail after that offset; do not use partial writes to preserve an untouched tail. See [per-particle control](https://github.com/chromealex/me-uitk-particles/wiki/API-Reference#per-particle-control) for supported fields and lifetime handling.

### GPU compatibility and VFXGraph bounds

```csharp
var shaderReason = ParticleElement.GpuCompatibility(effectPrefab);
if (shaderReason == null) {
    particles.SetPrefab(effectPrefab, ParticleRenderMode.GPU);
    particles.Play();
} else {
    Debug.Log(shaderReason);
}

particles.gpuBounds = new Bounds(Vector3.zero, new Vector3(20f, 12f, 10f));
particles.SetPrefab(vfxPrefab, ParticleRenderMode.VFXGraph);
particles.Play();
Debug.Log(particles.gpuBounds);
```

VFXGraph bounds configure capture, not the VFX Graph’s own culling bounds. VFXGraph particle access (`GetParticles`, `SetParticles`, `GetParticleCount`), manual emission and coordinate conversion throw `NotSupportedException`. Missing initialization throws `InvalidOperationException` for particle access. Invalid ranges, scales, tint or unresolved emission geometry throw argument/state exceptions; wait for layout rather than passing zero-size elements.

### All declarative C# properties

The `uxml*` properties correspond to the attributes in [UXML and USS](https://github.com/chromealex/me-uitk-particles/wiki/UXML-and-USS#uxml-and-uss). ApplyUxmlSettings flushes their scheduled application before an immediate Play. USS overrides still take priority. These aliases are a separate configuration approach. Position, tint, scales and speed also have declarative properties; see the markup examples in [Transfers and state](https://github.com/chromealex/me-uitk-particles/wiki/Transfers-and-State#color-scale-speed-and-attractors-in-markup).

```csharp
var particles = new ParticleElement {
    uxmlPrefab = effectPrefab,
    uxmlRenderMode = ParticleRenderMode.Auto,
    uxmlAutoPlay = false,
    uxmlPixelsPerUnit = 65f,
    uxmlUseJobs = true,
    uxmlJobVertexThreshold = 4096u,
    uxmlGpuBoundsCenter = Vector3.zero,
    uxmlGpuBoundsSize = new Vector3(10f, 10f, 10f),
    uxmlCompletionTimeEnabled = true,
    uxmlCompletionTimeGreaterThan = 2f,
    uxmlCompletionCountEnabled = true,
    uxmlCompletionCountLessThan = 1u,
    uxmlCompletionMatch = ParticleCompletionMatch.All,
    uxmlCompletionClock = ParticleCompletionClock.Unscaled,
    uxmlStopOnCompletion = true,
};
particles.style.width = 400f;
particles.style.height = 240f;
root.Add(particles);
particles.ApplyUxmlSettings();
particles.Play();
```

For all `ParticleCompletionSettings` fields, `ParticleCompletionMatch.Any` / `All`, `ParticleCompletionClock.Unscaled` / `Scaled`, and event subscription/unsubscription, see the complete [playback completion example](https://github.com/chromealex/me-uitk-particles/wiki/Playback-and-Lifecycle#playback-completion).

### Check compatibility before creating an element

```csharp
var result = ParticleElement.MeshCompatibility(effectPrefab);
if (result == MeshCompatibilityResult.Compatible) {
    Debug.Log("The prefab can use the mesh path.");
} else {
    Debug.Log($"RenderTexture fallback: {result}");
}
```

`MeshCompatibilityResult` values: `Compatible`, `MissingPrefab`, `NoParticleSystem`,
`UnsupportedSimulationSpace`, `TrailsEnabled`, `LightsEnabled`, `TextureSheetAnimationEnabled`,
`CustomDataEnabled`, `MissingRenderer`, `UnsupportedRenderMode`, `MissingMaterial`,
`MissingShader`, `UnsupportedShader`, and `MaterialUvTransform`.
The method returns one result, not a flags combination. `compatibilityInfo` remains a readable UI description.

Instances are created while attached to a panel: runtime panels require Play Mode; editor panels (EditorWindow and UI Toolkit Inspectors) also work in Edit Mode. Detach releases cameras, textures, meshes, and the prefab instance; attach recreates them and honors the retained playback intent. A detached effect restarts rather than resuming its previous simulation time.

## Per-particle control

`supportsParticleAccess` is true for Mesh, RenderTexture, RenderTextureAtlas and
GPU, including Auto when it selects any of these paths. VFXGraph does not support
this API and throws `NotSupportedException`. Before initialization or after disposal,
access throws `InvalidOperationException`.

GPU exposes the root (`systemIndex = 0`) and registered sub-emitter systems in local simulation space. It supports
position, velocity, startLifetime, remainingLifetime, startColor, uniform startSize or nonuniform startSize3D (billboard X/Y),
2D rotation and angularVelocity. Other Particle fields are retained but do not add
unsupported rendering features or simulation modules. GetParticles evaluates the
last rendered simulation time; SetParticles rebases motion and lifetime curves at
that time and updates the mesh. Gravity continues to apply. No native ParticleSystem
is created. Play restores the original prefab burst after edits.
GPU limits writes to `min(maxParticles, 16000)` and rejects offsets beyond the
live count. A write retains the prefix before offset and replaces the rest with the
supplied particles; nonpositive remainingLifetime entries are removed. Mesh/buffer
growth can allocate, and writes upload geometry; unchanged simulation stays on the GPU.

`GetParticles` / `SetParticles` use a reusable `ParticleSystem.Particle[]` and Unity's
native semantics. `size` defaults to -1 (the whole buffer); `offset` defaults to 0
and addresses particles in the system. Pass the returned count back to SetParticles.
Sizes and offsets use `int` to match Unity's API. Invalid buffer ranges throw.

`particleSystemCount` includes inactive child systems; `systemIndex` defaults to 0,
the first system in `GetComponentsInChildren<ParticleSystem>(true)` order. Indices
remain valid for the current instance only. `GetParticleCount(systemIndex)` returns
the count for that system; `particleCount` remains the total across all systems.

Position and velocity use the selected system's simulation space, not UI pixels.
For Local space, coordinates are relative to that system's transform. World-space
positions include the adapter's offscreen instance placement; Custom space follows
the configured custom transform. Calls do not convert coordinates or restart playback.
Use this during playback; SetParticles does not resume an element stopped with Stop.
Negative remainingLifetime removes a particle. Read-modify-write in the same frame,
and reuse the buffer between frames (grow it when necessary).

```csharp
// Allocate once, after attachment and Play(). Local simulation space in this example.
var buffer = new ParticleSystem.Particle[particles.GetParticleCount()];

// Each update:
var count = particles.GetParticles(buffer);
for (var i = 0; i < count; i++) {
    buffer[i].position += Vector3.up * Time.deltaTime;
}

particles.SetParticles(buffer, count);
// Child system: GetParticles(buffer, systemIndex: 1), SetParticles(buffer, count, systemIndex: 1).
```

## Runtime controls and button bursts

```csharp
particles.simulationSpeed = .5f; // Multiplier of the prefab's simulation speed.
particles.SetPosition(new Vector2(10f, -5f)); // Offset from the element's center, in UI units.
particles.SetTint(new Color(1f, .8f, .5f, .75f));
particles.Emit(12u); // Additional particles in system 0, without resetting existing particles.

// The ParticleElement should overlay the desired area and share a panel with the button.
// A click occurs after layout, so the button's size and transforms are available.
button.clicked += () => particles.EmitIn(button, 32u);
```

`EmitIn(VisualElement target, uint count, int systemIndex = 0)` emits a one-shot burst
uniformly across the target's rectangular border box. It accounts for target translation,
rotation, scale, nested layouts, the effect's position offset and both effect scales.
The target and effect must share a panel and have resolved, nonzero layout. The method
samples current geometry on each call; it does not subscribe to the target or move
existing particles after resize. Rounded corners, clipping masks and transparent image
regions do not restrict the sampled rectangle. Particles can leave the rectangle as they move.

`Emit(uint count, int systemIndex = 0)` uses the system's configured start parameters.
Native EmitIn overrides only the spawn position and bypasses Shape positioning; other
start parameters remain native. GPU Emit reuses its sampled start templates, and
EmitIn overrides their positions. Both preserve existing particles and keep paused
runs paused. Requested counts are capped to available maxParticles capacity (GPU:
min(maxParticles, 16000)); counts above int.MaxValue throw before reaching Unity.
VFXGraph Emit and EmitIn throw NotSupportedException because arbitrary VFX Graphs do not
provide a standard manual particle-spawn contract.

An Emit/EmitIn call on a stopped, initialized effect starts a manual run, suppressing
its automatic prefab burst/emission for that run. No preliminary Play is needed.
A later Play restores ordinary prefab playback. Emission during a running effect adds
to its current particles; emission after a reported completion arms a new completion
cycle without restarting the simulation. Zero-count calls do not start a run.

`simulationSpeed` defaults to 1 and multiplies the original speed/playRate of each
system. It accepts finite nonnegative values, including zero. Speed zero freezes
simulation but does not pause completion time thresholds; use Pause to freeze both.
Changes do not reset particle age. Position and tint affect presentation in all modes,
including VFXGraph, without modifying the prefab or particle data. Tint channels must be
finite and in [0, 1], and multiply the final RGB and alpha. A white tint restores normal output.

State and feature queries:

- `isAlive`: the backend has live particles or pending emission. VFXGraph state/counts can lag.
- `isPlaying`: there is an active run, it is not paused, and isAlive is true. Speed zero is still a running state.
- `isPaused`: explicit Pause state; a paused effect can remain alive.
- `capabilities`: ParticleCapabilities flags for the initialized backend, None before initialization.
  All backends support Pause, StopEmitting (VFXGraph requires OnStop handling), SimulationSpeed,
  Position, Tint and Scale. Native and GPU also support ParticleAccess, Emit, EmitIn
  and CoordinateConversion. Query again after SetPrefab or backend recreation.
